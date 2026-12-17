# PUBLORE Module Catalogue

- **Status:** Proposed module ownership baseline
- **Version:** 0.1
- **Last updated:** 2026-12-17
- **Purpose:** Define the ownership, boundaries and dependencies of major modules in the structural tree.
- **Implementation status:** Not authorised

## 1. Module rules

A module is a cohesive capability with an owner, contract, data boundary and test suite. A tree node is not automatically a deployment service. The initial implementation should prefer a modular monolith with explicit module interfaces unless independent deployment is justified by scale, trust, availability or release requirements.

Every module must publish:

- Stable ID and name.
- Purpose and user outcome.
- Owned entities and data.
- Commands, queries and events.
- Public/internal interfaces.
- Allowed and forbidden dependencies.
- Security and tenant scope.
- Failure and recovery behaviour.
- Domain-pack extension points.
- Metrics, logs and audit events.
- Requirements, tests and acceptance evidence.

## 2. Major module catalogue

| Module ID | Module | Primary responsibility | Core dependencies | Forbidden dependency |
|---|---|---|---|---|
| EXP-000 | Experience and Access | Public, author, editorial, institutional, operations and developer experiences | Application contracts, identity adapter | Direct persistence access |
| CNT-000 | Content Authoring | Draft creation, structured editor, reuse, collaboration and comparison | CORE, WFL, DAM | Renderer-owned source mutation |
| CORE-000 | Canonical Content Core | Stable documents, revisions, typed nodes, metadata, relationships and extension registry | Platform primitives only | UI, AI vendor or format-specific adapter |
| ING-000 | Ingestion and Parsing | Secure capture, format identification, parsing and canonical mapping | CORE, DAM, TRN contracts | Direct public publication |
| TRN-000 | Transformation and Rendering | Transform plans, mapping, render/export, jobs and fidelity ledger | CORE, ING, VAL | Mutation of original source revision |
| VAL-000 | Validation and Quality | Structural, semantic, metadata, accessibility, citation and domain validation | CORE, DOM, TRN | Silent content correction |
| WFL-000 | Workflow and Governance | Definitions, task execution, decisions, policy hooks and audit integration | CORE, AUT references, policy service | Ownership of external identity credentials |
| PUB-000 | Publishing and Distribution | Publication, release, channel, scheduling and withdrawal | CORE, WFL, TRN, RGT | Public release without release policy |
| AUT-000 | Author and Organisation | Author/contributor profiles, affiliations and attribution | External identity adapter, CORE | Password or external credential storage |
| EDT-000 | Editorial and Scholarly | Submission, screening, reviewer assignment, review and editorial decision | AUT, WFL, PUB | Claims of peer review without evidence |
| DAM-000 | Digital Asset Management | Asset identity, binaries, renditions, rights and media metadata | Storage adapter, CORE, RGT | Executable untrusted uploads |
| KNO-000 | Knowledge and Discovery | Taxonomy, search, graph, related content and recommendations | CORE, policy filtering, OBS | Authoritative content source or access override |
| DOM-000 | Domain Pack Manager | Pack manifests, compatibility, schemas, vocabularies, workflows and lifecycle | CORE, WFL, VAL | Unreviewed executable pack code |
| INT-000 | AI and Intelligence | Optional model adapters, evaluation, suggestions and AI provenance | Integration gateway, CORE references | Silent authoritative edits |
| EXT-000 | Integration and Exchange | API, webhooks, identity, identifier, LMS, enterprise and repository adapters | Contracts, policy, audit | Direct foreign database access |
| RGT-000 | Rights, Privacy and Records | Copyright, licence, consent, embargo, retention, legal hold, privacy, secure redaction policy and controlled disclosure | CORE, WFL, OPS, TRN, VAL, PUB, DAM | Legal interpretation without qualified review or redaction that only overlays visible content |
| OBS-000 | Analytics and Observability | Publication, workflow, operational and usage metrics | Events, authorised projections | Access-control authority |
| OPS-000 | Platform Security and Operations | Tenant context, authorisation enforcement, jobs, configuration, backup, upgrades and incident controls | All module contracts | Unowned business rules |
| COM-000 | Notifications and Communication | In-app/email/push/SMS adapter orchestration, templates, user preferences and delivery status | WFL events, AUT references, EXT | Sending restricted content to an unapproved channel |
| TRU-000 | Trust, Safety and Moderation | Reports, spam/abuse detection, moderation queues, sanctions, appeals and safety signals | PUB, AUT, WFL, RGT, OBS | Unreviewable automated moderation decisions |
| FRM-000 | Forms and Data Capture | Versioned form definitions, field schemas, submissions, validation, consent and workflow routing | CORE, WFL, RGT, TRU | Unbounded storage of sensitive data or legal-basis determinations |
| CMM-000 | Community and Audience | Follows, comments, reactions, reading lists, discussion spaces and membership references | PUB, AUT references, TRU, COM, KNO | Payment ledgers, identity credentials or unmoderated public access |
| WKS-000 | Workspace and Portfolio | Workspace/project/case/portfolio containers, content scope and collaboration context | CORE, WFL, AUT references, OPS | Authentication credentials or external identity source of truth |
| MIG-000 | Migration and Portability | Source inventory, dry-runs, mapping rehearsal, resumable jobs, reconciliation and exit packages | ING, TRN, CORE, RGT | Destructive source-system changes without separate authorisation |

COM-000, TRU-000, FRM-000, CMM-000, WKS-000 and MIG-000 are represented in the Platform Structural Tree. Their inclusion in this catalogue does not authorise implementation.

## 3. Module interaction rules

- CORE is the canonical content authority.
- ING creates candidate canonical representations from source artefacts; it does not approve publication.
- TRN renders or maps content; it does not decide editorial policy.
- VAL reports findings; severity and required action come from the applicable policy profile.
- WFL coordinates review and approvals; it does not silently edit content.
- PUB creates immutable releases from approved revisions.
- KNO indexes authorised projections; it cannot grant access.
- DOM provides configuration; it cannot weaken core security constraints.
- INT provides optional suggestions; human/policy approval governs authoritative changes.
- EXT communicates through contracts and records exchange provenance.
- RGT supplies rights and retention decisions to owning workflows.
- COM sends only notifications permitted by policy and user preferences.
- TRU records moderation actions and appeals with attributable decision history.
- FRM owns form definitions and submissions; it applies validation, data classification and retention policies before routing submissions.
- CMM owns community interactions and audience relationships; moderation is delegated to TRU and notifications to COM.
- WKS owns workspace and project context; it references external identity/team membership and does not create credential ownership.
- MIG owns migration planning and execution evidence; source deletion and cutover remain separately authorised.
- RGT controls redaction policy and authorisation; TRN performs safe transformation, and VAL verifies the disclosure artefacts.
- MIG performs dry-run and verified migration operations; source deletion requires separate approval.

## 4. Cross-cutting services and capabilities

These capabilities are used by modules but should not become an unbounded shared-kitchen-sink service:

- Tenant and organisation context.
- Policy evaluation.
- Audit and provenance recording.
- Job orchestration and retry.
- Event/outbox delivery.
- Schema and metadata registry.
- Configuration and feature flags.
- Secret/key management adapter.
- Search indexing contract.
- Correlation and observability.
- Time, locale and localisation services.

Each cross-cutting capability must have an owner and versioned interface.

## 5. Module extraction criteria

A module may become a separate deployment service only when at least one documented reason exists:

- Independent scaling profile.
- Stronger isolation or trust boundary.
- Different availability or recovery requirement.
- Independent release cadence.
- Distinct resource profile (for example, high-cost document rendering).
- Regulatory or data-residency requirement.
- Clear operational ownership.

A separate process must not be created solely because a folder exists.

## Related documents

- [Platform Structural Tree](PLATFORM-STRUCTURAL-TREE.md)
- [Master Architecture](MASTER-ARCHITECTURE.md)
- [Master Requirements Catalogue](../specifications/MASTER-REQUIREMENTS-CATALOGUE.md)
- [Traceability Matrix](../specifications/TRACEABILITY-MATRIX.md)
