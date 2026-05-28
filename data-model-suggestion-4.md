# Data Model Suggestion 4: Graph-Relational Hybrid

> Project: Digital Asset Management · Created: 2026-05-20

## Philosophy

This model combines a relational core for operational CRUD (assets, users, tenants) with a property graph layer for relationship-intensive queries. The graph layer uses PostgreSQL's `ltree` extension for hierarchical data and dedicated relationship tables that model the DAM as a network of connected entities — assets relate to other assets (similarity, derivation, grouping), assets relate to people (creators, models, rights holders), assets relate to campaigns and channels, and users relate to assets through multiple roles (uploader, reviewer, downloader).

The insight driving this design is that DAM systems are fundamentally about relationships: an asset is derived from another asset, belongs to multiple collections, is licensed from a vendor, features identifiable people, was used in campaigns across channels, and is similar to other assets in the library. Traditional relational schemas flatten these relationships into junction tables that become unwieldy for multi-hop queries ("find all assets that share a rights holder with assets used in the Q2 campaign"). A graph-relational hybrid makes these traversals natural.

This approach is used in knowledge graph systems, social networks, and content recommendation engines. For DAM specifically, it enables powerful features: visual similarity graphs, rights chain analysis, asset lineage tracking (original → cropped → resized → posted), and conflict-of-interest detection in rights management.

**Best for:** Large asset libraries where relationship discovery, asset lineage, visual similarity networks, and rights chain analysis are core requirements.

**Trade-offs:**
- Pro: Multi-hop relationship queries are natural and efficient (find related assets, trace lineage, analyse rights chains)
- Pro: Asset similarity graphs enable "more like this" recommendations powered by relationship traversal
- Pro: Asset lineage tracking (original → derivatives) is a first-class concept
- Pro: ltree enables efficient hierarchical queries for folder trees and taxonomy navigation
- Pro: Flexible relationship types — new relationship kinds can be added without schema changes
- Con: More complex query patterns — developers need to understand graph traversal and recursive CTEs
- Con: Graph indexes (GiST for ltree) consume more storage than B-tree indexes
- Con: Write performance for relationship-heavy operations is slower due to maintaining edge tables
- Con: Some queries require recursive CTEs which can be hard to optimise
- Con: Not a full graph database — very deep traversals (10+ hops) may hit performance limits

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| IPTC Photo Metadata 2025.1 | IPTC metadata stored in JSONB; IPTC `PersonInImage` fields create graph edges from assets to person nodes |
| Dublin Core (ISO 15836) | Dublin Core `relation` field modelled as explicit graph edges between assets (isPartOf, isVersionOf, isFormatOf) |
| Schema.org | Relationship types aligned with Schema.org vocabulary (isBasedOn, hasPart, associatedMedia, creator) |
| MPEG-7 (ISO 15938) | Visual similarity relationships between assets follow MPEG-7's content description framework — structural and semantic similarity as typed edges |
| ISO 3166-1 | Territory/jurisdiction modelled as ltree paths (e.g. `world.americas.us.ca`) enabling hierarchical territory queries |
| Creative Commons | Licence relationships modelled as edges from assets to licence nodes, with CC licence type as edge property |

---

## Core Asset Tables

```sql
-- ============================================================
-- EXTENSIONS
-- ============================================================

CREATE EXTENSION IF NOT EXISTS ltree;
CREATE EXTENSION IF NOT EXISTS vector;

-- ============================================================
-- TENANT & USER
-- ============================================================

CREATE TABLE tenant (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) NOT NULL UNIQUE,
    plan            VARCHAR(50) NOT NULL DEFAULT 'free',
    storage_quota_bytes BIGINT,
    settings        JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE "user" (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    email           VARCHAR(320) NOT NULL,
    display_name    VARCHAR(255) NOT NULL,
    role            VARCHAR(30) NOT NULL DEFAULT 'viewer',
    status          VARCHAR(20) NOT NULL DEFAULT 'active',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE(tenant_id, email)
);

-- ============================================================
-- ASSET (Core entity)
-- ============================================================

CREATE TABLE asset (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    folder_path     LTREE,                  -- ltree path e.g. 'marketing.2026.summer'
    asset_type      VARCHAR(50) NOT NULL,
    filename        VARCHAR(1024) NOT NULL,
    original_filename VARCHAR(1024) NOT NULL,
    mime_type       VARCHAR(255) NOT NULL,
    file_size_bytes BIGINT NOT NULL,
    file_hash_sha256 VARCHAR(64) NOT NULL,
    storage_path    TEXT NOT NULL,
    cdn_url         TEXT,
    width_px        INTEGER,
    height_px       INTEGER,
    duration_seconds NUMERIC(12,3),
    status          VARCHAR(30) NOT NULL DEFAULT 'draft',
    
    -- Metadata (JSONB for flexibility)
    metadata_iptc       JSONB NOT NULL DEFAULT '{}',
    metadata_exif       JSONB NOT NULL DEFAULT '{}',
    metadata_custom     JSONB NOT NULL DEFAULT '{}',
    
    -- AI-generated
    ai_tags             JSONB NOT NULL DEFAULT '[]',
    ai_description      TEXT,
    
    created_by      UUID NOT NULL REFERENCES "user"(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_asset_tenant ON asset(tenant_id);
CREATE INDEX idx_asset_folder_path ON asset USING GIST(folder_path);
CREATE INDEX idx_asset_status ON asset(tenant_id, status);
CREATE INDEX idx_asset_type ON asset(tenant_id, asset_type);
CREATE INDEX idx_asset_hash ON asset(file_hash_sha256);
CREATE INDEX idx_asset_created ON asset(tenant_id, created_at DESC);
CREATE INDEX idx_asset_iptc ON asset USING GIN(metadata_iptc);
CREATE INDEX idx_asset_custom ON asset USING GIN(metadata_custom);
CREATE INDEX idx_asset_ai_tags ON asset USING GIN(ai_tags);

-- Full-text search
CREATE INDEX idx_asset_fts ON asset USING GIN(
    to_tsvector('english',
        COALESCE(metadata_iptc->>'title', '') || ' ' ||
        COALESCE(metadata_iptc->>'description', '') || ' ' ||
        COALESCE(filename, '')
    )
);
```

## Graph Layer: Nodes and Edges

```sql
-- ============================================================
-- GRAPH NODES (entities that participate in relationships)
-- ============================================================

-- Graph nodes represent entities that assets connect to.
-- Assets themselves are implicitly nodes (referenced by asset.id).
-- This table holds non-asset entities that participate in the graph.

CREATE TABLE graph_node (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    node_type       VARCHAR(50) NOT NULL,   -- 'person', 'organisation', 'campaign', 'channel', 'licence', 'location', 'product'
    label           VARCHAR(255) NOT NULL,
    slug            VARCHAR(255) NOT NULL,
    properties      JSONB NOT NULL DEFAULT '{}',
    -- Properties vary by node_type:
    --
    -- person: {
    --   "full_name": "Jane Smith",
    --   "email": "jane@example.com",
    --   "role": "photographer",
    --   "model_release_on_file": true,
    --   "iptc_creator_id": "jane-smith-001"
    -- }
    --
    -- organisation: {
    --   "legal_name": "Getty Images Inc.",
    --   "type": "stock_agency",
    --   "website": "https://gettyimages.com"
    -- }
    --
    -- campaign: {
    --   "name": "Summer 2026",
    --   "start_date": "2026-06-01",
    --   "end_date": "2026-08-31",
    --   "budget": 50000,
    --   "channels": ["web", "social", "email"]
    -- }
    --
    -- licence: {
    --   "licence_type": "royalty_free",
    --   "cc_variant": "CC-BY-4.0",
    --   "terms_url": "https://...",
    --   "territory": ["US", "GB"],
    --   "territory_tree": "world.americas.us"  -- for ltree queries
    -- }
    --
    -- location: {
    --   "name": "San Francisco",
    --   "geo_path": "world.americas.us.ca.san_francisco",
    --   "latitude": 37.7749,
    --   "longitude": -122.4194
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE(tenant_id, node_type, slug)
);

CREATE INDEX idx_gnode_tenant_type ON graph_node(tenant_id, node_type);
CREATE INDEX idx_gnode_properties ON graph_node USING GIN(properties);

-- ============================================================
-- GRAPH EDGES (relationships between entities)
-- ============================================================

CREATE TABLE graph_edge (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    
    -- Source and target can be assets or graph_nodes
    source_type     VARCHAR(30) NOT NULL,   -- 'asset' or 'node'
    source_id       UUID NOT NULL,
    target_type     VARCHAR(30) NOT NULL,   -- 'asset' or 'node'
    target_id       UUID NOT NULL,
    
    -- Relationship type (Schema.org aligned where possible)
    relation_type   VARCHAR(100) NOT NULL,
    -- Relationship types:
    --   Asset → Asset:
    --     'derived_from'       — this asset was created from the target (crop, resize, edit)
    --     'similar_to'         — visual or semantic similarity (AI-generated)
    --     'variant_of'         — same content, different format/size
    --     'is_part_of'         — this asset is part of a multi-page document or set
    --     'replaces'           — this asset supersedes the target
    --
    --   Asset → Person (node):
    --     'created_by'         — photographer, designer, creator
    --     'features'           — person appears in the asset (IPTC PersonInImage)
    --     'model_release_from' — model release signed by this person
    --
    --   Asset → Organisation (node):
    --     'licensed_from'      — stock agency or rights holder
    --     'owned_by'           — copyright holder
    --
    --   Asset → Campaign (node):
    --     'used_in'            — asset used in this campaign
    --
    --   Asset → Licence (node):
    --     'governed_by'        — licence terms that apply
    --
    --   Asset → Location (node):
    --     'depicts'            — location shown in the asset
    --     'shot_at'            — where the asset was captured
    
    -- Edge properties
    properties      JSONB NOT NULL DEFAULT '{}',
    -- properties examples:
    --   derived_from: {"transformation": "crop_16x9", "tool": "photoshop"}
    --   similar_to:   {"similarity_score": 0.94, "model": "clip-vit-large"}
    --   licensed_from: {"purchase_date": "2026-01-15", "purchase_order": "PO-2026-001", "cost": 250.00}
    --   governed_by:  {"start_date": "2026-01-01", "expiry_date": "2027-01-01", "alert_days": 30}
    --   features:     {"person_name": "Jane Doe", "has_model_release": true}
    
    weight          NUMERIC(6,4) DEFAULT 1.0,  -- for similarity scoring, ranking
    is_bidirectional BOOLEAN NOT NULL DEFAULT FALSE,  -- similar_to is bidirectional; derived_from is not
    
    created_by      UUID REFERENCES "user"(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Prevent duplicate edges
    UNIQUE(source_type, source_id, target_type, target_id, relation_type)
);

CREATE INDEX idx_gedge_source ON graph_edge(source_type, source_id);
CREATE INDEX idx_gedge_target ON graph_edge(target_type, target_id);
CREATE INDEX idx_gedge_relation ON graph_edge(tenant_id, relation_type);
CREATE INDEX idx_gedge_properties ON graph_edge USING GIN(properties);
CREATE INDEX idx_gedge_weight ON graph_edge(relation_type, weight DESC);
```

## Folder Hierarchy with ltree

```sql
-- ============================================================
-- FOLDER HIERARCHY (ltree)
-- ============================================================

CREATE TABLE folder (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    path            LTREE NOT NULL,          -- e.g. 'marketing.2026.summer'
    name            VARCHAR(255) NOT NULL,   -- leaf name, e.g. 'summer'
    settings        JSONB NOT NULL DEFAULT '{}',
    created_by      UUID NOT NULL REFERENCES "user"(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE(tenant_id, path)
);

CREATE INDEX idx_folder_path ON folder USING GIST(path);
CREATE INDEX idx_folder_tenant ON folder(tenant_id);

-- Example ltree queries:
--
-- All subfolders of 'marketing':
--   SELECT * FROM folder WHERE path <@ 'marketing' AND tenant_id = '...';
--
-- All assets in 'marketing' and below:
--   SELECT * FROM asset WHERE folder_path <@ 'marketing' AND tenant_id = '...';
--
-- Immediate children of 'marketing.2026':
--   SELECT * FROM folder WHERE path ~ 'marketing.2026.*{1}' AND tenant_id = '...';
--
-- All ancestors of 'marketing.2026.summer' (breadcrumb):
--   SELECT * FROM folder WHERE path @> 'marketing.2026.summer' AND tenant_id = '...';

-- ============================================================
-- TAXONOMY (also ltree-based for hierarchical tags)
-- ============================================================

CREATE TABLE taxonomy (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    name            VARCHAR(255) NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE(tenant_id, name)
);

CREATE TABLE tag (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    taxonomy_id     UUID NOT NULL REFERENCES taxonomy(id) ON DELETE CASCADE,
    path            LTREE NOT NULL,          -- e.g. 'colour.warm.red'
    label           VARCHAR(255) NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE(taxonomy_id, path)
);

CREATE INDEX idx_tag_path ON tag USING GIST(path);

CREATE TABLE asset_tag (
    asset_id        UUID NOT NULL REFERENCES asset(id) ON DELETE CASCADE,
    tag_id          UUID NOT NULL REFERENCES tag(id) ON DELETE CASCADE,
    confidence      NUMERIC(5,4),
    source          VARCHAR(30) NOT NULL DEFAULT 'manual',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (asset_id, tag_id)
);
```

## Collections, Versions, Sharing

```sql
-- ============================================================
-- COLLECTIONS (modelled as graph relationships too)
-- ============================================================

CREATE TABLE collection (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    cover_asset_id  UUID REFERENCES asset(id),
    visibility      VARCHAR(30) NOT NULL DEFAULT 'private',
    created_by      UUID NOT NULL REFERENCES "user"(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Collection membership uses the graph_edge table:
--   source_type='asset', source_id=asset.id
--   target_type='collection_node', target_id=collection.id  (via graph_node)
--   relation_type='member_of'
-- This allows collections to participate in the same graph as assets.

-- For simple collection listing, a denormalised join table:
CREATE TABLE collection_asset (
    collection_id   UUID NOT NULL REFERENCES collection(id) ON DELETE CASCADE,
    asset_id        UUID NOT NULL REFERENCES asset(id) ON DELETE CASCADE,
    sort_order      INTEGER NOT NULL DEFAULT 0,
    added_at        TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (collection_id, asset_id)
);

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
    change_note     TEXT,
    created_by      UUID NOT NULL REFERENCES "user"(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE(asset_id, version_number)
);

-- Version lineage is also modelled as graph edges:
--   asset_version(v2) --[derived_from]--> asset_version(v1)

-- ============================================================
-- SHARE LINKS
-- ============================================================

CREATE TABLE share_link (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenant(id),
    token           VARCHAR(128) NOT NULL UNIQUE,
    target_type     VARCHAR(30) NOT NULL,
    target_id       UUID NOT NULL,
    settings        JSONB NOT NULL DEFAULT '{}',
    download_count  INTEGER NOT NULL DEFAULT 0,
    created_by      UUID NOT NULL REFERENCES "user"(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

## Visual Similarity and Audit

```sql
-- ============================================================
-- VISUAL SIMILARITY (pgvector + graph edges)
-- ============================================================

CREATE TABLE asset_visual_embedding (
    asset_id        UUID PRIMARY KEY REFERENCES asset(id) ON DELETE CASCADE,
    model_name      VARCHAR(100) NOT NULL,
    embedding       VECTOR(768),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_visual_embedding ON asset_visual_embedding USING ivfflat (embedding vector_cosine_ops);

-- When similarity is computed, results are written as graph_edge records:
--   source_type='asset', source_id=asset_a.id
--   target_type='asset', target_id=asset_b.id
--   relation_type='similar_to'
--   properties={"similarity_score": 0.94, "model": "clip-vit-large"}
--   weight=0.94
--   is_bidirectional=TRUE
-- This allows similarity to participate in larger graph traversals.

-- ============================================================
-- ACTIVITY LOG
-- ============================================================

CREATE TABLE activity_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL,
    actor_id        UUID,
    action          VARCHAR(50) NOT NULL,
    target_type     VARCHAR(50) NOT NULL,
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
```

## Example Graph Queries

### Find all assets derived from a source asset (lineage tree)

```sql
-- Recursive CTE to trace the full derivation tree
WITH RECURSIVE lineage AS (
    -- Base: the original asset
    SELECT source_id AS asset_id, 0 AS depth, ARRAY[source_id] AS path
    FROM graph_edge
    WHERE target_id = '{{original_asset_id}}'
      AND target_type = 'asset'
      AND relation_type = 'derived_from'
      AND source_type = 'asset'
    
    UNION ALL
    
    -- Recurse: find assets derived from derivatives
    SELECT e.source_id, l.depth + 1, l.path || e.source_id
    FROM graph_edge e
    JOIN lineage l ON e.target_id = l.asset_id
    WHERE e.relation_type = 'derived_from'
      AND e.source_type = 'asset'
      AND e.target_type = 'asset'
      AND e.source_id != ALL(l.path)  -- prevent cycles
      AND l.depth < 10                 -- depth limit
)
SELECT a.id, a.filename, a.asset_type, l.depth
FROM lineage l
JOIN asset a ON a.id = l.asset_id
ORDER BY l.depth;
```

### Find all assets that share a rights holder with a given asset

```sql
-- "What other assets are licensed from the same vendor?"
SELECT DISTINCT a.id, a.filename, gn.label AS rights_holder
FROM graph_edge e1
JOIN graph_edge e2 ON e2.target_id = e1.target_id
    AND e2.target_type = e1.target_type
    AND e2.relation_type = e1.relation_type
    AND e2.source_id != e1.source_id
JOIN asset a ON a.id = e2.source_id
JOIN graph_node gn ON gn.id = e1.target_id
WHERE e1.source_id = '{{asset_id}}'
  AND e1.source_type = 'asset'
  AND e1.relation_type = 'licensed_from';
```

### Find visually similar assets and their campaigns

```sql
-- "Show me similar assets and what campaigns they were used in"
SELECT
    a.id,
    a.filename,
    e_sim.properties->>'similarity_score' AS similarity,
    gn_camp.label AS campaign_name
FROM graph_edge e_sim
JOIN asset a ON a.id = e_sim.target_id
LEFT JOIN graph_edge e_camp ON e_camp.source_id = a.id
    AND e_camp.source_type = 'asset'
    AND e_camp.relation_type = 'used_in'
LEFT JOIN graph_node gn_camp ON gn_camp.id = e_camp.target_id
WHERE e_sim.source_id = '{{asset_id}}'
  AND e_sim.relation_type = 'similar_to'
  AND e_sim.weight > 0.8
ORDER BY e_sim.weight DESC
LIMIT 20;
```

### Navigate folder hierarchy with ltree

```sql
-- All assets under 'marketing' and its subfolders
SELECT id, filename, folder_path
FROM asset
WHERE tenant_id = '{{tenant_id}}'
  AND folder_path <@ 'marketing'
  AND status = 'approved';

-- Breadcrumb: all ancestor folders
SELECT id, name, path
FROM folder
WHERE tenant_id = '{{tenant_id}}'
  AND path @> 'marketing.2026.summer'
ORDER BY nlevel(path);
```

### Find expiring licences across the graph

```sql
-- Assets with licences expiring in the next 30 days
SELECT
    a.id AS asset_id,
    a.filename,
    gn.label AS licence_name,
    e.properties->>'expiry_date' AS expiry_date,
    gn.properties->>'licence_type' AS licence_type
FROM graph_edge e
JOIN asset a ON a.id = e.source_id
JOIN graph_node gn ON gn.id = e.target_id
WHERE e.relation_type = 'governed_by'
  AND e.source_type = 'asset'
  AND e.tenant_id = '{{tenant_id}}'
  AND (e.properties->>'expiry_date')::date BETWEEN CURRENT_DATE AND CURRENT_DATE + INTERVAL '30 days'
ORDER BY (e.properties->>'expiry_date')::date;
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Core Asset | 3 | asset, asset_version, folder |
| Graph Layer | 2 | graph_node, graph_edge (the relationship engine) |
| Taxonomy | 3 | taxonomy, tag, asset_tag |
| Collections | 2 | collection, collection_asset (denormalised; also in graph) |
| Identity | 2 | tenant, user |
| Sharing | 1 | share_link |
| Audit & Webhooks | 2 | activity_log, webhook |
| Upload | 1 | upload_session |
| AI / Similarity | 1 | asset_visual_embedding |
| **Total** | **17** | Low table count; relationship complexity lives in graph_edge |

---

## Key Design Decisions

1. **Generic graph_node + graph_edge tables** rather than separate tables for persons, organisations, campaigns, and licences — this allows new entity types and relationship types to be added without schema migrations. The `node_type` and `relation_type` fields provide type safety at the application layer.

2. **ltree for folder hierarchy and taxonomy** — PostgreSQL's ltree extension provides native hierarchical queries (ancestor, descendant, depth, path matching) that are significantly faster than recursive CTEs for tree navigation. Both folders and tags use ltree paths.

3. **Dual representation for collections** — collections exist as both a relational table (for fast listing) and as graph edges (for graph traversal). This is intentional redundancy: the relational table serves the "list my collections" API, while the graph edges enable "find assets related to assets in this collection" queries.

4. **Visual similarity as graph edges** — when pgvector computes similarity scores, the top-N results are materialised as `similar_to` graph edges. This means similarity relationships participate in the same graph as rights, lineage, and campaign relationships, enabling compound queries like "find assets similar to this one that are also licensed for web use."

5. **Edge properties in JSONB** — relationship-specific data (similarity scores, licence dates, purchase costs) is stored in the edge's `properties` column rather than in separate tables. This keeps the edge table generic while allowing rich relationship metadata.

6. **Bidirectional edge flag** — some relationships are symmetric (similar_to) while others are directional (derived_from, licensed_from). The `is_bidirectional` flag tells the query layer whether to traverse edges in both directions.

7. **Weight column for ranking** — the `weight` column on graph edges enables ranked traversal results. For similarity edges, weight = similarity score. For other edges, weight can represent relevance, recency, or importance.

8. **Asset lineage as a first-class concept** — the `derived_from` relationship type tracks how assets evolve (original → cropped → resized → watermarked), enabling full provenance tracking and the ability to find all derivatives of an original asset.
