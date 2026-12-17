# Technical Foundation

- **Status:** Foundation draft
- **Last updated:** 2026-12-17
- **Purpose:** Define the technical direction for PUBLORE at a foundation level.

## Scope

This document describes the intended system shape, core components, and technical principles. It is not an implementation specification and does not authorise code, database, or infrastructure work.

## Design goals

1. **Universal core.** Support multiple domains through configuration, not forks.
2. **Canonical model.** Represent content in a stable internal model independent of input/output formats.
3. **Transformation-first.** Make import, normalisation, validation, enrichment, rendering, and export first-class.
4. **Workflow-aware.** Model editorial and publishing lifecycles explicitly.
5. **Integration-safe.** Use documented interfaces; no direct cross-system DB access.
6. **Independent operation.** Ordinary publishing works without Optional Research Intelligence Service.
7. **Governable.** Support audit, permissions, retention, and policy enforcement.
8. **Portable.** Avoid lock-in through documented models and standard formats.

## System context

```text
+--------------------+        approved interface        +----------------------+
|  External Identity and Commercial Platform   | <------------------------------> |        PUBLORE       |
| identity/auth/     |   identity/entitlements context  | content, workflow,   |
| roles/permissions/ |                                  | transformation,      |
| billing/commercial |                                  | publishing           |
+--------------------+                                  +----------+-----------+
                                                                   |
                                                                   | approved interface (optional)
                                                                   v
                                                        +----------------------+
                                                        |      Optional Research Intelligence Service       |
                                                        | research-intelligence|
                                                        +----------------------+

External channels/formats: web, PDF, EPUB, HTML, DOCX, XML, Markdown, JSON, APIs, feeds, archives
```

PUBLORE may also operate standalone (no Optional Research Intelligence Service) and in environments where External Identity and Commercial Platform provides identity/commercial services through an agreed contract.

## Core components (conceptual)

| Component | Responsibility | Owns |
|---|---|---|
| Content Core | Canonical content model, versioning, metadata, relationships | Content objects, revisions, semantic structure |
| Transformation Engine | Import/export, mapping, validation, rendering, enrichment | Transformation jobs, mappings, validation results |
| Workflow Engine | Configurable editorial/publishing states and transitions | Workflow definitions, task state, audit events |
| Publishing Manager | Channels, packages, releases, access rules, distribution metadata | Publications, releases, channel outputs |
| Domain Pack Manager | Loads domain-specific schemas, rules, workflows, templates | Pack manifests, profiles, configuration bindings |
| Integration Gateway | Approved inbound/outbound interfaces to external systems | API contracts, adapters, sync records (no foreign DB access) |
| Governance & Audit | Policy checks, audit trail, retention, traceability | Audit logs, policy decisions, retention schedules |
| Search/Discovery Index (logical) | Indexes published/managed content for discovery | Search documents, facets, indexing state |

## Conceptual data areas

- **Content:** canonical documents, components, assets, metadata, relations.
- **Workflow:** definitions, instances, assignments, decisions, comments, audit trail.
- **Publication:** publications, issues/collections, releases, channels, distribution records.
- **Transformation:** source artifacts, mappings, jobs, outputs, validation reports.
- **Configuration:** domain packs, templates, rules, taxonomies, feature flags.
- **Integration:** external references, interface events, sync status.

No identity credentials or billing ledgers are owned by PUBLORE; it stores only the external references/claims needed for authorised operation as defined by interface contracts.

## Key technical principles

- **Canonical-first:** all imports map to canonical; all exports render from canonical.
- **Schema-driven:** content types and metadata are defined by schemas/profiles, not hard-coded per domain.
- **Event-aware:** significant actions (create, revise, submit, approve, publish, transform, export) emit auditable events.
- **Idempotent transformations:** the same input + mapping + version should produce the same output.
- **Fail-safe integrations:** external system outages degrade optional features, not core publishing.
- **Explicit versioning:** drafts, published versions, and corrections are distinct.
- **Secure defaults:** least privilege, deny-by-default for unpublished content, audited administrative actions.

## Non-functional requirements (foundation)

| Category | Requirement |
|---|---|
| Security | Strong access control, audit logs, secure secrets handling, safe parsing of untrusted documents |
| Privacy | Data minimisation, configurable retention, export/delete support where required by policy |
| Reliability | Recoverable jobs, no silent data loss, clear failure states |
| Performance | Handle large documents and batch transformations; asynchronous long-running jobs |
| Scalability | Horizontal scaling for stateless services; scalable storage/indexing |
| Accessibility | Published outputs support accessibility standards (e.g., WCAG-aware rendering) |
| Portability | Export canonical content and metadata in documented formats |
| Observability | Logs, metrics, traces, job status, audit events |

## Technology posture

The foundation phase does not lock a stack. Future stack selection must satisfy:

- strong structured-data and document processing support;
- mature web/API ecosystem;
- good support for background jobs and observability;
- deployable on-premise and cloud;
- compatible with secure enterprise operation.

Stack selection is recorded as open decision OD-002.

## Expanded architecture

The complete logical architecture, bounded-context ownership and structural source tree are maintained in the [Master Architecture](../architecture/MASTER-ARCHITECTURE.md) and [Platform Structural Tree](../architecture/PLATFORM-STRUCTURAL-TREE.md). The current file remains the concise foundation summary.

## Related documents

- [Master Architecture](../architecture/MASTER-ARCHITECTURE.md)
- [Platform Structural Tree](../architecture/PLATFORM-STRUCTURAL-TREE.md)
- [Canonical Content Model](CANONICAL-CONTENT-MODEL.md)
- [Transformation Architecture](TRANSFORMATION-ARCHITECTURE.md)
- [Domain Packs](DOMAIN-PACKS.md)
- [Product Capabilities](PRODUCT-CAPABILITIES.md)
- [Interoperability and Integrations](INTEROPERABILITY-AND-INTEGRATIONS.md)
- [Security, Privacy, and Governance](SECURITY-PRIVACY-GOVERNANCE.md)
- [Deployment and Operations](DEPLOYMENT-AND-OPERATIONS.md)
- [Implementation Roadmap](IMPLEMENTATION-ROADMAP.md)
