# PUBLORE Universal Feature Catalogue

- **Status:** Proposed product capability catalogue
- **Version:** 0.1
- **Last updated:** 2026-12-17
- **Purpose:** Identify the breadth of product capabilities and distinguish core differentiators from optional extensions.
- **Implementation status:** Not authorised

## 1. Priority and scope

This catalogue is a capability inventory, not a promise that every feature ships in the first release.

- **Foundation:** required architectural primitive or non-negotiable control.
- **Release 1 candidate:** candidate for the first usable product slice, subject to approved scope.
- **Expansion:** add after the first vertical slice is stable.
- **Advanced:** optional capability requiring separate cost, security, market and feasibility review.

## 2. Creation and authoring

| Feature ID | Capability | Priority | Notes |
|---|---|---|---|
| FEA-001 | Structured block-based editor | Release 1 candidate | Uses canonical content nodes, not HTML as source of truth |
| FEA-002 | Rich-text editing with semantic roles | Release 1 candidate | Heading, list, quote, citation, code, caption and domain elements |
| FEA-003 | Autosave and recoverable drafts | Release 1 candidate | Recovery must not overwrite newer revisions |
| FEA-004 | Templates and document profiles | Release 1 candidate | Profile-aware document creation |
| FEA-005 | Reusable content components | Expansion | Shared components with version and dependency impact |
| FEA-006 | Multi-author attribution | Expansion | Explicit contribution roles and approval records |
| FEA-007 | Collaborative editing | Expansion | Concurrency and merge model to be designed before implementation |
| FEA-008 | Change suggestions and comments | Expansion | Anchored to stable content nodes |
| FEA-009 | Offline authoring and later sync | Advanced | Requires conflict resolution and encrypted local storage |
| FEA-010 | Document repair and recovery assistant | Expansion | Suggest recovery; never silently alter original |

## 3. Canonical content and semantic structure

| Feature ID | Capability | Priority | Notes |
|---|---|---|---|
| FEA-020 | Canonical document tree | Foundation | Stable IDs, typed nodes, ordered relationships |
| FEA-021 | Semantic document profiles | Foundation | Academic, technical, business, policy, education and others |
| FEA-022 | Metadata profiles | Foundation | Descriptive, administrative, technical, rights and domain |
| FEA-023 | Content relationships | Foundation | Citations, references, translations, dependencies, derivatives |
| FEA-024 | Schema registry and evolution | Foundation | Versioned, compatible schema migration |
| FEA-025 | Unknown-node preservation | Foundation | Preserve unsupported structures as opaque extensions where possible |
| FEA-026 | Structured data and datasets | Expansion | Dataset descriptions, units, field definitions, external data links |
| FEA-027 | Equation and formula representation | Expansion | Evaluate MathML and other suitable standards |
| FEA-028 | Spatial and geospatial content | Advanced | Domain-driven schema, map assets and coordinate reference metadata |

## 4. Import, parsing and transformation

| Feature ID | Capability | Priority | Notes |
|---|---|---|---|
| FEA-030 | Format detection and safe ingestion | Foundation | Type, size, archive and active-content checks |
| FEA-031 | Intermediate representation | Foundation | Decouples parsers from canonical mapping |
| FEA-032 | Canonical mapping and normalisation | Foundation | Explicit, versioned mappings |
| FEA-033 | HTML import/export | Release 1 candidate | Sanitised, semantic mapping |
| FEA-034 | Markdown import/export | Release 1 candidate | Documented flavour and feature mapping |
| FEA-035 | DOCX import/export | Release 1 candidate | Feature coverage and limitations published |
| FEA-036 | PDF rendering | Release 1 candidate | Output generation, not necessarily editable round-trip |
| FEA-037 | XML and JATS adapters | Expansion | Standards-targeted profiles |
| FEA-038 | DITA and DocBook adapters | Expansion | Technical content interchange |
| FEA-039 | EPUB generation | Expansion | Reflowable publication profile |
| FEA-040 | Batch conversion | Expansion | Resumable jobs and reports |
| FEA-041 | Semantic diff | Expansion | Compare headings, nodes, citations and relationships |
| FEA-042 | Visual diff | Expansion | Compare rendered page/layout output |
| FEA-043 | Fidelity ledger | Foundation | Per-dimension preservation, loss and warning report |
| FEA-044 | Deterministic transformation replay | Foundation | Reproduce outputs using version-pinned mappings/renderers |
| FEA-045 | OCR and multimodal extraction | Advanced | Isolated adapters, confidence and review |
| FEA-046 | Transformation migration toolkit | Expansion | Bulk migration, dry-run and rollback plan |

## 5. Publishing and distribution

| Feature ID | Capability | Priority | Notes |
|---|---|---|---|
| FEA-050 | Public article and page publishing | Release 1 candidate | Core public publishing use case |
| FEA-051 | Private/intranet publication | Release 1 candidate | Policy-enforced access |
| FEA-052 | Publication collections and series | Expansion | Journals, issues, books, manuals and series |
| FEA-053 | Scheduled publication and embargo | Expansion | Time-zone-safe policy |
| FEA-054 | Immutable release snapshots | Foundation | Binds content revision and outputs |
| FEA-055 | Multi-channel rendering | Expansion | Web, PDF, EPUB, print and partner channels |
| FEA-056 | RSS, Atom and JSON Feed | Expansion | Feed-specific privacy filtering |
| FEA-057 | SEO and structured metadata | Release 1 candidate | Canonical URLs, sitemaps and metadata |
| FEA-058 | Content withdrawal, correction and retraction | Expansion | Preserve record and explain status |
| FEA-059 | White-label publication spaces | Expansion | Branding and organisation configuration |
| FEA-060 | Subscription and paid access adapters | Advanced | Requires external entitlement/payment contracts |
| FEA-061 | Digital books and magazine production | Expansion | Chapters, editions, contents and packaging |

## 6. Editorial and scholarly workflows

| Feature ID | Capability | Priority | Notes |
|---|---|---|---|
| FEA-070 | Editorial screening | Expansion | Configurable requirements and decisions |
| FEA-071 | Reviewer assignment | Expansion | Conflict, workload and expertise considerations |
| FEA-072 | Anonymous/open review modes | Expansion | Configurable privacy model |
| FEA-073 | Revision rounds and author response | Expansion | Revision lineage |
| FEA-074 | Conflict-of-interest declarations | Expansion | Explicit workflow evidence |
| FEA-075 | Editorial board management | Expansion | Roles and terms |
| FEA-076 | Peer-review decision records | Expansion | Does not imply accreditation |
| FEA-077 | Reviewer recognition options | Advanced | Consent and privacy controls |
| FEA-078 | Corrections and retractions | Expansion | Persistent version relationships |
| FEA-079 | Publication ethics and policy declarations | Expansion | Domain pack configuration |

## 7. Knowledge management and discovery

| Feature ID | Capability | Priority | Notes |
|---|---|---|---|
| FEA-080 | Full-text and metadata search | Release 1 candidate | Permission-aware |
| FEA-081 | Facets and controlled vocabularies | Release 1 candidate | Domain-aware |
| FEA-082 | Related content | Expansion | Explain relationship reason |
| FEA-083 | Knowledge graph | Expansion | Provenance-bearing relationships |
| FEA-084 | Saved lists and collections | Expansion | User-controlled |
| FEA-085 | Semantic search | Advanced | Optional model/vector provider |
| FEA-086 | Recommendation engine | Advanced | Privacy-safe, explainable, policy-aware |
| FEA-087 | Enterprise knowledge portals | Expansion | Restricted/public boundaries |
| FEA-088 | Duplicate and near-duplicate detection | Expansion | Similarity is advisory, not automatic merge |
| FEA-089 | Content freshness and review reminders | Expansion | Owner and expiry policy |

## 8. Author, organisation and institutional functions

| Feature ID | Capability | Priority | Notes |
|---|---|---|---|
| FEA-090 | Author profiles | Release 1 candidate | Public/private profile fields |
| FEA-091 | Contributor roles and attribution | Release 1 candidate | Explicit contribution records |
| FEA-092 | Organisation and affiliation records | Expansion | Verified/unverified distinction |
| FEA-093 | ORCID and ROR references | Expansion | External identifiers, not identity replacement |
| FEA-094 | Institutional publication portals | Expansion | Tenant/organisation configuration |
| FEA-095 | Editorial team spaces | Expansion | Role and task scope |
| FEA-096 | Institutional collections and repositories | Expansion | Metadata and deposit profiles |

## 9. Digital assets and rich media

| Feature ID | Capability | Priority | Notes |
|---|---|---|---|
| FEA-100 | Asset registry and deduplication | Release 1 candidate | Checksums and stable identity |
| FEA-101 | Image variants and responsive renditions | Release 1 candidate | Preserve originals |
| FEA-102 | Audio/video renditions | Expansion | Media metadata |
| FEA-103 | Captions and transcripts | Expansion | Human-reviewed quality |
| FEA-104 | Alt text and accessibility metadata | Release 1 candidate | Required where applicable |
| FEA-105 | Rights and consent metadata | Foundation | Asset-level controls |
| FEA-106 | Compound digital objects | Expansion | IIIF or other evaluated profile |
| FEA-107 | Media annotation and time-based references | Expansion | Anchored annotations |
| FEA-108 | Digital preservation package | Advanced | Fixity, events, formats and preservation metadata |

## 10. Domain packs and configuration

| Feature ID | Capability | Priority | Notes |
|---|---|---|---|
| FEA-110 | Domain pack manifest | Foundation | Stable ID, version, compatibility |
| FEA-111 | Schema and vocabulary packs | Foundation | Declarative |
| FEA-112 | Workflow and validation packs | Foundation | Declarative and testable |
| FEA-113 | Jurisdiction overlays | Expansion | Require expert validation |
| FEA-114 | Organisation-specific overlays | Expansion | Cannot weaken core controls |
| FEA-115 | Pack compatibility checker | Foundation | Dependency and schema validation |
| FEA-116 | Pack signing/trust registry | Expansion | Supply-chain controls |
| FEA-117 | Domain pack test harness | Foundation | Conformance before activation |
| FEA-118 | No-code domain configuration studio | Advanced | Guarded, versioned configuration editing |

## 11. Rights, compliance and records

| Feature ID | Capability | Priority | Notes |
|---|---|---|---|
| FEA-120 | Copyright and licence declarations | Foundation | Content and asset scope |
| FEA-121 | Consent and permission records | Expansion | Evidence and expiry |
| FEA-122 | Retention and disposal rules | Expansion | Jurisdiction/profile driven |
| FEA-123 | Legal hold | Expansion | Blocks prohibited deletion |
| FEA-124 | Data classification | Foundation | Public through highly restricted |
| FEA-125 | Privacy request workflows | Expansion | Access/export/correction/deletion |
| FEA-126 | Compliance evidence packs | Advanced | Evidence, controls and traceability, not certification |
| FEA-127 | Policy exception and appeal | Expansion | Attributable and time-bound |
| FEA-128 | Records export and preservation | Expansion | Durable formats and metadata |

## 12. AI and intelligence

| Feature ID | Capability | Priority | Notes |
|---|---|---|---|
| FEA-130 | Provider-independent AI interface | Foundation | Optional and replaceable |
| FEA-131 | AI metadata suggestions | Expansion | Human approval |
| FEA-132 | AI classification and extraction | Expansion | Confidence/provenance |
| FEA-133 | Summarisation and translation | Expansion | Source and target lineage |
| FEA-134 | Citation and reference assistance | Expansion | Not a guarantee of source accuracy |
| FEA-135 | Content question answering | Advanced | Answer with evidence boundaries |
| FEA-136 | AI evaluation harness | Foundation | Regression and model comparison |
| FEA-137 | AI disclosure and provenance | Foundation | Record assistance level |
| FEA-138 | Agentic workflow assistant | Advanced | Scoped tools, approvals and budgets |
| FEA-139 | Local/private inference | Advanced | Deployment-specific feasibility |

## 13. Collaboration and productivity

| Feature ID | Capability | Priority | Notes |
|---|---|---|---|
| FEA-140 | Comments and anchored annotations | Expansion | Stable node selectors |
| FEA-141 | Review assignments and notifications | Release 1 candidate | Basic workflow |
| FEA-142 | Task lists and deadlines | Expansion | Escalation policy |
| FEA-143 | Parallel approvals and quorum | Expansion | Policy-defined |
| FEA-144 | Document compare and merge | Expansion | Conflict-safe |
| FEA-145 | Content scheduling calendar | Expansion | Time zone and release constraints |
| FEA-146 | Workspace dashboards | Expansion | Role-based |

## 14. Integration and ecosystem

| Feature ID | Capability | Priority | Notes |
|---|---|---|---|
| FEA-150 | Versioned public API | Release 1 candidate | Contract-first |
| FEA-151 | Webhooks and events | Expansion | Signed, retryable, idempotent |
| FEA-152 | OIDC/OAuth identity adapter | Release 1 candidate | External authority |
| FEA-153 | LMS and education connectors | Expansion | LTI and vendor connectors evaluated separately |
| FEA-154 | ERP/CRM/ECM/DAM connectors | Expansion | Contracted adapters |
| FEA-155 | DOI/ORCID/ROR/Crossref adapters | Expansion | Eligibility and metadata rights |
| FEA-156 | OAI-PMH repository exchange | Expansion | Scholarly/repository use cases |
| FEA-157 | ActivityPub/federation adapter | Advanced | Protocol, moderation and abuse review |
| FEA-158 | Full content portability bundle | Foundation | Manifest, checksums, content, assets and provenance |
| FEA-159 | Import/export SDK | Advanced | Public, versioned and documented |

## 15. Enterprise and operational capabilities

| Feature ID | Capability | Priority | Notes |
|---|---|---|---|
| FEA-160 | Multi-tenant organisation model | Foundation | Isolation tested |
| FEA-161 | Dedicated tenant deployment | Expansion | Cost and operations |
| FEA-162 | On-premises/self-managed deployment | Advanced | Support and upgrade model |
| FEA-163 | Restricted-network/air-gapped profile | Advanced | Offline update and supply-chain controls |
| FEA-164 | Audit and operational dashboards | Release 1 candidate | Structured logs and events |
| FEA-165 | Backup and restore tooling | Release 1 candidate | Tested recovery |
| FEA-166 | Disaster recovery profile | Expansion | RTO/RPO set by customer requirements |
| FEA-167 | Cost and quota management | Expansion | Storage, conversion and AI usage |
| FEA-168 | Upgrade and migration manager | Expansion | Dry-run and rollback |
| FEA-169 | Feature flags and staged rollout | Release 1 candidate | Safe rollout and rollback |

## 16. High-value differentiators

The following are recommended as signature PUBLORE capabilities. They should be treated as product differentiators only after design and feasibility validation.

### 16.1 Transformation Fidelity Ledger

For every import/export, record preservation at the text, structure, semantics, assets, metadata, relationships, accessibility and presentation levels. Show explicit loss and unsupported features. This is more useful than a single conversion-success flag.

### 16.2 Content Provenance Graph

Connect source artefacts, authors, contributors, AI assistance, transformations, reviews, approvals, releases, corrections and derivatives. Users can inspect how an output came to exist.

### 16.3 Domain Pack Studio and Conformance Harness

Allow authorised domain experts to configure schemas, vocabularies, workflows, rules and templates. Validate pack compatibility, security, dependencies and sample documents before activation. Keep packs declarative by default.

### 16.4 Semantic Diff and Safe Reuse

Compare document meaning and structure, not only bytes. Show changed sections, broken references, impacted reused components and affected published versions before an update.

### 16.5 Portability and Exit Bundle

Export a complete, self-describing package containing canonical content, assets, metadata, identifiers, rights, revision history, relationships and provenance, with checksums and a manifest.

### 16.6 Translation Alignment

Maintain source/target section and node relationships, translation memory references, reviewer status and stale-segment detection. A source change should identify which translated segments need review.

### 16.7 Publication Evidence Pack

Generate an auditable bundle containing approved source revision, review decisions, rights declarations, validation results, accessibility checks, transformation reports, release metadata and output checksums.

### 16.8 Policy-Aware Knowledge Discovery

Search, recommendations and graph navigation must enforce the same access policy as the underlying content. Restricted content must not leak through snippets, facets, counts or inferred relationships.

### 16.9 Workflow Simulation

Allow a publication or organisation to simulate a workflow against sample scenarios before activating it. Detect dead ends, missing roles, circular transitions, unreachable states and separation-of-duty conflicts.

### 16.10 Preservation and Recovery

Maintain fixity checks, format identification, preservation events, export packages and verified restore exercises. Treat long-term access as a product capability, not a backup checkbox.

## 17. Trust, safety and moderation

| Feature ID | Capability | Priority | Notes |
|---|---|---|---|
| FEA-170 | Report content, profile or publication | Release 1 candidate | Reporter privacy and evidence controls |
| FEA-171 | Moderation queue and assignment | Release 1 candidate | Queue scope, priority and audit |
| FEA-172 | Spam, bot and abuse throttling | Release 1 candidate | Proportionate and configurable |
| FEA-173 | Policy-based warnings, restrictions and takedowns | Expansion | Reasoned, time-bound and appealable where appropriate |
| FEA-174 | Appeals and reinstatement workflow | Expansion | Independent review where policy requires |
| FEA-175 | Moderation transparency reporting | Expansion | Aggregate metrics without exposing private cases |
| FEA-176 | Automated moderation assistance | Expansion | Human oversight for high-impact decisions |
| FEA-177 | Repeat-abuse and coordinated-behaviour signals | Advanced | Privacy, accuracy and proportionality review |

## 18. Notifications and communication

| Feature ID | Capability | Priority | Notes |
|---|---|---|---|
| FEA-180 | Central notification orchestration | Release 1 candidate | Events from workflow and publishing modules |
| FEA-181 | In-app and email delivery adapters | Release 1 candidate | Provider-independent |
| FEA-182 | User channel preferences and consent | Release 1 candidate | Granular preferences and categories |
| FEA-183 | Localised templates | Expansion | Versioned templates with preview |
| FEA-184 | Retry, deduplication and delivery status | Release 1 candidate | Idempotency and dead-letter reporting |
| FEA-185 | Quiet hours and notification scheduling | Expansion | Time zone and locale aware |
| FEA-186 | Sensitive-content minimisation | Foundation | No leakage in previews or unauthorised channels |
| FEA-187 | SMS and push adapters | Advanced | Enabled only where consent, provider and jurisdiction allow |

## 19. Forms and structured data capture

| Feature ID | Capability | Priority | Notes |
|---|---|---|---|
| FEA-190 | Schema-driven form builder | Expansion | Reusable, versioned field definitions |
| FEA-191 | Conditional fields and validation | Expansion | Rules must be inspectable and testable |
| FEA-192 | Public and authenticated submission portals | Expansion | Tenant, consent and anti-spam controls |
| FEA-193 | Submission-to-workflow routing | Expansion | Link forms to review, case or approval processes |
| FEA-194 | Submission review and export | Expansion | Policy-controlled access and retention |
| FEA-195 | Form templates and domain pack integration | Advanced | Industry-specific reusable forms |
| FEA-196 | Data minimisation and retention automation | Expansion | Classification and policy evidence |

## 20. Community and audience engagement

| Feature ID | Capability | Priority | Notes |
|---|---|---|---|
| FEA-200 | Follow authors, publications and topics | Expansion | Preferences and consent |
| FEA-201 | Comments and anchored discussion | Release 1 candidate | Moderation, reporting and retention |
| FEA-202 | Reactions and appreciation signals | Expansion | Anti-abuse and privacy controls |
| FEA-203 | Bookmarks and reading lists | Release 1 candidate | User-controlled collections |
| FEA-204 | Community discussion spaces | Advanced | Moderated and publication-scoped |
| FEA-205 | Audience subscriptions and membership references | Advanced | External entitlement/payment integration |
| FEA-206 | Member-only and subscriber content access | Advanced | Access policy and external entitlements |
| FEA-207 | Creator/publication engagement analytics | Expansion | Privacy-aware and configurable |
| FEA-208 | Audience moderation preferences and controls | Expansion | User safety and community standards |

## 21. Workspace and portfolio management

| Feature ID | Capability | Priority | Notes |
|---|---|---|---|
| FEA-209 | Workspace, project, case and programme spaces | Release 1 candidate | Distinguish tenant, organisation and workspace |
| FEA-210 | Workspace templates and configurable hierarchy | Expansion | Industry-specific terminology and structure |
| FEA-211 | Workspace membership references and scoped access | Foundation | Consume approved external identity/authorisation claims |
| FEA-212 | Content and asset scoping by workspace | Release 1 candidate | Enforce policy at resource boundary |
| FEA-213 | Cross-workspace sharing and transfer | Expansion | Explicit, limited and audited |
| FEA-214 | Workspace closure, archive and transfer | Expansion | Retention and legal-hold aware |

## 22. Migration and portability

| Feature ID | Capability | Priority | Notes |
|---|---|---|---|
| FEA-215 | Source-system inventory and migration discovery | Foundation | Read-only inventory first |
| FEA-216 | Mapping rehearsal and dry-run | Foundation | Predict records, losses and exceptions before execution |
| FEA-217 | Resumable batch migration | Expansion | Idempotency, checkpoints and safe retries |
| FEA-218 | Reconciliation and exception report | Foundation | Counts, checksums, relationships and sampled content |
| FEA-219 | Complete exit/portability package | Foundation | Content, assets, metadata, rights, revisions and provenance |
| FEA-220 | Controlled source cutover and rollback plan | Expansion | No implicit source deletion or alteration |

## 23. Verified redaction and controlled disclosure

| Feature ID | Capability | Priority | Notes |
|---|---|---|---|
| FEA-221 | Redaction request and review workflow | Expansion | Reason, scope, authoriser and evidence |
| FEA-222 | Secure redaction of text, image and media content | Expansion | Preserve authoritative original under restricted access |
| FEA-223 | Hidden-content and metadata sanitisation | Foundation for regulated profiles | Include OCR, comments, embedded files and alternate layers |
| FEA-224 | Multi-format redaction verification | Foundation for disclosure profiles | Block export if residual content is detected |
| FEA-225 | Disclosure evidence package | Expansion | Redaction map, verifier version and output checksums |
| FEA-226 | Prompt-injection-resistant content processing | Foundation | Treat retrieved/imported content as untrusted data; scoped tools and adversarial tests |

## 24. Feature selection rule

A feature cannot enter an implementation phase without:

- User problem and target persona.
- Requirement IDs.
- Module owner.
- Domain applicability.
- Security/privacy/accessibility impact.
- Dependencies.
- Acceptance criteria.
- Test evidence plan.
- Cost and operational implications.
- Explicit priority and release gate.

## Related documents

- [Platform Structural Tree](../architecture/PLATFORM-STRUCTURAL-TREE.md)
- [Master Requirements Catalogue](MASTER-REQUIREMENTS-CATALOGUE.md)
- [Domain Pack Catalogue](DOMAIN-PACK-CATALOGUE.md)
- [Traceability Matrix](TRACEABILITY-MATRIX.md)
