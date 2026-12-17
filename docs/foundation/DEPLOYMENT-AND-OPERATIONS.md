# Deployment and Operations

- **Status:** Foundation draft
- **Last updated:** 2026-12-17
- **Purpose:** Define deployment and operational expectations for future PUBLORE implementations.

## Operating model goals

- Deployable in controlled environments (cloud or on-premise) based on approved decision.
- Observable, supportable, and recoverable.
- Secure by default.
- Scales from small team to institutional deployment.
- Does not require Optional Research Intelligence Service for ordinary publishing.

## Deployment profiles (candidate)

| Profile | Use case | Characteristics |
|---|---|---|
| Single-node | pilot/small team | simple deploy, limited scale, full backup discipline |
| Multi-service | institutional/enterprise | separate app, worker, storage, search/index components |
| Hybrid | mixed constraints | local content processing with managed hosting components (only with approved boundaries) |

Selection is an open decision (OD-005).

## Logical runtime components

| Component | Role | Scaling note |
|---|---|---|
| Web/API service | UI/API, auth context enforcement, workflow actions | stateless horizontal scale |
| Worker service | transformations, imports/exports, indexing jobs | queue-driven scale |
| Database/storage | canonical content, metadata, workflow, audit | managed/HA per profile |
| Object storage | assets, source files, rendered packages | durable blob storage |
| Search index | discovery/query | dedicated index service |
| Message/queue | async jobs/events | reliable delivery/retry |

## Environment separation

Minimum environments for future implementation:

- `dev` - development and experimentation
- `test` - automated validation
- `staging` - pre-production verification
- `prod` - live operation

Rules:
- No production secrets in dev/test.
- Production data is not copied to lower environments without approved sanitisation.
- Configuration is environment-specific and version-controlled (excluding secrets).

## Configuration management

- Configuration stored as code/manifests where possible.
- Secrets stored in secret manager / OS-level secure store.
- Domain packs versioned and promoted like code.
- Feature flags for risky capabilities.

## Observability

| Signal | Requirement |
|---|---|
| Logs | structured logs with correlation IDs; no secrets/PII dumps |
| Metrics | request rate, errors, latency, queue depth, job outcomes, storage usage |
| Traces | end-to-end tracing for API and job flows |
| Alerts | actionable alerts for availability, job failures, error spikes, storage exhaustion |

## Backup and recovery

- Regular automated backups for database and object storage metadata.
- Backup integrity checks.
- Documented restore procedure.
- Recovery targets defined during implementation planning (RPO/RTO).
- Test restores periodically.

## Operational runbooks (required before production)

- deploy/rollback
- backup/restore
- key/secret rotation
- incident response
- job queue backlog recovery
- content reindex/re-render
- integration outage handling (External Identity and Commercial Platform / Optional Research Intelligence Service)

## Release and change management (future)

- CI validates docs/tests/builds.
- Staging verification before production.
- Rollback plan for every release.
- Database/content migrations are forward-safe and documented.
- Domain pack changes versioned with compatibility notes.

## Data lifecycle operations

- Retention policies by content class.
- Archive/export procedures.
- Deletion/anonymisation workflows as approved.
- Audit log retention policy.

## Performance and capacity

Initial planning assumptions (to be validated):

- documents range from short articles to large reports/books;
- transformations can be CPU/memory intensive;
- batch imports/exports happen;
- search indexing must keep up with publication events.

Capacity planning must include storage growth for assets, versions, and rendered outputs.

## Local development constraint

The primary Windows working directory is the approved local workspace. During foundation and early setup, keep project files and supporting tools on approved local development storage where feasible. Do not install or modify global tooling during the initial foundation phase.

## Production readiness gate (future)

Before any production deployment:

- security review completed;
- backup/restore tested;
- monitoring/alerts active;
- runbooks available;
- integration contracts tested;
- boundary check passed (no direct DB access);
- performance smoke test completed;
- rollback tested.
