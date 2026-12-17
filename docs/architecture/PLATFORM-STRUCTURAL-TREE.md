# PUBLORE Platform Structural Tree

- **Status:** Proposed logical and repository tree
- **Version:** 0.1
- **Last updated:** 2026-12-17
- **Purpose:** Provide one traceable hierarchy for architecture, modules, future source code, domain packs, tests and delivery.
- **Implementation status:** Not authorised

## 1. How to use this tree

This is the master structural map. It contains three related trees:

1. **Product capability tree:** what the platform provides.
2. **Logical software architecture tree:** how capabilities are grouped and depend on one another.
3. **Future repository tree:** where approved implementation artefacts should live.

The third tree is a target structure, not permission to create code. The technology stack and concrete framework conventions remain open.

IDs are stable traceability identifiers. Do not rename an ID merely because a folder or display label changes. Record ID changes in the decision log and traceability matrix.

## 2. Product capability tree

    PUBLORE (PUB-000)
    |
    +-- 01 EXPERIENCE AND ACCESS (EXP-000)
    |   +-- EXP-010 Public discovery and reading
    |   +-- EXP-020 Author workspace
    |   +-- EXP-030 Structured editor
    |   +-- EXP-040 Editorial and reviewer workspace
    |   +-- EXP-050 Institution and publication workspace
    |   +-- EXP-060 Platform operations console
    |   +-- EXP-070 Developer and integration portal
    |   +-- EXP-080 Accessible and multilingual interfaces
    |
    +-- 02 CONTENT AUTHORING AND MANAGEMENT (CNT-000)
    |   +-- CNT-010 Document and publication creation
    |   +-- CNT-020 Structured block editor
    |   +-- CNT-030 Reusable components and snippets
    |   +-- CNT-040 Content relationships and references
    |   +-- CNT-050 Collaborative editing
    |   +-- CNT-060 Content comparison and merge
    |   +-- CNT-070 Drafts, branches and revision history
    |   +-- CNT-080 Templates and content profiles
    |   +-- CNT-090 Import and recovery
    |
    +-- 03 CANONICAL CONTENT CORE (CORE-000)
    |   +-- CORE-010 Stable identity and revision model
    |   +-- CORE-020 Typed content tree and semantic nodes
    |   +-- CORE-030 Schema and extension registry
    |   +-- CORE-040 Metadata and taxonomy
    |   +-- CORE-050 Relationships and graph references
    |   +-- CORE-060 Asset references and renditions
    |   +-- CORE-070 Provenance and attribution
    |   +-- CORE-080 Rights and licence metadata
    |   +-- CORE-090 Internationalisation primitives
    |   +-- CORE-100 Content portability and package export
    |
    +-- 04 INGESTION AND PARSING (ING-000)
    |   +-- ING-010 Upload, quarantine and source capture
    |   +-- ING-020 Format identification
    |   +-- ING-030 Parser adapter registry
    |   +-- ING-040 Format-specific parsers
    |   +-- ING-050 Intermediate representation
    |   +-- ING-060 Canonical mapping
    |   +-- ING-070 Import validation and issue reporting
    |   +-- ING-080 Batch ingestion and migration
    |   +-- ING-090 OCR and extraction adapters (optional)
    |
    +-- 05 TRANSFORMATION AND RENDERING (TRN-000)
    |   +-- TRN-010 Transformation planner
    |   +-- TRN-020 Mapping and profile registry
    |   +-- TRN-030 Semantic normalisation
    |   +-- TRN-040 HTML renderer
    |   +-- TRN-050 DOCX adapter
    |   +-- TRN-060 PDF renderer/exporter
    |   +-- TRN-070 XML and standards adapters
    |   +-- TRN-080 Markdown and text adapters
    |   +-- TRN-090 EPUB and digital publication adapters
    |   +-- TRN-100 Media and compound-object packaging
    |   +-- TRN-110 Fidelity and loss ledger
    |   +-- TRN-120 Transformation provenance
    |   +-- TRN-130 Batch and asynchronous jobs
    |
    +-- 06 VALIDATION AND QUALITY (VAL-000)
    |   +-- VAL-010 Structural validation
    |   +-- VAL-020 Semantic validation
    |   +-- VAL-030 Metadata completeness
    |   +-- VAL-040 Citation and reference checks
    |   +-- VAL-050 Accessibility checks
    |   +-- VAL-060 Link and asset checks
    |   +-- VAL-070 Domain policy validation
    |   +-- VAL-080 Visual and output comparison
    |   +-- VAL-090 Quality reports and evidence bundles
    |
    +-- 07 WORKFLOW AND GOVERNANCE (WFL-000)
    |   +-- WFL-010 Workflow definition and versioning
    |   +-- WFL-020 Workflow execution
    |   +-- WFL-030 Task assignment and delegation
    |   +-- WFL-040 Parallel review and approvals
    |   +-- WFL-050 Separation of duties
    |   +-- WFL-060 Escalation, deadline and exception handling
    |   +-- WFL-070 Policy decision points
    |   +-- WFL-080 Audit event integration
    |   +-- WFL-090 Retention and legal hold integration
    |
    +-- 08 PUBLISHING AND DISTRIBUTION (PUB-000)
    |   +-- PUB-010 Publication and collection management
    |   +-- PUB-020 Issue, series and edition management
    |   +-- PUB-030 Release and immutable publication snapshots
    |   +-- PUB-040 Channels and output profiles
    |   +-- PUB-050 Scheduling and embargoes
    |   +-- PUB-060 Public, private and restricted access
    |   +-- PUB-070 SEO and structured metadata
    |   +-- PUB-080 Feeds, sitemaps and syndication
    |   +-- PUB-090 Correction, withdrawal and retraction
    |   +-- PUB-100 Download and export centre
    |
    +-- 09 AUTHOR, ORGANISATION AND COLLABORATION (AUT-000)
    |   +-- AUT-010 Author and contributor profiles
    |   +-- AUT-020 Affiliations and organisation references
    |   +-- AUT-030 ORCID/ROR and external identifiers
    |   +-- AUT-040 Editorial boards and teams
    |   +-- AUT-050 Collaboration invitations
    |   +-- AUT-060 Attribution and contribution roles
    |   +-- AUT-070 Profile verification status
    |
    +-- 10 EDITORIAL AND SCHOLARLY PUBLISHING (EDT-000)
    |   +-- EDT-010 Submission intake
    |   +-- EDT-020 Editorial screening
    |   +-- EDT-030 Reviewer assignment
    |   +-- EDT-040 Single, double or open review models
    |   +-- EDT-050 Reviewer reports and author responses
    |   +-- EDT-060 Editorial decisions
    |   +-- EDT-070 Revision rounds
    |   +-- EDT-080 Conflicts of interest declarations
    |   +-- EDT-090 Corrections and retractions
    |   +-- EDT-100 Journal and publication policy profiles
    |
    +-- 11 DIGITAL ASSETS AND MEDIA (DAM-000)
    |   +-- DAM-010 Asset registry
    |   +-- DAM-020 Binary object storage adapter
    |   +-- DAM-030 Image, audio and video renditions
    |   +-- DAM-040 Captions, transcripts and alt text
    |   +-- DAM-050 Media metadata and technical properties
    |   +-- DAM-060 Rights, consent and usage restrictions
    |   +-- DAM-070 Checksums, deduplication and integrity
    |   +-- DAM-080 Compound objects and IIIF adapters
    |
    +-- 12 KNOWLEDGE, SEARCH AND DISCOVERY (KNO-000)
    |   +-- KNO-010 Taxonomy and controlled vocabulary
    |   +-- KNO-020 Full-text and faceted search
    |   +-- KNO-030 Semantic search adapter
    |   +-- KNO-040 Knowledge graph
    |   +-- KNO-050 Related-content discovery
    |   +-- KNO-060 Reading lists and saved collections
    |   +-- KNO-070 Recommendations and relevance policy
    |   +-- KNO-080 Permission-aware indexing
    |   +-- KNO-090 Search analytics
    |
    +-- 13 DOMAIN PACKS AND EXTENSIONS (DOM-000)
    |   +-- DOM-010 Pack manifest and compatibility
    |   +-- DOM-020 Schema/profile registry
    |   +-- DOM-030 Vocabulary and terminology packs
    |   +-- DOM-040 Workflow packs
    |   +-- DOM-050 Validation and policy packs
    |   +-- DOM-060 Template and rendering packs
    |   +-- DOM-070 Jurisdiction overlays
    |   +-- DOM-080 Organisation-specific overlays
    |   +-- DOM-090 Pack signing, trust and lifecycle
    |
    +-- 14 AI AND INTELLIGENCE (INT-000)
    |   +-- INT-010 Provider-independent model gateway adapter
    |   +-- INT-020 Content classification and extraction
    |   +-- INT-030 Summarisation and translation
    |   +-- INT-040 Metadata and taxonomy suggestions
    |   +-- INT-050 Citation and source assistance
    |   +-- INT-060 Semantic comparison and question answering
    |   +-- INT-070 Human approval and AI disclosure
    |   +-- INT-080 Evaluation, telemetry and model governance
    |   +-- INT-090 Local/private model adapters
    |
    +-- 15 INTEGRATION AND EXCHANGE (EXT-000)
    |   +-- EXT-010 Public and partner API
    |   +-- EXT-020 OpenAPI contract registry
    |   +-- EXT-030 Webhook/event delivery
    |   +-- EXT-040 External identity federation
    |   +-- EXT-050 LMS and education adapters
    |   +-- EXT-060 ERP/CRM/DAM/ECM adapters
    |   +-- EXT-070 Identifier and metadata registries
    |   +-- EXT-080 Repository and archive exchange
    |   +-- EXT-090 Import/export packages
    |   +-- EXT-100 Federation and social distribution (optional)
    |
    +-- 16 RIGHTS, PRIVACY AND RECORDS (RGT-000)
    |   +-- RGT-010 Copyright and licence statements
    |   +-- RGT-020 Consent and permissions evidence
    |   +-- RGT-030 Embargo and access restrictions
    |   +-- RGT-040 Retention and disposal rules
    |   +-- RGT-050 Legal hold and preservation locks
    |   +-- RGT-060 Privacy requests and data subject workflows
    |   +-- RGT-070 Data classification and residency profile
    |   +-- RGT-080 Secure redaction and controlled disclosure
    |
    +-- 17 ANALYTICS AND OBSERVABILITY (OBS-000)
    |   +-- OBS-010 Content and publication analytics
    |   +-- OBS-020 Workflow and editorial analytics
    |   +-- OBS-030 Usage and adoption metrics
    |   +-- OBS-040 Audit and security telemetry
    |   +-- OBS-050 Logs, metrics and traces
    |   +-- OBS-060 Operational dashboards and alerts
    |   +-- OBS-070 Data export and reporting
    |
    +-- 18 PLATFORM SECURITY AND OPERATIONS (OPS-000)
        +-- OPS-010 Tenant and organisation isolation
        +-- OPS-020 Policy and authorisation enforcement
        +-- OPS-030 Secrets and key management adapters
        +-- OPS-040 Secure file processing
        +-- OPS-050 Backup and recovery
        +-- OPS-060 Job scheduling and retry
        +-- OPS-070 Configuration and feature flags
        +-- OPS-080 Deployment and health management
        +-- OPS-090 Upgrade and migration controls
        +-- OPS-100 Incident and operational runbooks
    |
    +-- 19 NOTIFICATIONS AND COMMUNICATION (COM-000)
    |   +-- COM-010 Notification orchestration
    |   +-- COM-020 Channel adapters (email, in-app, push, SMS where approved)
    |   +-- COM-030 Template and localisation registry
    |   +-- COM-040 User preferences and consent
    |   +-- COM-050 Delivery status, retry and deduplication
    |   +-- COM-060 Sensitive-content minimisation
    |
    +-- 20 TRUST, SAFETY AND MODERATION (TRU-000)
    |   +-- TRU-010 Content and account reporting
    |   +-- TRU-020 Abuse/spam signal intake
    |   +-- TRU-030 Moderation queues and assignment
    |   +-- TRU-040 Policy-based actions and restrictions
    |   +-- TRU-050 Appeals and reinstatement
    |   +-- TRU-060 Transparency and moderator audit
    |   +-- TRU-070 Risk-based automation with human oversight
    |
    +-- 21 FORMS AND DATA CAPTURE (FRM-000)
    |   +-- FRM-010 Form schema and version registry
    |   +-- FRM-020 Form builder and reusable field components
    |   +-- FRM-030 Conditional logic and validation
    |   +-- FRM-040 Submission capture and workflow routing
    |   +-- FRM-050 Consent, privacy and data classification
    |   +-- FRM-060 Submission review and export
    |   +-- FRM-070 Anti-spam and abuse controls
    |
    +-- 22 COMMUNITY AND AUDIENCE (CMM-000)
        +-- CMM-010 Author/publication following
        +-- CMM-020 Comments and anchored discussion
        +-- CMM-030 Reactions, bookmarks and reading lists
        +-- CMM-040 Audience subscriptions and membership references
        +-- CMM-050 Community spaces and discussion threads
        +-- CMM-060 Moderation and reporting integration
        +-- CMM-070 Engagement preferences and notifications
    |
    +-- 23 WORKSPACE, PROJECT AND PORTFOLIO (WKS-000)
    |   +-- WKS-010 Tenant/organisation workspace hierarchy references
    |   +-- WKS-020 Project, case, programme and engagement spaces
    |   +-- WKS-030 Workspace templates and configuration
    |   +-- WKS-040 Content, asset and workflow scoping
    |   +-- WKS-050 Team and external collaborator references
    |   +-- WKS-060 Cross-workspace sharing and transfer
    |   +-- WKS-070 Workspace lifecycle, archive and closure
    |
    +-- 24 MIGRATION AND PORTABILITY (MIG-000)
        +-- MIG-010 Source inventory and discovery
        +-- MIG-020 Mapping rehearsal and dry-run
        +-- MIG-030 Batch import/export orchestration
        +-- MIG-040 Checksum and fixity verification
        +-- MIG-050 Reconciliation and exception reporting
        +-- MIG-060 Resumable/idempotent migration jobs
        +-- MIG-070 Cutover, rollback and source preservation
        +-- MIG-080 Complete content exit and portability package

## 3. Logical dependency tree

The dependency direction is inward. Experience and integration adapters call domain/application contracts. Domain contexts depend on platform contracts and canonical content contracts. The canonical model must not depend on a user interface, AI provider or one output format.

    Experience / API / External Adapters
                  |
                  v
          Application Use Cases
                  |
                  v
          Bounded Context Contracts
                  |
          +-------+--------+
          |                |
          v                v
      Canonical Core   Policy / Workflow
          |                |
          +-------+--------+
                  |
                  v
            Ports and Adapters
                  |
          +-------+--------+---------+
          |                |         |
          v                v         v
      Persistence       Search   Object Storage

Forbidden dependency examples:

- Canonical core -> editor UI.
- Canonical core -> specific AI provider.
- Domain pack -> direct database access.
- Search index -> source of truth for content.
- Renderer -> authority to alter original content.
- External adapter -> bypass domain authorisation.
- AI output -> automatic publication without required workflow.

## 4. Future repository tree (technology-neutral)

The following is the intended structure when implementation is separately authorised. Exact package conventions may be adapted to the selected stack while preserving module IDs and boundaries.

    PUBLORE/
    +-- README.md
    +-- AGENTS.md
    +-- CHANGELOG.md
    +-- CONTRIBUTING.md
    +-- SECURITY.md
    +-- LICENSE (only after licensing approval)
    |
    +-- docs/
    |   +-- manifesto/
    |   +-- vision/
    |   +-- research/
    |   +-- architecture/
    |   +-- specifications/
    |   +-- domain-packs/
    |   +-- security/
    |   +-- integration/
    |   +-- governance/
    |   +-- roadmap/
    |   +-- reviews/
    |
    +-- apps/
    |   +-- public-web/                 (EXP-010)
    |   +-- author-workspace/            (EXP-020)
    |   +-- content-editor/              (EXP-030)
    |   +-- editorial-workspace/         (EXP-040)
    |   +-- institution-workspace/       (EXP-050)
    |   +-- operations-console/          (EXP-060)
    |   +-- developer-portal/            (EXP-070)
    |
    +-- modules/
    |   +-- content-core/                (CORE-000)
    |   +-- ingestion/                   (ING-000)
    |   +-- transformation/              (TRN-000)
    |   +-- validation/                  (VAL-000)
    |   +-- workflow/                    (WFL-000)
    |   +-- publishing/                  (PUB-000)
    |   +-- author-organisation/         (AUT-000)
    |   +-- editorial-scholarly/         (EDT-000)
    |   +-- digital-assets/              (DAM-000)
    |   +-- knowledge-discovery/         (KNO-000)
    |   +-- notifications/               (COM-000)
        |   +-- trust-safety-moderation/     (TRU-000)
    |   +-- forms-data-capture/          (FRM-000)
        |   +-- community-audience/          (CMM-000)
    |   +-- workspace-portfolio/         (WKS-000)
    |   +-- migration-portability/       (MIG-000)
    |   +-- domain-packs/                (DOM-000)
    |   +-- intelligence/                (INT-000)
    |   +-- rights-records/              (RGT-000)
    |   +-- analytics-observability/     (OBS-000)
    |
    +-- platform/
    |   +-- identity-adapters/
    |   +-- policy-engine/
    |   +-- tenant-context/
    |   +-- metadata-registry/
    |   +-- eventing/
    |   +-- job-orchestration/
    |   +-- configuration/
    |   +-- audit-provenance/
    |   +-- integration-gateway/
    |   +-- notification-delivery/
        |   +-- abuse-prevention-controls/
    |   +-- form-validation/
    |   +-- community-policy-adapters/
    |
    +-- contracts/
    |   +-- public-api/
    |   +-- internal-module-contracts/
    |   +-- event-schemas/
    |   +-- import-export-schemas/
    |   +-- domain-pack-manifests/
    |
    +-- adapters/
    |   +-- identity/
    |   +-- ai-providers/
    |   +-- document-formats/
    |   +-- storage/
    |   +-- search/
    |   +-- identifiers/
    |   +-- lms-ecm-erp-crm/
    |   +-- syndication/
    |
    +-- domain-packs/
    |   +-- common/
    |   +-- academic-publishing/
    |   +-- enterprise-knowledge/
    |   +-- technical-documentation/
    |   +-- public-information/
    |   +-- education/
    |   +-- industry-specific/
    |   +-- jurisdiction-overlays/
    |
    +-- infrastructure/
    |   +-- deployment-profiles/
    |   +-- observability/
    |   +-- backup-recovery/
    |   +-- security-baselines/
    |   +-- local-development/
    |
    +-- tests/
    |   +-- unit/
    |   +-- contract/
    |   +-- integration/
    |   +-- security/
    |   +-- tenant-isolation/
    |   +-- transformation-fidelity/
    |   +-- accessibility/
    |   +-- performance/
    |   +-- migration/
    |   +-- acceptance/
    |
    +-- tools/
        +-- documentation-validation/
        +-- schema-validation/
        +-- domain-pack-validation/
        +-- test-fixtures/
        +-- release-verification/

## 5. Domain pack tree

    domain-pack/
    +-- manifest
    +-- compatibility/
    +-- schemas/
    +-- metadata-profiles/
    +-- vocabularies/
    +-- validation-rules/
    +-- workflow-definitions/
    +-- templates/
    +-- output-profiles/
    +-- localisation/
    +-- policy-references/
    +-- integration-profiles/
    +-- migration-mappings/
    +-- tests/
    +-- documentation/

A pack must declare dependencies, compatibility range, version, author, licence, trust metadata and security classification. A pack cannot weaken a core security invariant.

## 6. Test tree and trace IDs

Each test uses a stable identifier:

- UT-xxxx: unit test.
- CT-xxxx: contract test.
- IT-xxxx: integration test.
- SEC-xxxx: security test.
- TEN-xxxx: tenant isolation test.
- FID-xxxx: transformation fidelity test.
- A11Y-xxxx: accessibility test.
- PERF-xxxx: performance test.
- MIG-xxxx: migration test.
- MOD-xxxx: moderation and appeal test.
- NOT-xxxx: notification and delivery test.
- WKS-xxxx: workspace hierarchy and sharing test.
- MIG-xxxx: migration, portability and reconciliation test.
- RED-xxxx: redaction and disclosure verification test.
- FRM-xxxx: form definition and data capture test.
- CMM-xxxx: community and audience capability test.
- UAT-xxxx: user acceptance test.

Tests must trace to requirement IDs in the [Traceability Matrix](../specifications/TRACEABILITY-MATRIX.md).

## 7. Module contract template

Every implemented module must have a module specification containing:

- Stable module ID and name.
- Purpose and user outcomes.
- Owned entities and data.
- Public and internal interfaces.
- Dependencies and forbidden dependencies.
- Events emitted and consumed.
- Security and tenancy requirements.
- Failure and recovery behaviour.
- Configuration and domain-pack extension points.
- Observability requirements.
- Functional and non-functional requirements.
- Unit, contract, integration and acceptance tests.
- Migration and versioning policy.
- Acceptance evidence.

## 8. Change control

Tree changes require:

1. Reason for change.
2. Affected stable IDs.
3. Dependency impact.
4. Requirements and tests affected.
5. Migration impact, if any.
6. Security and privacy review.
7. Decision-log entry for material architectural changes.

## Related documents

- [Master Architecture](MASTER-ARCHITECTURE.md)
- [A–Z Architecture Invariants](ARCHITECTURE-INVARIANTS-A-Z.md)
- [Master Requirements Catalogue](../specifications/MASTER-REQUIREMENTS-CATALOGUE.md)
- [Traceability Matrix](../specifications/TRACEABILITY-MATRIX.md)
