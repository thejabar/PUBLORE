# PUBLORE Architecture Design Reviews

- **Status:** Initial design review prepared; human approval pending
- **Version:** 0.1
- **Last updated:** 2026-12-17
- **Purpose:** Record cross-disciplinary architecture review coverage and outstanding validation.
- **Implementation status:** Not authorised

## 1. Review statement

This document defines ten independent review lenses for the proposed architecture. These are design reviews, not implementation tests, external audits, legal opinions or certifications.

The reviews identify the questions and evidence required before architecture approval. A review cannot be marked fully Passed until its evidence exists. The added modules and controls expand the initial design scope and must be incorporated into P1 detailed design.

## 2. Review 1 - Product and user coverage

**Scope:** personas, use cases, workflows, public and private publication, enterprise content.

Checks:
- Individual and organisational use cases are separated.
- Public, internal, restricted and embargoed content are supported.
- User outcomes map to modules and requirements.
- Core publishing does not depend on optional intelligence.
- Initial product slice is bounded.

**Initial assessment:** Proposed coverage is broad. Customer research and prioritisation remain outstanding.

**Status:** Pass with open validation.

## 3. Review 2 - Content model and document semantics

**Scope:** canonical model, nodes, revisions, assets, metadata, relationships and schema evolution.

Checks:
- Stable identity and immutable revisions.
- Separation of semantics and presentation.
- Unknown-node preservation.
- Mixed-language and RTL support.
- Structured data and compound objects.
- Extensibility and schema migration.

**Initial assessment:** Architectural principles are defined. Concrete schema, ID policy, extension namespace and migration design remain to be specified in P1.

**Status:** Pass with open design work.

## 4. Review 3 - Transformation and document fidelity

**Scope:** parsing, intermediate representation, mapping, rendering, validation and fidelity reports.

Checks:
- Parsers are isolated and resource limited.
- Mapping and renderer versions are recorded.
- Loss and unsupported content are visible.
- Round-trip testing is multidimensional.
- Deterministic replay is possible where expected.
- PDF and complex layout limitations are explicit.

**Initial assessment:** Pipeline and fidelity model are defined. Representative document corpus and format feature matrices are still required.

**Status:** Pass with open test evidence.

## 5. Review 4 - Domain pack universality

**Scope:** declarative pack manifests, profiles, layering, compatibility and industry variation.

Checks:
- Core constraints cannot be weakened.
- Domain rules are declarative and reviewable.
- Jurisdiction and organisation overlays are distinct.
- Packs have versioning and compatibility tests.
- Two contrasting domain packs can use the same core.

**Initial assessment:** Framework is defined. The proposed pack catalogue and first two pack definitions need expert validation.

**Status:** Pass with open prioritisation.

## 6. Review 5 - Publishing, editorial and trust/safety

**Scope:** public publishing, scholarly review, enterprise controlled documents, moderation, corrections and retractions.

Checks:
- Draft, workflow and released revision are distinct.
- Public release has explicit approval.
- Review confidentiality is preserved.
- Correction/retraction lineage is maintained.
- Reporting, abuse prevention, moderation and appeals exist.
- Notifications respect preferences and disclosure controls.

**Initial assessment:** Publishing and workflow coverage is defined. Trust/safety, notification, forms/data capture and community/audience modules are now included in the structural tree and module catalogue. Detailed policies, form data classification, community moderation and abuse threat models remain open.

**Status:** Pass with open design work.

## 7. Review 6 - Security, privacy and data governance

**Scope:** tenant isolation, resource permissions, upload processing, AI data handling, retention, privacy and audit.

Checks:
- Deny-by-default resource/action policy.
- Tenant isolation across database, storage, search, jobs and caches.
- Secure parsing and file quarantine.
- Data classification and residency.
- Secret and key management.
- Retention, legal hold and deletion.
- AI provider data controls.
- Threat modelling and incident response.

**Initial assessment:** Baseline principles are defined. Deployment-specific threat model, privacy assessment and measurable security requirements remain open.

**Status:** Pass with open evidence.

## 8. Review 7 - Standards and interoperability

**Scope:** JATS, DITA, DocBook, TEI, Schema.org, PROV, IIIF, OpenAPI, JSON Schema, WCAG and federation.

Checks:
- Standards are applied by use case.
- Exact versions and conformance levels are pinned.
- Mapping to canonical model is documented.
- Licences and external service terms are reviewed.
- Draft protocols are not treated as stable standards.
- Contract testing and deprecation policies exist.

**Initial assessment:** A standards adoption matrix has been added with cautious adoption states. Detailed conformance profiles and legal review remain open.

**Status:** Pass with open implementation evidence.

## 9. Review 8 - Globalisation and accessibility

**Scope:** Unicode, RTL, mixed-direction, localization, translation alignment, accessible authoring and output.

Checks:
- Language and script metadata are preserved.
- RTL and mixed-direction use cases are tested.
- Locale formats are separate from canonical storage.
- Translations retain source lineage.
- WCAG target includes manual testing.
- Accessible output is checked, not merely promised.

**Initial assessment:** Cross-cutting requirements are specified. Representative locale tests, assistive-technology review and user validation remain outstanding.

**Status:** Pass with open test evidence.

## 10. Review 9 - Deployment, resilience and operations

**Scope:** modularity, tenancy, storage, jobs, backup, observability, recovery and cost.

Checks:
- Modular monolith is preferred unless evidence supports service extraction.
- Authoritative and derived data stores are distinguished.
- Jobs are retryable/idempotent.
- Outages degrade safely.
- Backup restoration is tested.
- Deployment profiles are evaluated against cost and support.
- Production objectives are quantified before release.

**Initial assessment:** Logical deployment model and failure behaviour are defined. Stack, hosting, SLO, RTO/RPO and cost targets remain open decisions.

**Status:** Pass with open decisions.

## 11. Review 10 - Traceability and long-term evolution

**Scope:** A-Z invariants, module IDs, requirement IDs, work packages, tests and evidence.

Checks:
- A-Z maps to architecture invariants.
- Modules have stable ownership IDs.
- Requirements have unique IDs.
- Features trace to requirements.
- Work packages trace to modules.
- Tests trace to requirements.
- Changes include compatibility and migration analysis.
- Public/private publication review is mandatory.

**Initial assessment:** Traceability structure is defined across architecture, requirements, features and roadmap. The notifications, trust/safety, forms and community modules have been added to the structural tree and traceability matrix. Other P1 gaps remain open.

**Status:** Pass with required tree reconciliation.

## 12. Consolidated architecture gaps

| Gap ID | Gap | Priority | Required action |
|---|---|---|---|
| ADG-001 | Structural tree must include COM-000 notifications and TRU-000 trust/safety | P1 | Resolved in Platform Structural Tree v0.1 and Traceability Matrix v0.1; retain IDs in all future module planning |
| ADG-002 | Concrete canonical schema and node type registry not yet defined | P1 | Specify schema v0.1 and migration policy |
| ADG-003 | Representative document corpus and format capability matrix absent | P1 | Build a format fixture inventory before parser implementation |
| ADG-004 | Stack, runtime and first deployment profile are open | P1 | Complete workload and environment assessment |
| ADG-005 | Tenant threat model and privacy impact analysis are conceptual | P1 | Produce threat model for selected deployment profile |
| ADG-006 | Initial domain pack priority requires user/market validation | P1 | Validate first two domain packs with domain experts |
| ADG-007 | Measurable performance, availability, recovery and cost targets are not set | P1 | Define workloads and SLO/RTO/RPO in P1 |
| ADG-008 | Collaboration conflict/merge strategy is not designed | P2 | Specify concurrency model before collaborative editing |
| ADG-009 | Rights, consent, legal hold and retention need jurisdiction-specific review | P2 | Define jurisdictional scope and expert review |
| ADG-010 | Federation/ActivityPub has operational moderation and abuse implications | P3 | Keep optional pending dedicated assessment |
| ADG-011 | Executable extensions add supply-chain and sandbox risks | P3 | Keep packs declarative; defer executable SDK |
| ADG-012 | Public/private and enterprise deployment support matrix not yet costed | P2 | Conduct operational and commercial feasibility study |
| ADG-013 | Workspace, project, case and tenant semantics need a concrete scope and membership model | P1 | Specify the workspace hierarchy, ownership and sharing model without weakening tenant isolation |
| ADG-014 | Migration/portability needs source inventory, dry-run, reconciliation and non-destructive cutover evidence | P1 | Specify migration package manifests, idempotency, checkpoints, reconciliation and cutover acceptance |
| ADG-015 | Redaction requires multi-format verification beyond visual overlays | P1 | Define format-specific residual-content tests for extracted text, OCR, metadata, images, comments, attachments and rendered outputs |
| ADG-016 | AI prompt-injection risks from imported/retrieved content need operational controls | P1 | Threat-model content-to-instruction boundaries, retrieval isolation, tool permissions, output validation and adversarial fixtures

## 13. Architecture review disposition

**Disposition: Ready for owner review as a proposed architecture baseline; not approved for implementation. ADG-001 has been reconciled. ADG-013 to ADG-016 are newly identified P1 design tasks. Other listed P1/P2/P3 gaps remain open until their required evidence is produced.**

The architecture has enough structure to conduct a formal product and architecture review. It is not yet a build-ready specification. The P1 gaps above must be resolved before implementation is considered.

## Related documents

- [Master Architecture](../architecture/MASTER-ARCHITECTURE.md)
- [Platform Structural Tree](../architecture/PLATFORM-STRUCTURAL-TREE.md)
- [Architecture Decision Register](../architecture/ARCHITECTURE-DECISION-REGISTER.md)
- [Master Implementation Plan](../roadmap/MASTER-IMPLEMENTATION-PLAN.md)
- [Traceability Matrix](../specifications/TRACEABILITY-MATRIX.md)
