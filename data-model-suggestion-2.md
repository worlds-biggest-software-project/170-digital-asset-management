# Data Model Suggestion 2: Event-Sourced / Audit-First

> Project: Digital Asset Management · Created: 2026-05-20

## Philosophy

This model uses event sourcing as its architectural foundation: every change to the system is captured as an immutable event in an append-only event store. The current state of any asset, collection, or permission is derived by replaying its event history. Materialised read models (CQRS pattern) provide fast query access for the UI and API without scanning the event log.

This approach is rooted in the insight that DAM platforms have exceptionally strong audit requirements — rights compliance demands knowing who accessed which asset and when, licence management requires temporal queries ("was this asset licensed for web use on March 15?"), and regulatory environments (GDPR, SOC 2) require tamper-proof activity records. Rather than bolting an audit log onto a mutable relational schema, this design makes the audit trail the source of truth.

Event sourcing is used in financial systems (bank ledgers are event-sourced by nature), healthcare records (FHIR Provenance resources), and content management systems where full version history is critical. For a DAM, the pattern is particularly powerful because it naturally supports version history, undo/redo, and temporal rights queries.

**Best for:** Organisations with strict audit requirements, rights compliance obligations, and a need for temporal queries ("what was true on date X?").

**Trade-offs:**
- Pro: Complete, tamper-proof audit trail — every change is preserved, nothing is lost
- Pro: Temporal queries are natural — reconstruct the state of any asset at any point in time
- Pro: Event replay enables new read models without data migration — add a new analytics view by replaying events
- Pro: Natural fit for AI analytics — event streams feed ML models for usage prediction and anomaly detection
- Con: Higher storage requirements — events accumulate; snapshots mitigate but add complexity
- Con: Eventual consistency between event store and read models requires careful design
- Con: More complex to implement than direct CRUD — developers must think in events, not mutations
- Con: Simple queries require read model infrastructure; cannot just "SELECT * FROM asset"
- Con: Schema evolution of event types requires careful versioning (upcasting)

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| IPTC Photo Metadata 2025.1 | IPTC fields are captured in `MetadataUpdated` events; the read model materialises current IPTC state; historical IPTC values are preserved in the event stream |
| Dublin Core (ISO 15836) | Dublin Core elements stored as fields in metadata events; the `asset_read_model` materialises current Dublin Core values |
| OCSF (Open Cybersecurity Schema Framework) | Event schema follows OCSF activity patterns — actor, action, target, outcome — for structured audit logging |
| ISO/IEC 27001:2022 | Append-only event store satisfies A.8.3 (audit trail integrity) and A.12.4.1 (event logging) requirements |
| SOC 2 Type II | Immutable event log provides the tamper-proof audit trail required for SOC 2 CC7.2 (monitoring) and CC8.1 (change management) |
| GDPR Article 17 | Right to erasure implemented via "crypto-shredding" — personal data in events encrypted with per-user keys; key deletion renders data unrecoverable without altering the event stream |
| tus Protocol | Upload progress tracked as events (UploadStarted, ChunkReceived, UploadCompleted) |

---

## Event Store

```sql
-- ============================================================
-- EVENT STORE (Source of Truth)
-- ============================================================

CREATE TABLE event_store (
    event_id        UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    stream_id       UUID NOT NULL,         -- aggregate ID (asset_id, collection_id, user_id, etc.)
    stream_type     VARCHAR(50) NOT NULL,   -- 'Asset', 'Collection', 'User', 'Licence', 'Folder'
    event_type      VARCHAR(100) NOT NULL,  -- e.g. 'AssetUploaded', 'MetadataUpdated', 'AssetApproved'
    event_version   INTEGER NOT NULL,       -- monotonically increasing per stream
    tenant_id       UUID NOT NULL,
    actor_id        UUID,                   -- user or system that caused the event
    actor_type      VARCHAR(30) NOT NULL DEFAULT 'user', -- 'user', 'system', 'api_key', 'webhook'
    payload         JSONB NOT NULL,         -- event-specific data
    metadata        JSONB,                  -- correlation_id, causation_id, ip_address, user_agent
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE(stream_id, event_version)
);

-- Partition by month for large-scale deployments
-- CREATE TABLE event_store_2026_05 PARTITION OF event_store
--     FOR VALUES FROM ('2026-05-01') TO ('2026-06-01');

CREATE INDEX idx_event_stream ON event_store(stream_id, event_version);
CREATE INDEX idx_event_type ON event_store(event_type, created_at);
CREATE INDEX idx_event_tenant ON event_store(tenant_id, created_at DESC);
CREATE INDEX idx_event_actor ON event_store(actor_id, created_at DESC);
CREATE INDEX idx_event_created ON event_store(created_at);

-- ============================================================
-- SNAPSHOTS (Performance optimisation)
-- ============================================================

CREATE TABLE event_snapshot (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    stream_id       UUID NOT NULL,
    stream_type     VARCHAR(50) NOT NULL,
    snapshot_version INTEGER NOT NULL,      -- event_version at time of snapshot
    state           JSONB NOT NULL,         -- serialised aggregate state
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE(stream_id, snapshot_version)
);

CREATE INDEX idx_snapshot_stream ON event_snapshot(stream_id, snapshot_version DESC);
```

## Event Type Catalogue

```sql
-- ============================================================
-- EVENT TYPE REGISTRY
-- ============================================================

-- This table documents all event types and their payload schemas.
-- It serves as a schema registry for event consumers.

CREATE TABLE event_type_registry (
    event_type      VARCHAR(100) PRIMARY KEY,
    stream_type     VARCHAR(50) NOT NULL,
    description     TEXT NOT NULL,
    payload_schema  JSONB NOT NULL,        -- JSON Schema for the event payload
    version         INTEGER NOT NULL DEFAULT 1,
    deprecated      BOOLEAN NOT NULL DEFAULT FALSE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Example event types and their payload structures:
--
-- AssetUploaded: {
--   "filename": "hero-image.jpg",
--   "original_filename": "IMG_4523.jpg",
--   "mime_type": "image/jpeg",
--   "file_size_bytes": 4523890,
--   "file_hash_sha256": "a1b2c3...",
--   "storage_path": "tenants/abc/assets/2026/05/uuid.jpg",
--   "width_px": 4000,
--   "height_px": 2667,
--   "folder_id": "uuid"
-- }
--
-- MetadataUpdated: {
--   "standard": "iptc",
--   "changes": {
--     "title": {"old": null, "new": "Summer Campaign Hero"},
--     "keywords": {"old": [], "new": ["summer", "outdoors", "lifestyle"]},
--     "copyright_notice": {"old": null, "new": "© 2026 Acme Corp"}
--   }
-- }
--
-- AssetTagged: {
--   "tags_added": [{"tag_id": "uuid", "label": "sunset", "confidence": 0.95, "source": "ai_auto"}],
--   "tags_removed": []
-- }
--
-- AssetStatusChanged: {
--   "old_status": "draft",
--   "new_status": "approved",
--   "workflow_instance_id": "uuid"
-- }
--
-- VersionUploaded: {
--   "version_number": 2,
--   "filename": "hero-image-v2.jpg",
--   "file_size_bytes": 4812340,
--   "change_note": "Updated colour grading"
-- }
--
-- LicenceAttached: {
--   "licence_id": "uuid",
--   "licence_type": "royalty_free",
--   "licence_start": "2026-01-01",
--   "licence_expiry": "2027-01-01",
--   "territory": ["US", "GB", "AU"],
--   "source_vendor": "Getty Images"
-- }
--
-- AssetShared: {
--   "share_link_id": "uuid",
--   "share_type": "collection",
--   "recipient_email": "partner@example.com",
--   "expires_at": "2026-06-30T23:59:59Z"
-- }
--
-- AssetDownloaded: {
--   "download_preset": "web_optimised",
--   "output_format": "webp",
--   "dimensions": "1200x800",
--   "share_link_id": "uuid"   -- null if direct download
-- }
--
-- AssetArchived: {
--   "reason": "licence_expired",
--   "previous_status": "approved"
-- }
```

## Read Models (Materialised Views)

```sql
-- ============================================================
-- ASSET READ MODEL (Materialised from events)
-- ============================================================

CREATE TABLE asset_read_model (
    id              UUID PRIMARY KEY,
    tenant_id       UUID NOT NULL,
    folder_id       UUID,
    folder_path     TEXT,
    asset_type      VARCHAR(50) NOT NULL,
    filename        VARCHAR(1024) NOT NULL,
    original_filename VARCHAR(1024) NOT NULL,
    mime_type       VARCHAR(255) NOT NULL,
    file_size_bytes BIGINT NOT NULL,
    storage_path    TEXT NOT NULL,
    cdn_url         TEXT,
    width_px        INTEGER,
    height_px       INTEGER,
    duration_seconds NUMERIC(12,3),
    status          VARCHAR(30) NOT NULL DEFAULT 'draft',
    current_version INTEGER NOT NULL DEFAULT 1,
    -- Denormalised IPTC Core fields for search
    iptc_title      TEXT,
    iptc_description TEXT,
    iptc_keywords   TEXT[],
    iptc_creator    TEXT[],
    iptc_copyright  TEXT,
    -- Denormalised Dublin Core
    dc_subject      TEXT[],
    dc_language     VARCHAR(10),
    -- Denormalised rights summary
    has_active_licence BOOLEAN NOT NULL DEFAULT FALSE,
    licence_expiry_earliest DATE,
    -- AI tagging summary
    ai_tags         JSONB,             -- [{label, confidence, source}]
    -- Counters (updated by event projections)
    view_count      BIGINT NOT NULL DEFAULT 0,
    download_count  BIGINT NOT NULL DEFAULT 0,
    share_count     BIGINT NOT NULL DEFAULT 0,
    -- Event tracking
    last_event_version INTEGER NOT NULL DEFAULT 0,
    created_by      UUID NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL,
    updated_at      TIMESTAMPTZ NOT NULL
);

CREATE INDEX idx_arm_tenant ON asset_read_model(tenant_id);
CREATE INDEX idx_arm_status ON asset_read_model(tenant_id, status);
CREATE INDEX idx_arm_folder ON asset_read_model(folder_id);
CREATE INDEX idx_arm_keywords ON asset_read_model USING GIN(iptc_keywords);
CREATE INDEX idx_arm_type ON asset_read_model(tenant_id, asset_type);
CREATE INDEX idx_arm_licence_expiry ON asset_read_model(licence_expiry_earliest) WHERE has_active_licence = TRUE;
CREATE INDEX idx_arm_created ON asset_read_model(tenant_id, created_at DESC);

-- Full-text search on combined metadata
CREATE INDEX idx_arm_fts ON asset_read_model USING GIN(
    to_tsvector('english', COALESCE(iptc_title, '') || ' ' || COALESCE(iptc_description, '') || ' ' || COALESCE(filename, ''))
);

-- ============================================================
-- COLLECTION READ MODEL
-- ============================================================

CREATE TABLE collection_read_model (
    id              UUID PRIMARY KEY,
    tenant_id       UUID NOT NULL,
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    cover_asset_id  UUID,
    asset_count     INTEGER NOT NULL DEFAULT 0,
    visibility      VARCHAR(30) NOT NULL DEFAULT 'private',
    created_by      UUID NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL,
    updated_at      TIMESTAMPTZ NOT NULL,
    last_event_version INTEGER NOT NULL DEFAULT 0
);

CREATE TABLE collection_asset_read_model (
    collection_id   UUID NOT NULL REFERENCES collection_read_model(id),
    asset_id        UUID NOT NULL REFERENCES asset_read_model(id),
    sort_order      INTEGER NOT NULL DEFAULT 0,
    added_at        TIMESTAMPTZ NOT NULL,
    PRIMARY KEY (collection_id, asset_id)
);

-- ============================================================
-- RIGHTS TIMELINE READ MODEL
-- ============================================================

CREATE TABLE rights_timeline_read_model (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    asset_id        UUID NOT NULL,
    event_type      VARCHAR(100) NOT NULL,  -- 'LicenceAttached', 'LicenceExpired', 'RightsUpdated'
    effective_date  DATE NOT NULL,
    licence_type    VARCHAR(50),
    territory       VARCHAR(10)[],
    usage_terms     TEXT,
    source_vendor   VARCHAR(255),
    event_id        UUID NOT NULL,           -- back-reference to event_store
    created_at      TIMESTAMPTZ NOT NULL
);

CREATE INDEX idx_rights_timeline ON rights_timeline_read_model(asset_id, effective_date);

-- ============================================================
-- ANALYTICS READ MODEL (Time-series optimised)
-- ============================================================

CREATE TABLE asset_analytics_daily (
    tenant_id       UUID NOT NULL,
    asset_id        UUID NOT NULL,
    day             DATE NOT NULL,
    views           INTEGER NOT NULL DEFAULT 0,
    downloads       INTEGER NOT NULL DEFAULT 0,
    shares          INTEGER NOT NULL DEFAULT 0,
    unique_viewers  INTEGER NOT NULL DEFAULT 0,
    PRIMARY KEY (tenant_id, asset_id, day)
);

CREATE INDEX idx_analytics_day ON asset_analytics_daily(tenant_id, day DESC);
```

## Supporting Infrastructure

```sql
-- ============================================================
-- TENANT & USER (minimal relational tables for identity)
-- ============================================================

CREATE TABLE tenant (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) NOT NULL UNIQUE,
    plan            VARCHAR(50) NOT NULL DEFAULT 'free',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE "user" (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    email           VARCHAR(320) NOT NULL,
    display_name    VARCHAR(255) NOT NULL,
    status          VARCHAR(20) NOT NULL DEFAULT 'active',
    encryption_key_id VARCHAR(255),        -- for crypto-shredding (GDPR erasure)
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE(tenant_id, email)
);

-- ============================================================
-- PROJECTION TRACKING
-- ============================================================

CREATE TABLE projection_checkpoint (
    projection_name VARCHAR(100) PRIMARY KEY,
    last_event_id   UUID NOT NULL,
    last_event_at   TIMESTAMPTZ NOT NULL,
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- ============================================================
-- COMMAND IDEMPOTENCY
-- ============================================================

CREATE TABLE command_dedup (
    command_id      UUID PRIMARY KEY,
    command_type    VARCHAR(100) NOT NULL,
    processed_at    TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Auto-expire old entries
-- CREATE INDEX idx_command_dedup_ttl ON command_dedup(processed_at);

-- ============================================================
-- VISUAL SIMILARITY (Read model fed by AssetEmbeddingGenerated events)
-- ============================================================

CREATE TABLE asset_visual_embedding (
    asset_id        UUID PRIMARY KEY,
    model_name      VARCHAR(100) NOT NULL,
    embedding       VECTOR(768),
    created_at      TIMESTAMPTZ NOT NULL
);

CREATE INDEX idx_visual_embedding ON asset_visual_embedding USING ivfflat (embedding vector_cosine_ops);
```

## Example Queries

### Reconstruct asset state at a specific point in time

```sql
-- "What did asset X look like on March 15, 2026?"
SELECT payload
FROM event_store
WHERE stream_id = '{{asset_id}}'
  AND stream_type = 'Asset'
  AND created_at <= '2026-03-15T23:59:59Z'
ORDER BY event_version ASC;

-- Application code replays these events to reconstruct the state
```

### Find all assets whose licence was active on a specific date

```sql
SELECT DISTINCT asset_id
FROM rights_timeline_read_model
WHERE effective_date <= '2026-03-15'
  AND event_type = 'LicenceAttached'
  AND asset_id NOT IN (
    SELECT asset_id FROM rights_timeline_read_model
    WHERE effective_date <= '2026-03-15'
      AND event_type = 'LicenceExpired'
  );
```

### Who accessed this asset in the last 30 days?

```sql
SELECT actor_id, event_type, payload, created_at
FROM event_store
WHERE stream_id = '{{asset_id}}'
  AND event_type IN ('AssetDownloaded', 'AssetViewed', 'AssetShared')
  AND created_at >= NOW() - INTERVAL '30 days'
ORDER BY created_at DESC;
```

### Rebuild a read model from scratch

```sql
-- Truncate the read model and replay all events
TRUNCATE asset_read_model;

-- Application code:
-- 1. SELECT * FROM event_store WHERE stream_type = 'Asset' ORDER BY created_at, event_version
-- 2. For each event, apply the projection function to update asset_read_model
-- 3. Update projection_checkpoint with the last processed event_id
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Event Store | 3 | event_store, event_snapshot, event_type_registry |
| Asset Read Models | 2 | asset_read_model, asset_visual_embedding |
| Collection Read Models | 2 | collection_read_model, collection_asset_read_model |
| Rights Read Model | 1 | rights_timeline_read_model |
| Analytics Read Model | 1 | asset_analytics_daily |
| Identity | 2 | tenant, user |
| Infrastructure | 2 | projection_checkpoint, command_dedup |
| **Total** | **13** | Fewer tables; complexity is in the event types and projections |

---

## Key Design Decisions

1. **Single event store table with JSONB payloads** rather than typed event tables — this keeps the write path simple (one INSERT) and allows new event types to be added without schema migrations. The `event_type_registry` table provides schema documentation.

2. **Stream-based partitioning** (stream_id + event_version) — events are ordered per aggregate, enabling efficient replay of a single asset's history without scanning the entire event log.

3. **Denormalised read models** — the `asset_read_model` table duplicates data from the event stream into a query-optimised structure. This is intentional: read models are disposable and can be rebuilt from the event store at any time.

4. **Crypto-shredding for GDPR compliance** — instead of deleting events (which would break the immutable log), personal data in event payloads is encrypted with per-user keys. Deleting the key makes the data irrecoverable while preserving the event sequence.

5. **Projection checkpoints** — the `projection_checkpoint` table tracks which events have been processed by each read model, enabling reliable catch-up after downtime and supporting multiple independent projections.

6. **Rights timeline as a dedicated read model** — rather than querying the general event store for rights questions, a specialised `rights_timeline_read_model` pre-computes the temporal rights state, enabling efficient "was this asset licensed on date X?" queries.

7. **Monthly partitioning ready** — the event store schema is designed for PostgreSQL declarative partitioning by `created_at`, which becomes essential when the event count reaches tens of millions.

8. **Command idempotency** — the `command_dedup` table prevents duplicate event creation from retried API calls, ensuring at-most-once processing for all write operations.
