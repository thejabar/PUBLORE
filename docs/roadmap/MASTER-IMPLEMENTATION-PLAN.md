# PUBLORE Master Implementation Plan

- **Status:** Proposed gated delivery plan
- **Version:** 0.1
- **Last updated:** 2026-12-17
- **Purpose:** Sequence the future development of PUBLORE without losing architectural traceability.
- **Implementation status:** Not authorised

## 1. Delivery strategy

PUBLORE must be developed in independently verifiable vertical slices. The entire platform must not be attempted in one large build.

The plan preserves three boundaries:

1. **Product independence:** core publishing operates without optional intelligence or external enterprise integrations.
2. **Module independence:** modules have explicit contracts and data ownership, but are not automatically separate services.
3. **Release independence:** a completed work package does not authorise the next work package or production deployment.

The initial delivery architecture is a modular monolith with contract-defined boundaries, subject to stack and deployment review. Separate services may be extracted only where operational evidence justifies the cost.

## 2. Delivery phases

| Phase | Name | Main outcome | Status |
|---|---|---|---|
| P0 | Foundation and architecture baseline | Product, architecture, tree, requirements and traceability reviewed | Documentation baseline prepared; owner review pending |
| P1 | Architecture selection and detailed design | Stack, threat model, contracts, schema baseline and MVP scope approved | Not authorised |
| P2 | Platform and canonical content kernel | Stable content model, revisions, metadata, tenant boundary and audit foundation | Not authorised |
| P3 | First publishing vertical slice | Author creates, reviews and publishes an article/page with immutable release | Not authorised |
| P4 | Ingestion, transformation and fidelity | Safe import/export, initial format adapters and fidelity ledger | Not authorised |
| P5 | Domain packs and workflow expansion | Academic/open and enterprise knowledge profiles prove reuse of one core | Not authorised |
| P6 | Assets, discovery and global experience | Media, search, localisation, accessibility and knowledge relationships | Not authorised |
| P7 | Editorial and scholarly capabilities | Submission, review, decisions, journals and research publication profiles | Not authorised |
| P8 | Enterprise governance and operations | Retention, legal hold, evidence, backup, recovery, deployment profiles | Not authorised |
| P9 | Intelligence and ecosystem integrations | Optional AI, identifiers, repositories, LMS and enterprise adapters | Not authorised |
| P10 | Scale, ecosystem and advanced capabilities | Federation, advanced analytics, offline and specialised domains as approved | Not authorised |

## 3. Phase P0: Foundation and architecture baseline

### Entry
Project charter and documentation-first boundary accepted.

### Deliverables
- A-Z manifesto.
- Master architecture.
- Platform structural tree.
- Module catalogue.
- A-Z architecture invariants.
- Master requirements catalogue.
- Universal feature catalogue.
- Domain pack catalogue.
- Content lifecycle and workflows.
- Internationalisation/accessibility specification.
- Standards adoption matrix.
- Traceability matrix.
- Master implementation plan.
- Architecture decision register.
- Architecture review records.

### Exit gate
- Owner review completed.
- Critical inconsistencies resolved.
- Public/private publication review passed.
- Stable IDs and tree agreed.
- Open decisions identified with owners and due gates.
- Explicit approval to begin P1 only.

## 4. Phase P1: Architecture selection and detailed design

### Work packages

- WP-01 Stack and runtime assessment.
- WP-02 Deployment and operating model assessment.
- WP-03 Canonical schema version 0.1 specification.
- WP-04 Module contracts and dependency rules.
- WP-05 API and event contract policy.
- WP-06 Tenant and policy architecture.
- WP-07 Threat model and privacy impact.
- WP-08 Transformation format matrix and fixture plan.
- WP-09 First release scope and user journeys.
- WP-10 Cost, support and observability model.

### Exit gate

- Stack decision record accepted.
- Deployment profile selected for development/test.
- Architecture decision records reviewed.
- Schema and migration strategy approved.
- Security threat model reviewed.
- MVP scope and acceptance criteria approved.
- No unresolved P0 architecture blockers.

## 5. Phase P2: Platform and canonical content kernel

### Candidate scope

- Stable document and revision identifiers.
- Canonical typed content tree.
- Schema/version registry.
- Metadata and relationship model.
- Author/contributor references.
- Asset references and rights metadata.
- Revision immutability and branch relationships.
- Tenant context and authorisation enforcement.
- Audit and provenance events.
- Portable document package specification.
- Tenant, organisation and workspace/project scope model.
- Workspace lifecycle, collaboration scope and explicit cross-workspace sharing.

### Proof points

- Create and retrieve structured document.
- Save immutable revision.
- Compare revisions.
- Validate schema.
- Export and re-import a complete package.
- Enforce tenant isolation.
- Rebuild derived projections from authoritative records.
- Create, close and archive a workspace without crossing tenant boundaries.

### Exit gate

All P0 canonical, security, portability and audit tests pass. Schema migration and export behaviour are demonstrated.

## 6. Phase P3: First publishing vertical slice

### Candidate scope

- Public and private author workspace.
- Structured article/page editor.
- Draft and preview.
- Basic author profile and attribution.
- Moderation/reporting baseline.
- Workflow: draft -> submit/review -> approve -> release.
- Immutable publication release.
- Public page rendering.
- Private content access control.
- Version history and audit.
- Basic search/listing.
- Accessible interface baseline.
- Basic notification preferences and delivery adapter.

### Explicit exclusions unless separately approved

- Full peer-review journal system.
- Billing/payment execution.
- Optional AI integration.
- Federation.
- Offline collaboration.
- Advanced knowledge graph.
- Large set of industry packs.

### Exit gate

A user can create, review, approve, publish, correct and export a publication end-to-end. Security, accessibility and recovery checks pass.

## 7. Phase P4: Ingestion, transformation and fidelity

### Candidate format sequence

1. Canonical package import/export.
2. Markdown profile.
3. HTML profile.
4. DOCX profile with documented feature coverage.
5. PDF rendering.
6. XML/JATS or DITA adapters according to first target domain.
7. EPUB and additional profiles after validation.

### Required pipeline

- Upload and quarantine.
- File identification and validation.
- Parser adapter.
- Intermediate representation.
- Canonical mapping.
- Schema and semantic validation.
- Fidelity/loss ledger.
- Renderer/exporter.
- Checksums and provenance.
- Failure reporting and retry.
- Regression fixture library.
- Source-system inventory, migration dry-run, mapping rehearsal and reconciliation reports.
- Verified redaction and controlled disclosure across selected import/export profiles.

### Exit gate

Every supported format has documented coverage, fixtures, known limitations and round-trip evidence. Unsupported features are reported.

## 8. Phase P5: Domain packs and workflow expansion

Start with at least two contrasting profiles to prove universality:

- Academic and Open Publishing.
- Enterprise Knowledge and Controlled Documentation.

Candidate profiles should exercise different metadata, workflow, access, output and retention needs without core forks. Schema-driven forms and structured data capture should be tested as reusable capabilities across at least one academic intake and one enterprise process.

### Exit gate

Both packs pass conformance tests on the same core version. A pack update does not silently change active documents or workflow instances.

## 9. Phase P6: Assets, discovery and global experience

Candidate scope:

- Digital asset management.
- Image/audio/video derivatives.
- Captions, transcripts and alt text.
- Permission-aware search.
- Taxonomies and facets.
- Related content and knowledge graph baseline.
- Multi-language and RTL.
- Translation alignment.
- WCAG 2.2 AA target verification.
- Analytics and public discovery.
- Follows, reading lists, comments, publication-scoped discussion and audience preferences.
- External entitlement integration evaluation for member-only access.
- SEO and feeds.

### Exit gate

Accessibility review, language/RTL tests, search isolation tests and media rights tests pass.

## 10. Phase P7: Editorial and scholarly capabilities

Candidate scope:

- Submission intake.
- Editorial screening.
- Reviewer assignment.
- Review models.
- Conflict-of-interest declarations.
- Revision rounds.
- Author response.
- Editorial decisions.
- Journal issues, volumes and series.
- Scholarly metadata export.
- Corrections and retractions.
- JATS adapter and repository exchange where approved.

### Exit gate

End-to-end editorial workflow, confidentiality and audit tests pass. No claim of peer review or scholarly accreditation is made without the configured process and evidence.

## 11. Phase P8: Enterprise governance and operations

Candidate scope:

- Policy and retention profiles.
- Legal hold.
- Rights and consent management.
- Secure redaction requests, reviewer authorisation and verified disclosure packages.
- Workspace closure, transfer and retention enforcement.
- Data residency and tenant key options.
- Backup and tested restore.
- Disaster recovery exercises.
- Audit export.
- Operational dashboards.
- Incident response.
- Upgrade and migration manager.
- Dedicated and self-managed deployment profiles.
- Restricted-network profile feasibility.

### Exit gate

Operational runbooks, recovery evidence, threat-model updates and deployment acceptance pass for the chosen profile.

## 12. Phase P9: Intelligence and ecosystem integrations

Candidate scope:

- Optional AI provider adapters.
- Prompt-injection-resistant document and retrieval handling, scoped tool access and adversarial evaluation.
- Local/private model support where justified.
- AI evaluation harness.
- Citation/reference assistance.
- Classification and summarisation.
- Human approval and AI provenance.
- Identity federation.
- DOI/ORCID/ROR/Crossref adapters.
- LMS, repository, DAM, ECM, ERP and CRM adapters.
- API and webhook partner ecosystem.

### Exit gate

Every integration has an approved contract, threat review, failure policy, idempotency plan and test environment. PUBLORE continues core operation if optional integrations are unavailable.

## 13. Phase P10: Advanced capabilities

Candidate scope, each requiring a separate business and technical case:

- Federation and ActivityPub adapter.
- Offline authoring and conflict resolution.
- Advanced workflow simulation.
- Automated migration assistant.
- Large-scale preservation workflows.
- Spatial and geospatial content.
- Domain-pack marketplace.
- Sandboxed executable extensions.
- Advanced analytics and recommendation.
- Multi-region and air-gapped operations.

## 14. Cross-phase workstreams

| Workstream | Required throughout |
|---|---|
| Architecture and A-Z invariants | Preserve module boundaries and traceability |
| Security and privacy | Threat model, least privilege, tenant isolation, data classification |
| Quality | Unit, contract, integration, regression and acceptance tests |
| Transformation fidelity | Per-format fixtures and loss reporting |
| Migration and exit | Source inventory, dry-run, idempotency, reconciliation and complete portability packages |
| Workspace and collaboration | Tenant/org/workspace separation, scope enforcement and sharing review |
| Redaction and disclosure | Residual-content checks for hidden text, OCR, assets, metadata and rendered outputs |
| AI content safety | Prompt-injection separation, scoped tools and adversarial fixtures |
| Accessibility and globalisation | RTL, Unicode, language, keyboard and assistive-technology tests |
| Domain pack governance | Manifest, version, dependencies, conformance and upgrade tests |
| Data portability | Export, import, checksums and migration tests |
| Documentation | Module specs, API contracts, decisions and operational runbooks |
| Operations | Observability, backup, restore, capacity and incident response |
| Trust and safety | Abuse reporting, moderation, appeals and notification privacy throughout public publishing |
| Structured intake | Form schema, validation, consent, workflow routing and retention across domain packs |
| Public disclosure | Publication review before public commits |

## 15. Release gates

- **G0 Scope approval:** user problem, requirements, priority and explicit permission.
- **G1 Architecture approval:** module ownership, dependencies, data model and design decisions.
- **G2 Security approval:** threat model, data classification and access rules.
- **G3 Contract approval:** APIs, events, domain pack and data interchange contracts.
- **G4 Implementation completion:** code review, tests and requirement coverage.
- **G5 Integration acceptance:** failure, isolation, compatibility and observability verified.
- **G6 Release readiness:** backup/restore, rollback, runbooks, security and accessibility evidence.
- **G7 Production authorisation:** explicit owner approval for production deployment.

Passing a gate does not automatically authorise the next one.

## 16. Work item format

Every implementation work item must include:

- Work package and phase.
- Stable module ID.
- Requirement IDs.
- Feature IDs.
- A-Z invariants affected.
- Dependencies.
- Data/schema changes.
- Security/privacy/accessibility impact.
- Acceptance criteria.
- Test IDs.
- Rollback/migration plan.
- Documentation updates.
- Approval state.

## 17. Project success measures

Targets must be chosen during P1, but the following measures are mandatory:

- Requirement coverage and traceability.
- Supported-format feature coverage.
- Semantic/structural transformation fidelity.
- Percentage of conversions with complete fidelity reports.
- Domain packs passing conformance without core forks.
- Tenant isolation test results.
- Accessibility test outcomes.
- Export/import completeness.
- Workflow completion and exception rates.
- Job recovery and retry success.
- Search permission leakage tests.
- Backup restore and disaster recovery evidence.
- Operational cost per publication, conversion and stored asset.
- User task success and time-to-publish.

## 18. Dependencies and critical path

Critical path:

P0 architecture review
-> P1 decisions and detailed design
-> P2 canonical core/security foundation
-> P3 first publishing vertical slice
-> P4 transformation and fidelity
-> P5 domain-pack proof
-> P6/P7 product expansion
-> P8/P9 enterprise and integrations
-> P10 optional advanced ecosystem.

Transformation schema, security boundaries, domain-pack contracts and versioning are cross-cutting and must be designed early even when their full features ship later.

## Related documents

- [Implementation Roadmap](../foundation/IMPLEMENTATION-ROADMAP.md)
- [Master Architecture](../architecture/MASTER-ARCHITECTURE.md)
- [Platform Structural Tree](../architecture/PLATFORM-STRUCTURAL-TREE.md)
- [Traceability Matrix](../specifications/TRACEABILITY-MATRIX.md)
- [Release Gates](../governance/DEVELOPMENT-GOVERNANCE.md)
