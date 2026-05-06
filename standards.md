# Standards & API Reference

> Project: Digital Asset Management · Generated: 2026-05-03

## Industry Standards & Specifications

### ISO Standards

- **ISO 16684-1 — XMP (Extensible Metadata Platform)** — ISO standard (2012) for processing and storing metadata within digital assets; developed by Adobe; allows metadata to be embedded directly into files in RDF/XML format; the outer container for IPTC Core, Dublin Core, and Adobe-specific metadata schemas in image/video files. URL: https://www.iso.org/standard/57421.html

- **ISO 15836 — Dublin Core Metadata Standard** — ISO standard for the Dublin Core Metadata Element Set; foundational 15-element metadata vocabulary (title, creator, subject, description, rights, etc.) used for interoperability between DAM, CMS, and library systems; IPTC Core fields map cleanly to five Dublin Core fields. URL: https://www.iso.org/standard/71339.html

- **ISO/IEC 27001:2022** — Information security management; governs access controls, encryption, and audit logging for DAM platforms managing proprietary creative assets, pre-release marketing materials, and rights-restricted content; Annex A A.8.3 (Information access restriction) and A.5.31 (Legal, statutory, regulatory and contractual requirements). URL: https://www.iso.org/standard/82875.html

- **ISO/IEC 27018:2019 — Protection of PII in Public Clouds** — Governs processing of creator/author personal data and any personal data embedded in digital assets (photos containing individuals, voiceovers, model releases) in cloud-hosted DAM platforms. URL: https://www.iso.org/standard/76559.html

### W3C & IETF Standards

- **RFC 9110 — HTTP Semantics** — Governs the REST API design of DAM management and delivery APIs; cache headers (ETag, Cache-Control, Vary) are critical for CDN-cached asset delivery optimisation; content negotiation (Accept: image/webp, image/avif) enables automatic format selection. URL: https://datatracker.ietf.org/doc/html/rfc9110

- **RFC 6749 — OAuth 2.0** — Authorization framework used by all major DAM platforms (Bynder, Cloudinary, Brandfolder, Canto) for third-party app authorisation, CMS integrations, and developer API access. URL: https://datatracker.ietf.org/doc/html/rfc6749

- **RFC 7519 — JSON Web Token (JWT)** — Used in DAM API authentication tokens and signed CDN delivery URLs for private/time-limited asset access. URL: https://datatracker.ietf.org/doc/html/rfc7519

- **W3C WCAG 2.2 — Web Content Accessibility Guidelines** — Governs the accessibility of DAM web interfaces; asset browsing, metadata editing, and brand portal sharing interfaces must meet WCAG 2.2 AA; also drives the requirement for alt text generation (automatically generated or AI-assisted) for images stored in the DAM. URL: https://www.w3.org/TR/WCAG22/

- **RFC 5988 / RFC 8288 — Web Linking** — Defines HTTP Link header for cursor-based pagination in DAM REST API asset listing responses. URL: https://datatracker.ietf.org/doc/html/rfc8288

### Data Model & API Specifications

- **IPTC Photo Metadata Standard 2025.1** — Industry standard maintained by the International Press Telecommunications Council for embedding copyright, rights, creator, and descriptive information directly into image files; IPTC Core (basic properties) and IPTC Extension (detailed rights, usage terms, model/property releases) schemas; all enterprise DAM platforms index IPTC fields on ingest. URL: https://iptc.org/std/photometadata/specification/IPTC-PhotoMetadata-2025.1.html

- **EXIF — Exchangeable Image File Format** — De facto standard for embedding camera technical metadata (shutter speed, ISO, GPS coordinates, timestamp) in JPEG, TIFF, and HEIC files; DAM platforms automatically extract and index EXIF data for search and filtering. URL: https://www.cipa.jp/std/documents/e/DC-X010-2020_E.pdf

- **Dublin Core Metadata Initiative (DCMI)** — Open metadata vocabulary used for interoperability between DAM, CMS, and catalogue systems; 15 core elements used for cross-system asset description and discovery. URL: https://www.dublincore.org/specifications/dublin-core/dcmi-terms/

- **OpenAPI 3.1** — Used by Cloudinary (Programmable Media API), Bynder (REST API), Canto (API v3), and ResourceSpace (REST API) to describe their management APIs; enables SDK generation and Postman collection creation. URL: https://spec.openapis.org/oas/latest.html

- **tus Protocol (Resumable Upload)** — Open protocol for resumable file uploads over HTTP; used by DAM platforms for reliable large media file uploads (high-resolution images, 4K video files) with pause/resume and progress tracking. URL: https://tus.io/

- **Schema.org ImageObject / VideoObject** — Structured data vocabulary for marking up DAM-delivered assets in web pages to improve search engine understanding, rich results, and knowledge graph integration. URL: https://schema.org/ImageObject

- **WebP / AVIF** — Next-generation image formats; W3C / AOM standards for modern compressed images; DAM platforms with CDN delivery automatically convert to WebP/AVIF for supported browsers (Cloudinary's f_auto parameter; automatic format selection). URL: https://www.w3.org/TR/webp-format/

- **MPEG-7 / ISO 15938 — Multimedia Content Description Interface** — ISO standard for describing multimedia content structure, features, and semantics; provides the conceptual framework for AI-powered visual search and metadata generation in DAM platforms. URL: https://www.iso.org/standard/70011.html

### Security & Authentication Standards

- **SCIM 2.0 (RFC 7643/7644)** — System for Cross-domain Identity Management; used for automated user provisioning and deprovisioning in enterprise DAM deployments with identity providers (Okta, Azure AD, Ping Identity) to manage large creative teams. URL: https://datatracker.ietf.org/doc/html/rfc7643

- **SAML 2.0** — Security Assertion Markup Language; required for enterprise SSO integration; Bynder, Brandfolder, Canto, AEM Assets, and MediaValet all support SAML 2.0 for corporate identity provider integration. URL: https://docs.oasis-open.org/security/saml/v2.0/

- **GDPR Article 6 & 32 — Lawful Processing and Security of Processing** — DAM platforms processing creative assets that contain images of identifiable individuals must have lawful basis for facial data processing; GDPR Article 9 applies when AI facial recognition is used for asset tagging; assets containing personal data (HR photos, event photography) require appropriate access controls and retention policies. URL: https://gdpr-info.eu/art-32-gdpr/

- **Rights Management / Copyright Law** — DAM platforms must enforce copyright licence terms (RF, RM, Creative Commons variants) embedded in IPTC rights fields; expiry date tracking and licence compliance monitoring are core DAM compliance requirements. URL: https://iptc.org/std/photometadata/specification/IPTC-PhotoMetadata-2025.1.html

- **SOC 2 Type II** — Required enterprise compliance certification for SaaS DAM platforms; Bynder, Brandfolder, Cloudinary, and Canto maintain SOC 2 Type II reports. URL: https://www.aicpa-cima.com/topic/audit-assurance/audit-and-assurance-greater-than-soc-2

- **OWASP API Security Top 10 (2023)** — Governs REST API security for DAM management APIs; API1 (Broken Object Level Authorization) is critical for ensuring users can only access assets they are permitted to view; API3 (Broken Object Property Level Authorization) governs watermarked vs. full-resolution access. URL: https://owasp.org/API-Security/

### MCP Server Specifications

DAM platforms are integrating with the MCP ecosystem for AI-assisted asset management workflows:

- **Cloudinary MCP Server (Beta, 2026)** — Cloudinary's official MCP server in beta enables AI agents to upload, search, transform, and manage media assets in Cloudinary via the Model Context Protocol; supports API rate-limit header embedding for responsible agent use. URL: https://cloudinary.com/documentation

- **DAM MCP Pattern** — Emerging architecture: AI agents query DAM via MCP server to retrieve on-brand assets for marketing copy generation, social post creation, and email campaign assembly; the DAM becomes the AI agent's "brand asset memory" layer.

- **AI Tagging via MCP** — AI agents can call DAM APIs via MCP to trigger or retrieve AI-generated tags, enabling natural-language queries like "show me all summer campaign photos with outdoor settings" against the DAM's metadata store.

---

## Similar Products — Developer Documentation & APIs

### Cloudinary (Programmable Media Platform + DAM)

- **Description:** Developer-focused programmable media platform combining DAM with dynamic image/video transformations and global CDN delivery; URL-based transformation API is the industry benchmark; AI features (background removal, smart crop, generative fill); MCP server (beta 2026).
- **API Documentation:** https://cloudinary.com/documentation/cloudinary_references
- **Admin API:** https://cloudinary.com/documentation/admin_api
- **SDKs/Libraries:** cloudinary-python; cloudinary-node; cloudinary-java; cloudinary-php; cloudinary-ruby; cloudinary-ios; cloudinary-android; React/Vue/Angular SDKs
- **Developer Guide:** https://cloudinary.com/documentation
- **Standards:** REST/JSON (OpenAPI), URL transformation API, OAuth 2.0, API key auth, Webhooks, tus upload, WebP/AVIF delivery, IPTC metadata indexing
- **Authentication:** API key + API secret (environment variable or signed upload)

### Bynder

- **Description:** Enterprise DAM with AI auto-tagging, brand portal, creative workflow management, and CDN delivery; acquired by Thomas H. Lee Partners ($600M, 2025); strong brand governance and rights management.
- **API Documentation:** https://developers.bynder.com/
- **Bynder API (Apiary):** https://bynder.docs.apiary.io/
- **SDKs/Libraries:** bynder-python; bynder-js; bynder-php; REST API (JSON)
- **Developer Guide:** https://developers.bynder.com/
- **Standards:** REST/JSON, OpenAPI, OAuth 2.0, SAML 2.0, SCIM 2.0, Webhooks, IPTC metadata
- **Authentication:** OAuth 2.0 (authorization code flow); Personal access tokens

### Brandfolder (Smartsheet)

- **Description:** Visual DAM with AI auto-tagging, asset analytics (views/downloads/links), brand portal, rights expiry flagging, and Smartsheet integration; acquired by Smartsheet (2020, $155M).
- **API Documentation:** https://help.smartsheet.com/articles/2482389 (requires account)
- **SDKs/Libraries:** REST API (JSON); Zapier integration; Salesforce connector
- **Developer Guide:** Brandfolder developer portal (account required)
- **Standards:** REST/JSON, OpenAPI, OAuth 2.0, API token auth, Webhooks
- **Authentication:** API key (Bearer token); OAuth 2.0 for SSO

### Canto

- **Description:** Mid-market DAM with AI-powered visual search, rights management, portal sharing, and metadata management; REST API v3 for programmatic asset management.
- **API Documentation:** https://support.canto.com/hc/en-us/sections/360005200631 (requires account)
- **SDKs/Libraries:** REST API (JSON) v3; Zapier integration; Adobe Creative Cloud plugin
- **Developer Guide:** Canto developer portal (account required)
- **Standards:** REST/JSON, OpenAPI, OAuth 2.0, SAML 2.0, Webhooks, IPTC metadata
- **Authentication:** OAuth 2.0; API token

### Adobe Experience Manager Assets

- **Description:** Enterprise DAM tightly integrated with Adobe Creative Cloud, AI tagging via Adobe Sensei, Dynamic Media for adaptive delivery, and AEM Sites for headless content; part of Adobe DXP; six-figure annual contracts.
- **API Documentation:** https://experienceleague.adobe.com/docs/experience-manager-65/assets/administer/mac-api-assets.html
- **AEM as Cloud Service API:** https://developer.adobe.com/experience-cloud/
- **SDKs/Libraries:** AEM Assets HTTP API; Adobe I/O SDK; GraphQL API (Content Fragments); AEM Maven archetypes
- **Developer Guide:** https://developer.adobe.com/experience-cloud/experience-manager/
- **Standards:** REST/JSON (Assets HTTP API), GraphQL (Content Fragments), OAuth 2.0 (Adobe IMS), SAML 2.0, IPTC/XMP metadata, Dublin Core
- **Authentication:** Adobe IMS OAuth 2.0; Service credentials for programmatic access

### ResourceSpace (Open Source)

- **Description:** Open-source (BSD) self-hosted DAM; searchable media library with IPTC/XMP/EXIF metadata indexing; REST API; user access controls; workflow states; LDAP/SAML integration; no per-user licensing fees.
- **API Documentation:** https://www.resourcespace.com/knowledge-base/api
- **SDKs/Libraries:** REST API (JSON/XML); PHP API; Python community SDK; CLI import tools
- **Developer Guide:** https://www.resourcespace.com/knowledge-base/
- **Standards:** REST/JSON, OpenAPI (partial), OAuth 2.0 (optional), LDAP, SAML 2.0, IPTC/XMP/EXIF, Dublin Core, BSD licence
- **Authentication:** API key (user key + private key signing); optional OAuth 2.0

### Pimcore (Open Source)

- **Description:** Open-source (GPLv3) enterprise platform combining DAM, PIM (Product Information Management), MDM, and CMS; REST and GraphQL APIs; self-hostable; strong in retail and manufacturing for unified product + asset management.
- **API Documentation:** https://pimcore.com/docs/platform/
- **SDKs/Libraries:** PHP SDK; REST API (JSON); GraphQL API; data importer/exporter tools
- **Developer Guide:** https://pimcore.com/docs/
- **Standards:** REST/JSON, GraphQL, OpenAPI, OAuth 2.0, SAML 2.0, IPTC/XMP metadata, Dublin Core, GPLv3 licence
- **Authentication:** API key; OAuth 2.0; SAML 2.0 (Enterprise)

---

## Notes

- **IPTC Photo Metadata Standard 2025.1**: The current IPTC standard (updated 2025) is the definitive reference for copyright, rights, and creator metadata in image files; all enterprise DAM platforms index IPTC fields on ingest; new DAM implementations must support full IPTC Core and Extension import/export.

- **ISO 16684-1 (XMP) as the metadata container**: XMP is the outer container for all embedded metadata in modern media files (images, PDFs, video); IPTC Core, Dublin Core, and Adobe-specific schemas are all expressed as XMP namespaces; DAM platforms that preserve XMP metadata round-trip maintain standards compliance for downstream tools.

- **Cloudinary MCP Server (Beta 2026)**: Cloudinary's MCP server is the first major DAM platform to offer a production-ready MCP integration; enables AI agents to search, retrieve, and transform assets programmatically — a significant shift toward AI-native media workflows.

- **tus protocol for large file uploads**: The tus open protocol is now the standard for reliable large media file uploads across professional media platforms; DAM platforms should implement tus server-side to handle gigabyte-scale video file uploads reliably.

- **Open-source landscape**: ResourceSpace (BSD) is the most mature open-source DAM with enterprise features; Pimcore (GPLv3) is the leading open-source option for organisations needing unified DAM + PIM + CMS; both require self-hosting expertise and lack built-in CDN delivery.

- **AI tagging as table stakes**: AI auto-tagging using Google Vision, Microsoft Azure Computer Vision, or Amazon Rekognition APIs has become a baseline expectation in 2026; DAM platforms differentiate on custom taxonomy training, brand-specific concept recognition, and rights-aware AI metadata generation.
