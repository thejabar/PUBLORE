# Public and Private Documentation Boundary

- **Status:** Active
- **Last updated:** 2026-12-17
- **Purpose:** Define what may be published in this public repository and what must remain in a private project workspace.

## 1. Core rule

This repository is public. Treat every committed item as readable, searchable, copyable and retainable by anyone. Deleting a file later does not guarantee that public copies, forks, caches or Git history disappear.

Maintain two deliberate documentation surfaces:

- **Public project documentation:** explains PUBLORE's global mission, product capabilities, domain-neutral architecture, standards research, intended use cases, contribution process and public roadmap.
- **Private project documentation:** records internal ecosystem relationships, private integration plans, internal repository locations, local environment instructions, sensitive business strategy and operational details.

Do not use the public repository as the internal project notebook.

## 2. Publicly appropriate content

The following may be published after factual and security review:

- PUBLORE's global product mission and intended users.
- Domain-neutral architecture and product principles.
- Generic component responsibilities and capability maps.
- Generic canonical content and transformation concepts.
- Public standards and interoperability research with sources.
- General industry use cases, clearly labelled as potential applications.
- Generic security, privacy, accessibility and governance requirements.
- Public contribution rules and issue templates.
- Public project phase and documented release status.
- Integration patterns described generically, without naming private systems or revealing internal contracts.
- Generic deployment models and supported-environment goals.

## 3. Private-only content

Keep the following in a separate private workspace or private repository:

- Names of internal products, companies, projects or customers when their relationship to PUBLORE is not approved for public disclosure.
- Specific statements that PUBLORE is being developed for, inside, alongside or as part of a private product ecosystem.
- Internal architecture diagrams that reveal private system boundaries or integration dependencies.
- Internal integration ownership matrices, endpoints, payloads, tokens, claims, event names or contract assumptions.
- Local machine paths, usernames, hostnames, IP addresses, internal domains and infrastructure topology.
- Internal repository URLs, branch names, commit references and private code locations.
- Unpublished commercial plans, pricing, contracts, customer lists, supplier details and negotiations.
- Security threat details that would help an attacker, credentials, secrets, private keys, certificates and environment files.
- Internal decision discussions, unresolved organisation-specific decisions and private risk acceptance.
- Assessment results or details obtained from non-public repositories or systems.
- Personal, confidential, regulated or customer-identifiable information.

## 4. Public integration language

Public documentation may say:

"PUBLORE is designed to integrate with external identity, research, AI, storage, analytics and enterprise systems through documented, secure interfaces."

Public documentation must not name or describe a private integration partner unless the project owner has explicitly approved that disclosure.

## 5. Generic architecture diagrams

Public diagrams should use neutral labels such as:

- External Identity Provider
- Optional Research Intelligence Service
- AI Model Gateway
- External Billing Provider
- Content Storage
- Enterprise Information System

Do not include internal ecosystem names, service names, repository locations or private technical details.

## 6. Required publication review

Before each public commit:

1. Search changed files for private product and organisation names.
2. Search for local paths, hostnames, IP addresses, internal URLs and repository references.
3. Search for credentials, tokens, secrets and environment data.
4. Inspect diagrams, metadata, comments and examples, not only prose.
5. Confirm all industry examples are generic and do not imply actual customers.
6. Confirm all capability claims reflect the current project status.
7. Confirm no unapproved licensing rights are implied.
8. Review automation logs and artifacts for sensitive output if workflows are enabled.
9. Record the review result in the public release checklist.
10. Stop publication when uncertain; obtain project-owner review.

## 7. Public visibility is not an open-source licence

Repository visibility and copyright licensing are separate. This repository has no approved licence at present. Do not add a licence or grant permissions by implication.

## 8. Handling accidental disclosure

If sensitive information is discovered:

- Stop further publication.
- Notify the project owner.
- Rotate any exposed credentials immediately.
- Assess forks, clones, caches and logs.
- Follow the incident procedure.
- Do not assume deleting the visible file removes historical copies.
- Decide whether Git history remediation is necessary with explicit approval.

## 9. Classification

Use these classifications in private project records:

- **PUBLIC:** approved for this public repository.
- **INTERNAL:** may be shared only with authorised project collaborators.
- **CONFIDENTIAL:** restricted business, architecture, customer or operational information.
- **SECRET:** credentials, keys, tokens and sensitive security material. Never commit to Git.

When in doubt, classify as INTERNAL or higher until reviewed.
