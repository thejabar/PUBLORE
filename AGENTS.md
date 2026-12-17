# AGENTS.md — PUBLORE Public Repository

## Purpose

This repository is the public-facing PUBLORE project repository. It is intended to communicate the global product vision, domain-neutral architecture, public research, standards strategy, generic capabilities and approved public roadmap.

## Mandatory reading

Before changing files, read:

1. `README.md`
2. `docs/PUBLIC-PRIVATE-BOUNDARY.md`
3. `docs/REPOSITORY-DESCRIPTION.md`
4. `docs/governance/PUBLICATION-REVIEW.md`

## Public-scope rules

- Treat every committed item as permanently public.
- Present PUBLORE as an independent, globally applicable product concept.
- Do not name private domestic products, companies, internal systems, customers or projects unless explicit public-disclosure approval is recorded.
- Do not disclose private integration plans, interface contracts, internal repository locations, local machine paths, credentials, hostnames, IP addresses or infrastructure topology.
- Use generic labels such as "External Identity Provider" and "Optional Research Intelligence Service".
- Describe industries and organisations as potential use cases unless deployment evidence and publication approval exist.
- Distinguish proposed, researched, designed, implemented, tested and production capabilities accurately.
- Do not claim certification, compliance, security assurance or standards conformance without evidence.
- Do not add a licence grant until a licensing decision is approved.

## Technical content

Public technical documentation may describe domain-neutral concepts, generic boundaries, public standards and reusable patterns. Keep private system contracts, deployment specifics, internal ownership arrangements and ecosystem-specific architecture in a private workspace.

## Publication review

Before every commit or push:

1. Review the complete diff.
2. Search changed content for sensitive names, local paths, internal URLs and secrets.
3. Inspect Markdown links, diagrams, code blocks, comments and metadata.
4. Confirm current project status and capability claims.
5. Check licence and attribution implications.
6. Record the outcome in the public publication review checklist.

If uncertain, do not publish. Ask the project owner.

## Development boundary

The current public milestone is documentation only. Do not add production application code, databases, migrations, integrations, deployments or infrastructure configuration until explicitly authorised.

## Git discipline

- Preserve existing history.
- Never force-push.
- Never rewrite public history without explicit approval.
- Use small, reviewable commits.
- Verify the target repository and branch before pushing.
