# Development Governance

- **Status:** Active
- **Last updated:** 2026-12-17
- **Applies to:** All work in the PUBLORE repository

## Purpose

Define how decisions are made, how work is reviewed, and how the foundation phase stays controlled.

## Governing principles

1. **Documentation before implementation.** No application code is written until the foundation is approved.
2. **Boundaries are explicit.** Ownership and integration rules are documented, not implied.
3. **Evidence over assumption.** External claims are sourced; unknowns are labeled.
4. **Small, traceable changes.** Every material change can be reviewed and understood.
5. **Independence by design.** PUBLORE must remain usable for ordinary publishing without Optional Research Intelligence Service.

## Roles (foundation phase)

| Role | Responsibility |
|---|---|
| Project owner | Sets direction, approves scope/boundary changes, authorises implementation phases |
| Foundation author/reviewer (human or agent) | Produces and reviews documentation, records decisions, runs completeness reviews |
| Future engineering/ops/security | Consumers of the foundation; not active implementers in this phase |

In the current phase, an agent may draft documentation but must follow this governance and the OpenCode initialization directive.

## Decision making

- **Reversible documentation decisions** (wording, structure, clarifications): make the change and record it in commit/decision log when material.
- **Material decisions** (scope, boundaries, ownership, licensing, technology commitments, integration contracts): record in `docs/governance/DECISION-LOG.md` with status, rationale, and consequences.
- **Boundary changes** (External Identity and Commercial Platform / Optional Research Intelligence Service / PUBLORE ownership): require explicit owner approval and a decision-log entry before being treated as effective.

## Decision log rules

Each entry must include:

- ID (`D-###`)
- Date
- Decision
- Status (`proposed`, `accepted`, `superseded`, `rejected`)
- Context
- Rationale
- Consequences / follow-ups

## Change control

- Baseline documents are the ones referenced by `README.md` and `AGENTS.md`.
- Breaking conceptual changes (renaming core entities, moving ownership boundaries, changing the independence rule) require a decision-log entry.
- Do not silently rewrite history; use git commits. No force-push.

## Branching and commits

- Default branch: `main`.
- For substantive work, prefer a feature branch and a clear commit. Direct commits to `main` are acceptable only when the work is small, reviewed, and explicitly intended.
- Commit messages should state intent (e.g., `docs: add PUBLORE technical foundation`).
- Do not bundle unrelated changes.

## Review requirements

Foundation work must pass:

1. **Completeness reviews** - ten distinct reviews as defined in `docs/reviews/COMPLETENESS-REVIEWS.md`.
2. **Gap analysis** - consolidated list of gaps with disposition.
3. **Documentation validation** - links resolve, files exist, naming consistent, no unresolved markers, README accurate.
4. **Boundary check** - no document violates ownership/independence rules.
5. **Scope check** - no implementation artifacts beyond documentation/config needed for docs.

## Quality standards

- Clear titles, purpose, status, last-updated date.
- Relative links for internal references.
- Tables/lists for requirements and boundaries.
- Assumptions, facts, and open questions labeled.
- No secrets, credentials, or private data.
- No unverified claims about External Identity and Commercial Platform or Optional Research Intelligence Service internals.

## Security and privacy handling (documentation phase)

- Do not include secrets, tokens, credentials, or personal data in docs or commits.
- Do not copy proprietary source from other systems into this repo.
- Treat integration details as sensitive until confirmed and approved for documentation.

## Licensing posture

No licence has been selected. Do not add a licence file that grants rights or imply open-source availability. A licensing decision must be recorded in the decision log before any licence is added.

## Escalation

Stop and escalate (record as open question/decision) when:

- A request requires implementation.
- A request conflicts with product boundaries.
- A request requires access to another system's internal DB.
- A request requires guessing about External Identity and Commercial Platform or Optional Research Intelligence Service internals.
- A destructive git operation is requested.

