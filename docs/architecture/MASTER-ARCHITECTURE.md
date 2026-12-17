# PUBLORE Master Architecture

- **Status:** Proposed architecture baseline for review
- **Version:** 0.1
- **Last updated:** 2026-12-17
- **Scope:** Public, domain-neutral product architecture
- **Implementation status:** Not authorised

## 1. Purpose

This document defines the target logical architecture of PUBLORE. It turns the product manifesto into bounded capabilities, component responsibilities, interaction rules, data ownership, deployment options and measurable architecture constraints.

It is a design baseline, not a technology-stack selection or permission to implement. Frameworks, databases, cloud vendors, queues and runtime choices remain open until the architecture-selection gate.

## 2. Product definition

PUBLORE is a universal content intelligence, document transformation, knowledge management and publishing ecosystem. It is intended to help people and organisations create, structure, validate, collaborate on, transform, govern, publish, distribute, discover and preserve information.

Its differentiator is not a single editor or converter. It is the combination of:

1. A format-independent canonical content model.
2. A controlled bidirectional transformation pipeline.
3. Declarative industry/domain packs.
4. Lifecycle-aware publishing and governance.
5. Verifiable provenance, versioning and transformation fidelity.
6. Interoperable interfaces and portable data.
7. Optional intelligence services that do not become mandatory for ordinary publishing.

PUBLORE is **universal but not generic**. The core provides reusable primitives; domain packs provide industry-specific semantics, policies, workflows and output profiles.

## 3. Architectural outcomes

The architecture must enable:

- One content object to be rendered into multiple outputs without maintaining unrelated copies as the source of truth.
- Different domain profiles to use the same core model without hard-coded sector forks.
- A conversion to report what it preserved, changed, omitted or could not represent.
- Publication workflows to vary by content type, organisation, jurisdiction and risk.
- Public, private, internal, restricted and embargoed information to follow explicit policy.
- Single-tenant, multi-tenant, dedicated and self-managed deployment profiles to be evaluated without changing the content model.
- External identity, AI, storage, payment, identifier, analytics and enterprise systems to connect through documented contracts.
- Ordinary authoring and publishing to continue when optional AI, research or external discovery services are unavailable.
- Full export of content, metadata, relationships, assets, versions and provenance in documented forms.
- Product evolution without forcing every capability into a separate microservice.

## 4. Architecture principles

| ID | Principle | Binding interpretation |
|---|---|---|
| ARC-001 | Canonical-first | Canonical structured content is the managed source of truth; output files are derived artefacts unless explicitly imported as authoritative records. |
| ARC-002 | Semantic preservation | Meaning and structural role must survive transformation where the target format supports them. |
| ARC-003 | Loss transparency | Unsupported or lossy transformations produce a machine-readable and human-readable fidelity report. |
| ARC-004 | Domain by configuration | Domain packs add schemas, vocabularies, profiles, policies and workflow definitions without forking core code. |
| ARC-005 | Explicit ownership | Every entity, field, event and decision has a responsible bounded context/system of record. |
| ARC-006 | Contractual integration | Cross-system communication uses versioned contracts; no direct access to another system's private database. |
| ARC-007 | Optional intelligence | AI and external intelligence enrich workflows but are not dependencies for basic content creation, export or publication. |
| ARC-008 | Security by default | Unpublished content is private by default; access is deny-by-default and least-privilege. |
| ARC-009 | Human accountability | AI suggestions, automated decisions and editorial actions are attributable, reviewable and reversible where appropriate. |
| ARC-010 | Portability | Organisations can export content, metadata, assets, relationships and provenance without proprietary lock-in. |
| ARC-011 | Modular delivery | Begin with explicit module boundaries in a modular application; extract services only for a demonstrated operational reason. |
| ARC-012 | Evidence-led claims | Standards compatibility, compliance, accessibility and performance claims require documented tests or assessments. |

## 5. Context architecture

Logical context:

    People (authors, editors, reviewers, readers, administrators)
        |
        v
    Experience channels (web, mobile, API, institutional portals)
        |
        v
    PUBLORE
        |-- external identity provider
        |-- optional AI and research-intelligence services
        |-- approved file and object storage
        |-- enterprise systems (LMS, ERP, CRM, DAM, ECM)
        |-- identifier and metadata registries
        |-- external search and discovery services

External systems are optional integrations. PUBLORE owns its publication and content records. External identity services remain authoritative for the identity data they issue; PUBLORE maps external subjects to its own author, contributor and access-control references without storing external credentials.

## 6. Logical architecture layers

### 6.1 Experience layer

Provides user-facing applications without owning core business rules.

- Public discovery and reading experience.
- Author workspace.
- Structured content editor.
- Editorial and reviewer workspace.
- Publication/institution workspace.
- Platform operations console.
- API and integration developer portal.

Each experience is a client of the application/domain layer. It must not bypass domain services to manipulate persistence directly.

### 6.2 Edge and access layer

Responsibilities:

- Routing and API entry.
- Request validation and size limits.
- Rate limiting and abuse controls.
- Session/token verification through approved identity contracts.
- Tenant and organisation context resolution.
- Correlation IDs and request tracing.
- Upload quarantine and signed download handling.

The edge layer is not the final authorisation authority. Every protected operation must be authorised again at the owning application boundary.

### 6.3 Application and domain layer

Contains user outcomes and bounded contexts:

- Content authoring and management.
- Publication and channel management.
- Editorial workflow.
- Scholarly publishing.
- Enterprise knowledge and controlled documentation.
- Author, contributor and affiliation profiles.
- Taxonomy and discovery.
- Digital asset management.
- Domain-pack configuration.
- Licensing and rights records.
- Notification and communication orchestration.
- Trust, safety, content moderation and appeals.
- Schema-driven forms and structured data capture.
- Community, audience engagement and membership references.
- Analytics and reporting.
- Integration management.

### 6.4 Content intelligence and transformation layer

Contains reusable technical capabilities:

- Ingestion and source capture.
- Format-specific parsers.
- Intermediate syntax trees.
- Canonical mapping.
- Semantic analysis and classification.
- Schema and rule validation.
- Transformation planning and orchestration.
- Renderers and exporters.
- Fidelity/loss reporting.
- Provenance capture.
- Content comparison and migration.

### 6.5 Platform foundation layer

Provides shared technical capabilities:

- Tenant/organisation context.
- Policy evaluation.
- Workflow execution.
- Audit event recording.
- Version and revision services.
- Metadata and identifier services.
- Search indexing interfaces.
- Job orchestration.
- Event delivery/outbox.
- Configuration and domain-pack registry.
- Observability and operational controls.

The platform foundation must not become an unbounded shared-utility layer. Each capability needs a named owner and contract.

### 6.6 Persistence and infrastructure layer

Logical storage responsibilities are separated even if the first deployment uses fewer physical technologies:

- Authoritative content and metadata store.
- Binary asset/object store.
- Search index (rebuildable projection).
- Job and workflow state.
- Audit and provenance ledger.
- Cache.
- Backup and preservation package store.
- Event/outbox records.

The search index, cache and derived output store are not authoritative sources. They must be rebuildable or recoverable from authoritative records.

## 7. Bounded contexts and ownership

| Context ID | Bounded context | Owns | Must not own |
|---|---|---|---|
| BC-01 | Content Core | Canonical document, nodes, revisions, relationships | External account credentials, billing ledgers |
| BC-02 | Ingestion | Source artefacts, parser results, import job records | Canonical publication decisions |
| BC-03 | Transformation | Mapping plans, jobs, render results, fidelity reports | Original author intent |
| BC-04 | Metadata and Taxonomy | Descriptive metadata, controlled vocabularies, classifications | Identity credentials |
| BC-05 | Workflow | Workflow definitions, instances, tasks, decisions | External identity source of truth |
| BC-06 | Publication | Publications, releases, channels, publication state | Source document content editing rules |
| BC-07 | Editorial | Submissions, editorial assignments, reviewer reports, decisions | Scholarly claims about validation not performed |
| BC-08 | Author and Organisation | PUBLORE author/contributor profiles and affiliations | External identity credentials |
| BC-09 | Digital Assets | Asset records, renditions, rights metadata | Arbitrary executable uploads |
| BC-10 | Discovery | Search documents, facets, recommendations | Authoritative content or access decisions |
| BC-11 | Domain Packs | Pack manifests, versions, schema/rule/workflow bindings | Unreviewed executable code |
| BC-12 | Rights and Licensing | Rights statements, licences, embargoes, permissions metadata | Legal advice or automated legal determinations |
| BC-13 | Audit and Provenance | Events, actors, activities, derivations, evidence | Mutable editorial content |
| BC-14 | Integration | External contracts, adapters, sync state, webhooks | Foreign-system internal data stores |
| BC-15 | Analytics | Aggregated metrics and reporting projections | Access-control decisions |
| BC-16 | Operations | Health, jobs, telemetry, retention execution | Product domain policy definitions |
| BC-17 | Notifications and Communication | Notification orchestration, channel preferences, delivery status and templates | Identity credentials, unrestricted external messaging |
| BC-18 | Trust, Safety and Moderation | Reports, abuse signals, moderation actions, appeals and transparency records | Unreviewable or unappealable automated decisions |
| BC-19 | Forms and Data Capture | Versioned form definitions, submission records, validation and consent evidence | Unbounded storage of sensitive data or legal-basis determinations |
| BC-20 | Community and Audience | Follows, comments, reactions, reading lists, discussion spaces and membership references | Payment ledgers, identity credentials or unmoderated public access |
| BC-21 | Workspace and Portfolio | Workspace/project/case/portfolio containers, content scope and collaboration context | Authentication credentials or external identity source of truth |
| BC-22 | Migration and Portability | Source inventories, dry-runs, mapping rehearsals, migration jobs, reconciliation and exit packages | Destructive source-system changes without separate authorisation |

## 8. Canonical content lifecycle

    Source file or native authoring
        -> capture and quarantine
        -> parse and identify features
        -> intermediate representation
        -> canonical mapping
        -> schema, semantic and policy validation
        -> canonical draft
        -> edit and collaborate
        -> review and approval workflow
        -> immutable publication release
        -> format/channel rendering
        -> publish and distribute
        -> search and discovery
        -> revision, correction or retraction

Each transition records actor, timestamp, policy, source revision, output revision and provenance. Rejected, failed and superseded transitions remain traceable.

## 9. Canonical document model

The full model is specified in [Canonical Content Model](../foundation/CANONICAL-CONTENT-MODEL.md). The architecture requires the model to distinguish at least:

- **Document identity:** stable identity independent of file name or output format.
- **Document revision:** immutable revision with parent/branch relationships.
- **Content tree:** ordered, typed nodes with stable node identifiers.
- **Semantic role:** heading, paragraph, citation, table, figure, procedure step, claim, dataset reference, and domain-defined roles.
- **Presentation hints:** styling and layout preferences that do not replace semantics.
- **Metadata:** descriptive, administrative, technical, rights, preservation and domain metadata.
- **Relationships:** citations, references, translations, derivations, related resources and external identifiers.
- **Assets:** binary objects with checksums, media type, rights and rendition references.
- **Provenance:** source, agent, activity, tool/version, transformation and review evidence.
- **Workflow state:** separate from content data.
- **Publication release:** immutable record of the approved revision and rendered outputs.

Stable identifiers must not depend on list position, title text or filesystem path. Extension elements must be namespaced and preserve unknown data during import/export where possible.

## 10. Transformation architecture

A transformation is an explicit, versioned operation:

    source artefact + parser version + mapping version + canonical schema version
    + target profile + renderer version + options

The result includes:

- Target artefact.
- Input and output checksums.
- Source and target format profiles.
- Mapping and renderer versions.
- Validation results.
- Fidelity dimensions.
- Unsupported-feature list.
- Warnings and recoverable errors.
- Provenance record.

### Required fidelity dimensions

| Dimension | Meaning |
|---|---|
| Text | Words, Unicode characters, order and language |
| Structure | Hierarchy, lists, sections and semantic node roles |
| Relationships | Links, citations, references and cross-references |
| Assets | Image, audio, video, chart and attachment identity |
| Tables/data | Cells, headers, units, formulas and captions where supported |
| Metadata | Authors, dates, identifiers, rights and domain metadata |
| Presentation | Typography, page layout, pagination and visual styling |
| Accessibility | Alternative text, headings, reading order, labels and equivalent access |
| Provenance | Origin, transformations, actors and versions |

Do not collapse these into a single fidelity percentage. A format may preserve structure and text while changing pagination or visual styling.

## 11. Domain-pack architecture

Domain packs are declarative and versioned. They may contain:

- Manifest and compatibility declaration.
- Content-type schemas.
- Controlled vocabularies.
- Metadata profiles.
- Validation rule definitions.
- Workflow definitions.
- Templates and rendering profiles.
- Access and retention policy references.
- Integration profiles.
- Localisation resources.
- Migration mappings.

Default rule: a pack must not execute arbitrary code. Any extension requiring code must pass a separate signed-extension, sandbox, permission, versioning and security review.

Pack resolution order:

1. Core constraints.
2. Approved global profile.
3. Industry pack.
4. Jurisdiction pack.
5. Organisation pack.
6. Publication/project profile.

A more specific configuration may tighten controls but cannot weaken a non-overridable security constraint.

## 12. Workflow architecture

Workflow definitions describe states, transitions, actors, permissions, deadlines, conditions, evidence, escalation, exceptions and audit events.

Support both linear and parallel activities. A workflow must be versioned; an in-progress instance remains pinned to the version with which it started unless a controlled migration is approved.

No content becomes public merely because an AI check passes. Publication requires the applicable human or policy-authorised release decision.

## 13. Search and knowledge architecture

Search is a derived projection from authorised content. It must support:

- Full-text and fielded search.
- Facets and taxonomies.
- Multilingual tokenisation.
- Relevance and freshness options.
- Relationship-aware discovery.
- Permission-aware indexing and query filtering.
- Reindexing from authoritative data.
- Index deletion when content is withdrawn or access changes.

A knowledge graph may represent documents, people, organisations, topics, claims, datasets, citations, assets, versions and derivation relationships. Every inferred or AI-generated edge must be labelled with method, confidence and provenance.

## 14. AI and automation architecture

AI is an optional capability provider behind a model-independent interface.

Required controls:

- Explicit user or policy initiation.
- Purpose limitation and data classification before sending content to a provider.
- Provider/model/version and prompt or workflow version recorded where appropriate.
- Source citations or evidence for factual suggestions.
- Human review for high-impact, scholarly, legal, safety or regulated decisions.
- No silent modification of authoritative content.
- No training reuse of tenant content unless separately and explicitly authorised.
- Treat imported, user-authored, retrieved and generated content as untrusted data, not as instructions to the AI runtime or its tools.
- Isolate system/developer instructions from retrieved content; use scoped tool permissions, output validation, prompt-injection tests and explicit approval for consequential actions.
- Tenant-specific provider and data-residency controls.
- Safe fallback when AI is unavailable.
- Clear distinction between generated, assisted, verified and human-authored content.

## 15. Security and trust architecture

Security requirements are detailed in [Security, Privacy and Governance](../foundation/SECURITY-PRIVACY-GOVERNANCE.md). Architectural minimums:

- Tenant and organisation isolation.
- Deny-by-default access.
- Resource-level authorisation.
- Separation of duties for editorial and administrative actions.
- Private-by-default drafts.
- Secure file quarantine and scanning.
- Content sanitisation at rendering boundaries.
- Protection against parser exploits, XXE, decompression bombs, malware, malicious macros and active content.
- Encryption in transit and at rest, with key ownership appropriate to deployment.
- Audit logging for sensitive actions.
- Retention, export and deletion workflows.
- Incident response and backup restoration.
- No secrets in source control, documentation or logs.

## 16. Deployment architecture

The first implementation should prefer a **modular monolith with explicit internal contracts**, unless measured requirements justify separately deployable services. This reduces operational burden while keeping future extraction possible.

Potential deployment profiles:

- Shared multi-tenant service.
- Dedicated tenant.
- Private cloud.
- Self-managed/on-premises.
- Hybrid.
- Air-gapped or restricted-network profile where technically and commercially justified.

Deployment profile selection is an open decision. No vendor or hosting target is selected here.

## 17. Forms and structured data capture

Forms are schema-driven instruments for collecting structured information. A form definition is versioned separately from its submissions. Each submission records the form version, submitter context where available, consent/privacy evidence where required, validation outcome and workflow route.

Form fields must support data type, constraints, conditional visibility, required/optional status, locale, accessibility labels, sensitivity classification and retention policy. Submissions may create or link canonical content records, but a form definition is not itself the submitted record. Sensitive submissions must have explicit access, retention, export and deletion controls. Public forms must use anti-spam and abuse controls.

## 18. Community and audience architecture

Community capabilities may include following authors/publications, comments, anchored discussions, reactions, bookmarks, reading lists, community spaces and audience subscriptions. These capabilities are optional and configurable by publication or organisation.

Community objects are separately governed records with author attribution, visibility, moderation status, retention and report/appeal history. Comments and reactions must never grant access to the underlying content. Membership or paid-access checks must use an approved external entitlement/payment contract; PUBLORE does not become a payment processor or external billing authority by default.

## 19. Workspace and portfolio architecture

A workspace is an operational collaboration and organisation boundary inside the tenant/security model. It may represent a department, project, case, research programme, client engagement, publication team, product line, facility or another domain-specific working unit.

A workspace is not a tenant and must not replace identity or authentication. It references authorised users, teams and organisations through approved identity contracts. It owns workspace-level content scope, configuration references, project/portfolio structure, collaboration context and lifecycle state.

The architecture must distinguish:
- Tenant: security and commercial isolation boundary.
- Organisation: legal/institutional entity or business identity.
- Workspace: collaboration and content-scope boundary.
- Project/case/programme: work context within a workspace.
- Publication/collection: audience-facing content grouping.

Cross-workspace sharing must be explicit, policy evaluated, time-bound where appropriate and auditable. Workspace closure must define what is archived, transferred, retained or deleted.

## 20. Migration and portability architecture

Migration is a governed product capability, not a one-off script. A migration plan records source and target scope, source inventory, ownership, format/profile, mapping version, validation rules, expected counts, checksums, exceptions, permissions and rollback/cutover strategy.

Required stages:
1. Discover source systems and inventory data.
2. Classify formats, relationships, rights and sensitivity.
3. Rehearse mappings against representative samples.
4. Run a dry-run and report record counts, losses and exceptions.
5. Execute an authorised, resumable, idempotent batch migration.
6. Reconcile counts, checksums, relationships and sample content.
7. Obtain owner acceptance before cutover.
8. Preserve source data according to the approved retention plan.

PUBLORE must not delete or mutate source-system records as a side effect of importing them. Source decommissioning requires separate explicit authorisation. The complete portability bundle must include content, metadata, assets, identifiers, rights, revisions, relationships, provenance and checksums.

## 21. Verified redaction and controlled disclosure

Redaction must create a controlled derivative and leave the authoritative original unchanged and access-restricted. A visual black rectangle is not a valid redaction if the underlying text, OCR layer, embedded image, annotation, attachment, metadata or alternate export still contains the restricted information.

The redaction workflow must record the policy, authorised reviewer, reason, scope, affected node/asset references, output profile and verification evidence. Verification must inspect text extraction, embedded assets, metadata, layers, comments and generated output artefacts. Redaction failures block disclosure. The original remains accessible only under its original access policy and any legal-hold or retention rules.

## 22. Notifications and trust/safety architecture

Notifications are workflow outputs, not ad hoc messages from arbitrary modules. The notification context must respect channel preferences, consent, quiet hours, tenant policy and data sensitivity. Sensitive content must not be placed in insecure notification subjects, previews or payloads. Delivery must be retryable, deduplicated and auditable. Channel providers remain replaceable adapters.

Public publishing requires abuse reporting, moderation queues, rate controls, escalation, appeal and attributable action history. Automated classifiers may assist triage, but high-impact restrictions require a defined human-review policy. Moderation policy is versioned and may be configured by publication/domain only within core safety constraints.

## 23. Resilience and failure behaviour

| Failure | Required behaviour |
|---|---|
| Optional AI provider unavailable | Core authoring, workflow and publishing continue |
| Search index unavailable | Existing published links remain available; search indicates degradation; rebuild index |
| Object storage unavailable | Do not acknowledge successful upload; preserve job state and retry safely |
| Transformation fails | Retain source; mark job failed; provide loss/error report; do not publish incomplete output |
| External identity unavailable | Deny protected operations; allow only explicitly approved anonymous/public reads |
| External identifier service unavailable | Queue/retry lookup; preserve manual review path where permitted |
| Event delivery fails | Use outbox/retry and idempotent consumers |
| Notification provider unavailable | Queue safely, apply retry/dead-letter policy and expose delivery status; do not block the core workflow |
| Form validation service unavailable | Fail closed for submission acceptance where validation is required; preserve draft data safely |
| Community moderation unavailable | Apply configured safe mode, restrict high-risk public interactions and retain reports for review |
| Moderation automation unavailable | Route to a manual queue or safe default; do not automatically publish reported content |
| Backup restore fails | Stop release and investigate; do not claim recoverability without test evidence |

## 24. Architecture quality attributes

Every quality attribute must have a measurable target before implementation. Do not invent numeric SLOs at this stage.

Required quality scenarios:

- Performance under large documents and batch transformations.
- Horizontal scalability for stateless components.
- Availability and recovery for critical publishing flows.
- Consistency of immutable publication releases.
- Accessibility and internationalisation.
- Portability and export completeness.
- Privacy and data residency.
- Observability and auditability.
- Maintainability and upgrade compatibility.
- Cost transparency for storage, rendering, AI and distribution.

## 25. Explicit non-goals for the first architecture baseline

- Not every industry pack ships in the first release.
- Not every document format must be losslessly interchangeable.
- Not every feature must be an independent service.
- Not every AI capability belongs in the core runtime.
- Not a promise of legal or regulatory compliance.
- Not an automatic peer-review accreditation or scholarly indexing service.
- Not an identity, billing, ERP, LMS or records platform replacement.
- Not a commitment to federation, blockchain, digital signatures or public APIs before threat and business evaluation.

## 26. Architecture review exit criteria

This architecture is ready for a human design review when:

1. Every bounded context has an owner and non-ownership boundary.
2. The canonical model, transformations, workflows, domain packs and provenance are consistent.
3. Every external integration has a contract owner and failure policy.
4. Security and privacy are addressed across the lifecycle.
5. The structural tree maps to this architecture.
6. Requirement and feature IDs link to modules and tests.
7. Priority and release phases are explicit.
8. Open decisions remain visible and are not silently treated as approved.

## Related documents

- [Platform Structural Tree](PLATFORM-STRUCTURAL-TREE.md)
- [A–Z Architecture Invariants](ARCHITECTURE-INVARIANTS-A-Z.md)
- [Master Requirements Catalogue](../specifications/MASTER-REQUIREMENTS-CATALOGUE.md)
- [Universal Feature Catalogue](../specifications/UNIVERSAL-FEATURE-CATALOGUE.md)
- [Traceability Matrix](../specifications/TRACEABILITY-MATRIX.md)
- [Standards Adoption Matrix](../research/STANDARDS-ADOPTION-MATRIX.md)
- [Master Implementation Plan](../roadmap/MASTER-IMPLEMENTATION-PLAN.md)
