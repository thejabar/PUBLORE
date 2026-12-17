# Interoperability and Integrations

- **Status:** Foundation draft
- **Last updated:** 2026-12-17
- **Purpose:** Define how PUBLORE integrates with external systems safely.

## Integration principles

1. **Approved interfaces only.** No direct database access to another system.
2. **Clear ownership.** Every data element has a system of record.
3. **Loose coupling.** Integrations use contracts, not shared internals.
4. **Graceful degradation.** Optional integrations fail without breaking core publishing.
5. **Auditability.** Integration calls and data exchanges are logged.
6. **Least privilege.** Each integration gets only the access it needs.

## System boundary matrix

| System | Owns | PUBLORE may do | PUBLORE must not do |
|---|---|---|---|
| PUBLORE | Content, editorial workflows, publication data, content structures, document transformation | Store/manage/publish content; run transformations; expose PUBLORE APIs | Own identity/billing; own research intelligence; access foreign DBs |
| External Identity and Commercial Platform | Identity, authentication, roles, permissions, billing, commercial administration | Validate identity/session context; request authorisation decisions; receive entitlement/billing context via contract | Create alternate user store; bypass auth/permissions; read/write Admin DB |
| Optional Research Intelligence Service | Research-intelligence capabilities | Request/provide approved research-intelligence signals via contract | Depend on Optional Research Intelligence Service for ordinary publishing; copy internal models/DB; own research intelligence |

## Integration patterns

| Pattern | Use | Notes |
|---|---|---|
| REST/HTTP API | Synchronous queries/commands | Preferred default; versioned contracts |
| Webhooks/events | State change notifications | Signed, retryable, idempotent handlers |
| File/package exchange | Bulk import/export | Manifest + checksums + validation report |
| OIDC/OAuth2 token flow | Identity context delegation | External Identity and Commercial Platform remains authority |
| Scheduled sync | Non-real-time reference updates | Only for approved reference data; no DB replication |

## External Identity and Commercial Platform integration (conceptual)

**Status:** boundary defined; contract not confirmed in this phase.

| Direction | Data | Purpose |
|---|---|---|
| Admin -> PUBLORE (or token claim) | authenticated identity context, user reference, role/permission/entitlement claims | authorise actions in PUBLORE |
| PUBLORE -> Admin | authorisation check request, usage/billing event (if approved) | enforce commercial/permission rules |
| Admin -> PUBLORE | organisation/tenant context (approved fields only) | scope content and configuration |

**Independence rule:** PUBLORE stores external user/tenant references, not credential secrets. If Admin is unavailable, behaviour must follow an explicit fail-safe policy (e.g., read-only or deny protected actions), never silent privilege escalation.

## Optional Research Intelligence Service integration (conceptual)

**Status:** optional; contract not confirmed.

| Direction | Data | Purpose |
|---|---|---|
| PUBLORE -> Optional Research Intelligence Service | publication/content metadata references (approved) | request research-intelligence analysis |
| Optional Research Intelligence Service -> PUBLORE | intelligence signals/annotations (approved) | enrich discovery or editorial insight |

**Independence rule:** if Optional Research Intelligence Service is unavailable, PUBLORE continues all ordinary publishing, editorial, and transformation functions. Optional Research Intelligence Service-derived data is marked as external/provenanced.

## External standards/interfaces (candidate)

| Area | Candidate standard/interface | Use |
|---|---|---|
| Metadata | Dublin Core, JSON-LD, schema.org | discovery and metadata exchange |
| Scholarly | JATS XML, DOI metadata, OAI-PMH (evaluate) | academic publishing/export/indexing |
| Syndication | RSS, Atom, JSON Feed | content feeds |
| Identifiers | DOI, ORCID, ROR, ISBN/ISSN (as references) | external identifier linking |
| Accessibility | WCAG, EPUB Accessibility | output quality |
| Documents | DOCX, PDF, EPUB, HTML, Markdown | transformation formats |
| Auth | OAuth2/OIDC | delegated identity context (authority remains External Identity and Commercial Platform) |
| Webhooks | Signed HTTP webhooks | event delivery |

Adoption requires evaluation and a recorded decision per interface.

## API design rules (future)

- Versioned APIs (`/v1/...`).
- Explicit schemas (OpenAPI/JSON Schema).
- Idempotency keys for mutating operations where needed.
- Pagination, filtering, and rate limits.
- Clear error model.
- Audit correlation IDs.
- No internal DB IDs leaked as the only integration contract unless intentionally stable.

## Data exchange rules

- Use documented schemas and field definitions.
- Include provenance (`source`, `timestamp`, `contract_version`).
- Prefer minimal data exchange.
- Classify data sensitivity before exchange.
- Handle PII according to privacy rules and contracts.

## Failure modes and fallbacks

| Integration | Failure | Fallback |
|---|---|---|
| External Identity and Commercial Platform auth/permissions | unavailable/timeout | deny protected actions; allow only explicitly approved anonymous/public paths; log incident |
| External Identity and Commercial Platform billing/entitlement | unavailable | follow contract-defined safe mode (usually deny new commercial action, preserve existing content) |
| Optional Research Intelligence Service intelligence | unavailable | hide/mark intelligence features unavailable; core publishing unaffected |
| External identifier service | unavailable | queue/retry lookup; allow manual identifier entry if policy permits |
| Export/render dependency | failure | fail job with report; do not publish broken output |

## Security requirements for integrations

- TLS in transit.
- Signed webhooks or equivalent verification.
- Secrets in managed secret stores, never in repo.
- Least-privilege credentials per integration.
- Rotatable credentials.
- Rate limiting and abuse protection.
- Input validation on all inbound payloads.

## Open questions

- Exact External Identity and Commercial Platform contract (endpoints, claims, entitlements) - requires confirmed assessment.
- Exact Optional Research Intelligence Service contract and data model - requires confirmed assessment.
- Whether OAI-PMH is needed for first academic release.
- Event bus vs direct webhooks for first implementation.
