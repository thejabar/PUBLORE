# Project Charter

- **Project:** PUBLORE
- **Status:** Foundation and research phase (active)
- **Last updated:** 2026-12-17
- **Document owner:** PUBLORE founding documentation
- **Milestone:** PUBLORE Foundation Milestone 001

## Purpose

This charter defines why PUBLORE exists, what the foundation phase must produce, and the boundaries that govern all work in this repository.

## Problem statement

Content work is fragmented across incompatible tools: authoring, editing, formatting, transformation, publishing, archival, discovery, and governance often live in separate systems with inconsistent models. Organisations then pay a repeated tax in manual conversion, broken workflows, duplicated data, and brittle integrations. The problem is sharper when the same organisation needs to serve multiple domains (academic publishing, enterprise knowledge, public information, education, research outputs) with different rules but similar underlying content operations.

PUBLORE exists to prove and then build a single extensible content foundation that can handle this diversity without collapsing into a one-off system per use case.

## Vision

PUBLORE is a universal content intelligence, document transformation, knowledge management, and publishing ecosystem. It provides a configurable core and industry-specific domain packs so that different sectors can use the same foundation with their own content types, workflows, policies, and outputs.

## Mission

Build one extensible content foundation that can support multiple document types, publishing models, industries, workflows, deployment models, and output formats without turning every new use case into a rewrite of the core.

## Goals (foundation phase)

| ID | Goal | Output |
|---|---|---|
| G1 | Understand the landscape | Research landscape covering products, standards, protocols, and industry needs |
| G2 | Define the product identity | A-Z PUBLORE Manifesto |
| G3 | Define the core model | Canonical content model and transformation architecture |
| G4 | Define configurability | Domain pack model and initial pack profiles |
| G5 | Define capabilities | Publishing, editorial, academic, and enterprise capability map |
| G6 | Define trust and operability | Security, privacy, governance, interoperability, and deployment specs |
| G7 | Respect system boundaries | Confirmed integration boundaries for External Identity and Commercial Platform and Optional Research Intelligence Service |
| G8 | Validate completeness | Ten completeness reviews and consolidated gap analysis |
| G9 | Enable execution | Gated implementation roadmap with explicit approval points |

## Non-goals (foundation phase)

- No production application code, database schemas, migrations, or runtime services.
- No UI implementation.
- No external service integrations or credentials.
- No deployment, infrastructure provisioning, or CI/CD build pipelines for an application.
- No modification of External Identity and Commercial Platform or Optional Research Intelligence Service.
- No direct access to any other system's internal database.
- No licence grant or open-source declaration.

## Product boundaries

| Area | Owner | Notes |
|---|---|---|
| Publishing, editorial workflows, publication data, content structures, document transformation | PUBLORE | Core product scope |
| Identity, authentication, roles, permissions, billing, commercial administration | External Identity and Commercial Platform | External authority; integrate via approved documented interfaces only |
| Research-intelligence capabilities | Optional Research Intelligence Service | External authority; integrate via approved documented interfaces only; PUBLORE must function without it |

These boundaries are hard constraints. A proposal that violates them is out of scope unless a recorded decision explicitly changes the boundary.

## Stakeholders and audiences

- **Product and architecture:** defines what PUBLORE is and how it should be built.
- **Engineering (future):** consumes the roadmap and specs when implementation is authorised.
- **Operations and security (future):** consumes governance, deployment, and security requirements.
- **Integration partners (External Identity and Commercial Platform, Optional Research Intelligence Service):** need clear interface and ownership boundaries.
- **Publishers, institutions, enterprises, public-sector users (future):** represented through domain needs and capability requirements.

## Deliverables

The foundation milestone is complete when the following exist, are internally consistent, and pass the review gate:

- Project charter (this document)
- OpenCode initialization directive
- Development governance and decision log
- A-Z PUBLORE Manifesto
- Technical foundation (model, transformation, domain packs, capabilities, integrations, security/privacy/governance, deployment, roadmap)
- Research landscape
- Repository description
- AGENTS.md and .gitignore
- Master architecture, platform structural tree, module catalogue and A-Z architecture invariants
- Master requirements catalogue, universal feature catalogue and traceability matrix
- Global domain pack catalogue, lifecycle/workflow and internationalisation/accessibility specifications
- Standards adoption matrix and architecture decision register
- Master implementation plan and architecture design reviews
- Ten completeness reviews and consolidated gap analysis with resolved dispositions

## Success criteria

- Every deliverable listed above exists and is linked from `README.md` or the repository layout in `AGENTS.md`.
- No document contradicts the product boundaries.
- No document claims implementation is authorised.
- Naming is consistent (`PUBLORE`).
- Open questions and assumptions are explicit, not hidden.
- The review gate in `docs/reviews/COMPLETENESS-REVIEWS.md` passes.

## Constraints

- Documentation-first. No implementation without explicit approval.
- Local workstation paths are environment-specific and must not be treated as product architecture.
- Keep project files and supporting tools on approved local development storage where feasible.
- Do not install or modify global tooling during the initial foundation phase.
- No force-push; preserve existing work.
- No direct cross-system database access.

## Assumptions

- The repository remains the canonical home for foundation documentation until a separate system is approved.
- External Identity and Commercial Platform and Optional Research Intelligence Service interfaces will be confirmed later through read-only, approved access; this phase records boundary assumptions, not internal details.
- Initial domain focus includes academic/open publishing, but the core must remain domain-agnostic.

## Risks

| Risk | Impact | Mitigation |
|---|---|---|
| Scope expands into implementation | Wasted effort, governance breach | Hard "no implementation" gate; decision log for any exception |
| Core becomes academic-only | Limits product vision | Domain-pack model; explicit independence requirements |
| Boundary drift with external platform and research-intelligence services | Integration and ownership conflicts | Boundary table in every relevant doc; no DB access rule |
| Documentation sprawl / contradiction | Unusable foundation | Single source per topic; reviews and link validation |
| Unverified claims about external systems | False requirements | Mark assumptions; require confirmed read-only access for system assessments |

## Approval and change control

- This charter is the baseline for Foundation Milestone 001.
- Material changes to scope, boundaries, or deliverables must be recorded in `docs/governance/DECISION-LOG.md`.
- Implementation phases require explicit approval recorded in the decision log.

