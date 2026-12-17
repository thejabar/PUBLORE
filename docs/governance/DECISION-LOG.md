# Decision Log

- **Status:** Active
- **Last updated:** 2026-12-17

## Purpose

Record material decisions for PUBLORE so future contributors understand what was decided, why, and what follows.

## How to use

Add new entries at the bottom. Never delete history; supersede decisions with a new entry.

## Entries

| ID | Date | Decision | Status | Context | Rationale | Consequences / Follow-ups |
|---|---|---|---|---|---|---|
| D-001 | 2026-12-17 | The official product name is **PUBLORE**. | accepted | Project naming | A single canonical name avoids brand and identifier drift. | Do not use PUBLORA or other variants in docs, identifiers, or metadata. |
| D-002 | 2026-12-17 | PUBLORE begins as a documentation-first foundation project; software implementation is not authorised. | accepted | Project bootstrap | Foundation must be defined and reviewed before code. | No app code, DB, migrations, integrations, or deployment until explicitly approved. |
| D-003 | 2026-12-17 | PUBLORE owns publishing, editorial workflows, publication data, content structures, and document transformation capabilities. | accepted | Product boundary definition | Clear ownership prevents scope collisions. | All specs must assign these capabilities to PUBLORE. |
| D-004 | 2026-12-17 | External Identity and Commercial Platform remains the authority for identity, authentication, roles, permissions, billing, and commercial administration. | accepted | Ecosystem boundary | Avoids duplicating identity/commercial control. | PUBLORE integrates via approved documented interfaces; no local authority duplication without decision. |
| D-005 | 2026-12-17 | Optional Research Intelligence Service remains the authority for research-intelligence capabilities. | accepted | Ecosystem boundary | Preserves existing system ownership. | PUBLORE may integrate optionally; no Optional Research Intelligence Service internals copied or assumed. |
| D-006 | 2026-12-17 | No direct cross-system database access is permitted. | accepted | Integration safety and ownership | Protects data ownership, security, and coupling. | All integrations must use approved documented interfaces. |
| D-007 | 2026-12-17 | PUBLORE must be capable of ordinary independent publishing without Optional Research Intelligence Service availability. | accepted | Product resilience and scope control | Academic/research features must not become hard dependencies for core publishing. | Integration designs must include degraded/standalone mode. |
| D-008 | 2026-12-17 | No open-source licence is selected at bootstrap. | accepted | Legal/licensing uncertainty | Avoids accidental rights grant. | Do not add LICENSE granting rights; revisit with explicit legal/product decision. |
| D-009 | 2026-12-17 | Workstation-specific paths and tooling preferences are not part of PUBLORE's public product architecture. | accepted | Public repository hygiene | Prevents machine-specific information from being mistaken for product requirements. | Keep local setup instructions in an appropriate private workspace. |
| D-010 | 2026-12-17 | Foundation completion requires ten completeness reviews, consolidated gap analysis, and documentation validation before commit/push of the completed foundation. | accepted | Quality gate | Ensures the foundation is reviewable and internally consistent. | See `docs/reviews/COMPLETENESS-REVIEWS.md`. |
| D-011 | 2026-12-17 | Academic and open publishing are initial product applications, not architectural limits. | accepted | Vision guardrail | Prevents core model from being overfit to one domain. | Domain packs and capability map must cover non-academic cases. |

## Open decisions

| ID | Topic | Why open | Needed to resolve |
|---|---|---|---|
| OD-001 | Licence | No licence selected | Owner/legal decision on licensing model |
| OD-002 | Primary implementation stack | Foundation phase is stack-agnostic by design | Architecture review after foundation approval |
| OD-003 | External Identity and Commercial Platform interface contract | External system; internals not confirmed here | Confirmed read-only assessment and approved interface spec |
| OD-004 | Optional Research Intelligence Service interface contract | External system; internals not confirmed here | Confirmed read-only assessment and approved interface spec |
| OD-005 | Hosting/deployment target for first implementation | Depends on operational and commercial constraints | Deployment decision after roadmap approval |
| OD-006 | Initial domain pack priority order | Multiple valid starting points | Product prioritisation decision |
