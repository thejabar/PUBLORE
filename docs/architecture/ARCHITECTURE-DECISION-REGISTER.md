# PUBLORE Architecture Decision Register

- **Status:** Proposed decisions for owner review
- **Version:** 0.1
- **Last updated:** 2026-12-17
- **Purpose:** Record architecture proposals separately from approved project decisions.
- **Implementation status:** Not authorised

## 1. Status vocabulary

- **Proposed:** recommended for review; not binding.
- **Accepted:** explicitly approved by the project owner.
- **Rejected:** explicitly declined.
- **Superseded:** replaced by a later decision.
- **Open:** insufficient evidence or missing external dependency.

The entries below are proposals. They do not silently amend the existing project decision log.

## 2. Proposed architecture decisions

| ID | Decision topic | Proposal | Why | Status / required action |
|---|---|---|---|---|
| ADR-PUB-001 | Initial deployment architecture | Begin with a modular monolith and strict module contracts; extract services only with evidence | Limits operational complexity while protecting boundaries | Proposed; approve at P1 |
| ADR-PUB-002 | Canonical content authority | Use a versioned, typed canonical content model separate from formats and presentation | Enables semantic transformation and domain portability | Proposed; design schema v0.1 |
| ADR-PUB-003 | Transformation pipeline | Use source adapters -> intermediate representation -> canonical mapping -> validation -> target renderer | Decouples formats and makes loss visible | Proposed; approve after spike design |
| ADR-PUB-004 | Fidelity reporting | Maintain per-dimension fidelity/loss ledger for every transformation | Avoids misleading binary success status | Proposed; acceptance criteria required |
| ADR-PUB-005 | Domain packs | Use declarative, versioned packs with layered configuration and no arbitrary code by default | Reduces risk and prevents core forks | Proposed; pack manifest specification required |
| ADR-PUB-006 | Workflow engine | Keep workflow definitions and instances separate from content revisions; pin active instances to definition version | Preserves editorial and enterprise auditability | Proposed; workflow specification required |
| ADR-PUB-007 | Search authority | Treat search and knowledge graph as derived projections with mandatory policy filtering | Prevents stale index becoming source of truth | Proposed; isolation tests required |
| ADR-PUB-008 | AI governance | Make AI optional, provider-independent, auditable and human-reviewed for authoritative changes | Prevents vendor lock-in and silent modification | Proposed; AI risk model required |
| ADR-PUB-009 | Export portability | Define a complete package containing content, metadata, assets, relationships, versions and provenance | Supports migration and exit rights | Proposed; package manifest required |
| ADR-PUB-010 | Identity integration | Use an external identity provider contract while maintaining PUBLORE author/contributor profiles | Separates authentication from publication attribution | Open; identity contract and deployment context needed |
| ADR-PUB-011 | First domain proof | Use two contrasting domain packs: Academic/Open Publishing and Enterprise Knowledge | Tests universality early | Proposed; confirm demand and scope |
| ADR-PUB-012 | API contracts | Use contract-first, versioned APIs described with an evaluated OpenAPI version and JSON Schema | Improves external integrations and testability | Proposed; exact version pinning in P1 |
| ADR-PUB-013 | Accessibility target | Target WCAG 2.2 AA for public web experiences, with manual assessment | Establishes a clear baseline | Proposed; accessibility test strategy required |
| ADR-PUB-014 | Provenance | Model entities, activities, agents and derivations with a standards-aligned provenance layer | Supports trust and audit | Proposed; evaluate W3C PROV mapping |
| ADR-PUB-015 | Trust and safety | Establish moderation, abuse reporting, anti-spam and appeal as first-class capabilities | Public publishing creates abuse and safety risk | Proposed; module added to catalogue |
| ADR-PUB-016 | Notifications | Establish delivery orchestration with consent/preferences and channel restrictions | Workflows require reliable communication | Proposed; module added to catalogue |
| ADR-PUB-017 | Technology stack | Remain stack-neutral until workload, team, environment, integration and support assessment is complete | Avoids premature technology lock-in | Open; P1 assessment |
| ADR-PUB-018 | Deployment profile | Select initial hosting and tenancy model after threat, cost, residency and support analysis | Avoids unsupported operational promises | Open; P1 assessment |
| ADR-PUB-019 | Licensing | Do not add an open-source licence until legal and commercial model is approved | Repository visibility does not grant licence rights | Open; project owner/legal decision |
| ADR-PUB-020 | Federation | Keep ActivityPub and other federation protocols optional until moderation, security and support are assessed | Federation expands reach and abuse surface | Monitor; P10 candidate |
| ADR-PUB-021 | Schema-driven forms | Treat form definitions, versions and submissions as first-class bounded-context objects linked to content and workflows | Supports structured intake and data capture across industries | Proposed; approve at P1 |
| ADR-PUB-022 | Community and audience | Provide publication-scoped follows, comments, reactions, reading lists and membership references with trust/safety controls | Supports community publishing without conflating social interactions with content ownership or payment processing | Proposed; approve at P1

## 3. Required decision template

Every future decision should include:

- ID.
- Date.
- Status.
- Context and problem.
- Constraints.
- Options considered.
- Decision and rationale.
- Consequences.
- Risks.
- Related A-Z invariants.
- Related module IDs.
- Related requirement IDs.
- Validation/evidence.
- Approver.

## 4. Relationship to the project decision log

The existing project decision log remains the authoritative project record. Once the project owner approves a proposal, record it there or create a linked formal ADR according to governance. Do not mark a proposal Accepted merely because it appears in this register.

## Related documents

- [Decision Log](../governance/DECISION-LOG.md)
- [Master Architecture](MASTER-ARCHITECTURE.md)
- [Master Implementation Plan](../roadmap/MASTER-IMPLEMENTATION-PLAN.md)
