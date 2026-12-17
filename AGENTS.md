# AGENTS.md — PUBLORE

## Purpose

This repository is the PUBLORE foundation repository. It is currently in a **documentation-first research and planning phase**. The goal of this phase is to produce a complete, reviewable foundation: manifesto, technical architecture, governance, research, and an implementation roadmap.

**Software implementation has not been authorised.** Do not create application code, databases, migrations, deployment pipelines, or external integrations unless an explicit, recorded approval authorises that specific work.

## Read first

Before making changes, read:

1. `README.md`
2. `docs/PROJECT-CHARTER.md`
3. `docs/governance/DEVELOPMENT-GOVERNANCE.md`
4. `docs/governance/DECISION-LOG.md`
5. `docs/OPENCODE-INITIALIZATION-DIRECTIVE.md`

## Non-negotiable boundaries

- **PUBLORE owns** publishing, editorial workflows, publication data, content structures, and document transformation capabilities.
- **MavenMeeM Admin** remains the authority for its existing identity, authentication, roles, permissions, billing, and commercial administration.
- **AcademyOS** remains the authority for its existing research-intelligence capabilities.
- **No direct cross-system database access.** Integrations must use approved, documented interfaces only.
- **PUBLORE must work independently.** Ordinary publishing must not require AcademyOS to be available.
- **Do not modify** MavenMeeM Admin or AcademyOS from this repository.
- **Do not force-push.** Do not rewrite shared history.
- **Preserve existing work.** Investigate unfamiliar files before deleting or overwriting them.

## Naming

- The official product name is **PUBLORE** (all caps).
- Do not use alternative spellings (e.g., PUBLORA, Publore in identifiers) in documentation, identifiers, repository metadata, or branding. Use `PUBLORE` in prose and `publore` only where a lowercase technical slug is strictly required.

## Working rules

- Keep changes small, reviewable, and traceable.
- Prefer updating existing documents over creating overlapping duplicates.
- When a decision is made or a constraint is discovered, record it in `docs/governance/DECISION-LOG.md`.
- Use clear, concrete language. Avoid marketing filler, vague claims, and unverified assertions.
- Distinguish **confirmed facts**, **assumptions**, and **open questions**.
- Cite sources for external research (standards, products, protocols). Do not invent capabilities or references.
- Use ASCII punctuation in files unless there is a strong reason not to.

## Documentation standards

- Every document starts with a title, purpose, status, and last-updated date.
- Use relative links between documents in this repository.
- Keep the manifesto aspirational but grounded; keep technical specs testable and specific.
- When describing integrations, specify owner, interface direction, data exchanged, and failure/independence behaviour.
- Prefer tables and explicit lists over long prose for requirements and boundaries.

## Repository layout

```
/
  README.md
  AGENTS.md
  .gitignore
  docs/
    PROJECT-CHARTER.md
    OPENCODE-INITIALIZATION-DIRECTIVE.md
    REPOSITORY-DESCRIPTION.md
    governance/
      DEVELOPMENT-GOVERNANCE.md
      DECISION-LOG.md
    manifesto/
      PUBLORE-MANIFESTO-A-Z.md
    foundation/
      TECHNICAL-FOUNDATION.md
      CANONICAL-CONTENT-MODEL.md
      TRANSFORMATION-ARCHITECTURE.md
      DOMAIN-PACKS.md
      PRODUCT-CAPABILITIES.md
      INTEROPERABILITY-AND-INTEGRATIONS.md
      SECURITY-PRIVACY-GOVERNANCE.md
      DEPLOYMENT-AND-OPERATIONS.md
      IMPLEMENTATION-ROADMAP.md
    research/
      RESEARCH-LANDSCAPE.md
    reviews/
      COMPLETENESS-REVIEWS.md
```

## Review and quality gate

Before committing foundation work, complete:

1. All ten completeness reviews documented in `docs/reviews/COMPLETENESS-REVIEWS.md`.
2. Consolidated gap analysis with dispositions (resolved / accepted risk / deferred with rationale).
3. Documentation validation: links resolve, referenced files exist, naming is consistent, no unresolved marker text remains in foundation docs, and README reflects actual contents.

Do not claim the foundation is complete until these gates pass.

## Git and delivery

- Work on `main` only when explicitly intended; prefer a feature branch for substantive work when practical.
- Write meaningful commit messages.
- Verify `origin` points to `https://github.com/thejabar/PUBLORE.git` before pushing.
- Never force-push.
- Do not commit secrets, credentials, local machine paths beyond what is already documented, or temporary files.

## When uncertain

If a request conflicts with these boundaries, stop and record the conflict in the decision log or raise it for confirmation. Do not guess across system boundaries (identity, billing, AcademyOS internals).

