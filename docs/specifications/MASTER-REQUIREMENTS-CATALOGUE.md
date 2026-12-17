# PUBLORE Master Requirements Catalogue

- **Status:** Proposed baseline for architecture review
- **Version:** 0.1
- **Last updated:** 2026-12-17
- **Purpose:** Establish stable, testable requirements for product, architecture, security, quality and operations.
- **Implementation status:** Not authorised

## 1. Requirement conventions

Requirement IDs are permanent traceability keys. Do not reuse a retired ID. If a requirement is split, superseded or withdrawn, record the relationship in the traceability matrix and decision log.

Priority:

- **P0 - Foundation invariant:** must be resolved in architecture and preserved from the first implementation.
- **P1 - Initial product release:** essential for a safe, useful initial vertical slice.
- **P2 - Product expansion:** important capability for broader industry and enterprise adoption.
- **P3 - Advanced/future:** valuable but requires separate business, technical or regulatory justification.

Requirement status:

- Proposed: not yet approved.
- Approved: accepted as a product requirement.
- Implemented: built, not necessarily verified.
- Verified: passed the specified acceptance evidence.
- Deferred: intentionally postponed with rationale.
- Rejected: explicitly excluded by decision.

The catalogue records proposed requirements, not a claim that they have been implemented.

### Architecture and boundary requirements (ARC)

| ID | Priority | Requirement |
|---|---|---|
| ARC-001 | P0 | The canonical structured content model shall be the managed source of truth; output files shall be derived artefacts unless explicitly designated as authoritative imports. |
| ARC-002 | P0 | Transformations shall preserve semantic and structural roles wherever the target format supports them. |
| ARC-003 | P0 | Unsupported or lossy transformations shall report the affected features and fidelity dimensions. |
| ARC-004 | P0 | Industry-specific variation shall be delivered through versioned domain packs and governed configuration rather than uncontrolled core forks. |
| ARC-005 | P0 | Every bounded context shall declare data ownership, authoritative records and non-ownership boundaries. |
| ARC-006 | P0 | Cross-system communication shall use documented, versioned and authorised contracts; direct access to another system's private database is prohibited. |
| ARC-007 | P0 | Optional AI and external intelligence services shall not be required for ordinary authoring, transformation or publishing. |
| ARC-008 | P0 | Security controls, tenant boundaries and non-overridable policy constraints shall apply to every module and domain pack. |
| ARC-009 | P0 | Human and automated decisions affecting authoritative content shall be attributable, reviewable and governed by policy. |
| ARC-010 | P0 | Content, assets, metadata, relationships, revisions and provenance shall be exportable through documented portability packages. |
| ARC-011 | P0 | Modules shall expose explicit contracts and dependencies; separate deployment services shall be created only when justified by operational evidence. |
| ARC-012 | P1 | Claims of standards compatibility, accessibility, compliance, fidelity or performance shall be supported by scoped evidence and versioned tests. |

## 2. Product and user requirements

| ID | Priority | Requirement |
|---|---|---|
| FR-001 | P0 | PUBLORE shall support individuals, teams, institutions and organisations through configurable operating profiles. |
| FR-002 | P0 | PUBLORE shall separate universal platform capabilities from industry-specific domain configuration. |
| FR-003 | P1 | Users shall be able to create, edit, save, preview and manage structured content. |
| FR-004 | P1 | Users shall be able to create public, private, internal, restricted and embargoed content according to policy. |
| FR-005 | P1 | Users shall be able to manage drafts, submissions, approved revisions and published releases as distinct lifecycle states. |
| FR-006 | P1 | Users shall be able to organise content using collections, series, categories, tags and controlled vocabularies. |
| FR-007 | P1 | Users shall be able to export their authorised content and associated metadata. |
| FR-008 | P2 | Organisations shall be able to configure their own publications, editorial teams, branding, templates and workflows. |
| FR-009 | P2 | Users shall be able to maintain author, contributor and organisation profile information with attribution. |
| FR-010 | P2 | Users shall be able to collaborate through comments, assignments, review tasks and controlled editing. |
| FR-011 | P2 | Administrators shall be able to configure domain packs without changing universal core code. |
| FR-012 | P3 | Users may publish through federated or distributed channels where an approved interoperability profile exists. |

## 3. Canonical content requirements

| ID | Priority | Requirement |
|---|---|---|
| DAT-001 | P0 | Every managed document shall have a stable identifier independent of its file name, path or output format. |
| DAT-002 | P0 | Every saved revision shall be immutable and shall identify its parent or branch relationship. |
| DAT-003 | P0 | The canonical model shall distinguish document identity, revision, content structure, semantics, metadata, presentation, rights and workflow state. |
| DAT-004 | P0 | Content shall be represented as typed, ordered nodes with stable node identifiers. |
| DAT-005 | P0 | Extensions shall be namespaced and shall preserve unknown elements where safe and technically possible. |
| DAT-006 | P1 | The model shall support text, headings, paragraphs, lists, tables, figures, images, media, equations, code, citations, references, notes and appendices. |
| DAT-007 | P1 | The model shall represent authors, contributors, affiliations, organisations, licences, rights, language and publication metadata. |
| DAT-008 | P1 | The model shall support references, citations, links, translations, derivatives, related content and external identifiers. |
| DAT-009 | P1 | Asset records shall identify checksum, media type, dimensions/duration where relevant, rights and rendition relationships. |
| DAT-010 | P2 | The model shall support structured data, datasets, data dictionaries, equations, charts, transcripts, time-based media and compound objects. |
| DAT-011 | P2 | The model shall support content reuse through stable references, dependency tracking and controlled variants. |
| DAT-012 | P2 | The model shall support multilingual and right-to-left content without flattening language or direction metadata. |
| DAT-013 | P3 | The model may support domain-specific object types for spatial, geospatial, engineering and other specialised content. |

## 4. Ingestion and transformation requirements

| ID | Priority | Requirement |
|---|---|---|
| TRN-001 | P0 | Every transformation shall record source, parser, mapping, canonical schema, renderer, target profile and options. |
| TRN-002 | P0 | A failed transformation shall preserve the original source artefact and shall not create a successful publication release. |
| TRN-003 | P0 | Unsupported, omitted or lossy features shall be reported explicitly. |
| TRN-004 | P0 | Fidelity shall be assessed across separate dimensions rather than a single opaque score. |
| TRN-005 | P1 | Initial format evaluation shall include HTML, Markdown, DOCX and PDF import/export paths. |
| TRN-006 | P1 | The transformation pipeline shall include file identification, quarantine, parsing, intermediate representation, canonical mapping and validation. |
| TRN-007 | P1 | Heavy transformation and batch jobs shall be asynchronous, observable and safely retryable. |
| TRN-008 | P1 | Transformation jobs shall be idempotent for the same source, versions, mapping profile and options where deterministic output is expected. |
| TRN-009 | P1 | The system shall generate a validation and fidelity report for each completed conversion. |
| TRN-010 | P2 | The system shall evaluate JATS, DITA, DocBook, EPUB, TEI and other domain-specific interchange adapters. |
| TRN-011 | P2 | The system shall support batch import, export, migration and conversion with resumable job status. |
| TRN-012 | P2 | The system shall support visual and semantic comparison between source and transformed outputs. |
| TRN-013 | P3 | The system may support advanced OCR, handwriting recognition and multimodal extraction through isolated adapters. |
| TRN-014 | P3 | The system may support layout reconstruction and specialised engineering drawing/document exchange after format-specific feasibility review. |

## 5. Publishing and editorial requirements

| ID | Priority | Requirement |
|---|---|---|
| PUB-001 | P0 | Public release shall require an explicit publication decision and immutable release record. |
| PUB-002 | P0 | A release shall bind the approved document revision, metadata snapshot, rights/policy decision, channel and output artefacts. |
| PUB-003 | P1 | The platform shall support articles, pages, reports and collections as initial publication types. |
| PUB-004 | P1 | The platform shall support draft, review, approval, scheduled publication, publication and withdrawal states. |
| PUB-005 | P1 | The platform shall provide public URLs and metadata for public content, without exposing private content. |
| PUB-006 | P2 | The platform shall support journals, issues, volumes, editions, books, series and multi-author publications. |
| PUB-007 | P2 | The editorial system shall support screening, assignment, review rounds, author responses and recorded decisions. |
| PUB-008 | P2 | The platform shall support configurable single-anonymous, double-anonymous and open review models where selected by a publication. |
| PUB-009 | P2 | The platform shall record conflicts of interest and reviewer declarations where required by workflow. |
| PUB-010 | P2 | Corrections, withdrawals and retractions shall retain a public or policy-appropriate record of the affected release and reason. |
| PUB-011 | P2 | The platform shall support RSS/Atom/JSON Feed, sitemap and structured metadata profiles where applicable. |
| PUB-012 | P3 | The platform may support DOI/ISBN/ISSN registration or deposit through approved providers and eligibility checks. |
| PUB-013 | P3 | The platform may support federated distribution through a separately assessed protocol profile. |

## 6. Domain-pack requirements

| ID | Priority | Requirement |
|---|---|---|
| DOM-001 | P0 | Every domain pack shall have a manifest, stable identifier, version and compatibility declaration. |
| DOM-002 | P0 | A domain pack shall be declarative by default and shall not execute arbitrary code. |
| DOM-003 | P0 | Core security and privacy invariants shall not be weakened by domain, jurisdiction or organisation configuration. |
| DOM-004 | P1 | Packs shall define content types, schemas, metadata profiles, vocabularies, validation rules and output profiles. |
| DOM-005 | P1 | Packs shall be independently testable against a published compatibility contract. |
| DOM-006 | P1 | Packs shall declare dependencies, version constraints, licence, provenance and trust status. |
| DOM-007 | P2 | Packs shall support layered jurisdiction and organisation overlays. |
| DOM-008 | P2 | Pack updates shall include compatibility and migration impact reports. |
| DOM-009 | P2 | An organisation shall be able to create private extensions without changing the universal core. |
| DOM-010 | P3 | A reviewed extension SDK may support sandboxed executable extensions with signed packages and permission grants. |

## 7. Workflow, governance and rights requirements

| ID | Priority | Requirement |
|---|---|---|
| WFL-001 | P0 | Workflow state shall be separate from canonical document content. |
| WFL-002 | P0 | Each workflow definition shall be versioned; active instances shall remain associated with their starting version unless migrated explicitly. |
| WFL-003 | P1 | Workflows shall support assignment, review, approval, return for revision, rejection and escalation. |
| WFL-004 | P1 | Sensitive workflows shall support separation of duties and prevent prohibited self-approval. |
| WFL-005 | P2 | Workflows shall support parallel tasks, quorum rules, deadlines, delegation and exception paths. |
| GOV-001 | P0 | Sensitive operations shall record actor, action, target, time, reason and outcome in an audit trail. |
| GOV-002 | P0 | Content ownership, contributor attribution and decision responsibility shall be traceable. |
| GOV-003 | P1 | Rights, licence, consent and embargo metadata shall be represented and visible to authorised users. |
| GOV-004 | P1 | Retention and deletion rules shall be configurable by policy and jurisdiction. |
| GOV-005 | P2 | Legal hold and preservation locks shall prevent prohibited disposal. |
| GOV-006 | P2 | The platform shall support correction, retraction, appeal and policy-exception records. |
| GOV-007 | P3 | Digital signature and trusted timestamp integrations may be added after jurisdictional and cryptographic review. |

## 8. Security, privacy and tenancy requirements

| ID | Priority | Requirement |
|---|---|---|
| SEC-001 | P0 | Access shall be denied by default unless an applicable policy grants permission. |
| SEC-002 | P0 | Authorisation shall be checked at the resource/action boundary, not only at the user interface or API gateway. |
| SEC-003 | P0 | Tenant and organisation isolation shall be tested against cross-tenant access attempts. |
| SEC-004 | P0 | Draft and unpublished content shall be private by default. |
| SEC-005 | P0 | Untrusted document parsing and media processing shall run with resource limits and isolation appropriate to risk. |
| SEC-006 | P1 | Uploads shall be validated, quarantined and scanned before trusted use. |
| SEC-007 | P1 | Secrets shall be held outside source control and exposed only to authorised runtime components. |
| SEC-008 | P1 | Sensitive actions and integration calls shall be auditable. |
| SEC-009 | P1 | APIs shall implement authentication, authorisation, rate limiting, input validation and abuse controls. |
| SEC-010 | P2 | Deployments shall support configurable data residency and tenant-specific encryption/key options where required. |
| SEC-011 | P2 | Privacy workflows shall support access, correction, export and deletion requests where legally applicable. |
| SEC-012 | P2 | Security testing shall include threat modelling, dependency scanning and penetration testing before production. |

## 9. Intelligence and automation requirements

| ID | Priority | Requirement |
|---|---|---|
| AI-001 | P0 | AI shall be optional and must not be required for basic authoring, conversion or publishing. |
| AI-002 | P0 | AI-generated or AI-modified suggestions shall be distinguishable from authoritative human-approved content. |
| AI-003 | P1 | AI requests shall respect tenant, sensitivity, data-residency and provider-use policies. |
| AI-004 | P1 | AI-assisted content changes shall be reviewable and attributable before becoming authoritative. |
| AI-005 | P2 | The platform shall support provider-independent adapters and local/private models where technically appropriate. |
| AI-006 | P2 | AI evaluations shall record model/provider versions, test sets and quality findings. |
| AI-007 | P2 | High-impact or regulated decisions shall require human review unless a separately approved lawful policy states otherwise. |
| AI-008 | P3 | The platform may support agentic workflow assistance with scoped tools, budgets, approvals and audit trails. |
| AI-009 | P0 | Untrusted content, attachments and retrieved documents shall be treated as data rather than executable instructions; AI tools shall use scoped permissions, explicit tool approval and prompt-injection controls. |

## 10. Search, knowledge and discovery requirements

| ID | Priority | Requirement |
|---|---|---|
| KNO-001 | P1 | Public and authorised users shall be able to search content using full-text and metadata fields. |
| KNO-002 | P1 | Search results shall enforce current access policy and must not disclose restricted metadata. |
| KNO-003 | P2 | Search shall support facets, multilingual analysis and configurable relevance profiles. |
| KNO-004 | P2 | Content relationships shall support related-content navigation and graph queries. |
| KNO-005 | P2 | Recommendations shall be explainable at a user-facing level and respect privacy and access rules. |
| KNO-006 | P3 | Knowledge graph inference may be supported with explicit source, confidence and provenance labels. |

## 11. Internationalisation and accessibility requirements

| ID | Priority | Requirement |
|---|---|---|
| I18N-001 | P0 | The content model shall use Unicode and preserve language and direction metadata. |
| I18N-002 | P1 | User interfaces shall support localisation of labels, dates, numbers, time zones and pluralisation. |
| I18N-003 | P1 | The architecture shall support right-to-left and mixed-direction content. |
| I18N-004 | P1 | Published experiences shall target WCAG 2.2 AA unless a stricter applicable profile is required. |
| I18N-005 | P1 | Images, audio, video and interactive content shall support appropriate accessible alternatives. |
| I18N-006 | P2 | Translation workflows shall preserve source/target alignment and revision lineage. |
| I18N-007 | P2 | Domain packs shall be localisable without forking core schemas. |

## 12. Interoperability requirements

| ID | Priority | Requirement |
|---|---|---|
| INT-001 | P0 | External interfaces shall be documented, versioned and owned. |
| INT-002 | P0 | No integration shall require direct access to another system's internal database. |
| INT-003 | P1 | APIs shall publish machine-readable contracts and a versioning/deprecation policy. |
| INT-004 | P1 | Mutating API operations shall support idempotency where duplicate delivery is possible. |
| INT-005 | P1 | Webhooks/events shall be authenticated, retryable and replay-safe. |
| INT-006 | P1 | Import/export packages shall include manifests, checksums and validation reports. |
| INT-007 | P2 | The platform shall evaluate connectors for LMS, repository, DAM, CMS, ECM, ERP and CRM systems. |
| INT-008 | P2 | The platform shall support external scholarly, organisational and publication identifiers where relevant. |
| INT-009 | P3 | Federation protocols shall be implemented only after security, abuse and moderation review. |

## 13. Operational and quality requirements

| ID | Priority | Requirement |
|---|---|---|
| OPS-001 | P0 | Every asynchronous job shall expose state, progress or stage, outcome and safe retry behaviour. |
| OPS-002 | P0 | Logs shall avoid secrets and unnecessary personal or document content. |
| OPS-003 | P1 | The platform shall expose health, metrics, structured logs and trace correlation. |
| OPS-004 | P1 | Backup and restore shall be tested, not merely configured. |
| OPS-005 | P1 | Release procedures shall support rollback and data migration safety. |
| OPS-006 | P1 | Search indexes and other derived projections shall be rebuildable from authoritative records. |
| OPS-007 | P2 | Performance, availability, recovery, retention and service objectives shall be quantified before production. |
| OPS-008 | P2 | The system shall support capacity planning for storage, conversion, media, search and AI cost. |
| OPS-009 | P2 | Upgrade compatibility shall be tested for core schemas, domain packs and transformation adapters. |
| OPS-010 | P3 | Restricted-network and air-gapped deployment profiles may be supported after operational assessment. |

## 14. Notifications and communication requirements

| ID | Priority | Requirement |
|---|---|---|
| COM-001 | P1 | Workflow and publication events shall use a central notification orchestration contract rather than sending ad hoc messages from domain modules. |
| COM-002 | P1 | Users shall be able to manage channel preferences and permitted notification categories. |
| COM-003 | P1 | Notification delivery shall support retry, deduplication, delivery status and failure reporting. |
| COM-004 | P1 | Notifications shall respect consent, quiet hours, locale and tenant policy where applicable. |
| COM-005 | P0 | Sensitive or restricted content shall not be disclosed in notification subjects, previews or payloads unless the recipient/channel is authorised. |
| COM-006 | P2 | Templates shall be versioned and localisable, with preview and approval controls. |
| COM-007 | P2 | Delivery adapters shall be replaceable and shall not make a specific messaging provider mandatory. |

## 15. Trust, safety and moderation requirements

| ID | Priority | Requirement |
|---|---|---|
| TRU-001 | P0 | Public content and accounts shall have a report and escalation path. |
| TRU-002 | P1 | Moderation actions shall be attributable, reasoned, time-stamped and auditable. |
| TRU-003 | P1 | The platform shall support spam, abuse and automated traffic controls proportionate to risk. |
| TRU-004 | P1 | Moderation policy shall be versioned and configurable by publication/domain within core safety limits. |
| TRU-005 | P1 | Users shall have an appeal or review path for significant restrictions where applicable. |
| TRU-006 | P1 | Moderation queues shall support assignment, prioritisation, evidence and escalation. |
| TRU-007 | P1 | Automated moderation signals shall be distinguishable from human decisions; high-impact actions require a defined review policy. |
| TRU-008 | P2 | The system shall support transparency reporting and aggregate moderation metrics without exposing reporters or private cases. |
| TRU-009 | P2 | Coordinated abuse, repeat violations and ban evasion signals may be recorded with privacy and proportionality controls. |

## 16. Controlled redaction and disclosure requirements

| ID | Priority | Requirement |
|---|---|---|
| GOV-008 | P0 | Redaction shall create a governed derivative without altering or broadening access to the authoritative original. |
| SEC-013 | P0 | Redaction verification shall check extracted text, OCR layers, images, annotations, comments, hidden metadata, embedded files and all relevant generated output formats before disclosure. |
| TRN-015 | P0 | A failed or incomplete redaction verification shall block the disclosure/export operation and produce an auditable failure report. |

## 17. Workspace and portfolio requirements

| ID | Priority | Requirement |
|---|---|---|
| WKS-001 | P0 | PUBLORE shall distinguish tenant, organisation, workspace, project/case/programme and publication/collection concepts. |
| WKS-002 | P1 | Authorised organisations shall be able to create workspace, project, case, programme or engagement containers using configurable profiles. |
| WKS-003 | P1 | Workspace membership and role claims shall be obtained through approved identity/authorisation contracts; PUBLORE shall not manage external credentials. |
| WKS-004 | P1 | Workspaces shall define content, asset, workflow and configuration scope without weakening tenant isolation. |
| WKS-005 | P2 | Workspaces shall support reusable templates, lifecycle, closure, archival and transfer rules. |
| WKS-006 | P1 | Cross-workspace sharing shall be explicit, policy-evaluated, limited in scope and auditable. |
| WKS-007 | P2 | Workspace/project structures shall support domain-specific labels and hierarchies without changing core security boundaries. |

## 18. Migration and portability requirements

| ID | Priority | Requirement |
|---|---|---|
| MIG-001 | P0 | Every migration shall have an approved plan identifying source/target, scope, ownership, mappings, expected counts, dependencies and rollback/cutover approach. |
| MIG-002 | P1 | Migration shall provide a read-only source inventory and dry-run before execution. |
| MIG-003 | P1 | Mapping and transformation versions shall be recorded for every migrated object. |
| MIG-004 | P0 | Migration jobs shall be resumable and idempotent where technically possible, with duplicate and conflict handling. |
| MIG-005 | P0 | Migration shall reconcile record counts, checksums, relationships, metadata and sampled content before acceptance. |
| MIG-006 | P0 | Importing from a source system shall not delete or mutate source records; source decommissioning requires separate explicit authorisation. |
| MIG-007 | P1 | A complete exit package shall include content, metadata, assets, relationships, revisions, identifiers, rights, provenance and checksums. |
| MIG-008 | P2 | Migration reports shall expose losses, unresolved references, errors, exceptions and acceptance status. |

## 19. Forms and structured data capture requirements

| ID | Priority | Requirement |
|---|---|---|
| FORM-001 | P1 | Authorised users shall be able to define versioned, schema-driven forms for structured information capture. |
| FORM-002 | P1 | Forms shall support typed fields, required/optional rules, constraints, conditional logic and accessible labels. |
| FORM-003 | P1 | Every accepted submission shall identify the exact form version and validation result used. |
| FORM-004 | P1 | Form submissions shall be linkable to workflow instances and canonical content records without conflating form definitions with submitted data. |
| FORM-005 | P0 | Forms and submissions shall support data classification, consent/privacy evidence and explicit access controls. |
| FORM-006 | P2 | Authorised users shall be able to review, export and retain submissions according to configured policy. |
| FORM-007 | P1 | Retention, deletion and legal-hold policies shall apply to form submissions and attached files. |
| FORM-008 | P1 | Public forms shall use proportionate spam and abuse controls. |

## 20. Community and audience requirements

| ID | Priority | Requirement |
|---|---|---|
| CMM-001 | P2 | Users may follow authors, publications and topics subject to privacy and notification preferences. |
| CMM-002 | P1 | Publications may enable comments and anchored discussion with visibility and moderation controls. |
| CMM-003 | P2 | Community features may support reactions, bookmarks, reading lists and discussion spaces. |
| CMM-004 | P2 | Audience subscriptions and membership references shall use explicit entitlement contracts and shall not create an unapproved payment or billing authority. |
| CMM-005 | P1 | Community content shall support reporting, moderation, appeal and retention through the trust/safety workflow. |
| CMM-006 | P1 | Community interactions shall not grant access to restricted source content or reveal private author/reviewer data. |
| CMM-007 | P2 | Organisations shall be able to configure community features by publication, audience and jurisdiction. |
| CMM-008 | P1 | Engagement analytics shall be privacy-aware, configurable and distinguish aggregated metrics from identifiable activity. |

## 21. Quality evidence requirements

| ID | Priority | Requirement |
|---|---|---|
| QUA-001 | P0 | Validation results shall identify the rule/profile version, severity, affected content location, outcome and timestamp. |
| QUA-002 | P1 | Quality reports shall provide actionable findings and distinguish errors, warnings, informational notices and unsupported features. |
| QUA-003 | P0 | Validation and quality checks shall not silently modify authoritative content. Suggested corrections require an explicit revision action. |
| QUA-004 | P1 | Critical parsers, mappings, renderers, workflows and domain packs shall have versioned regression fixtures. |
| QUA-005 | P1 | Quality evidence shall be retained with the relevant transformation, submission or publication release where required by policy. |

## 22. Acceptance evidence

No requirement is Verified without evidence. Evidence may include:

- Test case and result.
- Contract validation report.
- Threat model and security test.
- Accessibility audit with manual evaluation.
- Transformation fixture and fidelity report.
- Recovery exercise result.
- Performance/load test.
- Domain-pack conformance report.
- Migration/portability exercise.
- Approved human acceptance record.

## Related documents

- [Master Architecture](../architecture/MASTER-ARCHITECTURE.md)
- [Platform Structural Tree](../architecture/PLATFORM-STRUCTURAL-TREE.md)
- [Universal Feature Catalogue](UNIVERSAL-FEATURE-CATALOGUE.md)
- [Traceability Matrix](TRACEABILITY-MATRIX.md)
- [Master Implementation Plan](../roadmap/MASTER-IMPLEMENTATION-PLAN.md)
