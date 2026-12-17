# PUBLORE Traceability Matrix

- **Status:** Proposed baseline for architecture review
- **Version:** 0.1
- **Last updated:** 2026-12-17
- **Purpose:** Connect manifesto rules, requirements, modules, features, tests, phases and evidence.
- **Implementation status:** Not authorised

## 1. Traceability rule

Every delivered capability must be traceable from the product mission to an accepted requirement, an owning module, an implementation work package, an acceptance test and evidence.

No implementation task should exist without at least one requirement or an approved technical-enabler record.

No requirement should be marked complete only because a module exists.

Traceability direction:

    Manifesto A-Z
        -> architecture invariant
        -> requirement ID
        -> module ID
        -> feature ID
        -> work package / release phase
        -> test ID
        -> acceptance evidence
        -> decision record (where applicable)

## 2. A–Z traceability matrix

| Letter | Invariant | Requirements | Primary modules | Features | Verification family | Planned phase |
|---|---|---|---|---|---|---|
| A | Authority of content | ARC-001, DAT-001, DAT-002, GOV-002, MIG-001, MIG-007 | CORE, PUB, DAM, RGT, MIG | FEA-020, FEA-054, FEA-158, FEA-219 | UT, IT, MIG | Phase 1–4 |
| B | Boundaries that protect | ARC-005, ARC-006, INT-001, INT-002, SEC-002, WKS-003, WKS-006 | All contexts, EXT, OPS, WKS | FEA-150, FEA-152, FEA-211, FEA-213 | CT, IT, SEC, TEN | Phase 1–4 |
| C | Canonical content model | ARC-001, ARC-002, DAT-003 to DAT-009, FORM-001, FORM-004, WKS-001, WKS-004 | CORE, FRM, WKS | FEA-020 to FEA-025, FEA-190 to FEA-194, FEA-209, FEA-212 | UT, CT, FID, FRM | Phase 1–3 |
| D | Domain packs | ARC-004, DOM-001 to DOM-009 | DOM, CORE, WFL, VAL | FEA-110 to FEA-118 | CT, IT, UAT | Phase 1–3 |
| E | Editorial integrity | PUB-007 to PUB-010, WFL-003, WFL-004, TRU-002, TRU-006, CMM-002, CMM-005, GOV-008 | EDT, WFL, PUB, TRU, COM, CMM, RGT | FEA-070 to FEA-079, FEA-141, FEA-170 to FEA-176, FEA-201, FEA-221 | IT, SEC, UAT, MOD, NOT, RED | Phase 2–4 |
| F | Formats are outputs | ARC-002, ARC-003, TRN-001 to TRN-009, TRN-015, MIG-002 to MIG-008 | ING, TRN, CORE, MIG, RGT | FEA-030 to FEA-046, FEA-215 to FEA-225 | FID, CT, IT, MIG, RED | Phase 1–4 |
| G | Governance by design | ARC-008, GOV-001 to GOV-008, WFL-001, WFL-002, WKS-004 to WKS-007, MIG-001, MIG-006 | WFL, RGT, OPS, audit, TRU, FRM, CMM, WKS, MIG | FEA-120 to FEA-128, FEA-190 to FEA-196, FEA-209 to FEA-220, FEA-221 to FEA-225 | SEC, IT, MIG, MOD, FRM, WKS, RED | Phase 1–4 |
| H | Human and machine readability | DAT-006, I18N-001 to I18N-005, FORM-002 | CORE, VAL, EXP, DAM, FRM | FEA-002, FEA-027, FEA-100 to FEA-107, FEA-190 to FEA-192 | A11Y, FID, UAT, FRM | Phase 1–3 |
| I | Interoperability | ARC-006, INT-001 to INT-009, MIG-001 to MIG-008 | EXT, TRN, CORE, MIG | FEA-150 to FEA-159, FEA-215 to FEA-220 | CT, IT, MIG | Phase 1–4 |
| J | Journeys, not just files | PUB-001 to PUB-004, WFL-001 to WFL-003, FORM-003, FORM-004, WKS-002, WKS-007, MIG-001 | WFL, PUB, CORE, EDT, FRM, WKS, MIG | FEA-054, FEA-070, FEA-141, FEA-193, FEA-194, FEA-209, FEA-214, FEA-215 | IT, UAT, FRM, WKS, MIG | Phase 1–4 |
| K | Knowledge that compounds | KNO-001 to KNO-006, CMM-001, CMM-003 | KNO, CORE, OBS, CMM, WKS | FEA-080 to FEA-089, FEA-200, FEA-202, FEA-203, FEA-212 | IT, TEN, UAT, CMM, WKS | Phase 2–4 |
| L | Longevity | ARC-010, DAT-010, GOV-004, GOV-005, OPS-004, MIG-004 to MIG-008 | CORE, TRN, DAM, RGT, MIG | FEA-108, FEA-122, FEA-123, FEA-128, FEA-217 to FEA-220 | MIG, FID, OPS | Phase 2–4 |
| M | Modularity | ARC-011, DOM-005, DOM-008, INT-001, WKS-007, MIG-003 | All modules | FEA-115, FEA-117, FEA-210, FEA-216 | CT, architecture fitness | Phase 1–4 |
| N | No lock-in | ARC-010, DAT-010, TRN-003, INT-006, MIG-007, MIG-008 | CORE, TRN, PUB, MIG | FEA-043, FEA-158, FEA-219, FEA-220 | MIG, FID | Phase 1–4 |
| O | Open standards first | INT-003, INT-007, INT-008, TRN-010 | TRN, EXT, DOM | FEA-037 to FEA-039, FEA-153 to FEA-156 | Standards validation | Phase 1–4 |
| P | Publishing with purpose | PUB-001 to PUB-013, CMM-001, CMM-004, CMM-007, WKS-002, WKS-004 | PUB, WFL, CORE, CMM, WKS | FEA-050 to FEA-061, FEA-200, FEA-204 to FEA-206, FEA-209, FEA-212 | IT, SEC, UAT, CMM, WKS | Phase 2–4 |
| Q | Quality you can verify | ARC-012, QUA-001 to QUA-005, TRN-003, TRN-004, TRN-009, TRN-015, OPS-001, MIG-005, GOV-008, SEC-013 | VAL, TRN, OBS, MIG, RGT | FEA-043, FEA-044, FEA-218, FEA-223 to FEA-226 | FID, PERF, UAT, MIG, RED | Phase 1–4 |
| R | Reuse without chaos | DAT-008, DAT-011 | CORE, CNT, KNO, WKS | FEA-005, FEA-023, FEA-041, FEA-210, FEA-212 | UT, IT, MIG | Phase 2–4 |
| S | Security and privacy | ARC-008, SEC-001 to SEC-013, GOV-003 to GOV-008, AI-009, COM-005, TRU-001 to TRU-009, FORM-005 to FORM-008, CMM-005, CMM-006, CMM-008, WKS-003 to WKS-006, MIG-006 | OPS, RGT, EXT, COM, TRU, FRM, CMM, WKS, MIG, all domains | FEA-120 to FEA-128, FEA-160, FEA-170 to FEA-177, FEA-190 to FEA-196, FEA-200 to FEA-208, FEA-213, FEA-221 to FEA-226 | SEC, TEN, audit, MOD, NOT, FRM, CMM, WKS, RED | Phase 1–4 |
| T | Transformation as a core capability | TRN-001 to TRN-015, MIG-002 to MIG-005, GOV-008, SEC-013 | ING, TRN, VAL, CORE, MIG, RGT | FEA-030 to FEA-046, FEA-215 to FEA-218, FEA-221 to FEA-225 | FID, CT, PERF, MIG, RED | Phase 1–4 |
| U | Universal, not generic | ARC-004, DOM-001 to DOM-009, FR-001, FR-002, WKS-001, WKS-007 | DOM, CORE, WFL, VAL, WKS | FEA-110 to FEA-118, FEA-209 to FEA-214 | Domain conformance, WKS | Phase 1–4 |
| V | Versioning with honesty | DAT-002, PUB-002, PUB-010, WKS-005, MIG-003 | CORE, PUB, EDT, AUD, WKS, MIG | FEA-007, FEA-054, FEA-058, FEA-214, FEA-216 | UT, IT, MIG | Phase 1–4 |
| W | Workflow that fits reality | WFL-001 to WFL-005, COM-001 to COM-007, FORM-003, FORM-004, WKS-002, WKS-006, MIG-001 | WFL, EDT, PUB, COM, FRM, WKS, MIG | FEA-070 to FEA-079, FEA-141 to FEA-146, FEA-193, FEA-194, FEA-211, FEA-214 to FEA-218 | IT, UAT, SEC, NOT, FRM, WKS, MIG | Phase 1–4 |
| X | eXchange through contracts | ARC-006, INT-001 to INT-009, MIG-001 to MIG-008 | EXT, CORE, OPS, MIG | FEA-150 to FEA-159, FEA-215 to FEA-220 | CT, IT, MIG, resilience | Phase 1–4 |
| Y | Yield for every audience | FR-001, FR-008, FR-011, OPS-007 to OPS-010, CMM-001, CMM-007, FORM-001, WKS-002 | EXP, OPS, OBS, DOM, CMM, FRM, WKS | FEA-090 to FEA-096, FEA-160 to FEA-169, FEA-190 to FEA-208, FEA-209 to FEA-214 | UAT, PERF, OPS, FRM, CMM, WKS | Phase 2–4 |
| Z | Zeal for clarity | ARC-009, ARC-012, QUA-001, QUA-002, GOV-001, OPS-001 to OPS-003, TRN-009, COM-003, TRU-002, FORM-003, CMM-005, MIG-008, SEC-013 | EXP, VAL, OBS, GOV, COM, TRU, FRM, CMM, MIG, RGT | FEA-043, FEA-136, FEA-164, FEA-170 to FEA-177, FEA-190 to FEA-226 | UAT, documentation, audit, MOD, NOT, FRM, CMM, MIG, RED | All phases |

## 3. Requirement-to-module assignment

| Requirement family | Owning module groups |
|---|---|
| ARC | All bounded contexts; enforced through architecture governance |
| QUA | VAL-000, TRN-000, OBS-000 and all requirement-owning modules |
| FR | EXP, CNT, PUB, AUT, DOM |
| DAT | CORE, DAM, RGT |
| TRN | ING, TRN, VAL, CORE |
| PUB | PUB, WFL, EDT |
| DOM | DOM, CORE, WFL, VAL |
| WFL / GOV | WFL, EDT, RGT, OPS, audit/provenance |
| SEC | OPS, RGT, EXT and all resource-owning contexts |
| AI | INT and the owning context for any accepted AI-assisted use case |
| KNO | KNO, CORE, OBS |
| I18N | CORE, EXP, VAL, DAM |
| INT | EXT, adapters and the owning domain context |
| OPS | OPS, OBS, COM, TRU and all job-owning contexts |

## 4. Test identifier convention

Tests use the following prefixes:

| Prefix | Meaning |
|---|---|
| UT | Unit |
| CT | Contract |
| IT | Integration |
| SEC | Security |
| TEN | Tenant isolation |
| FID | Transformation fidelity |
| A11Y | Accessibility |
| PERF | Performance |
| UAT | User acceptance |
| OPS | Operational recovery |
| WKS | Workspace and project scope |
| RED | Redaction and disclosure verification |

Example: requirement TRN-003 is verified by FID tests that intentionally import documents containing unsupported constructs and confirm the loss ledger lists them. A test must identify fixtures, expected result and evidence output.

## 5. Additional requirement family ownership

| Requirement family | Owning modules |
|---|---|
| COM | COM-000, WFL-000, EXT-000 |
| TRU | TRU-000, PUB-000, AUT-000, WFL-000, RGT-000 |
| WKS | WKS-000, CORE-000, WFL-000, AUT-000, OPS-000 |
| MIG | MIG-000, ING-000, TRN-000, CORE-000, RGT-000 |
| RED | RGT-000, TRN-000, VAL-000, PUB-000, DAM-000 |
| FORM | FRM-000, CORE-000, WFL-000, RGT-000 |
| CMM | CMM-000, TRU-000, COM-000, PUB-000, AUT-000 |

## 6. Work-package traceability

| Work package | Primary modules | Requirement families | Exit evidence |
|---|---|---|---|
| WP-00 Architecture governance | All | ARC, GOV | Approved architecture decisions and baseline |
| WP-01 Canonical content foundation | CORE | DAT, ARC | Versioned schema, model tests and migration policy |
| WP-02 Ingestion and transformation | ING, TRN, VAL | TRN, DAT, QUA | Format fixture suite and fidelity reports |
| WP-03 Domain-pack foundation | DOM | DOM, SEC, GOV | Pack manifest, schema and conformance tests |
| WP-04 Workflow and publication | WFL, PUB, EDT | PUB, WFL, GOV | End-to-end draft/review/release workflow |
| WP-05 Author and asset management | AUT, DAM | FR, DAT, GOV | Attribution and asset lifecycle tests |
| WP-06 Public experience and discovery | EXP, KNO | FR, KNO, I18N | Accessible public browse/publish acceptance |
| WP-07 Governance and security | OPS, RGT, AUD | SEC, GOV | Threat model, tenancy and audit evidence |
| WP-08 Interoperability | EXT | INT | Versioned contracts and contract tests |
| WP-09 Intelligence | INT | AI, KNO | Evaluation set, provenance and human approval |
| WP-10 Enterprise operations | OPS, OBS | OPS, SEC | Backup restore, monitoring and recovery evidence |
| WP-11 Trust, safety and communication | TRU, COM, WFL, PUB | TRU, COM, SEC, GOV | Report-to-resolution, appeals, notification consent and delivery tests |
| WP-12 Forms and data capture | FRM, CORE, WFL, RGT | FORM, DAT, SEC, GOV | Versioned form schema, validated submissions, retention and privacy tests |
| WP-13 Community and audience | CMM, PUB, TRU, COM, KNO | CMM, PUB, SEC, GOV | Follows, comments, moderation, audience preference and restricted-access tests |
| WP-14 Workspace and portfolio | WKS, CORE, AUT, WFL, OPS | WKS, FR, SEC, GOV | Tenant/org/workspace separation, workspace scope, collaboration and sharing tests |
| WP-15 Migration and portability | MIG, ING, TRN, CORE, RGT | MIG, DAT, TRN, INT, GOV, SEC | Read-only inventory, dry-run, migration replay, reconciliation and complete exit bundle |
| WP-16 Redaction and controlled disclosure | RGT, TRN, VAL, PUB, DAM | GOV, SEC, TRN | Multi-format redaction verification, hidden metadata removal and blocked-failure tests |

## 7. Change traceability record

Every feature issue or implementation pull request must include:

- Requirement IDs.
- Module IDs.
- A–Z letters affected.
- Feature IDs.
- Test IDs.
- Domain packs affected.
- Data/schema impact.
- Security/privacy/accessibility impact.
- Decision record link where relevant.
- Acceptance evidence.

## 8. Coverage rules

A traceability review fails when:

- An implementation item has no requirement or approved technical-enabler.
- A requirement has no owning module.
- A P0 requirement has no planned test.
- A public release feature has no access-control review.
- A transformation feature has no fidelity test.
- A domain pack has no conformance test.
- A data migration has no rollback/export plan.
- A deferred requirement has no rationale or revisit trigger.

## Related documents

- [A–Z Architecture Invariants](../architecture/ARCHITECTURE-INVARIANTS-A-Z.md)
- [Platform Structural Tree](../architecture/PLATFORM-STRUCTURAL-TREE.md)
- [Master Requirements Catalogue](MASTER-REQUIREMENTS-CATALOGUE.md)
- [Universal Feature Catalogue](UNIVERSAL-FEATURE-CATALOGUE.md)
- [Master Implementation Plan](../roadmap/MASTER-IMPLEMENTATION-PLAN.md)
