# Data Model Suggestion 1: Entity-Centric Normalized Relational

> Project: Digital Asset Management · Created: 2026-05-20

## Philosophy

This model follows a fully normalized relational design where every concept has its own table with strict foreign key relationships. The schema is explicitly aligned with industry metadata standards — IPTC Photo Metadata, Dublin Core, and XMP — so that each standardised metadata field maps to a dedicated column rather than being stored in a generic key-value structure.

The design prioritises data integrity and query predictability. Every relationship is enforced at the database level, every metadata field has a declared type and constraint, and every query can be expressed as a straightforward JOIN. This is the approach used by mature open-source DAMs like ResourceSpace (which uses ~60 tables in its MySQL schema) and enterprise platforms like Adobe Experience Manager Assets.

This model is best suited for organisations that have well-defined metadata schemas, regulatory compliance requirements around rights management, and teams comfortable with traditional relational database administration.

**Best for:** Organisations with strict metadata governance, regulatory compliance needs, and stable, well-understood asset types.

**Trade-offs:**
- Pro: Strong data integrity — foreign keys and constraints prevent orphaned records and invalid states
- Pro: Standards-aligned columns make metadata import/export (IPTC, XMP, Dublin Core) a direct field-to-column mapping
- Pro: Predictable query performance with standard B-tree indexes; no JSONB parsing overhead
- Pro: Easy to audit and reason about — every piece of data has a defined home
- Con: High table count (~45-55 tables) increases schema complexity and migration burden
- Con: Adding new metadata fields requires schema migrations (ALTER TABLE)
- Con: Jurisdiction-specific or asset-type-specific fields lead to sparse columns or additional junction tables
- Con: Less flexible for rapid prototyping or schema evolution

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| IPTC Photo Metadata 2025.1 | Dedicated columns for IPTC Core fields (creator, description, copyright, keywords) and Extension fields (model release status, property release status, AI generation properties) in `asset_metadata_iptc` table |
| Dublin Core (ISO 15836) | The 15 Dublin Core elements map to columns in `asset_metadata_dublin_core` — title, creator, subject, description, publisher, contributor, date, type, format, identifier, source, language, relation, coverage, rights |
| XMP (ISO 16684-1) | XMP namespace tracking in `asset_xmp_namespace` table; round-trip preservation of XMP packets stored as XML in `asset_xmp_raw` |
| EXIF (CIPA DC-X010-2020) | Camera technical metadata stored in `asset_metadata_exif` — shutter speed, aperture, ISO, GPS coordinates, timestamp |
| SCIM 2.0 (RFC 7643/7644) | User provisioning fields in `user` table aligned with SCIM Core schema (userName, name, emails, groups) |
| OAuth 2.0 (RFC 6749) | `oauth_client`, `oauth_token` tables for API authentication |
| tus Protocol | `upload_session` table tracks resumable upload state (offset, length, metadata) |

---

## Core Asset Tables

```sql
-- ============================================================
-- ASSET MANAGEMENT
-- ============================================================

CREATE TABLE asset (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    folder_id       UUID REFERENCES folder(id),
    asset_type      VARCHAR(50) NOT NULL CHECK (asset_type IN ('image', 'video', 'audio', 'document', 'font', 'archive', 'other')),
    filename        VARCHAR(1024) NOT NULL,
    original_filename VARCHAR(1024) NOT NULL,
    mime_type       VARCHAR(255) NOT NULL,
    file_size_bytes BIGINT NOT NULL,
    file_hash_sha256 VARCHAR(64) NOT NULL,
    storage_path    TEXT NOT NULL,
    cdn_url         TEXT,
    width_px        INTEGER,
    height_px       INTEGER,
    duration_seconds NUMERIC(12,3),  -- for video/audio
    colour_space    VARCHAR(50),
    dpi             INTEGER,
    status          VARCHAR(30) NOT NULL DEFAULT 'draft' CHECK (status IN ('draft', 'pending_review', 'approved', 'archived', 'deleted')),
    created_by      UUID NOT NULL REFERENCES "user"(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_asset_tenant ON asset(tenant_id);
CREATE INDEX idx_asset_folder ON asset(folder_id);
CREATE INDEX idx_asset_status ON asset(tenant_id, status);
CREATE INDEX idx_asset_type ON asset(tenant_id, asset_type);
CREATE INDEX idx_asset_hash ON asset(file_hash_sha256);
CREATE INDEX idx_asset_created ON asset(tenant_id, created_at DESC);

CREATE TABLE asset_version (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    asset_id        UUID NOT NULL REFERENCES asset(id) ON DELETE CASCADE,
    version_number  INTEGER NOT NULL,
    filename        VARCHAR(1024) NOT NULL,
    file_size_bytes BIGINT NOT NULL,
    file_hash_sha256 VARCHAR(64) NOT NULL,
    storage_path    TEXT NOT NULL,
    width_px        INTEGER,
    height_px       INTEGER,
    change_note     TEXT,
    created_by      UUID NOT NULL REFERENCES "user"(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE(asset_id, version_number)
);

CREATE INDEX idx_asset_version_asset ON asset_version(asset_id);

CREATE TABLE folder (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    parent_id       UUID REFERENCES folder(id),
    name            VARCHAR(255) NOT NULL,
    path            TEXT NOT NULL,  -- materialised path e.g. '/marketing/2026/summer'
    depth           INTEGER NOT NULL DEFAULT 0,
    sort_order      INTEGER NOT NULL DEFAULT 0,
    created_by      UUID NOT NULL REFERENCES "user"(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE(tenant_id, path)
);

CREATE INDEX idx_folder_parent ON folder(parent_id);
CREATE INDEX idx_folder_path ON folder(tenant_id, path);
```

## Metadata Tables (Standards-Aligned)

```sql
-- ============================================================
-- IPTC PHOTO METADATA (2025.1)
-- ============================================================

CREATE TABLE asset_metadata_iptc (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    asset_id            UUID NOT NULL UNIQUE REFERENCES asset(id) ON DELETE CASCADE,
    -- IPTC Core: Administrative
    creator             TEXT[],                    -- Iptc4xmpCore:CreatorContactInfo
    credit_line         VARCHAR(255),              -- photoshop:Credit
    source              VARCHAR(255),              -- photoshop:Source
    -- IPTC Core: Descriptive
    title               TEXT,                      -- dc:title
    description         TEXT,                      -- dc:description
    headline            VARCHAR(255),              -- photoshop:Headline
    keywords            TEXT[],                    -- dc:subject
    intellectual_genre  VARCHAR(255),              -- Iptc4xmpCore:IntellectualGenre
    scene_codes         VARCHAR(20)[],             -- Iptc4xmpCore:Scene (IPTC Scene NewsCodes)
    subject_codes       VARCHAR(20)[],             -- Iptc4xmpCore:SubjectCode
    -- IPTC Core: Rights
    copyright_notice    TEXT,                      -- dc:rights
    rights_usage_terms  TEXT,                      -- xmpRights:UsageTerms
    -- IPTC Extension: People/Objects
    person_in_image     TEXT[],                    -- Iptc4xmpExt:PersonInImage
    -- IPTC Extension: Rights
    model_release_status VARCHAR(50),              -- Iptc4xmpExt:ModelReleaseStatus
    property_release_status VARCHAR(50),           -- Iptc4xmpExt:PropertyReleaseStatus
    -- IPTC 2025.1: AI Content Properties
    ai_prompt_info      TEXT,                      -- Iptc4xmpExt:AIPromptInformation
    ai_prompt_writer    VARCHAR(255),              -- Iptc4xmpExt:AIPromptWriterName
    ai_system_used      VARCHAR(255),              -- Iptc4xmpExt:AISystemUsed
    ai_system_version   VARCHAR(100),              -- Iptc4xmpExt:AISystemVersionUsed
    created_at          TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_iptc_keywords ON asset_metadata_iptc USING GIN(keywords);
CREATE INDEX idx_iptc_persons ON asset_metadata_iptc USING GIN(person_in_image);

-- ============================================================
-- DUBLIN CORE METADATA (ISO 15836)
-- ============================================================

CREATE TABLE asset_metadata_dublin_core (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    asset_id        UUID NOT NULL UNIQUE REFERENCES asset(id) ON DELETE CASCADE,
    dc_title        TEXT,                -- dc:title
    dc_creator      TEXT[],              -- dc:creator
    dc_subject      TEXT[],              -- dc:subject
    dc_description  TEXT,                -- dc:description
    dc_publisher    VARCHAR(255),        -- dc:publisher
    dc_contributor  TEXT[],              -- dc:contributor
    dc_date         TIMESTAMPTZ,         -- dc:date
    dc_type         VARCHAR(100),        -- dc:type (DCMI Type vocabulary)
    dc_format       VARCHAR(255),        -- dc:format (MIME type)
    dc_identifier   VARCHAR(255),        -- dc:identifier
    dc_source       TEXT,                -- dc:source
    dc_language     VARCHAR(10),         -- dc:language (RFC 5646)
    dc_relation     TEXT,                -- dc:relation
    dc_coverage     TEXT,                -- dc:coverage
    dc_rights       TEXT,                -- dc:rights
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- ============================================================
-- EXIF TECHNICAL METADATA
-- ============================================================

CREATE TABLE asset_metadata_exif (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    asset_id            UUID NOT NULL UNIQUE REFERENCES asset(id) ON DELETE CASCADE,
    camera_make         VARCHAR(255),
    camera_model        VARCHAR(255),
    lens_model          VARCHAR(255),
    focal_length_mm     NUMERIC(8,2),
    aperture_f_number   NUMERIC(6,2),
    shutter_speed       VARCHAR(50),      -- e.g. '1/250'
    iso_speed           INTEGER,
    exposure_mode       VARCHAR(50),
    white_balance       VARCHAR(50),
    flash_fired         BOOLEAN,
    gps_latitude        NUMERIC(10,7),
    gps_longitude       NUMERIC(10,7),
    gps_altitude_m      NUMERIC(8,2),
    date_time_original  TIMESTAMPTZ,
    orientation         SMALLINT,         -- EXIF orientation (1-8)
    colour_space        VARCHAR(50),
    created_at          TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- ============================================================
-- XMP RAW PRESERVATION
-- ============================================================

CREATE TABLE asset_xmp_raw (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    asset_id        UUID NOT NULL UNIQUE REFERENCES asset(id) ON DELETE CASCADE,
    xmp_packet      XML NOT NULL,        -- full XMP packet for round-trip
    extracted_at    TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

## Tagging and Taxonomy

```sql
-- ============================================================
-- TAXONOMY & TAGGING
-- ============================================================

CREATE TABLE taxonomy (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    is_hierarchical BOOLEAN NOT NULL DEFAULT FALSE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE(tenant_id, name)
);

CREATE TABLE tag (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    taxonomy_id     UUID NOT NULL REFERENCES taxonomy(id) ON DELETE CASCADE,
    parent_id       UUID REFERENCES tag(id),
    label           VARCHAR(255) NOT NULL,
    slug            VARCHAR(255) NOT NULL,
    path            TEXT,                 -- materialised path for hierarchical taxonomies
    sort_order      INTEGER NOT NULL DEFAULT 0,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE(taxonomy_id, slug)
);

CREATE INDEX idx_tag_taxonomy ON tag(taxonomy_id);
CREATE INDEX idx_tag_parent ON tag(parent_id);
CREATE INDEX idx_tag_path ON tag(path);

CREATE TABLE asset_tag (
    asset_id        UUID NOT NULL REFERENCES asset(id) ON DELETE CASCADE,
    tag_id          UUID NOT NULL REFERENCES tag(id) ON DELETE CASCADE,
    confidence      NUMERIC(5,4),        -- AI tag confidence score (0.0000-1.0000)
    source          VARCHAR(30) NOT NULL DEFAULT 'manual' CHECK (source IN ('manual', 'ai_auto', 'ai_suggested', 'imported')),
    created_by      UUID REFERENCES "user"(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (asset_id, tag_id)
);

CREATE INDEX idx_asset_tag_tag ON asset_tag(tag_id);
CREATE INDEX idx_asset_tag_source ON asset_tag(source);
```

## Collections and Sharing

```sql
-- ============================================================
-- COLLECTIONS
-- ============================================================

CREATE TABLE collection (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    cover_asset_id  UUID REFERENCES asset(id),
    is_smart        BOOLEAN NOT NULL DEFAULT FALSE,  -- smart collection = saved search
    smart_query     TEXT,                             -- saved search query for smart collections
    visibility      VARCHAR(30) NOT NULL DEFAULT 'private' CHECK (visibility IN ('private', 'team', 'public')),
    created_by      UUID NOT NULL REFERENCES "user"(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE collection_asset (
    collection_id   UUID NOT NULL REFERENCES collection(id) ON DELETE CASCADE,
    asset_id        UUID NOT NULL REFERENCES asset(id) ON DELETE CASCADE,
    sort_order      INTEGER NOT NULL DEFAULT 0,
    added_by        UUID NOT NULL REFERENCES "user"(id),
    added_at        TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (collection_id, asset_id)
);

-- ============================================================
-- BRAND PORTAL / SHARE LINKS
-- ============================================================

CREATE TABLE share_link (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    token           VARCHAR(128) NOT NULL UNIQUE,
    name            VARCHAR(255),
    link_type       VARCHAR(30) NOT NULL CHECK (link_type IN ('asset', 'collection', 'folder')),
    target_id       UUID NOT NULL,       -- references asset.id, collection.id, or folder.id
    password_hash   VARCHAR(255),
    expires_at      TIMESTAMPTZ,
    max_downloads   INTEGER,
    download_count  INTEGER NOT NULL DEFAULT 0,
    download_preset_id UUID REFERENCES download_preset(id),
    requires_email  BOOLEAN NOT NULL DEFAULT FALSE,
    created_by      UUID NOT NULL REFERENCES "user"(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_share_link_token ON share_link(token);
CREATE INDEX idx_share_link_target ON share_link(link_type, target_id);

CREATE TABLE download_preset (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    name            VARCHAR(255) NOT NULL,
    output_format   VARCHAR(50) NOT NULL,  -- e.g. 'jpeg', 'png', 'webp', 'original'
    max_width_px    INTEGER,
    max_height_px   INTEGER,
    quality         INTEGER CHECK (quality BETWEEN 1 AND 100),
    watermark       BOOLEAN NOT NULL DEFAULT FALSE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

## Rights Management

```sql
-- ============================================================
-- RIGHTS & LICENCE MANAGEMENT
-- ============================================================

CREATE TABLE licence (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    name            VARCHAR(255) NOT NULL,
    licence_type    VARCHAR(50) NOT NULL CHECK (licence_type IN (
        'royalty_free', 'rights_managed', 'creative_commons', 'editorial', 'custom'
    )),
    cc_variant      VARCHAR(20),         -- e.g. 'CC-BY-4.0', 'CC-BY-SA-4.0'
    terms_text      TEXT,
    terms_url       TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE asset_licence (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    asset_id        UUID NOT NULL REFERENCES asset(id) ON DELETE CASCADE,
    licence_id      UUID NOT NULL REFERENCES licence(id),
    licence_start   DATE NOT NULL,
    licence_expiry  DATE,
    territory       VARCHAR(10)[],       -- ISO 3166-1 alpha-2 country codes
    usage_limit     TEXT,                -- e.g. 'print only', 'web + social'
    source_vendor   VARCHAR(255),        -- e.g. 'Getty Images', 'Shutterstock'
    purchase_order  VARCHAR(100),
    cost_amount     NUMERIC(12,2),
    cost_currency   VARCHAR(3),          -- ISO 4217 currency code
    alert_days_before_expiry INTEGER DEFAULT 30,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_asset_licence_expiry ON asset_licence(licence_expiry);
CREATE INDEX idx_asset_licence_asset ON asset_licence(asset_id);

CREATE TABLE model_release (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    asset_id        UUID NOT NULL REFERENCES asset(id) ON DELETE CASCADE,
    model_name      VARCHAR(255) NOT NULL,
    release_document_asset_id UUID REFERENCES asset(id),  -- signed release stored as asset
    release_date    DATE NOT NULL,
    release_scope   TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

## Identity and Access Control

```sql
-- ============================================================
-- TENANT, USER, RBAC
-- ============================================================

CREATE TABLE tenant (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) NOT NULL UNIQUE,
    plan            VARCHAR(50) NOT NULL DEFAULT 'free',
    storage_quota_bytes BIGINT,
    sso_provider    VARCHAR(50),         -- 'saml', 'oidc', 'none'
    sso_config      JSONB,               -- IdP metadata URL, entity ID, etc.
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE "user" (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    email           VARCHAR(320) NOT NULL,
    display_name    VARCHAR(255) NOT NULL,
    avatar_url      TEXT,
    status          VARCHAR(20) NOT NULL DEFAULT 'active' CHECK (status IN ('active', 'suspended', 'deprovisioned')),
    scim_external_id VARCHAR(255),       -- SCIM 2.0 externalId
    last_login_at   TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE(tenant_id, email)
);

CREATE TABLE role (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    name            VARCHAR(100) NOT NULL,  -- e.g. 'viewer', 'editor', 'admin', 'rights_manager'
    description     TEXT,
    is_system       BOOLEAN NOT NULL DEFAULT FALSE,  -- system roles cannot be deleted
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE(tenant_id, name)
);

CREATE TABLE permission (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    code            VARCHAR(100) NOT NULL UNIQUE,  -- e.g. 'asset.upload', 'asset.delete', 'collection.share'
    description     TEXT
);

CREATE TABLE role_permission (
    role_id         UUID NOT NULL REFERENCES role(id) ON DELETE CASCADE,
    permission_id   UUID NOT NULL REFERENCES permission(id) ON DELETE CASCADE,
    PRIMARY KEY (role_id, permission_id)
);

CREATE TABLE user_role (
    user_id         UUID NOT NULL REFERENCES "user"(id) ON DELETE CASCADE,
    role_id         UUID NOT NULL REFERENCES role(id) ON DELETE CASCADE,
    scope_type      VARCHAR(30) DEFAULT 'tenant',  -- 'tenant', 'folder', 'collection'
    scope_id        UUID,              -- NULL = tenant-wide; else folder.id or collection.id
    granted_by      UUID REFERENCES "user"(id),
    granted_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (user_id, role_id, COALESCE(scope_id, '00000000-0000-0000-0000-000000000000'))
);
```

## Workflow and Upload

```sql
-- ============================================================
-- WORKFLOW
-- ============================================================

CREATE TABLE workflow_template (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    name            VARCHAR(255) NOT NULL,
    steps           JSONB NOT NULL,      -- ordered list of {step_name, approver_role_id, required_count}
    trigger_on      VARCHAR(50) NOT NULL DEFAULT 'upload',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE workflow_instance (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    template_id     UUID NOT NULL REFERENCES workflow_template(id),
    asset_id        UUID NOT NULL REFERENCES asset(id) ON DELETE CASCADE,
    current_step    INTEGER NOT NULL DEFAULT 0,
    status          VARCHAR(30) NOT NULL DEFAULT 'in_progress' CHECK (status IN ('in_progress', 'approved', 'rejected', 'cancelled')),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    completed_at    TIMESTAMPTZ
);

CREATE TABLE workflow_decision (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    instance_id     UUID NOT NULL REFERENCES workflow_instance(id) ON DELETE CASCADE,
    step_index      INTEGER NOT NULL,
    decision        VARCHAR(20) NOT NULL CHECK (decision IN ('approve', 'reject', 'request_changes')),
    comment         TEXT,
    decided_by      UUID NOT NULL REFERENCES "user"(id),
    decided_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- ============================================================
-- RESUMABLE UPLOAD (tus protocol)
-- ============================================================

CREATE TABLE upload_session (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    user_id         UUID NOT NULL REFERENCES "user"(id),
    filename        VARCHAR(1024) NOT NULL,
    mime_type       VARCHAR(255),
    total_bytes     BIGINT NOT NULL,
    uploaded_bytes  BIGINT NOT NULL DEFAULT 0,
    storage_path    TEXT NOT NULL,
    tus_metadata    JSONB,               -- tus upload-metadata key-value pairs
    status          VARCHAR(20) NOT NULL DEFAULT 'in_progress' CHECK (status IN ('in_progress', 'completed', 'expired')),
    expires_at      TIMESTAMPTZ NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

## Analytics and Audit

```sql
-- ============================================================
-- ANALYTICS & AUDIT
-- ============================================================

CREATE TABLE asset_activity_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    asset_id        UUID NOT NULL REFERENCES asset(id) ON DELETE CASCADE,
    user_id         UUID REFERENCES "user"(id),
    action          VARCHAR(50) NOT NULL,  -- 'view', 'download', 'share', 'edit_metadata', 'version_upload', 'approve', 'archive'
    ip_address      INET,
    user_agent      TEXT,
    details         JSONB,               -- action-specific context
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_activity_log_asset ON asset_activity_log(asset_id, created_at DESC);
CREATE INDEX idx_activity_log_tenant ON asset_activity_log(tenant_id, created_at DESC);
CREATE INDEX idx_activity_log_action ON asset_activity_log(tenant_id, action, created_at DESC);

CREATE TABLE webhook_endpoint (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    url             TEXT NOT NULL,
    secret          VARCHAR(255) NOT NULL,
    events          TEXT[] NOT NULL,      -- e.g. {'asset.created', 'asset.approved', 'licence.expiring'}
    is_active       BOOLEAN NOT NULL DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE webhook_delivery (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    endpoint_id     UUID NOT NULL REFERENCES webhook_endpoint(id) ON DELETE CASCADE,
    event_type      VARCHAR(100) NOT NULL,
    payload         JSONB NOT NULL,
    response_status INTEGER,
    response_body   TEXT,
    delivered_at    TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

## AI Features

```sql
-- ============================================================
-- AI TAGGING & SIMILARITY
-- ============================================================

CREATE TABLE ai_tagging_job (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    asset_id        UUID NOT NULL REFERENCES asset(id) ON DELETE CASCADE,
    provider        VARCHAR(50) NOT NULL,  -- 'google_vision', 'azure_cv', 'rekognition', 'custom'
    status          VARCHAR(20) NOT NULL DEFAULT 'pending',
    raw_response    JSONB,               -- full provider response for audit
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    completed_at    TIMESTAMPTZ
);

CREATE TABLE asset_visual_embedding (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    asset_id        UUID NOT NULL UNIQUE REFERENCES asset(id) ON DELETE CASCADE,
    model_name      VARCHAR(100) NOT NULL,  -- e.g. 'clip-vit-large-patch14'
    embedding       VECTOR(768),           -- pgvector for similarity search
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_visual_embedding ON asset_visual_embedding USING ivfflat (embedding vector_cosine_ops);
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Asset Management | 4 | asset, asset_version, folder, download_preset |
| Metadata (Standards) | 4 | IPTC, Dublin Core, EXIF, XMP raw |
| Taxonomy & Tagging | 3 | taxonomy, tag, asset_tag |
| Collections & Sharing | 3 | collection, collection_asset, share_link |
| Rights Management | 3 | licence, asset_licence, model_release |
| Identity & RBAC | 5 | tenant, user, role, permission, role_permission, user_role |
| Workflow | 3 | workflow_template, workflow_instance, workflow_decision |
| Upload | 1 | upload_session (tus) |
| Analytics & Audit | 3 | asset_activity_log, webhook_endpoint, webhook_delivery |
| AI Features | 2 | ai_tagging_job, asset_visual_embedding |
| **Total** | **31** | Core schema; additional tables for OAuth, API keys, etc. |

---

## Key Design Decisions

1. **Separate metadata tables per standard (IPTC, Dublin Core, EXIF)** rather than a single metadata table — this ensures each standard's fields have proper types and constraints, and import/export can target a specific standard without cross-contamination.

2. **Materialised path for folders** (`/marketing/2026/summer`) rather than recursive CTEs — faster for breadcrumb display and subtree queries with a simple `LIKE '/marketing/2026/%'` pattern, at the cost of needing path updates on folder moves.

3. **Array columns for multi-value IPTC fields** (keywords, creators, persons) with GIN indexes — PostgreSQL arrays with GIN indexing are efficient for containment queries (`keywords @> ARRAY['summer']`) without needing junction tables.

4. **Scoped RBAC** — the `user_role` table supports tenant-wide, folder-scoped, and collection-scoped permissions through the `scope_type` and `scope_id` columns, avoiding separate permission tables per scope type.

5. **AI tag confidence tracking** — the `asset_tag` junction table includes `confidence` and `source` columns so the system can distinguish between human-applied tags and AI-suggested tags, and filter by confidence threshold.

6. **pgvector for visual similarity** — the `asset_visual_embedding` table stores CLIP embeddings for visual similarity search, enabling "find similar assets" without external search infrastructure.

7. **tus protocol upload tracking** — the `upload_session` table maps directly to the tus protocol state machine (in_progress → completed/expired), enabling reliable resumable uploads for large media files.

8. **Rights management with territory and expiry** — the `asset_licence` table uses ISO 3166-1 country codes for territory restrictions and includes alert thresholds for proactive expiry notifications, aligned with IPTC Extension rights management fields.
