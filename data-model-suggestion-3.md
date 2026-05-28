# Data Model Suggestion 3: Hybrid Relational + JSONB

> Project: Digital Asset Management · Created: 2026-05-20

## Philosophy

This model uses a hybrid approach: core structural data (assets, users, tenants, folders, collections) lives in strongly-typed relational columns with foreign keys, while variable metadata — IPTC fields, EXIF data, Dublin Core properties, custom taxonomy attributes, and tenant-specific fields — is stored in JSONB columns with GIN indexes. This follows the pattern used by Cloudinary's structured metadata system, where typed metadata fields are defined dynamically and stored as flexible key-value data alongside core relational asset records.

The key insight is that DAM metadata varies enormously: a photography-focused DAM needs EXIF and IPTC fields, a video DAM needs duration and codec information, a brand asset library needs campaign and channel metadata, and every organisation invents custom fields. A fully normalised schema forces either sparse columns (many NULLs) or an explosion of junction and extension tables. JSONB columns absorb this variability while PostgreSQL's GIN indexes and JSONB containment operators (`@>`, `?`, `?|`) provide efficient query access.

This is the approach favoured by modern SaaS platforms that need to ship quickly, support multi-tenant customisation, and evolve their schema without downtime migrations. It trades some query-time type safety for development velocity and deployment flexibility.

**Best for:** Rapid MVP development, multi-tenant platforms where each tenant customises metadata fields, and teams that want relational integrity for core entities with flexibility for metadata.

**Trade-offs:**
- Pro: New metadata fields can be added without schema migrations — just update the JSONB structure
- Pro: Tenant-specific custom fields are natural — each tenant's metadata schema is stored as configuration
- Pro: Fewer tables than a fully normalised model (~20 vs ~35-50)
- Pro: JSONB GIN indexes provide good query performance for metadata search
- Pro: Easy to import/export standards-aligned metadata — IPTC, Dublin Core, EXIF map to JSON objects
- Con: No column-level constraints on JSONB fields — validation must happen in application code or CHECK constraints
- Con: JSONB queries are slightly slower than indexed relational column queries for large result sets
- Con: Reporting and analytics tools may struggle with JSONB columns vs. flat relational tables
- Con: Partial updates to deeply nested JSONB require `jsonb_set()` chains, which can be awkward

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| IPTC Photo Metadata 2025.1 | IPTC Core and Extension fields stored as a structured JSON object in `asset.metadata_iptc` — field names match the IPTC technical reference JSON format |
| Dublin Core (ISO 15836) | 15 Dublin Core elements stored in `asset.metadata_dublin_core` JSONB column |
| EXIF (CIPA DC-X010-2020) | Camera technical metadata stored in `asset.metadata_exif` JSONB column; extracted on upload |
| XMP (ISO 16684-1) | Full XMP packet preserved as text in `asset.xmp_raw`; structured XMP namespaces extracted into JSONB metadata columns |
| Cloudinary Structured Metadata | Custom metadata field definitions stored in `metadata_field_definition` table, following Cloudinary's pattern of typed, validated, searchable custom fields |
| SCIM 2.0 (RFC 7643/7644) | User attributes in `user.scim_attributes` JSONB for flexible SCIM schema extension |
| Schema.org ImageObject | CDN delivery API returns Schema.org-aligned JSON-LD; field mapping defined in delivery configuration |

---

## Core Tables

```sql
-- ============================================================
-- TENANT & CONFIGURATION
-- ============================================================

CREATE TABLE tenant (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) NOT NULL UNIQUE,
    plan            VARCHAR(50) NOT NULL DEFAULT 'free',
    storage_quota_bytes BIGINT,
    settings        JSONB NOT NULL DEFAULT '{}',
    -- settings example: {
    --   "sso": {"provider": "saml", "idp_metadata_url": "https://..."},
    --   "cdn": {"base_url": "https://cdn.example.com", "provider": "cloudflare"},
    --   "branding": {"logo_url": "...", "primary_colour": "#1a73e8"},
    --   "default_licence_type": "royalty_free",
    --   "auto_tag_on_upload": true,
    --   "ai_provider": "google_vision"
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- ============================================================
-- ASSET (Core relational + JSONB metadata)
-- ============================================================

CREATE TABLE asset (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    folder_id       UUID REFERENCES folder(id),
    
    -- Core relational fields (always present, strongly typed)
    asset_type      VARCHAR(50) NOT NULL CHECK (asset_type IN ('image', 'video', 'audio', 'document', 'font', 'archive', 'other')),
    filename        VARCHAR(1024) NOT NULL,
    original_filename VARCHAR(1024) NOT NULL,
    mime_type       VARCHAR(255) NOT NULL,
    file_size_bytes BIGINT NOT NULL,
    file_hash_sha256 VARCHAR(64) NOT NULL,
    storage_path    TEXT NOT NULL,
    cdn_url         TEXT,
    status          VARCHAR(30) NOT NULL DEFAULT 'draft' CHECK (status IN ('draft', 'pending_review', 'approved', 'archived', 'deleted')),
    
    -- Dimensional fields (nullable, type-dependent)
    width_px        INTEGER,
    height_px       INTEGER,
    duration_seconds NUMERIC(12,3),
    
    -- ============================================================
    -- JSONB METADATA COLUMNS
    -- ============================================================
    
    -- IPTC Photo Metadata (2025.1) — Core + Extension
    metadata_iptc   JSONB NOT NULL DEFAULT '{}',
    -- Example: {
    --   "title": "Summer Campaign Hero",
    --   "description": "Lifestyle photo of people enjoying...",
    --   "headline": "Summer 2026",
    --   "creator": ["Jane Smith"],
    --   "keywords": ["summer", "outdoors", "lifestyle", "campaign"],
    --   "copyright_notice": "© 2026 Acme Corp",
    --   "rights_usage_terms": "Internal marketing use only",
    --   "credit_line": "Photo by Jane Smith",
    --   "source": "In-house photography",
    --   "person_in_image": ["Model A"],
    --   "model_release_status": "MR-Released",
    --   "property_release_status": "PR-NotRequired",
    --   "ai_prompt_info": null,
    --   "ai_system_used": null
    -- }
    
    -- EXIF technical metadata
    metadata_exif   JSONB NOT NULL DEFAULT '{}',
    -- Example: {
    --   "camera_make": "Canon",
    --   "camera_model": "EOS R5",
    --   "lens_model": "RF 24-70mm f/2.8L",
    --   "focal_length_mm": 35.0,
    --   "aperture": 2.8,
    --   "shutter_speed": "1/250",
    --   "iso": 400,
    --   "gps_latitude": 37.7749,
    --   "gps_longitude": -122.4194,
    --   "date_time_original": "2026-05-15T10:30:00Z",
    --   "orientation": 1,
    --   "colour_space": "sRGB"
    -- }
    
    -- Dublin Core (ISO 15836)
    metadata_dublin_core JSONB NOT NULL DEFAULT '{}',
    -- Example: {
    --   "dc_title": "Summer Campaign Hero",
    --   "dc_creator": ["Jane Smith"],
    --   "dc_subject": ["marketing", "lifestyle"],
    --   "dc_description": "...",
    --   "dc_publisher": "Acme Corp",
    --   "dc_type": "Image",
    --   "dc_format": "image/jpeg",
    --   "dc_language": "en",
    --   "dc_rights": "© 2026 Acme Corp"
    -- }
    
    -- Custom tenant-specific metadata (dynamic fields)
    metadata_custom  JSONB NOT NULL DEFAULT '{}',
    -- Example: {
    --   "campaign": "summer-2026",
    --   "brand": "acme-outdoor",
    --   "channel": ["web", "social", "email"],
    --   "region": "APAC",
    --   "product_sku": "OUT-2026-001"
    -- }
    
    -- XMP raw packet (for round-trip preservation)
    xmp_raw         TEXT,
    
    -- AI-generated data
    ai_tags         JSONB NOT NULL DEFAULT '[]',
    -- Example: [
    --   {"label": "sunset", "confidence": 0.97, "source": "google_vision"},
    --   {"label": "beach", "confidence": 0.92, "source": "google_vision"},
    --   {"label": "summer campaign", "confidence": 0.88, "source": "custom_taxonomy"}
    -- ]
    
    ai_description  TEXT,                -- AI-generated alt text / description
    ai_embedding_model VARCHAR(100),     -- model used for visual embedding
    
    -- Counters (denormalised for performance)
    view_count      BIGINT NOT NULL DEFAULT 0,
    download_count  BIGINT NOT NULL DEFAULT 0,
    
    created_by      UUID NOT NULL REFERENCES "user"(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Core indexes
CREATE INDEX idx_asset_tenant ON asset(tenant_id);
CREATE INDEX idx_asset_folder ON asset(folder_id);
CREATE INDEX idx_asset_status ON asset(tenant_id, status);
CREATE INDEX idx_asset_type ON asset(tenant_id, asset_type);
CREATE INDEX idx_asset_hash ON asset(file_hash_sha256);
CREATE INDEX idx_asset_created ON asset(tenant_id, created_at DESC);

-- JSONB metadata indexes (GIN for containment queries)
CREATE INDEX idx_asset_iptc ON asset USING GIN(metadata_iptc);
CREATE INDEX idx_asset_exif ON asset USING GIN(metadata_exif);
CREATE INDEX idx_asset_custom ON asset USING GIN(metadata_custom);
CREATE INDEX idx_asset_ai_tags ON asset USING GIN(ai_tags);

-- Full-text search on IPTC title + description + filename
CREATE INDEX idx_asset_fts ON asset USING GIN(
    to_tsvector('english',
        COALESCE(metadata_iptc->>'title', '') || ' ' ||
        COALESCE(metadata_iptc->>'description', '') || ' ' ||
        COALESCE(metadata_iptc->>'headline', '') || ' ' ||
        COALESCE(filename, '')
    )
);

-- IPTC keyword array search (extract and index as text array)
CREATE INDEX idx_asset_iptc_keywords ON asset USING GIN(
    (metadata_iptc->'keywords')
);
```

## Custom Metadata Field Definitions

```sql
-- ============================================================
-- DYNAMIC METADATA FIELD DEFINITIONS (Cloudinary-style)
-- ============================================================

CREATE TABLE metadata_field_definition (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    field_key       VARCHAR(100) NOT NULL,  -- key in metadata_custom JSONB
    label           VARCHAR(255) NOT NULL,
    field_type      VARCHAR(30) NOT NULL CHECK (field_type IN (
        'text', 'textarea', 'number', 'date', 'boolean',
        'single_select', 'multi_select', 'url', 'email'
    )),
    options         JSONB,                  -- for select fields: ["option1", "option2"]
    is_required     BOOLEAN NOT NULL DEFAULT FALSE,
    is_searchable   BOOLEAN NOT NULL DEFAULT TRUE,
    validation_regex VARCHAR(500),          -- regex pattern for text fields
    default_value   JSONB,
    sort_order      INTEGER NOT NULL DEFAULT 0,
    applies_to      TEXT[] DEFAULT ARRAY['image', 'video', 'audio', 'document', 'font', 'archive', 'other'],
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE(tenant_id, field_key)
);

-- Example: Tenant defines a "campaign" select field
-- INSERT INTO metadata_field_definition VALUES (
--   gen_random_uuid(), 'tenant-uuid', 'campaign', 'Campaign',
--   'single_select', '["summer-2026", "winter-2026", "always-on"]',
--   true, true, null, null, 1, ARRAY['image', 'video']
-- );
```

## Folders, Versions, Collections

```sql
-- ============================================================
-- FOLDERS
-- ============================================================

CREATE TABLE folder (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    parent_id       UUID REFERENCES folder(id),
    name            VARCHAR(255) NOT NULL,
    path            TEXT NOT NULL,           -- materialised path '/marketing/2026/summer'
    settings        JSONB NOT NULL DEFAULT '{}',
    -- settings example: {
    --   "default_licence_id": "uuid",
    --   "auto_tag": true,
    --   "workflow_template_id": "uuid",
    --   "inherit_permissions": true
    -- }
    created_by      UUID NOT NULL REFERENCES "user"(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE(tenant_id, path)
);

CREATE INDEX idx_folder_parent ON folder(parent_id);
CREATE INDEX idx_folder_path ON folder(tenant_id, path text_pattern_ops);

-- ============================================================
-- ASSET VERSIONS
-- ============================================================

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
    metadata_snapshot JSONB,             -- snapshot of metadata at version time
    change_note     TEXT,
    created_by      UUID NOT NULL REFERENCES "user"(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE(asset_id, version_number)
);

-- ============================================================
-- COLLECTIONS
-- ============================================================

CREATE TABLE collection (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    cover_asset_id  UUID REFERENCES asset(id),
    is_smart        BOOLEAN NOT NULL DEFAULT FALSE,
    smart_query     JSONB,               -- structured search query for smart collections
    -- smart_query example: {
    --   "status": "approved",
    --   "asset_type": ["image"],
    --   "metadata_iptc": {"keywords": {"contains_any": ["summer", "campaign"]}},
    --   "metadata_custom": {"campaign": "summer-2026"},
    --   "created_after": "2026-01-01"
    -- }
    visibility      VARCHAR(30) NOT NULL DEFAULT 'private',
    settings        JSONB NOT NULL DEFAULT '{}',
    created_by      UUID NOT NULL REFERENCES "user"(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE collection_asset (
    collection_id   UUID NOT NULL REFERENCES collection(id) ON DELETE CASCADE,
    asset_id        UUID NOT NULL REFERENCES asset(id) ON DELETE CASCADE,
    sort_order      INTEGER NOT NULL DEFAULT 0,
    added_at        TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (collection_id, asset_id)
);
```

## Rights, Users, Permissions

```sql
-- ============================================================
-- RIGHTS MANAGEMENT
-- ============================================================

CREATE TABLE licence (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    name            VARCHAR(255) NOT NULL,
    licence_type    VARCHAR(50) NOT NULL,
    terms           JSONB NOT NULL DEFAULT '{}',
    -- terms example: {
    --   "cc_variant": "CC-BY-4.0",
    --   "usage_allowed": ["web", "print", "social"],
    --   "territory": ["US", "GB"],
    --   "exclusivity": false,
    --   "terms_url": "https://..."
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE asset_licence (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    asset_id        UUID NOT NULL REFERENCES asset(id) ON DELETE CASCADE,
    licence_id      UUID NOT NULL REFERENCES licence(id),
    licence_start   DATE NOT NULL,
    licence_expiry  DATE,
    cost_amount     NUMERIC(12,2),
    cost_currency   VARCHAR(3),           -- ISO 4217
    source_vendor   VARCHAR(255),
    purchase_order  VARCHAR(100),
    notes           TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_asset_licence_expiry ON asset_licence(licence_expiry) WHERE licence_expiry IS NOT NULL;

-- ============================================================
-- USERS & RBAC
-- ============================================================

CREATE TABLE "user" (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    email           VARCHAR(320) NOT NULL,
    display_name    VARCHAR(255) NOT NULL,
    avatar_url      TEXT,
    role            VARCHAR(30) NOT NULL DEFAULT 'viewer' CHECK (role IN ('viewer', 'editor', 'admin', 'owner')),
    status          VARCHAR(20) NOT NULL DEFAULT 'active',
    scim_attributes JSONB NOT NULL DEFAULT '{}',
    -- scim_attributes example: {
    --   "externalId": "abc123",
    --   "userName": "jsmith",
    --   "name": {"givenName": "Jane", "familyName": "Smith"},
    --   "groups": ["marketing", "creative"]
    -- }
    preferences     JSONB NOT NULL DEFAULT '{}',
    last_login_at   TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE(tenant_id, email)
);

-- Folder-level permission overrides
CREATE TABLE folder_permission (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    folder_id       UUID NOT NULL REFERENCES folder(id) ON DELETE CASCADE,
    user_id         UUID REFERENCES "user"(id) ON DELETE CASCADE,
    team_id         UUID REFERENCES team(id) ON DELETE CASCADE,
    permission      VARCHAR(30) NOT NULL CHECK (permission IN ('view', 'download', 'upload', 'edit', 'manage')),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    CHECK (user_id IS NOT NULL OR team_id IS NOT NULL)
);

CREATE TABLE team (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE(tenant_id, name)
);

CREATE TABLE team_member (
    team_id         UUID NOT NULL REFERENCES team(id) ON DELETE CASCADE,
    user_id         UUID NOT NULL REFERENCES "user"(id) ON DELETE CASCADE,
    PRIMARY KEY (team_id, user_id)
);

-- ============================================================
-- SHARE LINKS
-- ============================================================

CREATE TABLE share_link (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    token           VARCHAR(128) NOT NULL UNIQUE,
    target_type     VARCHAR(30) NOT NULL,  -- 'asset', 'collection', 'folder'
    target_id       UUID NOT NULL,
    settings        JSONB NOT NULL DEFAULT '{}',
    -- settings example: {
    --   "password_hash": "bcrypt...",
    --   "expires_at": "2026-06-30T23:59:59Z",
    --   "max_downloads": 100,
    --   "requires_email": true,
    --   "download_preset": {"format": "webp", "max_width": 1200, "quality": 85},
    --   "watermark": false
    -- }
    download_count  INTEGER NOT NULL DEFAULT 0,
    created_by      UUID NOT NULL REFERENCES "user"(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

## Audit, Webhooks, AI

```sql
-- ============================================================
-- ACTIVITY LOG
-- ============================================================

CREATE TABLE activity_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL,
    actor_id        UUID,
    action          VARCHAR(50) NOT NULL,
    target_type     VARCHAR(50) NOT NULL,   -- 'asset', 'collection', 'folder', 'user'
    target_id       UUID NOT NULL,
    details         JSONB,
    ip_address      INET,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_activity_tenant ON activity_log(tenant_id, created_at DESC);
CREATE INDEX idx_activity_target ON activity_log(target_type, target_id, created_at DESC);

-- ============================================================
-- WEBHOOKS
-- ============================================================

CREATE TABLE webhook (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    url             TEXT NOT NULL,
    secret          VARCHAR(255) NOT NULL,
    events          TEXT[] NOT NULL,
    is_active       BOOLEAN NOT NULL DEFAULT TRUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- ============================================================
-- UPLOAD SESSIONS (tus protocol)
-- ============================================================

CREATE TABLE upload_session (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    user_id         UUID NOT NULL REFERENCES "user"(id),
    filename        VARCHAR(1024),
    total_bytes     BIGINT NOT NULL,
    uploaded_bytes  BIGINT NOT NULL DEFAULT 0,
    storage_path    TEXT NOT NULL,
    tus_metadata    JSONB,
    status          VARCHAR(20) NOT NULL DEFAULT 'in_progress',
    expires_at      TIMESTAMPTZ NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- ============================================================
-- VISUAL SIMILARITY
-- ============================================================

CREATE TABLE asset_visual_embedding (
    asset_id        UUID PRIMARY KEY REFERENCES asset(id) ON DELETE CASCADE,
    model_name      VARCHAR(100) NOT NULL,
    embedding       VECTOR(768),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_visual_embedding ON asset_visual_embedding USING ivfflat (embedding vector_cosine_ops);
```

## Example Queries

### Search assets by IPTC keyword

```sql
-- Find assets with "summer" in IPTC keywords
SELECT id, filename, metadata_iptc->>'title' AS title
FROM asset
WHERE tenant_id = '{{tenant_id}}'
  AND metadata_iptc->'keywords' ? 'summer'
  AND status = 'approved';
```

### Search by custom metadata field

```sql
-- Find assets for a specific campaign
SELECT id, filename, metadata_custom->>'campaign' AS campaign
FROM asset
WHERE tenant_id = '{{tenant_id}}'
  AND metadata_custom @> '{"campaign": "summer-2026"}'::jsonb;
```

### Find assets with AI tags above a confidence threshold

```sql
-- Find assets tagged "sunset" with confidence > 0.9
SELECT a.id, a.filename, tag_elem->>'confidence' AS confidence
FROM asset a,
     jsonb_array_elements(a.ai_tags) AS tag_elem
WHERE a.tenant_id = '{{tenant_id}}'
  AND tag_elem->>'label' = 'sunset'
  AND (tag_elem->>'confidence')::numeric > 0.9;
```

### Full-text search across metadata

```sql
SELECT id, filename,
       ts_rank(
           to_tsvector('english',
               COALESCE(metadata_iptc->>'title', '') || ' ' ||
               COALESCE(metadata_iptc->>'description', '') || ' ' ||
               COALESCE(filename, '')
           ),
           plainto_tsquery('english', 'summer outdoor lifestyle')
       ) AS rank
FROM asset
WHERE tenant_id = '{{tenant_id}}'
  AND to_tsvector('english',
      COALESCE(metadata_iptc->>'title', '') || ' ' ||
      COALESCE(metadata_iptc->>'description', '') || ' ' ||
      COALESCE(filename, '')
  ) @@ plainto_tsquery('english', 'summer outdoor lifestyle')
ORDER BY rank DESC
LIMIT 50;
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Core Asset | 3 | asset (with JSONB metadata), asset_version, folder |
| Metadata Config | 1 | metadata_field_definition |
| Collections | 2 | collection, collection_asset |
| Rights | 2 | licence, asset_licence |
| Identity & RBAC | 5 | tenant, user, team, team_member, folder_permission |
| Sharing | 1 | share_link |
| Audit & Webhooks | 2 | activity_log, webhook |
| Upload | 1 | upload_session |
| AI | 1 | asset_visual_embedding |
| **Total** | **18** | Significantly fewer tables; metadata flexibility in JSONB |

---

## Key Design Decisions

1. **Multiple JSONB columns per standard rather than one giant metadata blob** — separating `metadata_iptc`, `metadata_exif`, `metadata_dublin_core`, and `metadata_custom` into distinct JSONB columns allows targeted GIN indexes, cleaner application code, and independent evolution of each metadata domain.

2. **Dynamic metadata field definitions** — the `metadata_field_definition` table lets each tenant define custom metadata fields with types, validation rules, and select options, following Cloudinary's structured metadata pattern. The actual values live in `asset.metadata_custom`.

3. **Simplified RBAC with role column + folder permission overrides** — instead of a full role/permission/junction table hierarchy, users have a tenant-level role (viewer/editor/admin/owner) with optional folder-level permission overrides. This covers 90% of DAM access control needs with far less complexity.

4. **Smart collections as saved JSONB queries** — smart collections store their search criteria as a JSONB document in `collection.smart_query`, which the application converts to SQL at query time. This avoids materialising smart collection membership.

5. **JSONB settings columns on tenant, folder, and share_link** — configuration that varies by deployment or feature flag is stored in JSONB `settings` columns rather than spawning new tables for each configuration domain.

6. **AI tags as a JSONB array on the asset** — rather than a separate `asset_tag` junction table, AI-generated tags with confidence scores are stored directly on the asset as a JSONB array. This simplifies queries and avoids JOIN overhead for the most common search pattern.

7. **Metadata snapshots in asset_version** — when a new version is uploaded, the current metadata state is snapshotted into `asset_version.metadata_snapshot`, providing version-level metadata history without a separate metadata versioning system.

8. **GIN indexes on all JSONB metadata columns** — PostgreSQL GIN indexes on JSONB columns support containment queries (`@>`) and existence queries (`?`) efficiently, making JSONB metadata searchable without sacrificing performance.
