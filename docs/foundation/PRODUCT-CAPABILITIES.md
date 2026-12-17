# Product Capabilities

- **Status:** Foundation draft
- **Last updated:** 2026-12-17
- **Purpose:** Map PUBLORE capabilities by domain and phase.

## Relationship to detailed architecture

This document is the original high-level capability map. The expanded architecture, stable module IDs, testable requirements and complete feature inventory are maintained in the [Master Architecture](../architecture/MASTER-ARCHITECTURE.md), [Module Catalogue](../architecture/MODULE-CATALOGUE.md), [Universal Feature Catalogue](../specifications/UNIVERSAL-FEATURE-CATALOGUE.md) and [Master Requirements Catalogue](../specifications/MASTER-REQUIREMENTS-CATALOGUE.md). Those documents provide the more detailed, current planning baseline; this summary remains useful as a domain-oriented overview.

## Capability principles

- Capabilities are grouped by user outcome, not by internal team.
- Core capabilities must be domain-agnostic; domain-specific behaviour comes from domain packs.
- "Available" in this document means "planned capability" unless explicitly marked otherwise. No capability is implemented in this phase.

## Capability map

### 1. Content creation and capture

| Capability | Description | Phase |
|---|---|---|
| Structured authoring | Create content using canonical block/component structures | Foundation target |
| Import from files | Import Markdown, DOCX, HTML, JSON (initial priority); XML as domain-pack extension | Foundation target |
| Asset management | Attach and manage images, data files, supplementary materials | Foundation target |
| Metadata capture | Capture descriptive, rights, and domain metadata | Foundation target |
| Template-based creation | Start from domain templates | Later |
| Collaborative editing | Multi-user editing with comments/suggestions | Later |

### 2. Document transformation

| Capability | Description | Phase |
|---|---|---|
| Canonical normalisation | Convert inputs to canonical model | Foundation target |
| Multi-format export | Render to HTML/PDF/DOCX/EPUB/XML/JSON per domain rules | Foundation target |
| Validation reports | Human/machine-readable import/export validation | Foundation target |
| Mapping management | Configure and version mappings | Foundation target |
| Batch transformation | Process sets of content with job tracking | Later |
| Round-trip workflows | Controlled DOCX/structured round-trips with loss reports | Later |

### 3. Editorial workflow

| Capability | Description | Phase |
|---|---|---|
| Configurable workflows | Define states, transitions, roles, conditions | Foundation target |
| Review and approval | Assign reviews, capture decisions and comments | Foundation target |
| Version control | Draft/published/corrected versions with history | Foundation target |
| Task management | Editorial tasks, deadlines, reminders | Later |
| Peer review support | Scholarly review flows (domain pack) | Later (domain) |
| Audit trail | Record who did what and when | Foundation target |

### 4. Publishing and distribution

| Capability | Description | Phase |
|---|---|---|
| Publication packaging | Build channel-ready packages with metadata/assets | Foundation target |
| Multi-channel publishing | Web, downloadable formats, feeds, APIs | Foundation target |
| Access control for content | Public/internal/embargoed/restricted publication rules | Foundation target |
| Collections/issues | Group content into issues, series, dossiers, knowledge bases | Foundation target |
| Scheduling | Schedule releases/embargo lifts | Later |
| Syndication | RSS/Atom/JSON Feed and metadata feeds | Later |

### 5. Knowledge management

| Capability | Description | Phase |
|---|---|---|
| Taxonomy and tagging | Controlled vocabularies and free tags | Foundation target |
| Search and discovery | Full-text and faceted search over managed content | Foundation target |
| Relationships and linking | Internal references, related content, citations | Foundation target |
| Collections and curation | Curated groups and reading paths | Later |
| Content reuse | Reuse components/sections with provenance | Later |
| Retention and archive | Retention rules and archival packages | Later |

### 6. Content intelligence

| Capability | Description | Phase |
|---|---|---|
| Quality checks | Missing metadata, broken links, structural issues | Foundation target |
| Metadata suggestions | Suggest keywords/taxonomy/identifiers (reviewable) | Later |
| Similarity/related content | Suggest related items | Later |
| Content health dashboards | Staleness, review due, completeness metrics | Later |
| AI-assisted enrichment | Optional, labelled, reviewable assistance | Later (optional) |

All intelligence features are optional and must not be required for ordinary publishing.

### Trust, safety and community

- abuse reporting, moderation queues, appeals and transparent action records
- publication-scoped comments, discussions, following and reading lists
- audience subscriptions and membership references through approved external entitlement contracts
- notification preferences, consent and delivery controls

### Forms and structured data capture

- schema-driven forms and reusable field definitions
- conditional logic, validation and accessible form controls
- versioned submissions linked to content and workflows
- consent, privacy, classification, retention and export controls

### Workspace and portfolio

- distinguish tenant, organisation, workspace, project, case, programme and publication spaces
- define workspace-level content, asset and workflow scope
- reuse workspace templates and domain-specific structures
- manage explicit, auditable cross-workspace sharing
- archive, transfer and close workspaces under retention policy

### Migration and portability

- inventory source systems and document collections before migration
- rehearse field/content mappings and run dry-runs
- execute resumable, idempotent bulk migration
- reconcile record counts, checksums, relationships and exceptions
- export complete content packages for portability and exit
- preserve source systems unless separately authorised for cutover or decommissioning

### Rights, redaction and controlled disclosure

- manage rights, licences, consent, embargoes and retention
- create redacted derivatives without changing authoritative originals
- verify hidden text, OCR, embedded media, comments, metadata and rendered output
- block disclosure when redaction verification fails
- preserve evidence of authorisation, verification and released artefacts

### Administration and configuration

| Capability | Description | Phase |
|---|---|---|
| Domain pack configuration | Enable/configure packs, schemas, workflows | Foundation target |
| Template management | Manage output templates | Foundation target |
| Integration configuration | Configure approved external interfaces | Later |
| Audit and reporting | Operational and governance reports | Later |

Identity/role/permission/billing administration is owned by External Identity and Commercial Platform. PUBLORE consumes authorised context.

## Domain-specific capability overlays

### Global domain coverage

The [Global Domain Pack Catalogue](../specifications/DOMAIN-PACK-CATALOGUE.md) identifies candidate profiles across education, research, healthcare, life sciences, finance, legal services, engineering, energy, construction, manufacturing, agriculture, logistics, technology, media, government, professional services and other sectors. These are candidate applications, not implemented or compliance-validated packs.

### Academic & Open Publishing

- article/issue/book structures
- peer review workflow
- citation/reference handling
- JATS-aligned export
- DOI/identifier metadata handling (via approved interfaces)
- OAI-PMH/feed exposure (evaluation)

### Enterprise Knowledge

- policy/procedure lifecycle
- effective/review dates
- classification and access control
- compliance review workflow
- knowledge base search

### Public Sector

- accessible public documents
- notice/report publication
- retention and provenance
- plain-language metadata
- multilingual content support (future)

## Capability boundaries (must remain true)

| Capability | PUBLORE | External Identity and Commercial Platform | Optional Research Intelligence Service |
|---|---|---|---|
| Content authoring/editing | Yes | No | No |
| Editorial workflow | Yes | No | No |
| Publication data/packages | Yes | No | No |
| Content transformation | Yes | No | No |
| User identity/auth | No (consumes) | Yes | No |
| Roles/permissions source of truth | No (consumes) | Yes | No |
| Billing/commercial admin | No | Yes | No |
| Research-intelligence analysis | No (optional consume) | No | Yes |

## Minimum viable foundation (for first implementation approval)

The first approved implementation should deliver only:

1. Canonical content model for a limited content type set.
2. Import/export for Markdown + DOCX + HTML + JSON (and PDF export).
3. Basic editorial workflow (draft/review/approve/publish).
4. Basic web publication package and metadata.
5. Audit trail and permission checks via external platform interface contract (or a defined stub contract).
6. One domain pack (recommended: Academic & Open Publishing) plus one non-academic profile proof (Enterprise Knowledge) at schema level.

This is a recommendation, not approval.


## Related architecture

- [Platform Structural Tree](../architecture/PLATFORM-STRUCTURAL-TREE.md)
- [Domain Pack Catalogue](../specifications/DOMAIN-PACK-CATALOGUE.md)
- [Traceability Matrix](../specifications/TRACEABILITY-MATRIX.md)
