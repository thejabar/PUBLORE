# PUBLORE A–Z Architecture Invariants

- **Status:** Proposed normative design rules
- **Version:** 0.1
- **Last updated:** 2026-12-17
- **Purpose:** Make the A–Z manifesto executable as architecture constraints, requirement groups and verification obligations.
- **Implementation status:** Not authorised

## 1. Rule

The A–Z model is the primary architecture and governance spine of PUBLORE. Each letter in the manifesto has:

- A stable architectural invariant.
- A set of owning module groups.
- A requirement family.
- A verification obligation.
- A change-control implication.

A proposal is not complete merely because it mentions an A–Z topic. It must show how the relevant invariant is satisfied and tested.

## 2. A–Z architecture matrix

| Letter | Manifesto principle | Architecture invariant | Primary modules | Requirement family | Verification |
|---|---|---|---|---|---|
| A | Authority of content | Every content object, revision, asset and release has a stable identity, owner and authoritative record. | CORE, PUB, DAM, RGT | DAT-001, DAT-002, GOV-002 | Identity/ownership tests; orphan detection |
| B | Boundaries that protect | Bounded contexts have explicit data ownership and communicate only through contracts. | All contexts, EXT, OPS | INT-001, INT-002, SEC-002 | Dependency graph and contract tests |
| C | Canonical content model | Meaning, structure, metadata, presentation hints and relationships are represented separately. | CORE, FRM | DAT-003 to DAT-005, FORM-001, FORM-004 | Schema and semantic round-trip tests |
| D | Domain packs | Industry variation is delivered through versioned, declarative, layered configuration. | DOM, CORE, WFL, VAL | DOM-001 to DOM-009 | Pack conformance and compatibility tests |
| E | Editorial integrity | Editorial states, decisions, reviewer activity and publication approval are auditable and attributable. | EDT, WFL, PUB, AUD, TRU, COM, CMM | PUB-007 to PUB-010, WFL-003, WFL-004, TRU-002, TRU-006 | Workflow transition and separation-of-duty tests |
| F | Formats are outputs, not prisons | Import/export adapters map between formats and the canonical model; no output format owns source meaning. | ING, TRN, CORE | TRN-001 to TRN-009 | Multi-format round-trip/fidelity tests |
| G | Governance by design | Policies, permissions, retention, rights, audit and review controls are enforced at domain boundaries. | WFL, RGT, OPS, AUD, TRU, FRM, CMM | GOV-001 to GOV-007, WFL-001, WFL-002 | Policy, audit and retention tests |
| H | Human and machine readability | Content is semantically structured, accessible and machine-processable, with language and modality information. | CORE, VAL, EXP, DAM, FRM | DAT-006, I18N-001 to I18N-005, FORM-002 | Accessibility and parser tests |
| I | Interoperability | External exchange is contract-based, versioned, minimal, authenticated and recoverable. | EXT, TRN, CORE | INT-001 to INT-009 | Contract, replay and compatibility tests |
| J | Journeys, not just files | Lifecycle state and transitions are modelled independently from binary artefacts. | WFL, PUB, CORE, EDT, FRM | PUB-001 to PUB-004, WFL-001 to WFL-003, FORM-003, FORM-004 | Lifecycle acceptance tests |
| K | Knowledge that compounds | Content relationships and discovery are first-class, permission-aware and provenance-bearing. | KNO, CORE, OBS, CMM | KNO-001 to KNO-006, CMM-001, CMM-003 | Relationship integrity and search isolation tests |
| L | Longevity | Content, metadata, rights and provenance can be exported and preserved independently of a specific UI or vendor. | CORE, TRN, DAM, RGT | DAT-010, GOV-004, GOV-005, OPS-004 | Full export/import and preservation tests |
| M | Modularity | Modules expose stable contracts and can evolve independently within compatibility rules. | All modules | DOM-005, DOM-008, INT-001 | Dependency, contract and architecture fitness tests |
| N | No lock-in by design | Documented export packages include content, metadata, assets, links, versions and provenance. | CORE, TRN, PUB | DAT-010, INT-006, TRN-003 | Exit/export completeness tests |
| O | Open standards first | Standards are adopted selectively through a documented fit, version and conformance decision. | TRN, EXT, DOM | INT-003, INT-007, INT-008, TRN-010 | Standards-specific validation suites |
| P | Publishing with purpose | A release binds an approved revision to metadata, policy, channel and output artefacts. | PUB, WFL, CORE, CMM | PUB-001 to PUB-013, CMM-001, CMM-004, CMM-007 | Immutable release consistency tests |
| Q | Quality you can verify | Validation results, warnings, accessibility and fidelity evidence are reproducible and inspectable. | VAL, TRN, OBS | TRN-003, TRN-004, TRN-009, OPS-001 | Deterministic fixtures and evidence tests |
| R | Reuse without chaos | Reusable content has explicit references, dependency tracking, variants and impact analysis. | CORE, CNT, KNO | DAT-008, DAT-011 | Reuse, dependency and update tests |
| S | Security and privacy | Every operation applies least privilege, tenant isolation, data classification and auditable access. | OPS, RGT, EXT, COM, TRU, FRM, CMM, all domains | SEC-001 to SEC-012, GOV-003 to GOV-005, COM-005, TRU-001 to TRU-009, FORM-005 to FORM-008, CMM-005, CMM-006, CMM-008 | Security and tenant isolation suites |
| T | Transformation as a core capability | Transformations are versioned, reproducible jobs with visible inputs, outputs and loss reports. | ING, TRN, VAL, CORE | TRN-001 to TRN-014 | Replay and fidelity tests |
| U | Universal, not generic | Domain-specific semantics are explicit and extensible without corrupting the universal core. | DOM, CORE, WFL, VAL | DOM-001 to DOM-009, FR-001, FR-002 | Independent domain-pack conformance |
| V | Versioning with honesty | Drafts, branches, released snapshots, corrections, retractions and derivatives are distinct states/records. | CORE, PUB, EDT, AUD | DAT-002, PUB-002, PUB-010 | Revision graph and release immutability tests |
| W | Workflow that fits reality | Workflows support parallel tasks, returns, exceptions, deadlines, delegation and version-pinned instances. | WFL, EDT, PUB, COM, FRM | WFL-001 to WFL-005, COM-001 to COM-007, FORM-003, FORM-004 | Concurrency and exception-path tests |
| X | eXchange through contracts | Every integration declares data owner, scope, version, trust, idempotency, retry and failure behaviour. | EXT, CORE, OPS | INT-001 to INT-009 | Contract and resilience tests |
| Y | Yield for every audience | Product experiences and operational profiles scale from individual use to governed organisations without feature confusion. | EXP, OPS, OBS, DOM, CMM, FRM | FR-001, FR-008, FR-011, OPS-007 to OPS-010, CMM-001, CMM-007, FORM-001 | Role-based usability and deployment tests |
| Z | Zeal for clarity | The product has clear language, status labels, explainable errors, documented decisions and traceable outputs. | EXP, VAL, OBS, GOV, COM, TRU, FRM, CMM | GOV-001, OPS-001 to OPS-003, TRN-009, COM-003, TRU-002, FORM-003, CMM-005 | Usability, documentation and error-quality review |

## 3. Non-negotiable architecture constraints

The following rules apply across every module and domain pack:

1. No module may silently change authoritative content.
2. No transformation may hide known loss or unsupported features.
3. No domain pack may bypass core security controls.
4. No external integration may depend on direct foreign database access.
5. No optional AI or discovery service may block ordinary publishing.
6. No public release may bypass its configured publication workflow.
7. No generated search result may override content access policy.
8. No mutable draft may be mistaken for an immutable published release.
9. No standards compatibility claim may exist without a named version, scope and test evidence.
10. No user, tenant or organisation identity may be inferred from an untrusted document.
11. No AI-generated content may be represented as human-authored without an explicit attribution policy.
12. No retention or deletion operation may ignore legal hold and preservation obligations.
13. No extension may weaken a non-overridable platform security constraint.
14. No private configuration, secret or personal data may be written to public logs or repository documentation.

## 4. Architecture fitness checks

A future continuous architecture verification suite should include:

- Module dependency allowlist/denylist.
- No UI-to-database bypass.
- No domain-pack executable code in the declarative pack path.
- No adapter dependency from canonical core.
- No renderer mutation of canonical revision.
- No cross-tenant access paths.
- No public search exposure of private records.
- No publish operation without release authorisation.
- No transformation job without source, mapping and renderer version.
- No untracked AI suggestion applied to authoritative text.

## 5. A–Z change impact rule

For every proposed module, capability, domain pack or architectural change, the change request must identify:

- A–Z letters affected.
- Existing invariants preserved or modified.
- Stable module IDs affected.
- Requirement IDs affected.
- Tests added or changed.
- Data migration or compatibility impact.
- Security, privacy, accessibility and operational impact.
- Decision record and approval.

## Related documents

- [A–Z Manifesto](../manifesto/PUBLORE-MANIFESTO-A-Z.md)
- [Master Architecture](MASTER-ARCHITECTURE.md)
- [Platform Structural Tree](PLATFORM-STRUCTURAL-TREE.md)
- [Master Requirements Catalogue](../specifications/MASTER-REQUIREMENTS-CATALOGUE.md)
- [Traceability Matrix](../specifications/TRACEABILITY-MATRIX.md)
