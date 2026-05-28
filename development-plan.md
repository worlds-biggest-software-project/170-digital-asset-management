# Digital Asset Management — Phased Development Plan

> Project: 170-digital-asset-management · Created: 2026-05-25
> Purpose: Provide sufficient detail for Claude Code (Opus) to implement each phase end-to-end.

---

## Technology Decisions

| Concern | Choice | Rationale |
|---------|--------|-----------|
| Language | TypeScript (full-stack) | DAM platforms are API+UI-heavy; single language across REST API, background workers, and frontend reduces context switching; mature SDKs for cloud vision APIs (Google Vision, AWS Rekognition) and LLM providers (Anthropic, OpenAI); first-class support for JSONB via Drizzle ORM |
| API & Web Framework | Next.js 15 (App Router) | Combines API routes, server-side rendering, and React Server Components; built-in image optimisation is relevant to a media platform; middleware layer handles auth and tenant resolution; supports both SaaS and self-hosted deployment |
| Database | PostgreSQL 16 + pgvector | JSONB with GIN indexes is essential for the hybrid relational+JSONB data model (data-model-suggestion-3); pgvector extension enables visual similarity search via CLIP embeddings; array types for IPTC keywords; full-text search with tsvector; UUID primary keys; robust RBAC with row-level security potential |
| ORM / Query Builder | Drizzle ORM | Type-safe schema definition in TypeScript; supports JSONB columns, PostgreSQL arrays, and custom types; lighter than Prisma with better raw SQL escape hatches for pgvector queries; generates SQL migrations |
| Object Storage | S3-compatible (AWS S3 / MinIO) | Industry standard for binary asset storage; MinIO provides self-hosted S3-compatible option; presigned URLs for direct upload; lifecycle policies for archival tiers; separates binary storage from database concerns |
| Task Queue | BullMQ (Redis-backed) | AI tagging, metadata extraction, thumbnail generation, CDN cache invalidation, and rights expiry checks are async workloads; BullMQ provides priority queues, retries, rate limiting, and concurrency control; Redis also serves as cache layer for CDN URL signing |
| CDN / Media Delivery | Cloudflare R2 + Workers (or self-hosted nginx) | R2 provides S3-compatible storage with zero egress fees; Cloudflare Workers enable URL-based image transformations (resize, format conversion, quality); self-hosted alternative uses nginx + libvips for on-the-fly transforms |
| Frontend UI | React 19 + Tailwind CSS 4 + shadcn/ui | Card-based asset browser requires drag-and-drop, infinite scroll, and lightbox components; Tailwind provides design-token theming for brand portal customisation; shadcn/ui gives accessible primitives (dialogs, dropdowns, command palette) without vendor lock-in |
| Metadata Extraction | sharp + exifr | sharp handles image processing (thumbnails, format detection, dimension extraction); exifr extracts EXIF, IPTC, and XMP metadata from uploaded images; both are pure-JS with native bindings for performance |
| AI Vision | Google Cloud Vision API (primary) + pluggable provider interface | Google Vision provides label detection, object localisation, face detection, and OCR; provider interface allows swapping to AWS Rekognition or Azure Computer Vision; custom taxonomy training via AutoML Vision |
| AI / LLM | Anthropic Claude (claude-sonnet-4-6) | Natural-language search query understanding; AI-generated alt text and descriptions; metadata enrichment; cost-effective at Sonnet tier for batch processing; structured output via tool use for reliable JSON generation |
| Vector Embeddings | OpenAI CLIP (via transformers.js or API) | CLIP embeddings enable visual similarity search ("find assets like this"); 768-dimensional vectors stored in pgvector; transformers.js allows self-hosted inference without API dependency |
| Upload Protocol | tus (tusd server or tus-node-server) | Resumable uploads for large media files (4K video, high-res photography); handles network interruptions; progress tracking; industry standard per standards.md |
| Search | PostgreSQL full-text search + pgvector | Full-text search on IPTC/Dublin Core metadata via tsvector with GIN indexes; vector similarity search for visual queries; avoids Elasticsearch dependency for MVP; upgrade path to Elasticsearch/Typesense if needed |
| Authentication | NextAuth.js v5 (Auth.js) | Supports credential login for self-hosted, plus SAML 2.0 and OIDC for enterprise SSO; SCIM provisioning via separate API routes; JWT sessions with configurable expiry |
| Schema Validation | Zod | Runtime validation of API inputs, upload metadata, configuration, and LLM outputs; generates TypeScript types from schemas; used at all system boundaries |
| Testing | Vitest + Playwright | Vitest for unit/integration tests (fast, ESM-native); Playwright for E2E testing of asset browser UI, upload flows, and brand portal; visual regression testing for thumbnail generation |
| Linting & Formatting | Biome | Single tool for linting + formatting; TypeScript-aware; faster than ESLint + Prettier |
| Package Manager | pnpm | Efficient disk usage for monorepo; workspace support for multi-package structure |
| Containerisation | Docker + Docker Compose | Orchestrates app + PostgreSQL + Redis + MinIO for local development; production deployment via single Docker image or Kubernetes |
| API Documentation | OpenAPI 3.1 (auto-generated) | REST API documented via OpenAPI spec auto-generated from Zod schemas; enables SDK generation and Postman collection export; aligns with standards.md requirement |

### Project Structure

```
digital-asset-management/
├── package.json
├── pnpm-workspace.yaml
├── biome.json
├── docker-compose.yml
├── Dockerfile
├── turbo.json
├── .env.example
├── packages/
│   ├── web/                              # Next.js application (API + UI)
│   │   ├── next.config.ts
│   │   ├── src/
│   │   │   ├── app/                      # App Router pages and API routes
│   │   │   │   ├── (auth)/               # Auth pages (login, SSO callback)
│   │   │   │   ├── (dashboard)/          # Dashboard pages
│   │   │   │   │   ├── assets/           # Asset browser, detail, upload
│   │   │   │   │   ├── collections/      # Collection management
│   │   │   │   │   ├── folders/          # Folder tree navigation
│   │   │   │   │   ├── rights/           # Licence and rights management
│   │   │   │   │   ├── analytics/        # Asset analytics dashboard
│   │   │   │   │   └── settings/         # Tenant settings, users, teams
│   │   │   │   ├── (portal)/             # Brand portal (external sharing)
│   │   │   │   │   └── [token]/          # Share link landing pages
│   │   │   │   └── api/                  # API route handlers
│   │   │   │       ├── assets/           # Asset CRUD, metadata, versions
│   │   │   │       ├── upload/           # tus upload endpoint
│   │   │   │       ├── collections/      # Collection CRUD
│   │   │   │       ├── folders/          # Folder CRUD
│   │   │   │       ├── search/           # Full-text + vector search
│   │   │   │       ├── share/            # Share link management
│   │   │   │       ├── rights/           # Licence CRUD, expiry alerts
│   │   │   │       ├── ai/              # AI tagging triggers, embedding generation
│   │   │   │       ├── delivery/         # CDN delivery + transformation URLs
│   │   │   │       ├── webhooks/         # Outbound webhook management
│   │   │   │       ├── users/            # User management, SCIM
│   │   │   │       └── admin/            # Tenant admin, settings
│   │   │   ├── components/               # React components
│   │   │   │   ├── asset-browser/        # Grid/list view, infinite scroll, filters
│   │   │   │   ├── asset-detail/         # Detail panel, metadata editor, versions
│   │   │   │   ├── upload/               # Upload dialog, drag-and-drop, progress
│   │   │   │   ├── collections/          # Collection views
│   │   │   │   ├── folder-tree/          # Folder sidebar tree
│   │   │   │   ├── rights/               # Rights management UI
│   │   │   │   ├── search/               # Search bar, filters, results
│   │   │   │   ├── portal/               # Brand portal components
│   │   │   │   └── ui/                   # shadcn/ui primitives
│   │   │   ├── lib/                      # Shared utilities
│   │   │   │   ├── auth.ts               # Auth configuration
│   │   │   │   ├── db.ts                 # Database client
│   │   │   │   ├── queue.ts              # BullMQ queue client
│   │   │   │   ├── storage.ts            # S3 client wrapper
│   │   │   │   └── tenant.ts             # Tenant resolution middleware
│   │   │   └── styles/
│   │   └── drizzle/                      # Database migrations
│   │       └── migrations/
│   ├── core/                             # Shared business logic
│   │   ├── src/
│   │   │   ├── metadata/                 # IPTC, EXIF, XMP extraction and mapping
│   │   │   ├── ai/                       # AI tagging, embedding, description generation
│   │   │   │   ├── providers/            # Pluggable vision API providers
│   │   │   │   ├── embeddings.ts         # CLIP embedding generation
│   │   │   │   └── taxonomy.ts           # Custom taxonomy mapping
│   │   │   ├── delivery/                 # CDN URL generation, transformations
│   │   │   ├── rights/                   # Licence expiry checking, compliance
│   │   │   ├── search/                   # Search query building (FTS + vector)
│   │   │   ├── workflow/                 # Approval workflow engine
│   │   │   └── storage/                  # S3 operations, thumbnail generation
│   │   └── package.json
│   ├── db/                               # Database schema and queries
│   │   ├── src/
│   │   │   ├── schema.ts                 # Drizzle schema definition
│   │   │   ├── queries/                  # Typed query functions
│   │   │   └── migrate.ts
│   │   └── package.json
│   └── worker/                           # Background job processors
│       ├── src/
│       │   ├── processors/               # Job processors (tagging, thumbnails, etc.)
│       │   └── index.ts                  # Worker entry point
│       └── package.json
├── fixtures/                             # Test fixtures (sample images, metadata)
│   ├── images/                           # Sample images with EXIF/IPTC data
│   ├── metadata/                         # Sample IPTC/XMP/EXIF JSON
│   └── api/                              # API request/response fixtures
└── docs/
    └── architecture.md
```

---

## Phase 1: Foundation & Infrastructure

### Purpose
Establish the project scaffolding, database schema, authentication system, and core tenant/user management. After this phase, a developer can log in, create a tenant workspace, and see an empty asset dashboard. This is the skeleton every subsequent phase builds upon.

### Tasks

#### 1.1 — Project Scaffolding & Tooling

**What**: Initialize the pnpm monorepo with four packages (web, core, db, worker), configure TypeScript, Biome, Vitest, and Docker Compose with PostgreSQL, Redis, and MinIO.

**Design**:

Root `package.json`:
```json
{
  "private": true,
  "scripts": {
    "dev": "turbo dev",
    "build": "turbo build",
    "test": "turbo test",
    "lint": "biome check .",
    "db:migrate": "pnpm --filter @dam/db migrate",
    "db:push": "pnpm --filter @dam/db push",
    "worker": "pnpm --filter @dam/worker start"
  }
}
```

`pnpm-workspace.yaml`:
```yaml
packages:
  - "packages/*"
```

`biome.json`:
```json
{
  "$schema": "https://biomejs.dev/schemas/2.0/schema.json",
  "formatter": { "indentStyle": "space", "indentWidth": 2 },
  "linter": { "rules": { "recommended": true } },
  "javascript": { "formatter": { "quoteStyle": "single", "trailingCommas": "all" } }
}
```

`docker-compose.yml`:
```yaml
services:
  db:
    image: pgvector/pgvector:pg16
    environment:
      POSTGRES_DB: dam
      POSTGRES_USER: dam
      POSTGRES_PASSWORD: dam_dev
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data
  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
  minio:
    image: minio/minio:latest
    command: server /data --console-address ":9001"
    environment:
      MINIO_ROOT_USER: minioadmin
      MINIO_ROOT_PASSWORD: minioadmin
    ports:
      - "9000:9000"
      - "9001:9001"
    volumes:
      - minio_data:/data
  app:
    build: .
    ports:
      - "3000:3000"
    environment:
      DATABASE_URL: postgres://dam:dam_dev@db:5432/dam
      REDIS_URL: redis://redis:6379
      S3_ENDPOINT: http://minio:9000
      S3_ACCESS_KEY: minioadmin
      S3_SECRET_KEY: minioadmin
      S3_BUCKET: dam-assets
    depends_on:
      - db
      - redis
      - minio
volumes:
  pgdata:
  minio_data:
```

`.env.example`:
```bash
# Database
DATABASE_URL=postgres://dam:dam_dev@localhost:5432/dam

# Redis
REDIS_URL=redis://localhost:6379

# S3-compatible storage
S3_ENDPOINT=http://localhost:9000
S3_ACCESS_KEY=minioadmin
S3_SECRET_KEY=minioadmin
S3_BUCKET=dam-assets
S3_REGION=us-east-1

# Auth
NEXTAUTH_SECRET=change-me-in-production
NEXTAUTH_URL=http://localhost:3000

# AI providers (optional for MVP)
GOOGLE_VISION_API_KEY=
ANTHROPIC_API_KEY=
OPENAI_API_KEY=
```

Root `tsconfig.json`:
```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "resolveJsonModule": true,
    "esModuleInterop": true,
    "declaration": true,
    "declarationMap": true,
    "sourceMap": true,
    "outDir": "dist",
    "rootDir": "src"
  }
}
```

**Testing**:
- Unit: `pnpm install` completes without errors
- Unit: `pnpm build` compiles all four packages
- Unit: `pnpm lint` passes with zero violations
- Unit: `pnpm test` runner initializes (no tests yet, exits 0)
- Integration: `docker compose up -d` starts PostgreSQL (with pgvector), Redis, and MinIO; all accept connections
- Integration: MinIO health check returns 200; default bucket can be created via `mc mb local/dam-assets`

#### 1.2 — Database Schema & Migrations

**What**: Define the hybrid relational+JSONB schema (based on data-model-suggestion-3) in Drizzle ORM and generate the initial migration, including pgvector extension setup.

**Design**:

Drizzle schema (`packages/db/src/schema.ts`):

```typescript
import {
  pgTable, uuid, varchar, text, boolean, integer, bigint, numeric,
  timestamp, jsonb, index, uniqueIndex, pgEnum,
} from 'drizzle-orm/pg-core';
import { sql } from 'drizzle-orm';

// ── Enums ──

export const assetTypeEnum = pgEnum('asset_type', [
  'image', 'video', 'audio', 'document', 'font', 'archive', 'other',
]);

export const assetStatusEnum = pgEnum('asset_status', [
  'draft', 'pending_review', 'approved', 'archived', 'deleted',
]);

export const userRoleEnum = pgEnum('user_role', [
  'viewer', 'editor', 'admin', 'owner',
]);

// ── Tenant ──

export const tenants = pgTable('tenants', {
  id: uuid('id').primaryKey().defaultRandom(),
  name: varchar('name', { length: 255 }).notNull(),
  slug: varchar('slug', { length: 100 }).notNull().unique(),
  plan: varchar('plan', { length: 50 }).notNull().default('free'),
  storageQuotaBytes: bigint('storage_quota_bytes', { mode: 'number' }),
  settings: jsonb('settings').notNull().default({}),
  createdAt: timestamp('created_at', { withTimezone: true }).notNull().defaultNow(),
  updatedAt: timestamp('updated_at', { withTimezone: true }).notNull().defaultNow(),
});

// ── User ──

export const users = pgTable('users', {
  id: uuid('id').primaryKey().defaultRandom(),
  tenantId: uuid('tenant_id').notNull().references(() => tenants.id),
  email: varchar('email', { length: 320 }).notNull(),
  displayName: varchar('display_name', { length: 255 }).notNull(),
  avatarUrl: text('avatar_url'),
  role: userRoleEnum('role').notNull().default('viewer'),
  status: varchar('status', { length: 20 }).notNull().default('active'),
  scimAttributes: jsonb('scim_attributes').notNull().default({}),
  preferences: jsonb('preferences').notNull().default({}),
  lastLoginAt: timestamp('last_login_at', { withTimezone: true }),
  createdAt: timestamp('created_at', { withTimezone: true }).notNull().defaultNow(),
  updatedAt: timestamp('updated_at', { withTimezone: true }).notNull().defaultNow(),
}, (table) => [
  uniqueIndex('uq_user_tenant_email').on(table.tenantId, table.email),
]);

// ── Team ──

export const teams = pgTable('teams', {
  id: uuid('id').primaryKey().defaultRandom(),
  tenantId: uuid('tenant_id').notNull().references(() => tenants.id),
  name: varchar('name', { length: 255 }).notNull(),
  description: text('description'),
  createdAt: timestamp('created_at', { withTimezone: true }).notNull().defaultNow(),
}, (table) => [
  uniqueIndex('uq_team_tenant_name').on(table.tenantId, table.name),
]);

export const teamMembers = pgTable('team_members', {
  teamId: uuid('team_id').notNull().references(() => teams.id, { onDelete: 'cascade' }),
  userId: uuid('user_id').notNull().references(() => users.id, { onDelete: 'cascade' }),
}, (table) => [
  { pk: { columns: [table.teamId, table.userId] } },
]);

// ── Folder ──

export const folders = pgTable('folders', {
  id: uuid('id').primaryKey().defaultRandom(),
  tenantId: uuid('tenant_id').notNull().references(() => tenants.id),
  parentId: uuid('parent_id'),
  name: varchar('name', { length: 255 }).notNull(),
  path: text('path').notNull(),
  settings: jsonb('settings').notNull().default({}),
  createdBy: uuid('created_by').notNull().references(() => users.id),
  createdAt: timestamp('created_at', { withTimezone: true }).notNull().defaultNow(),
  updatedAt: timestamp('updated_at', { withTimezone: true }).notNull().defaultNow(),
}, (table) => [
  uniqueIndex('uq_folder_tenant_path').on(table.tenantId, table.path),
  index('idx_folder_parent').on(table.parentId),
]);

// ── Asset ──

export const assets = pgTable('assets', {
  id: uuid('id').primaryKey().defaultRandom(),
  tenantId: uuid('tenant_id').notNull().references(() => tenants.id),
  folderId: uuid('folder_id').references(() => folders.id),
  assetType: assetTypeEnum('asset_type').notNull(),
  filename: varchar('filename', { length: 1024 }).notNull(),
  originalFilename: varchar('original_filename', { length: 1024 }).notNull(),
  mimeType: varchar('mime_type', { length: 255 }).notNull(),
  fileSizeBytes: bigint('file_size_bytes', { mode: 'number' }).notNull(),
  fileHashSha256: varchar('file_hash_sha256', { length: 64 }).notNull(),
  storagePath: text('storage_path').notNull(),
  cdnUrl: text('cdn_url'),
  widthPx: integer('width_px'),
  heightPx: integer('height_px'),
  durationSeconds: numeric('duration_seconds', { precision: 12, scale: 3 }),
  status: assetStatusEnum('status').notNull().default('draft'),

  // JSONB metadata columns (hybrid model from data-model-suggestion-3)
  metadataIptc: jsonb('metadata_iptc').notNull().default({}),
  metadataExif: jsonb('metadata_exif').notNull().default({}),
  metadataDublinCore: jsonb('metadata_dublin_core').notNull().default({}),
  metadataCustom: jsonb('metadata_custom').notNull().default({}),
  xmpRaw: text('xmp_raw'),

  // AI-generated data
  aiTags: jsonb('ai_tags').notNull().default([]),
  aiDescription: text('ai_description'),

  // Denormalised counters
  viewCount: bigint('view_count', { mode: 'number' }).notNull().default(0),
  downloadCount: bigint('download_count', { mode: 'number' }).notNull().default(0),

  createdBy: uuid('created_by').notNull().references(() => users.id),
  createdAt: timestamp('created_at', { withTimezone: true }).notNull().defaultNow(),
  updatedAt: timestamp('updated_at', { withTimezone: true }).notNull().defaultNow(),
}, (table) => [
  index('idx_asset_tenant').on(table.tenantId),
  index('idx_asset_folder').on(table.folderId),
  index('idx_asset_status').on(table.tenantId, table.status),
  index('idx_asset_type').on(table.tenantId, table.assetType),
  index('idx_asset_hash').on(table.fileHashSha256),
  index('idx_asset_created').on(table.tenantId, table.createdAt),
]);

// ── Asset Version ──

export const assetVersions = pgTable('asset_versions', {
  id: uuid('id').primaryKey().defaultRandom(),
  assetId: uuid('asset_id').notNull().references(() => assets.id, { onDelete: 'cascade' }),
  versionNumber: integer('version_number').notNull(),
  filename: varchar('filename', { length: 1024 }).notNull(),
  fileSizeBytes: bigint('file_size_bytes', { mode: 'number' }).notNull(),
  fileHashSha256: varchar('file_hash_sha256', { length: 64 }).notNull(),
  storagePath: text('storage_path').notNull(),
  widthPx: integer('width_px'),
  heightPx: integer('height_px'),
  metadataSnapshot: jsonb('metadata_snapshot'),
  changeNote: text('change_note'),
  createdBy: uuid('created_by').notNull().references(() => users.id),
  createdAt: timestamp('created_at', { withTimezone: true }).notNull().defaultNow(),
}, (table) => [
  uniqueIndex('uq_version_asset_number').on(table.assetId, table.versionNumber),
]);

// ── Collection ──

export const collections = pgTable('collections', {
  id: uuid('id').primaryKey().defaultRandom(),
  tenantId: uuid('tenant_id').notNull().references(() => tenants.id),
  name: varchar('name', { length: 255 }).notNull(),
  description: text('description'),
  coverAssetId: uuid('cover_asset_id').references(() => assets.id),
  isSmart: boolean('is_smart').notNull().default(false),
  smartQuery: jsonb('smart_query'),
  visibility: varchar('visibility', { length: 30 }).notNull().default('private'),
  settings: jsonb('settings').notNull().default({}),
  createdBy: uuid('created_by').notNull().references(() => users.id),
  createdAt: timestamp('created_at', { withTimezone: true }).notNull().defaultNow(),
  updatedAt: timestamp('updated_at', { withTimezone: true }).notNull().defaultNow(),
});

export const collectionAssets = pgTable('collection_assets', {
  collectionId: uuid('collection_id').notNull().references(() => collections.id, { onDelete: 'cascade' }),
  assetId: uuid('asset_id').notNull().references(() => assets.id, { onDelete: 'cascade' }),
  sortOrder: integer('sort_order').notNull().default(0),
  addedAt: timestamp('added_at', { withTimezone: true }).notNull().defaultNow(),
}, (table) => [
  { pk: { columns: [table.collectionId, table.assetId] } },
]);

// ── Rights Management ──

export const licences = pgTable('licences', {
  id: uuid('id').primaryKey().defaultRandom(),
  tenantId: uuid('tenant_id').notNull().references(() => tenants.id),
  name: varchar('name', { length: 255 }).notNull(),
  licenceType: varchar('licence_type', { length: 50 }).notNull(),
  terms: jsonb('terms').notNull().default({}),
  createdAt: timestamp('created_at', { withTimezone: true }).notNull().defaultNow(),
});

export const assetLicences = pgTable('asset_licences', {
  id: uuid('id').primaryKey().defaultRandom(),
  assetId: uuid('asset_id').notNull().references(() => assets.id, { onDelete: 'cascade' }),
  licenceId: uuid('licence_id').notNull().references(() => licences.id),
  licenceStart: timestamp('licence_start', { mode: 'date' }).notNull(),
  licenceExpiry: timestamp('licence_expiry', { mode: 'date' }),
  costAmount: numeric('cost_amount', { precision: 12, scale: 2 }),
  costCurrency: varchar('cost_currency', { length: 3 }),
  sourceVendor: varchar('source_vendor', { length: 255 }),
  purchaseOrder: varchar('purchase_order', { length: 100 }),
  notes: text('notes'),
  createdAt: timestamp('created_at', { withTimezone: true }).notNull().defaultNow(),
}, (table) => [
  index('idx_asset_licence_expiry').on(table.licenceExpiry),
  index('idx_asset_licence_asset').on(table.assetId),
]);

// ── Share Link ──

export const shareLinks = pgTable('share_links', {
  id: uuid('id').primaryKey().defaultRandom(),
  tenantId: uuid('tenant_id').notNull().references(() => tenants.id),
  token: varchar('token', { length: 128 }).notNull().unique(),
  targetType: varchar('target_type', { length: 30 }).notNull(),
  targetId: uuid('target_id').notNull(),
  settings: jsonb('settings').notNull().default({}),
  downloadCount: integer('download_count').notNull().default(0),
  createdBy: uuid('created_by').notNull().references(() => users.id),
  createdAt: timestamp('created_at', { withTimezone: true }).notNull().defaultNow(),
});

// ── Folder Permission ──

export const folderPermissions = pgTable('folder_permissions', {
  id: uuid('id').primaryKey().defaultRandom(),
  folderId: uuid('folder_id').notNull().references(() => folders.id, { onDelete: 'cascade' }),
  userId: uuid('user_id').references(() => users.id, { onDelete: 'cascade' }),
  teamId: uuid('team_id').references(() => teams.id, { onDelete: 'cascade' }),
  permission: varchar('permission', { length: 30 }).notNull(),
  createdAt: timestamp('created_at', { withTimezone: true }).notNull().defaultNow(),
});

// ── Activity Log ──

export const activityLogs = pgTable('activity_logs', {
  id: uuid('id').primaryKey().defaultRandom(),
  tenantId: uuid('tenant_id').notNull(),
  actorId: uuid('actor_id'),
  action: varchar('action', { length: 50 }).notNull(),
  targetType: varchar('target_type', { length: 50 }).notNull(),
  targetId: uuid('target_id').notNull(),
  details: jsonb('details'),
  ipAddress: varchar('ip_address', { length: 45 }),
  createdAt: timestamp('created_at', { withTimezone: true }).notNull().defaultNow(),
}, (table) => [
  index('idx_activity_tenant').on(table.tenantId, table.createdAt),
  index('idx_activity_target').on(table.targetType, table.targetId, table.createdAt),
]);

// ── Webhook ──

export const webhooks = pgTable('webhooks', {
  id: uuid('id').primaryKey().defaultRandom(),
  tenantId: uuid('tenant_id').notNull().references(() => tenants.id),
  url: text('url').notNull(),
  secret: varchar('secret', { length: 255 }).notNull(),
  events: text('events').array().notNull(),
  isActive: boolean('is_active').notNull().default(true),
  createdAt: timestamp('created_at', { withTimezone: true }).notNull().defaultNow(),
});

// ── Upload Session (tus protocol) ──

export const uploadSessions = pgTable('upload_sessions', {
  id: uuid('id').primaryKey().defaultRandom(),
  tenantId: uuid('tenant_id').notNull().references(() => tenants.id),
  userId: uuid('user_id').notNull().references(() => users.id),
  filename: varchar('filename', { length: 1024 }),
  totalBytes: bigint('total_bytes', { mode: 'number' }).notNull(),
  uploadedBytes: bigint('uploaded_bytes', { mode: 'number' }).notNull().default(0),
  storagePath: text('storage_path').notNull(),
  tusMetadata: jsonb('tus_metadata'),
  status: varchar('status', { length: 20 }).notNull().default('in_progress'),
  expiresAt: timestamp('expires_at', { withTimezone: true }).notNull(),
  createdAt: timestamp('created_at', { withTimezone: true }).notNull().defaultNow(),
});

// ── Metadata Field Definition (Cloudinary-style dynamic fields) ──

export const metadataFieldDefinitions = pgTable('metadata_field_definitions', {
  id: uuid('id').primaryKey().defaultRandom(),
  tenantId: uuid('tenant_id').notNull().references(() => tenants.id),
  fieldKey: varchar('field_key', { length: 100 }).notNull(),
  label: varchar('label', { length: 255 }).notNull(),
  fieldType: varchar('field_type', { length: 30 }).notNull(),
  options: jsonb('options'),
  isRequired: boolean('is_required').notNull().default(false),
  isSearchable: boolean('is_searchable').notNull().default(true),
  validationRegex: varchar('validation_regex', { length: 500 }),
  defaultValue: jsonb('default_value'),
  sortOrder: integer('sort_order').notNull().default(0),
  appliesTo: text('applies_to').array().default(sql`ARRAY['image','video','audio','document','font','archive','other']`),
  createdAt: timestamp('created_at', { withTimezone: true }).notNull().defaultNow(),
}, (table) => [
  uniqueIndex('uq_field_tenant_key').on(table.tenantId, table.fieldKey),
]);

// ── Visual Embedding (pgvector) ──

export const assetVisualEmbeddings = pgTable('asset_visual_embeddings', {
  assetId: uuid('asset_id').primaryKey().references(() => assets.id, { onDelete: 'cascade' }),
  modelName: varchar('model_name', { length: 100 }).notNull(),
  embedding: text('embedding'),  // stored as vector(768) via raw SQL; Drizzle lacks native pgvector support
  createdAt: timestamp('created_at', { withTimezone: true }).notNull().defaultNow(),
});
```

Migration bootstrap SQL (run before Drizzle migration to set up extensions):
```sql
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";
CREATE EXTENSION IF NOT EXISTS vector;
```

GIN indexes on JSONB columns (added via raw SQL migration):
```sql
CREATE INDEX idx_asset_iptc ON assets USING GIN(metadata_iptc);
CREATE INDEX idx_asset_exif ON assets USING GIN(metadata_exif);
CREATE INDEX idx_asset_custom ON assets USING GIN(metadata_custom);
CREATE INDEX idx_asset_ai_tags ON assets USING GIN(ai_tags);

CREATE INDEX idx_asset_fts ON assets USING GIN(
  to_tsvector('english',
    COALESCE(metadata_iptc->>'title', '') || ' ' ||
    COALESCE(metadata_iptc->>'description', '') || ' ' ||
    COALESCE(metadata_iptc->>'headline', '') || ' ' ||
    COALESCE(filename, '')
  )
);
```

**Testing**:
- Unit: Drizzle schema compiles without TypeScript errors
- Unit: `pnpm db:migrate` generates a migration file
- Integration: Migration applies cleanly to a fresh PostgreSQL database with pgvector extension
- Integration: `CREATE EXTENSION vector` succeeds; `SELECT * FROM pg_extension WHERE extname = 'vector'` returns a row
- Integration: GIN indexes exist on JSONB columns after migration
- Integration: All foreign key constraints are enforced (insert asset with invalid tenant_id fails)
- Unit: JSONB default values are `{}` or `[]` as specified

#### 1.3 — Authentication & Tenant Resolution

**What**: Implement credential-based authentication via NextAuth.js v5 with JWT sessions, tenant resolution middleware, and seed data for a default tenant.

**Design**:

Auth configuration (`packages/web/src/lib/auth.ts`):
```typescript
import NextAuth from 'next-auth';
import Credentials from 'next-auth/providers/credentials';
import { z } from 'zod';
import { db } from './db';
import { users } from '@dam/db/schema';
import { eq, and } from 'drizzle-orm';
import bcrypt from 'bcryptjs';

const loginSchema = z.object({
  email: z.string().email(),
  password: z.string().min(8),
});

export const { handlers, signIn, signOut, auth } = NextAuth({
  providers: [
    Credentials({
      credentials: {
        email: { label: 'Email', type: 'email' },
        password: { label: 'Password', type: 'password' },
      },
      async authorize(credentials) {
        const { email, password } = loginSchema.parse(credentials);
        // lookup user, verify password hash, return user object
        // ...
      },
    }),
  ],
  session: { strategy: 'jwt', maxAge: 24 * 60 * 60 },
  callbacks: {
    async jwt({ token, user }) {
      if (user) {
        token.userId = user.id;
        token.tenantId = user.tenantId;
        token.role = user.role;
      }
      return token;
    },
    async session({ session, token }) {
      session.user.id = token.userId as string;
      session.user.tenantId = token.tenantId as string;
      session.user.role = token.role as string;
      return session;
    },
  },
});
```

Tenant resolution middleware (`packages/web/src/lib/tenant.ts`):
```typescript
import { auth } from './auth';
import { db } from './db';
import { tenants } from '@dam/db/schema';
import { eq } from 'drizzle-orm';

export interface TenantContext {
  tenantId: string;
  tenantSlug: string;
  userId: string;
  userRole: string;
}

export async function requireTenantContext(): Promise<TenantContext> {
  const session = await auth();
  if (!session?.user?.tenantId) {
    throw new Error('Unauthorized: no tenant context');
  }
  return {
    tenantId: session.user.tenantId,
    tenantSlug: '', // resolved from DB if needed
    userId: session.user.id,
    userRole: session.user.role,
  };
}

export function requireRole(ctx: TenantContext, ...roles: string[]): void {
  if (!roles.includes(ctx.userRole)) {
    throw new Error(`Forbidden: requires one of [${roles.join(', ')}]`);
  }
}
```

Zod validators for API inputs (`packages/web/src/app/api/validators.ts`):
```typescript
import { z } from 'zod';

export const createTenantSchema = z.object({
  name: z.string().min(1).max(255),
  slug: z.string().min(1).max(100).regex(/^[a-z0-9-]+$/),
});

export const createUserSchema = z.object({
  email: z.string().email().max(320),
  displayName: z.string().min(1).max(255),
  role: z.enum(['viewer', 'editor', 'admin', 'owner']).default('viewer'),
  password: z.string().min(8).max(128),
});

export const updateUserSchema = createUserSchema.partial().omit({ password: true });
```

**Testing**:
- Unit: `loginSchema` accepts valid email+password, rejects missing fields
- Unit: `createTenantSchema` accepts valid slug, rejects slugs with spaces or uppercase
- Unit: `requireTenantContext()` throws when session is missing
- Unit: `requireRole()` throws when user role is not in allowed list
- Integration: POST `/api/auth/callback/credentials` with valid credentials returns JWT session
- Integration: POST `/api/auth/callback/credentials` with invalid password returns 401
- Integration: Protected API route returns 401 when no session cookie is present
- Integration: Protected API route returns tenant-scoped data when valid session is present

#### 1.4 — Tenant & User Management API

**What**: Implement REST API routes for tenant CRUD and user management within a tenant.

**Design**:

API routes:
```
POST   /api/admin/tenants          — Create tenant
GET    /api/admin/tenants/:id      — Get tenant details
PATCH  /api/admin/tenants/:id      — Update tenant settings
POST   /api/users                  — Create user (admin only)
GET    /api/users                  — List users in tenant
GET    /api/users/:id              — Get user details
PATCH  /api/users/:id              — Update user (admin or self)
DELETE /api/users/:id              — Deactivate user (admin only)
POST   /api/users/:id/teams        — Add user to team
GET    /api/teams                  — List teams in tenant
POST   /api/teams                  — Create team
```

Response types:
```typescript
interface TenantResponse {
  id: string;
  name: string;
  slug: string;
  plan: string;
  storageQuotaBytes: number | null;
  settings: Record<string, unknown>;
  createdAt: string;
}

interface UserResponse {
  id: string;
  email: string;
  displayName: string;
  avatarUrl: string | null;
  role: 'viewer' | 'editor' | 'admin' | 'owner';
  status: 'active' | 'suspended' | 'deprovisioned';
  lastLoginAt: string | null;
  createdAt: string;
}

interface PaginatedResponse<T> {
  data: T[];
  total: number;
  page: number;
  pageSize: number;
  hasMore: boolean;
}
```

**Testing**:
- Unit: Create tenant with valid data returns 201 with tenant object
- Unit: Create tenant with duplicate slug returns 409 Conflict
- Unit: Create user with valid data returns 201 with user object
- Unit: Create user with duplicate email in same tenant returns 409
- Unit: Non-admin user attempting to create user returns 403
- Integration: List users returns only users in the authenticated tenant (multi-tenant isolation)
- Integration: Update user role from viewer to editor persists correctly
- Integration: Deactivate user sets status to 'deprovisioned', does not delete row

---

## Phase 2: Asset Upload & Storage

### Purpose
Implement the core asset upload pipeline: resumable file upload via tus protocol, S3 storage, automatic metadata extraction (EXIF, IPTC, XMP), thumbnail generation, and asset CRUD API. After this phase, users can upload images, have metadata automatically extracted and stored, and browse their uploaded assets.

### Tasks

#### 2.1 — S3 Storage Layer

**What**: Implement an S3-compatible storage client that handles asset upload, download, presigned URL generation, and storage path management.

**Design**:

Storage client (`packages/core/src/storage/s3-client.ts`):
```typescript
import { S3Client, PutObjectCommand, GetObjectCommand, DeleteObjectCommand } from '@aws-sdk/client-s3';
import { getSignedUrl } from '@aws-sdk/s3-request-presigner';

export interface StorageConfig {
  endpoint: string;
  region: string;
  accessKey: string;
  secretKey: string;
  bucket: string;
}

export interface UploadResult {
  storagePath: string;
  etag: string;
  size: number;
}

export class AssetStorage {
  private client: S3Client;
  private bucket: string;

  constructor(config: StorageConfig) { /* ... */ }

  /** Generate a tenant-scoped storage path */
  generatePath(tenantId: string, assetId: string, filename: string): string {
    const date = new Date();
    const year = date.getFullYear();
    const month = String(date.getMonth() + 1).padStart(2, '0');
    return `tenants/${tenantId}/assets/${year}/${month}/${assetId}/${filename}`;
  }

  /** Upload a buffer to S3 */
  async upload(path: string, data: Buffer, contentType: string): Promise<UploadResult> { /* ... */ }

  /** Generate a presigned download URL (default 1 hour expiry) */
  async getPresignedUrl(path: string, expiresIn?: number): Promise<string> { /* ... */ }

  /** Generate a presigned upload URL for direct browser upload */
  async getPresignedUploadUrl(path: string, contentType: string, expiresIn?: number): Promise<string> { /* ... */ }

  /** Delete an object */
  async delete(path: string): Promise<void> { /* ... */ }

  /** Check if an object exists */
  async exists(path: string): Promise<boolean> { /* ... */ }
}
```

**Testing**:
- Unit: `generatePath()` produces correct path format with date components and tenant isolation
- Unit: `generatePath()` with different tenants produces different path prefixes
- Integration (MinIO): Upload a 1MB test image, verify it exists via `exists()`
- Integration (MinIO): Generate presigned download URL, fetch via HTTP, verify content matches
- Integration (MinIO): Delete object, verify `exists()` returns false
- Integration (MinIO): Generate presigned upload URL, PUT file via HTTP, verify object created

#### 2.2 — Metadata Extraction Pipeline

**What**: Implement automatic extraction of EXIF, IPTC, and XMP metadata from uploaded images using sharp and exifr, mapping extracted fields to the JSONB metadata columns.

**Design**:

Metadata extractor (`packages/core/src/metadata/extractor.ts`):
```typescript
import sharp from 'sharp';
import exifr from 'exifr';
import { createHash } from 'crypto';

export interface ExtractedMetadata {
  dimensions: { width: number; height: number } | null;
  exif: ExifMetadata;
  iptc: IptcMetadata;
  dublinCore: DublinCoreMetadata;
  xmpRaw: string | null;
  fileHash: string;
  mimeType: string;
  colorSpace: string | null;
}

export interface ExifMetadata {
  cameraMake?: string;
  cameraModel?: string;
  lensModel?: string;
  focalLengthMm?: number;
  aperture?: number;
  shutterSpeed?: string;
  iso?: number;
  gpsLatitude?: number;
  gpsLongitude?: number;
  dateTimeOriginal?: string;
  orientation?: number;
  colourSpace?: string;
}

export interface IptcMetadata {
  title?: string;
  description?: string;
  headline?: string;
  creator?: string[];
  keywords?: string[];
  copyrightNotice?: string;
  rightsUsageTerms?: string;
  creditLine?: string;
  source?: string;
  personInImage?: string[];
  modelReleaseStatus?: string;
  propertyReleaseStatus?: string;
}

export interface DublinCoreMetadata {
  dcTitle?: string;
  dcCreator?: string[];
  dcSubject?: string[];
  dcDescription?: string;
  dcPublisher?: string;
  dcType?: string;
  dcFormat?: string;
  dcLanguage?: string;
  dcRights?: string;
}

export async function extractMetadata(buffer: Buffer): Promise<ExtractedMetadata> {
  const hash = createHash('sha256').update(buffer).digest('hex');
  const image = sharp(buffer);
  const sharpMeta = await image.metadata();

  // Extract EXIF via exifr (supports EXIF, IPTC, XMP in one pass)
  const allMeta = await exifr.parse(buffer, {
    tiff: true, exif: true, iptc: true, xmp: true,
    gps: true, icc: false,
  });

  const xmpRaw = await exifr.parse(buffer, { xmp: true, mergeOutput: false });

  return {
    dimensions: sharpMeta.width && sharpMeta.height
      ? { width: sharpMeta.width, height: sharpMeta.height }
      : null,
    exif: mapExif(allMeta),
    iptc: mapIptc(allMeta),
    dublinCore: mapDublinCore(allMeta),
    xmpRaw: xmpRaw ? JSON.stringify(xmpRaw) : null,
    fileHash: hash,
    mimeType: `image/${sharpMeta.format}`,
    colorSpace: sharpMeta.space ?? null,
  };
}
```

Thumbnail generator (`packages/core/src/storage/thumbnails.ts`):
```typescript
import sharp from 'sharp';

export interface ThumbnailConfig {
  sizes: { name: string; width: number; height: number; fit: 'cover' | 'inside' }[];
  format: 'webp' | 'jpeg';
  quality: number;
}

export const DEFAULT_THUMBNAIL_CONFIG: ThumbnailConfig = {
  sizes: [
    { name: 'thumb', width: 200, height: 200, fit: 'cover' },
    { name: 'preview', width: 800, height: 800, fit: 'inside' },
    { name: 'large', width: 1920, height: 1920, fit: 'inside' },
  ],
  format: 'webp',
  quality: 80,
};

export async function generateThumbnails(
  buffer: Buffer,
  config: ThumbnailConfig = DEFAULT_THUMBNAIL_CONFIG
): Promise<Map<string, Buffer>> {
  const thumbnails = new Map<string, Buffer>();
  for (const size of config.sizes) {
    const resized = await sharp(buffer)
      .resize(size.width, size.height, { fit: size.fit, withoutEnlargement: true })
      .toFormat(config.format, { quality: config.quality })
      .toBuffer();
    thumbnails.set(size.name, resized);
  }
  return thumbnails;
}
```

**Testing**:
- Unit: `extractMetadata()` with a JPEG containing EXIF data returns camera make, model, GPS coordinates
- Unit: `extractMetadata()` with a JPEG containing IPTC keywords returns `iptc.keywords` array
- Unit: `extractMetadata()` with a PNG (no EXIF) returns empty EXIF but valid dimensions
- Unit: `extractMetadata()` computes correct SHA-256 hash
- Unit: `mapIptc()` correctly maps IPTC Photo Metadata 2025.1 field names to `IptcMetadata` interface
- Unit: `generateThumbnails()` produces three thumbnails at correct max dimensions
- Unit: `generateThumbnails()` with a small image (100x100) does not upscale (withoutEnlargement)
- Unit: `generateThumbnails()` output format is WebP
- Fixture: Use committed test images with known EXIF/IPTC values (fixtures/images/); verify extracted values match

#### 2.3 — Asset Upload API & tus Integration

**What**: Implement the asset upload endpoint supporting both direct upload (multipart) and resumable upload (tus protocol), integrated with the metadata extraction pipeline.

**Design**:

Asset upload flow:
1. Client initiates upload (POST `/api/upload` for direct, or tus protocol to `/api/upload/tus`)
2. File is written to S3
3. Metadata extraction runs (EXIF, IPTC, XMP)
4. Thumbnails generated and uploaded to S3
5. Asset record created in database with extracted metadata
6. AI tagging job enqueued (processed in Phase 4)

Direct upload handler (`packages/web/src/app/api/upload/route.ts`):
```typescript
import { z } from 'zod';

const uploadMetadataSchema = z.object({
  folderId: z.string().uuid().optional(),
  customMetadata: z.record(z.unknown()).optional(),
});

// POST /api/upload
// Content-Type: multipart/form-data
// Body: file (binary) + metadata (JSON)
// Response: { asset: AssetResponse }
```

Asset creation service (`packages/core/src/asset-service.ts`):
```typescript
export interface CreateAssetInput {
  tenantId: string;
  userId: string;
  file: Buffer;
  filename: string;
  mimeType: string;
  folderId?: string;
  customMetadata?: Record<string, unknown>;
}

export interface AssetResponse {
  id: string;
  filename: string;
  originalFilename: string;
  mimeType: string;
  fileSizeBytes: number;
  assetType: AssetType;
  status: AssetStatus;
  widthPx: number | null;
  heightPx: number | null;
  metadataIptc: IptcMetadata;
  metadataExif: ExifMetadata;
  thumbnails: { thumb: string; preview: string; large: string };
  createdAt: string;
  createdBy: string;
}

export function detectAssetType(mimeType: string): AssetType {
  if (mimeType.startsWith('image/')) return 'image';
  if (mimeType.startsWith('video/')) return 'video';
  if (mimeType.startsWith('audio/')) return 'audio';
  if (mimeType === 'application/pdf' || mimeType.includes('document')) return 'document';
  if (mimeType.includes('font')) return 'font';
  if (mimeType.includes('zip') || mimeType.includes('tar') || mimeType.includes('gzip')) return 'archive';
  return 'other';
}
```

**Testing**:
- Integration: POST multipart upload with a JPEG returns 201 with asset object including extracted EXIF metadata
- Integration: Uploaded file exists in S3 at the correct tenant-scoped path
- Integration: Three thumbnails (thumb, preview, large) exist in S3 after upload
- Integration: Asset record in database has correct metadata_iptc, metadata_exif JSONB populated
- Integration: Upload to a non-existent folder returns 404
- Integration: Upload with file exceeding tenant storage quota returns 413
- Unit: `detectAssetType('image/jpeg')` returns `'image'`
- Unit: `detectAssetType('application/pdf')` returns `'document'`
- Unit: `detectAssetType('application/octet-stream')` returns `'other'`
- Integration: Duplicate file (same SHA-256 hash) upload returns 409 with link to existing asset

#### 2.4 — Asset CRUD API

**What**: Implement REST API routes for asset listing, detail view, metadata update, version upload, status transitions, and deletion.

**Design**:

API routes:
```
GET    /api/assets                     — List assets (paginated, filtered)
GET    /api/assets/:id                 — Get asset detail with metadata
PATCH  /api/assets/:id                 — Update metadata (IPTC, custom)
PATCH  /api/assets/:id/status          — Change asset status
POST   /api/assets/:id/versions        — Upload new version
GET    /api/assets/:id/versions        — List versions
POST   /api/assets/:id/restore/:versionId — Restore a previous version
DELETE /api/assets/:id                 — Soft delete (status → deleted)
```

Query parameters for listing:
```typescript
const assetListQuerySchema = z.object({
  page: z.coerce.number().int().min(1).default(1),
  pageSize: z.coerce.number().int().min(1).max(100).default(50),
  folderId: z.string().uuid().optional(),
  assetType: z.enum(['image', 'video', 'audio', 'document', 'font', 'archive', 'other']).optional(),
  status: z.enum(['draft', 'pending_review', 'approved', 'archived']).optional(),
  q: z.string().max(500).optional(),  // full-text search query
  sortBy: z.enum(['created_at', 'filename', 'file_size_bytes', 'updated_at']).default('created_at'),
  sortOrder: z.enum(['asc', 'desc']).default('desc'),
});
```

Metadata update schema:
```typescript
const updateMetadataSchema = z.object({
  metadataIptc: z.object({
    title: z.string().optional(),
    description: z.string().optional(),
    headline: z.string().max(255).optional(),
    creator: z.array(z.string()).optional(),
    keywords: z.array(z.string()).optional(),
    copyrightNotice: z.string().optional(),
    rightsUsageTerms: z.string().optional(),
  }).optional(),
  metadataCustom: z.record(z.unknown()).optional(),
});
```

**Testing**:
- Unit: Asset list with default params returns paginated response with correct structure
- Unit: Asset list filtered by `assetType=image` returns only images
- Unit: Asset list filtered by `status=approved` excludes drafts and archived
- Unit: Full-text search `q=summer campaign` returns assets with matching IPTC title/description
- Integration: Update IPTC keywords via PATCH persists to database JSONB
- Integration: Status transition draft → pending_review → approved works correctly
- Integration: Status transition approved → draft returns 400 (invalid transition)
- Integration: Upload new version increments version_number, snapshots current metadata
- Integration: Restore previous version creates a new version with the old file
- Integration: Soft delete sets status to 'deleted', asset no longer appears in default listing
- Integration: Asset listing is tenant-scoped (tenant A cannot see tenant B's assets)

---

## Phase 3: Folder Management & Asset Browser UI

### Purpose
Implement the folder hierarchy system and the primary asset browser UI. After this phase, users can organise assets in a folder tree, browse assets with a card-based visual grid, filter and sort assets, and view asset detail with metadata. This is the first user-facing experience.

### Tasks

#### 3.1 — Folder CRUD API

**What**: Implement REST API for folder management with materialised path hierarchy and folder-level permissions.

**Design**:

API routes:
```
GET    /api/folders                    — List root folders (tree or flat)
GET    /api/folders/:id                — Get folder with children
POST   /api/folders                    — Create folder
PATCH  /api/folders/:id                — Rename or move folder
DELETE /api/folders/:id                — Delete folder (must be empty or recursive)
GET    /api/folders/:id/assets         — List assets in folder
GET    /api/folders/:id/breadcrumb     — Get ancestor path
```

Folder path management:
```typescript
export function buildFolderPath(parentPath: string | null, name: string): string {
  const slug = name.toLowerCase().replace(/[^a-z0-9-]/g, '-');
  return parentPath ? `${parentPath}/${slug}` : `/${slug}`;
}

export function getBreadcrumb(path: string): string[] {
  return path.split('/').filter(Boolean);
}

export async function moveFolderSubtree(
  db: Database,
  folderId: string,
  oldPath: string,
  newPath: string
): Promise<void> {
  // Update all descendant folder paths using LIKE prefix match
  // UPDATE folders SET path = REPLACE(path, oldPath, newPath)
  // WHERE path LIKE oldPath || '/%' AND tenant_id = ...
  // Also update the folder's own path
}
```

Create folder schema:
```typescript
const createFolderSchema = z.object({
  name: z.string().min(1).max(255),
  parentId: z.string().uuid().optional(),
  settings: z.object({
    defaultLicenceId: z.string().uuid().optional(),
    autoTag: z.boolean().optional(),
    workflowTemplateId: z.string().uuid().optional(),
    inheritPermissions: z.boolean().default(true),
  }).optional(),
});
```

**Testing**:
- Unit: `buildFolderPath(null, 'Marketing')` returns `'/marketing'`
- Unit: `buildFolderPath('/marketing', 'Summer 2026')` returns `'/marketing/summer-2026'`
- Unit: `getBreadcrumb('/marketing/2026/summer')` returns `['marketing', '2026', 'summer']`
- Integration: Create nested folder structure, verify paths are correct
- Integration: Move folder updates all descendant paths atomically
- Integration: Delete non-empty folder with `recursive=false` returns 400
- Integration: Delete non-empty folder with `recursive=true` removes folder and all descendants
- Integration: Folder listing is tenant-scoped
- Integration: Breadcrumb returns correct ancestor chain

#### 3.2 — Asset Browser UI

**What**: Build the primary asset browser interface with card grid, infinite scroll, folder tree sidebar, filter bar, and sort controls.

**Design**:

Component tree:
```
AssetBrowserPage
├── FolderTreeSidebar          # Collapsible folder tree navigation
│   ├── FolderTreeNode         # Recursive folder node with expand/collapse
│   └── NewFolderButton
├── AssetBrowserToolbar        # Filter bar + sort + view toggle
│   ├── SearchBar              # Full-text search input
│   ├── FilterDropdown         # Asset type, status, date range
│   ├── SortDropdown           # Sort by name, date, size
│   └── ViewToggle             # Grid / list view switch
├── AssetGrid                  # Card-based asset grid with infinite scroll
│   ├── AssetCard              # Individual asset card (thumbnail, name, type icon)
│   └── InfiniteScrollTrigger  # Intersection observer for pagination
└── AssetDetailPanel           # Slide-out panel with metadata, versions, actions
    ├── MetadataEditor         # Inline IPTC/custom metadata editing
    ├── VersionHistory         # Version list with restore action
    └── AssetActions           # Download, share, delete, move
```

AssetCard component props:
```typescript
interface AssetCardProps {
  asset: {
    id: string;
    filename: string;
    assetType: string;
    mimeType: string;
    thumbnailUrl: string;
    status: string;
    widthPx: number | null;
    heightPx: number | null;
    fileSizeBytes: number;
    createdAt: string;
  };
  isSelected: boolean;
  onSelect: (id: string) => void;
  onClick: (id: string) => void;
}
```

Infinite scroll hook:
```typescript
function useInfiniteAssets(params: AssetListParams) {
  // Uses React Query's useInfiniteQuery
  // Fetches next page when IntersectionObserver triggers
  // Returns { assets, fetchNextPage, hasNextPage, isFetching }
}
```

**Testing**:
- E2E (Playwright): Navigate to dashboard, verify empty state message when no assets exist
- E2E (Playwright): Upload an image, verify it appears in the asset grid
- E2E (Playwright): Click folder in sidebar, verify asset grid updates to show folder contents
- E2E (Playwright): Type search query, verify results filter in real-time
- E2E (Playwright): Change sort to "Filename A-Z", verify order changes
- E2E (Playwright): Scroll to bottom of grid, verify next page loads (infinite scroll)
- E2E (Playwright): Click asset card, verify detail panel opens with metadata
- E2E (Playwright): Toggle grid/list view, verify layout changes
- Unit: AssetCard renders thumbnail, filename, and file size correctly
- Unit: FolderTreeNode renders expand/collapse icon for folders with children

#### 3.3 — Upload Dialog UI

**What**: Build the upload interface with drag-and-drop, multi-file upload, progress tracking, and destination folder selection.

**Design**:

```typescript
interface UploadDialogProps {
  defaultFolderId?: string;
  onUploadComplete: (assets: AssetResponse[]) => void;
  onClose: () => void;
}

interface UploadFileState {
  file: File;
  progress: number;      // 0-100
  status: 'pending' | 'uploading' | 'processing' | 'complete' | 'error';
  error?: string;
  assetId?: string;       // set on completion
}
```

Upload flow:
1. User drops files or clicks to select
2. Files queued with `pending` status
3. Upload starts (max 3 concurrent uploads)
4. Progress bar updates via tus or XHR progress events
5. On completion, status transitions to `processing` (metadata extraction)
6. On final completion, status transitions to `complete` with asset preview

**Testing**:
- E2E (Playwright): Drag-and-drop a file onto the upload zone, verify upload starts
- E2E (Playwright): Upload 5 files simultaneously, verify progress bars appear for each
- E2E (Playwright): Upload completes, verify success state with thumbnail preview
- E2E (Playwright): Upload invalid file type (if restricted), verify error message
- E2E (Playwright): Cancel upload mid-progress, verify upload stops
- Unit: File queue processes max 3 concurrent uploads
- Unit: UploadFileState transitions correctly through status lifecycle

---

## Phase 4: AI Auto-Tagging & Search

### Purpose
Implement AI-powered auto-tagging on upload using pluggable vision API providers, visual similarity search via CLIP embeddings, and enhanced full-text search. After this phase, every uploaded asset automatically receives AI-generated tags, descriptions, and embeddings, and users can search assets by natural language or visual similarity.

### Tasks

#### 4.1 — AI Vision Provider Interface

**What**: Implement a pluggable AI vision provider interface with Google Cloud Vision as the primary implementation and a mock provider for testing.

**Design**:

Provider interface (`packages/core/src/ai/providers/types.ts`):
```typescript
export interface VisionTag {
  label: string;
  confidence: number;
  category?: string;       // 'object', 'scene', 'colour', 'text', 'face', 'landmark'
}

export interface VisionAnalysis {
  tags: VisionTag[];
  description: string;     // AI-generated description / alt text
  dominantColors: string[];
  safeSearch: {
    adult: 'VERY_UNLIKELY' | 'UNLIKELY' | 'POSSIBLE' | 'LIKELY' | 'VERY_LIKELY';
    violence: string;
    racy: string;
  };
  textContent?: string;    // OCR text detected in image
  faces: { count: number; boundingBoxes: number[][] }[];
}

export interface VisionProvider {
  name: string;
  analyze(imageBuffer: Buffer, mimeType: string): Promise<VisionAnalysis>;
}
```

Google Vision implementation (`packages/core/src/ai/providers/google-vision.ts`):
```typescript
import vision from '@google-cloud/vision';

export class GoogleVisionProvider implements VisionProvider {
  name = 'google_vision';
  private client: vision.ImageAnnotatorClient;

  constructor(apiKey: string) {
    this.client = new vision.ImageAnnotatorClient({ apiKey });
  }

  async analyze(imageBuffer: Buffer, mimeType: string): Promise<VisionAnalysis> {
    const [result] = await this.client.annotateImage({
      image: { content: imageBuffer.toString('base64') },
      features: [
        { type: 'LABEL_DETECTION', maxResults: 20 },
        { type: 'OBJECT_LOCALIZATION', maxResults: 10 },
        { type: 'FACE_DETECTION', maxResults: 10 },
        { type: 'TEXT_DETECTION' },
        { type: 'IMAGE_PROPERTIES' },
        { type: 'SAFE_SEARCH_DETECTION' },
      ],
    });
    return mapGoogleVisionResponse(result);
  }
}
```

Mock provider for testing (`packages/core/src/ai/providers/mock-vision.ts`):
```typescript
export class MockVisionProvider implements VisionProvider {
  name = 'mock';
  async analyze(imageBuffer: Buffer): Promise<VisionAnalysis> {
    return {
      tags: [
        { label: 'outdoor', confidence: 0.95, category: 'scene' },
        { label: 'person', confidence: 0.87, category: 'object' },
      ],
      description: 'A person standing outdoors in natural lighting',
      dominantColors: ['#4A90D9', '#2E7D32', '#FFFFFF'],
      safeSearch: { adult: 'VERY_UNLIKELY', violence: 'VERY_UNLIKELY', racy: 'VERY_UNLIKELY' },
      faces: [],
    };
  }
}
```

**Testing**:
- Unit: MockVisionProvider returns valid VisionAnalysis structure
- Unit: GoogleVisionProvider maps API response to VisionAnalysis correctly (mocked API)
- Unit: Tags include confidence scores between 0 and 1
- Unit: Provider factory creates correct provider based on config string
- Integration (mocked): AI tagging job processes image and writes ai_tags JSONB to asset record
- Integration (mocked): AI-generated description is stored in asset.ai_description

#### 4.2 — AI Tagging Background Worker

**What**: Implement BullMQ background worker that processes AI tagging jobs enqueued during asset upload.

**Design**:

Job types (`packages/worker/src/processors/types.ts`):
```typescript
export interface AiTaggingJob {
  type: 'ai_tagging';
  assetId: string;
  tenantId: string;
  storagePath: string;
  mimeType: string;
  provider: string;  // 'google_vision' | 'mock'
}

export interface ThumbnailJob {
  type: 'thumbnail_generation';
  assetId: string;
  tenantId: string;
  storagePath: string;
}

export interface EmbeddingJob {
  type: 'embedding_generation';
  assetId: string;
  tenantId: string;
  storagePath: string;
}
```

Worker processor (`packages/worker/src/processors/ai-tagging.ts`):
```typescript
export async function processAiTagging(job: Job<AiTaggingJob>): Promise<void> {
  const { assetId, storagePath, mimeType, provider: providerName } = job.data;

  // 1. Download image from S3
  const buffer = await storage.download(storagePath);

  // 2. Run AI analysis
  const provider = getVisionProvider(providerName);
  const analysis = await provider.analyze(buffer, mimeType);

  // 3. Map tags to JSONB format
  const aiTags = analysis.tags.map(t => ({
    label: t.label,
    confidence: t.confidence,
    category: t.category,
    source: providerName,
  }));

  // 4. Update asset record
  await db.update(assets)
    .set({
      aiTags: aiTags,
      aiDescription: analysis.description,
      updatedAt: new Date(),
    })
    .where(eq(assets.id, assetId));

  // 5. Log activity
  await logActivity(job.data.tenantId, null, 'ai_tagged', 'asset', assetId, {
    provider: providerName,
    tagCount: aiTags.length,
  });
}
```

Queue setup:
```typescript
const aiTaggingQueue = new Queue('ai-tagging', {
  connection: redisConnection,
  defaultJobOptions: {
    attempts: 3,
    backoff: { type: 'exponential', delay: 5000 },
    removeOnComplete: { age: 86400 },
    removeOnFail: { age: 604800 },
  },
});
```

**Testing**:
- Integration (mocked provider): Enqueue AI tagging job, verify worker processes it
- Integration (mocked provider): After processing, asset.ai_tags contains expected tags with confidence scores
- Integration (mocked provider): After processing, asset.ai_description is populated
- Integration: Failed job retries 3 times with exponential backoff
- Integration: Activity log records ai_tagged event with provider and tag count
- Unit: Worker gracefully handles missing asset (job for deleted asset)
- Unit: Worker handles provider timeout (30s timeout per API call)

#### 4.3 — CLIP Embedding Generation

**What**: Implement visual embedding generation using CLIP model for similarity search, stored in pgvector.

**Design**:

Embedding generator (`packages/core/src/ai/embeddings.ts`):
```typescript
export interface EmbeddingGenerator {
  modelName: string;
  dimensions: number;
  generate(imageBuffer: Buffer): Promise<number[]>;
}

// Option A: API-based (OpenAI CLIP endpoint)
export class OpenAIEmbeddingGenerator implements EmbeddingGenerator {
  modelName = 'clip-vit-large-patch14';
  dimensions = 768;

  async generate(imageBuffer: Buffer): Promise<number[]> {
    // POST to OpenAI embeddings API with image
    // Returns 768-dimensional vector
  }
}

// Option B: Self-hosted (transformers.js — no API dependency)
export class LocalCLIPGenerator implements EmbeddingGenerator {
  modelName = 'clip-vit-base-patch32';
  dimensions = 512;

  async generate(imageBuffer: Buffer): Promise<number[]> {
    // Uses @xenova/transformers for local CLIP inference
    // No external API calls
  }
}
```

pgvector storage:
```sql
-- Insert embedding
INSERT INTO asset_visual_embeddings (asset_id, model_name, embedding)
VALUES ($1, $2, $3::vector);

-- Similarity search (top 20 most similar)
SELECT asset_id,
       1 - (embedding <=> $1::vector) AS similarity
FROM asset_visual_embeddings
WHERE asset_id != $2
ORDER BY embedding <=> $1::vector
LIMIT 20;
```

**Testing**:
- Unit: Embedding generator returns array of correct dimensions (768 for CLIP-large)
- Unit: Embedding values are normalized (L2 norm approximately 1.0)
- Integration: Embedding stored in pgvector; similarity query returns results sorted by cosine distance
- Integration: Similar images (same subject, different crop) have similarity > 0.8
- Integration: Dissimilar images have similarity < 0.5
- Unit: Self-hosted generator produces embeddings without network calls

#### 4.4 — Enhanced Search API

**What**: Implement combined full-text search and vector similarity search, returning ranked results.

**Design**:

Search API (`packages/web/src/app/api/search/route.ts`):
```typescript
const searchQuerySchema = z.object({
  q: z.string().min(1).max(500),
  mode: z.enum(['text', 'visual', 'hybrid']).default('text'),
  assetType: z.enum(['image', 'video', 'audio', 'document', 'font', 'archive', 'other']).optional(),
  status: z.enum(['draft', 'pending_review', 'approved', 'archived']).optional(),
  folderId: z.string().uuid().optional(),
  similarTo: z.string().uuid().optional(),  // for visual similarity mode
  page: z.coerce.number().int().min(1).default(1),
  pageSize: z.coerce.number().int().min(1).max(100).default(50),
});

interface SearchResult {
  asset: AssetResponse;
  score: number;
  matchType: 'text' | 'visual' | 'hybrid';
  highlights?: { field: string; snippet: string }[];
}
```

Full-text search query builder:
```typescript
export function buildTextSearchQuery(q: string, tenantId: string, filters: SearchFilters) {
  return sql`
    SELECT a.*,
           ts_rank(
             to_tsvector('english',
               COALESCE(a.metadata_iptc->>'title', '') || ' ' ||
               COALESCE(a.metadata_iptc->>'description', '') || ' ' ||
               COALESCE(a.metadata_iptc->>'headline', '') || ' ' ||
               COALESCE(a.filename, '')
             ),
             plainto_tsquery('english', ${q})
           ) AS rank
    FROM assets a
    WHERE a.tenant_id = ${tenantId}
      AND a.status != 'deleted'
      AND to_tsvector('english', ...) @@ plainto_tsquery('english', ${q})
    ORDER BY rank DESC
    LIMIT ${filters.pageSize}
    OFFSET ${(filters.page - 1) * filters.pageSize}
  `;
}
```

**Testing**:
- Integration: Text search for "summer campaign" returns assets with matching IPTC title
- Integration: Text search ranks exact title match higher than description match
- Integration: Visual similarity search with `similarTo` asset ID returns similar images
- Integration: Hybrid mode combines text and visual scores
- Integration: Search results respect tenant isolation
- Integration: Search with `assetType=image` filter excludes documents
- Unit: Search query builder produces valid SQL for all filter combinations
- Unit: Empty search query returns 400 validation error

---

## Phase 5: Collections & Share Links

### Purpose
Implement asset collections (manual and smart/saved-search) and external share links with brand portal. After this phase, users can group assets into collections, create filtered smart collections, and generate password-protected share links for external stakeholders.

### Tasks

#### 5.1 — Collection CRUD API

**What**: Implement REST API for creating, managing, and querying collections (both manual and smart).

**Design**:

API routes:
```
GET    /api/collections                — List collections
POST   /api/collections                — Create collection
GET    /api/collections/:id            — Get collection with assets
PATCH  /api/collections/:id            — Update collection
DELETE /api/collections/:id            — Delete collection
POST   /api/collections/:id/assets     — Add assets to collection
DELETE /api/collections/:id/assets/:assetId — Remove asset from collection
```

Smart collection query schema:
```typescript
const smartQuerySchema = z.object({
  status: z.enum(['draft', 'pending_review', 'approved', 'archived']).optional(),
  assetType: z.array(z.string()).optional(),
  metadataIptc: z.object({
    keywords: z.object({
      containsAny: z.array(z.string()).optional(),
      containsAll: z.array(z.string()).optional(),
    }).optional(),
  }).optional(),
  metadataCustom: z.record(z.unknown()).optional(),
  createdAfter: z.string().datetime().optional(),
  createdBefore: z.string().datetime().optional(),
});

const createCollectionSchema = z.object({
  name: z.string().min(1).max(255),
  description: z.string().optional(),
  isSmart: z.boolean().default(false),
  smartQuery: smartQuerySchema.optional(),
  visibility: z.enum(['private', 'team', 'public']).default('private'),
});
```

Smart collection resolver:
```typescript
export async function resolveSmartCollection(
  tenantId: string,
  smartQuery: SmartQuery,
  page: number,
  pageSize: number,
): Promise<PaginatedResponse<AssetResponse>> {
  // Converts smartQuery JSON to SQL WHERE clauses
  // JSONB containment: metadata_iptc->'keywords' ?| ARRAY['summer', 'campaign']
  // Date range: created_at >= '2026-01-01'
  // Returns paginated asset list matching criteria
}
```

**Testing**:
- Integration: Create manual collection, add 3 assets, verify GET returns all 3
- Integration: Remove asset from collection, verify count decrements
- Integration: Create smart collection with keyword filter, verify matching assets returned
- Integration: Smart collection dynamically updates when new matching asset is uploaded
- Integration: Collection with visibility='private' not visible to other users
- Integration: Collection with visibility='team' visible to team members
- Unit: Smart query schema validates correct filter structures
- Unit: Smart query resolver builds correct SQL for keyword containment queries

#### 5.2 — Share Links & Brand Portal

**What**: Implement external share link generation with password protection, expiry, download presets, and a public-facing brand portal page.

**Design**:

Share link creation:
```typescript
const createShareLinkSchema = z.object({
  targetType: z.enum(['asset', 'collection', 'folder']),
  targetId: z.string().uuid(),
  name: z.string().max(255).optional(),
  settings: z.object({
    password: z.string().min(4).optional(),
    expiresAt: z.string().datetime().optional(),
    maxDownloads: z.number().int().positive().optional(),
    requiresEmail: z.boolean().default(false),
    downloadPreset: z.object({
      format: z.enum(['original', 'jpeg', 'png', 'webp']).default('original'),
      maxWidth: z.number().int().positive().optional(),
      quality: z.number().int().min(1).max(100).default(85),
      watermark: z.boolean().default(false),
    }).optional(),
  }).optional(),
});
```

Brand portal page (`packages/web/src/app/(portal)/[token]/page.tsx`):
```typescript
// Server component that:
// 1. Validates share link token
// 2. Checks expiry and download limit
// 3. If password-protected, shows password form
// 4. Renders asset grid/detail based on target type
// 5. Download button applies download preset transformations

interface PortalPageProps {
  params: { token: string };
}
```

Share link API routes:
```
POST   /api/share                      — Create share link
GET    /api/share                      — List share links (creator's view)
DELETE /api/share/:id                  — Revoke share link
GET    /api/share/:token/verify        — Verify share link (public)
POST   /api/share/:token/access        — Access with password (public)
GET    /api/share/:token/assets        — List assets in share (public)
GET    /api/share/:token/download/:id  — Download asset from share (public)
```

**Testing**:
- Integration: Create share link, access via token returns assets
- Integration: Expired share link returns 410 Gone
- Integration: Password-protected share link requires correct password
- Integration: Share link with maxDownloads=5 returns 403 after 5 downloads
- Integration: Download with preset applies format conversion and size limits
- E2E (Playwright): Brand portal page renders asset grid for collection share
- E2E (Playwright): Password form appears for protected share links
- E2E (Playwright): Download button triggers file download
- Unit: Token generation produces URL-safe random strings of 64 characters
- Integration: Revoking a share link makes it immediately inaccessible

---

## Phase 6: Rights & Licence Management

### Purpose
Implement licence tracking, rights expiry alerting, and compliance features. After this phase, users can attach licences to assets, track licence expiry dates, receive proactive alerts before licences expire, and audit the rights status of their library.

### Tasks

#### 6.1 — Licence CRUD & Asset Association

**What**: Implement REST API for creating licence records and associating them with assets, including territory restrictions and cost tracking.

**Design**:

API routes:
```
GET    /api/rights/licences            — List licences
POST   /api/rights/licences            — Create licence
GET    /api/rights/licences/:id        — Get licence detail
PATCH  /api/rights/licences/:id        — Update licence
POST   /api/rights/assets/:id/licence  — Attach licence to asset
DELETE /api/rights/assets/:id/licence/:licenceId — Remove licence from asset
GET    /api/rights/expiring            — List assets with licences expiring in N days
```

Licence schemas:
```typescript
const createLicenceSchema = z.object({
  name: z.string().min(1).max(255),
  licenceType: z.enum(['royalty_free', 'rights_managed', 'creative_commons', 'editorial', 'custom']),
  terms: z.object({
    ccVariant: z.string().optional(),           // 'CC-BY-4.0', etc.
    usageAllowed: z.array(z.string()).optional(), // ['web', 'print', 'social']
    territory: z.array(z.string().length(2)).optional(), // ISO 3166-1 alpha-2
    exclusivity: z.boolean().optional(),
    termsUrl: z.string().url().optional(),
    termsText: z.string().optional(),
  }),
});

const attachLicenceSchema = z.object({
  licenceId: z.string().uuid(),
  licenceStart: z.string().date(),
  licenceExpiry: z.string().date().optional(),
  costAmount: z.number().positive().optional(),
  costCurrency: z.string().length(3).optional(),  // ISO 4217
  sourceVendor: z.string().max(255).optional(),
  purchaseOrder: z.string().max(100).optional(),
  notes: z.string().optional(),
});
```

**Testing**:
- Integration: Create licence, attach to asset, verify asset detail includes licence info
- Integration: Attach multiple licences to one asset (different territories)
- Integration: Expiring licences query returns assets with licence_expiry within 30 days
- Integration: Expired licences query returns assets with licence_expiry in the past
- Unit: Territory codes validated against ISO 3166-1 alpha-2 (2 uppercase letters)
- Unit: Currency codes validated against ISO 4217 (3 uppercase letters)
- Unit: Creative Commons variant validates against known CC licence identifiers

#### 6.2 — Rights Expiry Alert System

**What**: Implement a scheduled background job that checks for licences expiring within configurable thresholds and sends notifications via webhook and in-app alerts.

**Design**:

Expiry checker (`packages/worker/src/processors/rights-expiry.ts`):
```typescript
export interface ExpiryAlert {
  assetId: string;
  assetFilename: string;
  licenceId: string;
  licenceName: string;
  licenceType: string;
  expiryDate: Date;
  daysRemaining: number;
  territory: string[];
  sourceVendor: string | null;
}

const ALERT_THRESHOLDS = [90, 60, 30, 14, 7, 1]; // days before expiry

export async function checkExpiringLicences(tenantId: string): Promise<ExpiryAlert[]> {
  const alerts: ExpiryAlert[] = [];
  for (const days of ALERT_THRESHOLDS) {
    const expiring = await db
      .select()
      .from(assetLicences)
      .innerJoin(assets, eq(assets.id, assetLicences.assetId))
      .innerJoin(licences, eq(licences.id, assetLicences.licenceId))
      .where(and(
        eq(assets.tenantId, tenantId),
        sql`${assetLicences.licenceExpiry} BETWEEN CURRENT_DATE AND CURRENT_DATE + INTERVAL '${days} days'`,
      ));
    // Map to ExpiryAlert and deduplicate
  }
  return alerts;
}
```

Scheduled job (runs daily via BullMQ repeatable job):
```typescript
const rightsExpiryQueue = new Queue('rights-expiry', { connection: redisConnection });
await rightsExpiryQueue.add('check-expiry', {}, {
  repeat: { pattern: '0 8 * * *' },  // daily at 8 AM
});
```

**Testing**:
- Integration: Licence expiring in 7 days triggers alert
- Integration: Already-expired licence triggers immediate alert
- Integration: Licence expiring in 180 days does not trigger alert
- Integration: Alert includes correct asset filename, licence name, and days remaining
- Integration: Webhook notification sent for expiring licences when webhook is configured
- Unit: Multiple thresholds produce one alert per asset-licence pair (deduplicated)
- Unit: Alert thresholds are configurable per tenant via settings JSONB

---

## Phase 7: CDN Delivery & Image Transformations

### Purpose
Implement CDN-backed asset delivery with URL-based image transformations (resize, format conversion, quality optimisation). After this phase, assets can be served via CDN with on-the-fly transformations for web-optimised delivery.

### Tasks

#### 7.1 — Delivery URL Generation

**What**: Implement a delivery API that generates signed CDN URLs with transformation parameters, supporting resize, format conversion, and quality settings.

**Design**:

Transformation URL format:
```
/api/delivery/{assetId}/{transformations}/{filename}

Examples:
/api/delivery/abc123/w_800,h_600,f_webp,q_80/hero-image.webp
/api/delivery/abc123/w_1200,f_auto,q_auto/banner.jpg
/api/delivery/abc123/original/document.pdf
```

Transformation parser (`packages/core/src/delivery/transforms.ts`):
```typescript
export interface TransformParams {
  width?: number;
  height?: number;
  fit?: 'cover' | 'contain' | 'inside' | 'outside' | 'fill';
  format?: 'jpeg' | 'png' | 'webp' | 'avif' | 'auto' | 'original';
  quality?: number | 'auto';
  blur?: number;
  sharpen?: boolean;
  watermark?: boolean;
}

export function parseTransformString(str: string): TransformParams {
  // 'w_800,h_600,f_webp,q_80' → { width: 800, height: 600, format: 'webp', quality: 80 }
  const params: TransformParams = {};
  for (const part of str.split(',')) {
    const [key, value] = part.split('_');
    switch (key) {
      case 'w': params.width = parseInt(value, 10); break;
      case 'h': params.height = parseInt(value, 10); break;
      case 'f': params.format = value as TransformParams['format']; break;
      case 'q': params.quality = value === 'auto' ? 'auto' : parseInt(value, 10); break;
      case 'fit': params.fit = value as TransformParams['fit']; break;
      case 'blur': params.blur = parseInt(value, 10); break;
      // ...
    }
  }
  return params;
}

export function applyTransform(buffer: Buffer, params: TransformParams): Promise<Buffer> {
  let pipeline = sharp(buffer);
  if (params.width || params.height) {
    pipeline = pipeline.resize(params.width, params.height, { fit: params.fit || 'inside' });
  }
  if (params.format && params.format !== 'original') {
    const fmt = params.format === 'auto' ? 'webp' : params.format;
    const quality = params.quality === 'auto' ? 80 : params.quality || 80;
    pipeline = pipeline.toFormat(fmt, { quality });
  }
  return pipeline.toBuffer();
}
```

Delivery API route with caching:
```typescript
// GET /api/delivery/[assetId]/[transforms]/[filename]
// Returns transformed image with cache headers
// Cache-Control: public, max-age=31536000, immutable
// ETag: based on assetId + transform string + version
// Varies: Accept (for f_auto format negotiation)
```

**Testing**:
- Unit: `parseTransformString('w_800,h_600,f_webp,q_80')` returns correct params
- Unit: `parseTransformString('original')` returns empty params (serve original)
- Unit: `parseTransformString('f_auto')` sets format to 'auto'
- Integration: Delivery URL returns transformed image at requested dimensions
- Integration: WebP format request returns image/webp content type
- Integration: AVIF format request returns image/avif content type
- Integration: Response includes Cache-Control header with max-age=31536000
- Integration: Response includes ETag; subsequent request with If-None-Match returns 304
- Integration: f_auto with Accept header containing image/avif returns AVIF
- Integration: f_auto with Accept header containing image/webp returns WebP
- Integration: Requesting delivery for non-existent asset returns 404
- Integration: Delivery respects asset status (deleted assets return 404)

#### 7.2 — Download Presets

**What**: Implement configurable download presets that apply transformations when users or share link recipients download assets.

**Design**:

Download preset configuration:
```typescript
const downloadPresetSchema = z.object({
  name: z.string().min(1).max(255),
  outputFormat: z.enum(['original', 'jpeg', 'png', 'webp']),
  maxWidthPx: z.number().int().positive().optional(),
  maxHeightPx: z.number().int().positive().optional(),
  quality: z.number().int().min(1).max(100).default(85),
  watermark: z.boolean().default(false),
});

// Preset examples:
// "Web Optimised" — webp, max 1920px, q80
// "Social Media"  — jpeg, 1200x1200, q85
// "Print Ready"   — original format, no resize
// "Thumbnail"     — webp, 400x400, q75
```

**Testing**:
- Integration: Download with "Web Optimised" preset returns WebP at max 1920px
- Integration: Download with "Print Ready" preset returns original file unchanged
- Integration: Download with watermark preset applies watermark overlay
- Unit: Preset validation rejects quality > 100
- Unit: Preset with no dimensions serves at original resolution

---

## Phase 8: Approval Workflow

### Purpose
Implement configurable approval workflows for asset review and publication. After this phase, assets can follow a multi-step approval process (upload -> review -> approve/reject -> publish) with role-based approvers.

### Tasks

#### 8.1 — Workflow Engine

**What**: Implement a configurable workflow engine that manages asset status transitions through approval steps.

**Design**:

Workflow template schema (stored in DB):
```typescript
interface WorkflowTemplate {
  id: string;
  tenantId: string;
  name: string;
  triggerOn: 'upload' | 'manual';
  steps: WorkflowStep[];
}

interface WorkflowStep {
  name: string;
  approverRole: string;     // 'editor', 'admin', 'rights_manager'
  requiredApprovals: number; // number of approvals needed to proceed
  autoApproveAfterDays?: number; // optional auto-approval timeout
}

interface WorkflowInstance {
  id: string;
  templateId: string;
  assetId: string;
  currentStep: number;
  status: 'in_progress' | 'approved' | 'rejected' | 'cancelled';
  decisions: WorkflowDecision[];
}

interface WorkflowDecision {
  stepIndex: number;
  decision: 'approve' | 'reject' | 'request_changes';
  comment?: string;
  decidedBy: string;
  decidedAt: string;
}
```

Workflow API routes:
```
GET    /api/workflows/templates        — List workflow templates
POST   /api/workflows/templates        — Create workflow template
GET    /api/workflows/pending          — List assets pending my approval
POST   /api/workflows/:instanceId/decide — Submit approval decision
GET    /api/assets/:id/workflow        — Get workflow status for asset
```

State machine:
```
draft ──[upload triggers workflow]──> pending_review
pending_review ──[all approvals met]──> approved
pending_review ──[any rejection]──> draft (with request_changes comments)
approved ──[admin action]──> archived
```

**Testing**:
- Integration: Upload asset with workflow template triggers workflow instance creation
- Integration: Approver submits approval; after required count met, asset transitions to approved
- Integration: Rejection returns asset to draft with comment
- Integration: Non-approver role cannot submit decisions (403)
- Integration: Workflow pending list returns only assets awaiting the current user's approval
- Unit: State machine rejects invalid transitions (e.g., draft -> approved without workflow)
- Unit: Auto-approve timeout correctly advances step after configured days

#### 8.2 — Workflow UI

**What**: Build the approval workflow UI with a review queue, approval/rejection actions, and comment thread.

**Design**:

Component tree:
```
WorkflowQueuePage
├── WorkflowQueueList          # List of assets pending approval
│   └── WorkflowQueueItem      # Asset preview + status badge + action buttons
├── WorkflowReviewPanel        # Detail view for reviewing an asset
│   ├── AssetPreview           # Large preview of the asset
│   ├── MetadataReadOnly       # IPTC metadata display
│   ├── WorkflowTimeline       # Visual timeline of workflow steps and decisions
│   ├── CommentThread          # Comments from previous reviewers
│   └── DecisionActions        # Approve / Reject / Request Changes buttons
└── WorkflowStepIndicator      # Progress indicator showing current step
```

**Testing**:
- E2E (Playwright): Navigate to workflow queue, see pending assets
- E2E (Playwright): Click approve on pending asset, verify status changes to approved
- E2E (Playwright): Click reject, enter comment, verify asset returns to draft
- E2E (Playwright): Workflow timeline shows all decisions with timestamps
- E2E (Playwright): Empty queue shows "no pending approvals" message

---

## Phase 9: Webhook Events & API Documentation

### Purpose
Implement outbound webhook events for external system integration and auto-generate OpenAPI 3.1 documentation for the REST API. After this phase, external systems can subscribe to DAM events, and the API is fully documented with interactive documentation.

### Tasks

#### 9.1 — Webhook Event System

**What**: Implement outbound webhook delivery for DAM events (asset created, approved, licence expiring, etc.) with HMAC signature verification and retry logic.

**Design**:

Event types:
```typescript
type WebhookEventType =
  | 'asset.created'
  | 'asset.updated'
  | 'asset.approved'
  | 'asset.archived'
  | 'asset.deleted'
  | 'asset.downloaded'
  | 'asset.shared'
  | 'asset.ai_tagged'
  | 'collection.created'
  | 'collection.updated'
  | 'licence.expiring'
  | 'licence.expired'
  | 'workflow.approved'
  | 'workflow.rejected';

interface WebhookPayload {
  event: WebhookEventType;
  timestamp: string;  // ISO 8601
  tenantId: string;
  data: Record<string, unknown>;
}
```

Webhook delivery with HMAC:
```typescript
export async function deliverWebhook(
  endpoint: WebhookEndpoint,
  event: WebhookEventType,
  data: Record<string, unknown>,
): Promise<void> {
  const payload: WebhookPayload = {
    event,
    timestamp: new Date().toISOString(),
    tenantId: endpoint.tenantId,
    data,
  };

  const body = JSON.stringify(payload);
  const signature = createHmac('sha256', endpoint.secret)
    .update(body)
    .digest('hex');

  const response = await fetch(endpoint.url, {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'X-DAM-Signature': `sha256=${signature}`,
      'X-DAM-Event': event,
    },
    body,
    signal: AbortSignal.timeout(10_000),
  });

  // Log delivery attempt
  await logWebhookDelivery(endpoint.id, event, payload, response.status);
}
```

**Testing**:
- Integration: Register webhook endpoint, upload asset, verify webhook received with correct event type
- Integration: Webhook includes valid HMAC signature
- Integration: Failed webhook delivery retries 3 times with exponential backoff
- Integration: Webhook delivery log records status code and response time
- Unit: HMAC signature computation is correct (verified against known test vector)
- Unit: Webhook payload matches documented schema
- Integration: Deactivated webhook endpoint does not receive events

#### 9.2 — OpenAPI Documentation

**What**: Auto-generate OpenAPI 3.1 specification from Zod schemas and API routes, served with Swagger UI.

**Design**:

OpenAPI generation via `zod-openapi`:
```typescript
import { createDocument } from 'zod-openapi';

const document = createDocument({
  openapi: '3.1.0',
  info: {
    title: 'Digital Asset Management API',
    version: '1.0.0',
    description: 'REST API for managing digital assets, metadata, collections, and rights.',
  },
  servers: [
    { url: '/api', description: 'API base path' },
  ],
  security: [
    { bearerAuth: [] },
  ],
  paths: {
    '/assets': {
      get: { /* generated from assetListQuerySchema + AssetResponse */ },
      post: { /* generated from upload schema */ },
    },
    // ... all routes
  },
});
```

**Testing**:
- Unit: Generated OpenAPI spec validates against OpenAPI 3.1 JSON Schema
- Unit: All API routes appear in the generated spec
- Integration: `/api/docs` endpoint serves Swagger UI with the generated spec
- Unit: Request/response schemas in OpenAPI match the Zod validators used by routes

---

## Phase 10: SAML/OIDC SSO & SCIM Provisioning

### Purpose
Implement enterprise identity integration with SAML 2.0 and OIDC single sign-on, and SCIM 2.0 user provisioning for directory sync. After this phase, enterprise organisations can connect their identity provider (Okta, Azure AD, Google Workspace) for SSO and automatic user provisioning.

### Tasks

#### 10.1 — SAML 2.0 & OIDC SSO

**What**: Implement SAML 2.0 and OIDC SSO authentication providers via NextAuth.js, with tenant-specific IdP configuration stored in tenant settings.

**Design**:

Tenant SSO configuration (stored in `tenants.settings`):
```typescript
interface SSOConfig {
  sso: {
    provider: 'saml' | 'oidc' | 'none';
    // SAML configuration
    saml?: {
      idpMetadataUrl: string;          // e.g., https://login.microsoftonline.com/.../metadata
      entityId: string;                 // SP entity ID
      assertionConsumerServiceUrl: string;
      signAuthnRequests: boolean;
    };
    // OIDC configuration
    oidc?: {
      issuer: string;                   // e.g., https://accounts.google.com
      clientId: string;
      clientSecret: string;             // encrypted at rest
      scopes: string[];
    };
    // Common
    defaultRole: 'viewer' | 'editor';   // role for auto-provisioned users
    allowedDomains: string[];           // restrict SSO to specific email domains
    autoProvision: boolean;             // create user on first login
  };
}
```

SSO API routes:
```
GET    /api/auth/sso/:tenantSlug/login     — Initiate SSO login
POST   /api/auth/sso/:tenantSlug/callback  — SSO callback (SAML ACS or OIDC redirect)
GET    /api/auth/sso/:tenantSlug/metadata  — SAML SP metadata (XML)
```

**Testing**:
- Integration (mocked IdP): SAML login flow redirects to IdP and returns with assertion
- Integration (mocked IdP): OIDC login flow redirects and exchanges code for tokens
- Integration: Auto-provisioned user created with correct tenant and default role
- Integration: SSO login with disallowed email domain returns 403
- Unit: SAML assertion parsing extracts email, name, and group attributes
- Unit: OIDC token validation verifies issuer, audience, and expiry

#### 10.2 — SCIM 2.0 User Provisioning

**What**: Implement SCIM 2.0 server endpoints for automated user provisioning and deprovisioning from identity providers.

**Design**:

SCIM API routes (per RFC 7643/7644):
```
GET    /api/scim/v2/Users               — List users (SCIM filter support)
POST   /api/scim/v2/Users               — Create user
GET    /api/scim/v2/Users/:id            — Get user
PUT    /api/scim/v2/Users/:id            — Replace user
PATCH  /api/scim/v2/Users/:id            — Update user (JSON Patch)
DELETE /api/scim/v2/Users/:id            — Deprovision user
GET    /api/scim/v2/Groups              — List groups (maps to teams)
POST   /api/scim/v2/Groups              — Create group
```

SCIM user schema mapping:
```typescript
interface ScimUser {
  schemas: ['urn:ietf:params:scim:schemas:core:2.0:User'];
  id: string;
  externalId: string;
  userName: string;
  name: { givenName: string; familyName: string; formatted: string };
  emails: { value: string; primary: boolean; type: string }[];
  active: boolean;
  groups: { value: string; display: string }[];
  meta: {
    resourceType: 'User';
    created: string;
    lastModified: string;
    location: string;
  };
}

// Maps to: users table + scim_attributes JSONB
```

**Testing**:
- Integration: POST SCIM user creates user in database with correct tenant and role
- Integration: DELETE SCIM user sets status to 'deprovisioned' (not hard delete)
- Integration: PATCH SCIM user updates display name and active status
- Integration: GET SCIM users with filter `userName eq "jsmith"` returns matching user
- Integration: SCIM bearer token authentication validates against tenant SCIM token
- Unit: SCIM user response matches RFC 7643 schema structure
- Unit: SCIM filter parser handles `eq`, `co`, `sw` operators

---

## Phase 11: Analytics & Activity Audit

### Purpose
Implement asset analytics (views, downloads, shares) and a comprehensive activity audit log. After this phase, users can see which assets are most viewed/downloaded, track engagement over time, and administrators can audit all actions in the system for compliance.

### Tasks

#### 11.1 — Activity Logging

**What**: Instrument all API routes and background workers to log actions to the activity_logs table with structured metadata.

**Design**:

Activity logger (`packages/core/src/audit/logger.ts`):
```typescript
export type ActivityAction =
  | 'asset.created' | 'asset.viewed' | 'asset.downloaded' | 'asset.updated'
  | 'asset.shared' | 'asset.deleted' | 'asset.approved' | 'asset.rejected'
  | 'asset.ai_tagged' | 'asset.version_uploaded'
  | 'collection.created' | 'collection.updated' | 'collection.deleted'
  | 'folder.created' | 'folder.moved' | 'folder.deleted'
  | 'licence.attached' | 'licence.expired'
  | 'user.created' | 'user.updated' | 'user.deprovisioned'
  | 'share_link.created' | 'share_link.accessed';

export async function logActivity(
  tenantId: string,
  actorId: string | null,
  action: ActivityAction,
  targetType: string,
  targetId: string,
  details?: Record<string, unknown>,
  ipAddress?: string,
): Promise<void> {
  await db.insert(activityLogs).values({
    tenantId, actorId, action, targetType, targetId,
    details: details ?? null,
    ipAddress: ipAddress ?? null,
  });
}
```

Audit log API:
```
GET /api/audit                          — List activity logs (paginated, filtered)
GET /api/audit/asset/:id               — Activity log for specific asset
GET /api/audit/user/:id                — Activity log for specific user
```

**Testing**:
- Integration: Upload asset generates 'asset.created' activity log entry
- Integration: Download asset generates 'asset.downloaded' entry with IP address
- Integration: Activity log query filtered by action type returns correct entries
- Integration: Activity log query filtered by date range returns correct entries
- Integration: Audit log is tenant-scoped (admin cannot see other tenant's logs)
- Unit: All defined ActivityAction types are used in at least one code path

#### 11.2 — Analytics Dashboard

**What**: Build analytics dashboard showing asset engagement metrics (views, downloads, shares) over time, top assets, and usage trends.

**Design**:

Analytics aggregation query:
```typescript
interface AnalyticsSummary {
  totalAssets: number;
  totalStorageBytes: number;
  totalViews: number;
  totalDownloads: number;
  topAssets: { assetId: string; filename: string; views: number; downloads: number }[];
  dailyActivity: { date: string; views: number; downloads: number; uploads: number }[];
}

// Aggregation from activity_logs:
// SELECT DATE(created_at) AS day,
//        COUNT(*) FILTER (WHERE action = 'asset.viewed') AS views,
//        COUNT(*) FILTER (WHERE action = 'asset.downloaded') AS downloads,
//        COUNT(*) FILTER (WHERE action = 'asset.created') AS uploads
// FROM activity_logs
// WHERE tenant_id = $1 AND created_at >= $2
// GROUP BY DATE(created_at)
// ORDER BY day DESC;
```

Analytics API:
```
GET /api/analytics/summary             — Overall analytics summary
GET /api/analytics/assets/:id          — Per-asset analytics
GET /api/analytics/daily?from=&to=     — Daily activity breakdown
GET /api/analytics/top-assets?period=  — Top assets by engagement
```

**Testing**:
- Integration: Analytics summary returns correct totals after seeding activity logs
- Integration: Daily breakdown aggregates correctly across date ranges
- Integration: Top assets sorted by download count
- Integration: Per-asset analytics returns views, downloads, and shares timeline
- E2E (Playwright): Analytics dashboard renders charts with correct data
- Unit: Date range validation rejects future dates and inverted ranges

---

## Phase 12: Custom Metadata Fields & Advanced AI

### Purpose
Implement tenant-configurable custom metadata fields (Cloudinary-style structured metadata) and advanced AI features: custom taxonomy training, natural-language search, and AI-generated alt text. This phase delivers the AI-native differentiators identified in the research.

### Tasks

#### 12.1 — Custom Metadata Field Configuration

**What**: Implement the dynamic metadata field definition system where tenants can define custom fields (text, select, date, boolean) that appear on assets and are searchable.

**Design**:

API routes:
```
GET    /api/metadata-fields             — List field definitions
POST   /api/metadata-fields             — Create field definition
PATCH  /api/metadata-fields/:id         — Update field definition
DELETE /api/metadata-fields/:id         — Delete field definition
```

Field definition UI:
```typescript
interface MetadataFieldFormProps {
  field?: MetadataFieldDefinition;  // null for create
  onSave: (field: MetadataFieldDefinition) => void;
}

// When rendering the asset metadata editor:
// 1. Fetch field definitions for tenant
// 2. For each definition, render appropriate form control
// 3. Validate values against field type and validation rules
// 4. Store validated values in asset.metadata_custom JSONB
```

Custom field validation:
```typescript
export function validateCustomMetadata(
  values: Record<string, unknown>,
  definitions: MetadataFieldDefinition[],
): z.ZodError | null {
  const schema = z.object(
    Object.fromEntries(
      definitions.map(def => {
        let fieldSchema: z.ZodTypeAny;
        switch (def.fieldType) {
          case 'text': fieldSchema = z.string(); break;
          case 'number': fieldSchema = z.number(); break;
          case 'date': fieldSchema = z.string().date(); break;
          case 'boolean': fieldSchema = z.boolean(); break;
          case 'single_select': fieldSchema = z.enum(def.options as [string, ...string[]]); break;
          case 'multi_select': fieldSchema = z.array(z.enum(def.options as [string, ...string[]])); break;
          default: fieldSchema = z.unknown();
        }
        if (def.validationRegex) fieldSchema = fieldSchema.pipe(z.string().regex(new RegExp(def.validationRegex)));
        if (!def.isRequired) fieldSchema = fieldSchema.optional();
        return [def.fieldKey, fieldSchema];
      })
    )
  );
  const result = schema.safeParse(values);
  return result.success ? null : result.error;
}
```

**Testing**:
- Integration: Create text field definition, upload asset with custom metadata, verify stored
- Integration: Create required field, upload asset without value, verify validation error
- Integration: Create single_select field with options, verify only listed options accepted
- Integration: Search by custom metadata field returns matching assets
- Integration: Delete field definition does not remove existing values from assets
- Unit: Dynamic Zod schema generation produces correct validators for all field types
- Unit: Validation regex is applied to text fields

#### 12.2 — Natural-Language Search with LLM

**What**: Implement natural-language search query understanding using Claude to convert natural queries ("summer campaign photos of people outdoors") into structured search filters.

**Design**:

NL search processor (`packages/core/src/search/nl-search.ts`):
```typescript
import Anthropic from '@anthropic-ai/sdk';

interface StructuredSearchQuery {
  textQuery: string;           // keywords for FTS
  filters: {
    assetType?: string[];
    keywords?: string[];        // IPTC keyword containment
    dateRange?: { from?: string; to?: string };
    hasLicence?: boolean;
    status?: string;
    customMetadata?: Record<string, unknown>;
  };
  intent: 'search' | 'count' | 'aggregate';
}

export async function parseNaturalLanguageQuery(
  query: string,
  tenantContext: { customFields: MetadataFieldDefinition[]; taxonomies: string[] },
): Promise<StructuredSearchQuery> {
  const anthropic = new Anthropic();
  const response = await anthropic.messages.create({
    model: 'claude-sonnet-4-6',
    max_tokens: 500,
    system: `You are a search query parser for a Digital Asset Management system.
Convert natural language queries into structured search filters.
Available custom metadata fields: ${JSON.stringify(tenantContext.customFields.map(f => f.fieldKey))}
Available taxonomies: ${JSON.stringify(tenantContext.taxonomies)}
Respond with a JSON object matching StructuredSearchQuery.`,
    messages: [{ role: 'user', content: query }],
    tools: [{
      name: 'structured_search',
      description: 'Convert a natural language query into structured search parameters',
      input_schema: { /* StructuredSearchQuery JSON Schema */ },
    }],
    tool_choice: { type: 'tool', name: 'structured_search' },
  });
  // Extract tool use result
}
```

**Testing**:
- Integration (mocked LLM): "summer campaign photos" produces textQuery with keywords filter
- Integration (mocked LLM): "images uploaded last week" produces date range filter
- Integration (mocked LLM): "approved videos" produces assetType and status filters
- Unit: LLM response parsing handles malformed JSON gracefully (fallback to text search)
- Unit: Structured query converts correctly to SQL WHERE clauses

#### 12.3 — AI Alt Text & Description Generation

**What**: Implement AI-generated alt text and descriptions for images using Claude's vision capabilities, supporting accessibility (WCAG 2.2) requirements.

**Design**:

Alt text generator (`packages/core/src/ai/alt-text.ts`):
```typescript
export async function generateAltText(
  imageBuffer: Buffer,
  mimeType: string,
  context?: { brand: string; campaign?: string },
): Promise<{ altText: string; description: string }> {
  const anthropic = new Anthropic();
  const base64 = imageBuffer.toString('base64');

  const response = await anthropic.messages.create({
    model: 'claude-sonnet-4-6',
    max_tokens: 500,
    messages: [{
      role: 'user',
      content: [
        {
          type: 'image',
          source: { type: 'base64', media_type: mimeType, data: base64 },
        },
        {
          type: 'text',
          text: `Generate two texts for this image:
1. "altText": A concise alt text (max 125 characters) suitable for screen readers (WCAG 2.2 compliance). Describe the essential content and function.
2. "description": A detailed description (2-3 sentences) for the asset library, mentioning subjects, setting, mood, and potential use cases.
${context?.brand ? `Brand context: ${context.brand}` : ''}
${context?.campaign ? `Campaign: ${context.campaign}` : ''}
Respond as JSON: {"altText": "...", "description": "..."}`,
        },
      ],
    }],
  });
  // Parse response
}
```

**Testing**:
- Integration (mocked LLM): Alt text for landscape photo includes scene description
- Integration (mocked LLM): Alt text is under 125 characters
- Integration (mocked LLM): Description includes mood and potential use case
- Unit: Alt text generation handles LLM timeout gracefully
- Unit: Brand context is included in prompt when provided
- Integration: Generated alt text stored in asset.ai_description field

---

## Phase Summary & Dependencies

```
Phase 1: Foundation & Infrastructure     ─── required by everything
    │
Phase 2: Asset Upload & Storage          ─── requires Phase 1
    │
    ├── Phase 3: Folders & Asset Browser UI  ─── requires Phase 2
    │       │
    │       └── Phase 8: Approval Workflow   ─── requires Phase 3
    │
    ├── Phase 4: AI Auto-Tagging & Search    ─── requires Phase 2
    │       │
    │       └── Phase 12: Custom Metadata & Advanced AI ─── requires Phase 4, Phase 5
    │
    ├── Phase 5: Collections & Share Links   ─── requires Phase 2
    │       │
    │       └── Phase 6: Rights & Licence Management ─── requires Phase 5
    │
    ├── Phase 7: CDN Delivery & Transforms   ─── requires Phase 2
    │
    ├── Phase 9: Webhooks & API Docs         ─── requires Phase 2
    │
    ├── Phase 10: SAML/OIDC SSO & SCIM      ─── requires Phase 1
    │
    └── Phase 11: Analytics & Audit          ─── requires Phase 2

Parallelism opportunities:
  - Phases 3, 4, 5, 7, 9, 11 can be developed concurrently after Phase 2
  - Phase 10 can be developed concurrently with Phase 2 (only depends on Phase 1)
  - Phase 6 can start as soon as Phase 5 is complete
  - Phase 8 can start as soon as Phase 3 is complete
  - Phase 12 requires both Phase 4 and Phase 5 but can parallel with Phases 8, 10, 11
```

---

## Definition of Done (per phase)

1. All tasks implemented with the specified design.
2. All unit tests pass (`pnpm test`).
3. All integration tests pass (requires running PostgreSQL, Redis, and MinIO via Docker Compose).
4. Biome linting and formatting passes (`pnpm lint`).
5. TypeScript compilation succeeds with zero errors (`pnpm build`).
6. Docker build succeeds (`docker build .`).
7. Feature works end-to-end (manual verification against test fixture data).
8. New environment variables documented in `.env.example`.
9. New API endpoints return appropriate HTTP status codes and error messages.
10. Database migrations are reversible (down migration exists).
11. No secrets or credentials committed to the repository.
12. New Zod validators added for all API input boundaries.
13. IPTC/XMP/Dublin Core metadata fields align with standards.md specifications.
14. Multi-tenant isolation verified (tenant A cannot access tenant B's data).
15. Activity log entries created for all state-changing operations.
