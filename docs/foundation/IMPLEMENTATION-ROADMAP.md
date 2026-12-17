# Implementation Roadmap

- **Status:** Foundation draft (planning only)
- **Last updated:** 2026-12-17
- **Purpose:** Provide a gated path from foundation to implementation.

## Relationship to the master implementation plan

This file is the original high-level roadmap summary. The detailed phased delivery sequence, work packages, release gates, acceptance evidence and cross-phase controls now live in the [Master Implementation Plan](../roadmap/MASTER-IMPLEMENTATION-PLAN.md). Use that document as the detailed planning baseline. The existing approval rules and open decisions in this repository remain authoritative; neither roadmap authorises implementation by itself.

## Roadmap rules

- No phase starts without explicit approval recorded in the decision log.
- Each phase has entry criteria, deliverables, and exit gate.
- Boundaries are non-negotiable unless changed by recorded decision.
- Ordinary publishing independence from Optional Research Intelligence Service must be preserved in every phase.

## Phase map

| Phase | Name | Goal | Status |
|---|---|---|---|
| 0 | Foundation | Complete documentation foundation and reviews | In progress (this repo) |
| 1 | Architecture approval | Confirm stack, contracts, and MVP scope | Not authorised |
| 2 | MVP implementation | Build minimal publishable vertical slice | Not authorised |
| 3 | Domain pack expansion | Add second domain pack and richer workflows | Not authorised |
| 4 | Intelligence and scale | Optional intelligence, integrations, operational hardening | Not authorised |

## Phase 0 - Foundation (current; baseline documentation completed, owner review pending)

**Entry:** repository bootstrap.

**Deliverables:**
- manifesto, charter, governance, decision log
- technical foundation docs
- research landscape
- ten completeness reviews + gap analysis
- documentation validation

**Exit gate:**
- all deliverables exist and are consistent
- review gate passes
- owner acknowledges foundation baseline

## Phase 1 - Architecture approval

**Entry:** Phase 0 exit passed.

**Work (planning/spec, still limited code unless separately approved):**
- select implementation stack (OD-002)
- define External Identity and Commercial Platform interface contract (OD-003)
- define Optional Research Intelligence Service optional interface contract (OD-004)
- define canonical schema version 0.1
- define MVP content types and workflow
- define deployment target (OD-005)
- security threat model

**Exit gate:**
- approved architecture decision record
- approved MVP scope
- approved integration contracts or approved stubs
- implementation plan with estimates and risks

## Phase 2 - MVP implementation (authorised only after Phase 1)

**Goal:** a minimal, independent publishing vertical slice.

**Recommended MVP scope:**
- one domain pack: Academic & Open Publishing (basic)
- content types: article, page/report
- import: Markdown, DOCX (limited), HTML (limited)
- export: HTML, PDF, JSON
- canonical model v0.1 with versioning
- workflow: draft -> review -> approve -> publish
- basic search/listing
- audit log
- integration stub/contract for External Identity and Commercial Platform authorisation context

**Explicitly out of MVP unless approved:**
- full peer-review system
- billing integration
- Optional Research Intelligence Service integration
- real-time collaborative editing
- advanced AI enrichment

**Exit gate:**
- MVP runs end-to-end for defined scope
- security baseline checks pass
- backup/restore tested
- boundary checks pass
- documentation updated

## Phase 3 - Domain pack expansion

**Goal:** prove universality beyond academic publishing.

**Deliverables:**
- Enterprise Knowledge domain pack (policy/procedure/knowledge article)
- richer metadata/vocabulary management
- improved transformation mappings and validation
- scheduled publishing and collections
- public/internal access controls

**Exit gate:**
- two domain packs operate on same core without core fork
- no boundary regressions
- migration/versioning approach validated

## Phase 4 - Intelligence and scale

**Goal:** add optional intelligence and operational maturity.

**Deliverables (candidate):**
- optional Optional Research Intelligence Service integration
- content health dashboards
- metadata suggestions and related-content signals
- OAI-PMH/feeds/identifier integrations as approved
- HA deployment profile and operational runbooks

**Exit gate:**
- optional services degrade gracefully
- performance/SLO targets met
- security/ops review passed

## Cross-phase workstreams

| Workstream | Phase 0 | Phase 1 | Phase 2 | Phase 3 | Phase 4 |
|---|---|---|---|---|---|
| Product/spec | lead | support | support | support | support |
| Content model | define | version | implement | extend | optimise |
| Transformation | define | design | implement MVP | expand | optimise |
| Workflow/publishing | define | design | implement MVP | expand | optimise |
| Integrations | boundaries | contracts | Admin stub/contract | expand | Optional Research Intelligence Service optional |
| Security/governance | define | threat model | baseline controls | harden | audit/scale |
| Operations | define | plan | basic runbooks | staging/prod | HA/SLO |

## Milestones and evidence

| Milestone | Evidence |
|---|---|
| M0 Foundation complete | docs + reviews + validated links + decision log |
| M1 Architecture approved | ADRs/decision log entries + approved contracts/specs |
| M2 MVP approved for build | signed-off scope + plan |
| M2.1 MVP delivered | working vertical slice + tests + runbook |
| M3 Second domain pack | config-only pack addition with minimal core change |
| M4 Operational maturity | monitoring, backups, incident runbooks, SLO report |

## Dependencies

- Confirmed External Identity and Commercial Platform interface contract for real auth/permissions integration.
- Confirmed Optional Research Intelligence Service interface contract for optional intelligence integration.
- Licensing decision before any public distribution.
- Security review before production.

## Risks to roadmap

| Risk | Effect | Mitigation |
|---|---|---|
| Contract delays with external systems | blocks real integration | use explicit stubs/contracts; keep core independent |
| MVP scope creep | delays first value | strict MVP gate and decision log |
| Domain overfitting | weak universality | require non-academic profile proof in Phase 2/3 |
| Premature implementation | rework | enforce Phase 0/1 gates |
