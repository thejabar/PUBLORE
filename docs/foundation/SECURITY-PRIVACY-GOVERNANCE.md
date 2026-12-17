# Security, Privacy, and Governance

- **Status:** Foundation draft
- **Last updated:** 2026-12-17
- **Purpose:** Define the security, privacy, and governance requirements for PUBLORE.

## Security principles

- **Least privilege.** Users and services get minimum required access.
- **Deny by default.** Unpublished and restricted content is inaccessible unless explicitly allowed.
- **Defense in depth.** Controls at identity, application, data, and infrastructure layers.
- **Auditability.** Security-relevant actions are logged.
- **Safe handling of untrusted content.** Imported files are treated as hostile until parsed/validated safely.
- **Secure by default configuration.** Safe defaults; risky options require explicit opt-in.

## Identity and access

Identity and authentication may be delegated to an external identity provider through an approved contract. PUBLORE is responsible for:

- enforcing authorisation on PUBLORE resources using approved identity/permission context;
- mapping external roles/entitlements to PUBLORE actions;
- maintaining audit trails for access decisions;
- supporting tenant/organisation scoping where required.

PUBLORE must not store passwords or own primary credential lifecycle.

### Authorisation model (conceptual)

| Dimension | Examples |
|---|---|
| Subject | user/service identity reference (external) |
| Organisation/tenant | publisher, institution, team |
| Resource | work, version, collection, asset, workflow task, publication |
| Action | view, create, edit, review, approve, publish, export, configure, administer |
| Condition | state, classification, embargo, ownership, domain pack policy |

## Data protection

| Concern | Requirement |
|---|---|
| Data in transit | TLS for external and internal network calls |
| Data at rest | Encryption at rest for storage volumes/databases where supported |
| Secrets | Managed secret store; no secrets in git or logs |
| Backups | Encrypted backups; access-controlled restore process |
| Key management | Rotation policy; limited access |

## Privacy

PUBLORE may handle personal data in content metadata (names, affiliations, contact details, contributor IDs) and operational logs.

Requirements:

- collect minimum personal data needed for publishing/workflow functions;
- define retention for content, logs, and drafts;
- support access/export/deletion workflows as required by applicable policy/law and system boundaries;
- avoid storing personal data in free-form logs;
- classify personal/confidential data in content and metadata.

This foundation does not assert legal compliance for a specific jurisdiction; implementation must undergo jurisdiction-specific review.

## Content governance

| Control | Purpose |
|---|---|
| Workflow states | Prevent premature publication |
| Approval rules | Ensure required review happens |
| Version history | Trace changes and decisions |
| Audit logs | Accountability and incident investigation |
| Retention schedules | Manage lifecycle and storage risk |
| Classification labels | Control access and handling |
| Legal/compliance review hooks | Support domain-specific approval |

## Audit events (minimum)

- authentication/authorisation context accepted or denied
- content created/edited/deleted/archived
- version state changes
- workflow assignments and decisions
- publication/retraction/correction actions
- export/transformation job execution
- configuration and domain pack changes
- integration exchanges (metadata-level, no secret leakage)

Audit records must be tamper-evident in storage design (implementation requirement) and time-stamped.

## Secure content handling

- Parse untrusted documents in isolated/sandboxed processing where feasible.
- Disable macro execution and active scripting.
- Limit file size, decompression ratio, parse time, and external resource fetches.
- Validate media types and file signatures.
- Store original uploads separately from processed outputs.
- Scan for malware where deployment policy requires.

## Supply chain and development security (future implementation)

- Dependency scanning and updates.
- Signed builds/artifacts where practical.
- CI checks for secrets, vulnerabilities, and lint/test gates.
- Reproducible build practices where feasible.
- Review required for security-sensitive changes.

## Incident response (foundation requirement)

Implementation must define:

- severity levels and response SLAs;
- logging and alerting paths;
- containment, eradication, recovery steps;
- communication/escalation owners;
- post-incident review and decision-log follow-up.

## Governance controls

| Area | Control |
|---|---|
| Scope | Charter + governance docs + decision log |
| Boundaries | Ownership matrix; no direct DB access rule |
| Changes | Decision log for material changes |
| Quality | Ten completeness reviews + gap analysis |
| Release (future) | Approval gates before implementation/deployment |

## Risks and mitigations

| Risk | Mitigation |
|---|---|
| Privilege escalation via integration bug | Deny-by-default, contract tests, audit logs |
| Sensitive data leakage in logs/exports | Data classification, redaction rules, export review |
| Malicious document upload | Safe parsing, sandboxing, limits, scanning |
| Unauthorised publication | Workflow gates, permission checks, audit |
| Data loss | Versioning, backups, tested restore |
| Boundary violation | Governance checks, code review rules, interface-only integration |
