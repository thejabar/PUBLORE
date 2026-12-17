# OpenCode Initialization Directive

- **Status:** Active
- **Last updated:** 2026-12-17
- **Applies to:** Any AI agent or contributor working in this repository

## Purpose

This directive tells agents how to start work in the PUBLORE repository safely and consistently.

## Required startup sequence

1. **Inspect the local directory.** Confirm you are in the approved local workspace and understand what files exist.
2. **Inspect Git state.** Run `git status`, `git branch -a`, `git remote -v`, and `git log --oneline -5`.
3. **Verify origin.** Confirm `origin` points to `https://github.com/thejabar/PUBLORE.git`.
4. **Preserve existing work.** Do not delete or overwrite unfamiliar files without investigation. Preserve `README.md`.
5. **Read the foundation docs.** Read `README.md`, `docs/PROJECT-CHARTER.md`, `docs/governance/DEVELOPMENT-GOVERNANCE.md`, and `docs/governance/DECISION-LOG.md`.
6. **Confirm scope.** This is a documentation/research foundation phase. No implementation.

## Hard rules

- Do not begin software implementation.
- Do not modify External Identity and Commercial Platform or Optional Research Intelligence Service.
- Do not access any other system's internal database.
- Do not force-push.
- Do not install or modify global tooling during the initial foundation phase.
- Do not add a licence grant.
- Do not commit secrets or credentials.

## How to work

- Make small, reviewable changes.
- Keep naming consistent: `PUBLORE`.
- Record material decisions in `docs/governance/DECISION-LOG.md`.
- When adding a document, link it from the relevant index (`README.md` or the layout in `AGENTS.md`) and ensure relative links resolve.
- Mark assumptions and open questions explicitly.

## Completeness gate before commit

Before committing foundation work:

1. Run the ten completeness reviews in `docs/reviews/COMPLETENESS-REVIEWS.md`.
2. Produce a consolidated gap analysis with dispositions.
3. Validate documentation: links, file existence, naming, no unresolved markers, README accuracy.
4. Confirm `git status` is clean of unintended files.
5. Use a meaningful commit message.

## When blocked

- If the task requires implementation, stop and record the boundary.
- If the task requires access to External Identity and Commercial Platform or Optional Research Intelligence Service internals, record it as an assumption/open question; do not guess.
- If a destructive action seems necessary, stop and confirm.

## Expected output of the foundation phase

A coherent documentation set that a future team can use to begin approved implementation without re-deciding core identity, boundaries, or architecture direction.

