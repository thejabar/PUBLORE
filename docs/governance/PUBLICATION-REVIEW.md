# Public Documentation Publication Review

- **Status:** Mandatory checklist
- **Last updated:** 2026-12-17
- **Purpose:** Prevent private project information and unsupported claims from entering the public repository.

Complete this review for every public documentation commit.

| Check | Required result |
|---|---|
| Product and organisation names | No unapproved private names |
| Internal project relationships | No unapproved ecosystem or customer relationships |
| Architecture diagrams | Generic labels only; no private topology |
| Integration details | No private endpoints, claims, payloads or contracts |
| Local environment | No machine-specific paths, usernames or hostnames |
| Infrastructure | No internal IPs, domains, deployment topology or service names |
| Secrets | No tokens, keys, credentials, certificates or environment files |
| Commercial information | No private pricing, contracts, negotiations or customer details |
| Capability claims | Status accurately labelled as proposed, specified, implemented or verified |
| Industry examples | Potential uses, not invented customers or deployments |
| Standards claims | No unsupported certification or conformance claims |
| Licensing | No unapproved licence or rights grant |
| Links and metadata | No internal links, private file paths or sensitive metadata |
| Git history and automation | No sensitive content in commits, logs, artifacts or workflows |

## Review decision

- **APPROVED:** every applicable check passes.
- **HOLD:** uncertainty remains; do not publish.
- **REJECTED:** private or misleading information is present; revise and repeat the review.

Reviewer notes and the commit SHA should be recorded in the private project publication record. Do not put internal review commentary in the public repository.
