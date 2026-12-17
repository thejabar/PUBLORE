# Transformation Architecture

- **Status:** Foundation draft
- **Last updated:** 2026-12-17
- **Purpose:** Define how PUBLORE imports, normalises, validates, enriches, renders, and exports content.

## Role in PUBLORE

Transformation is a core capability. It connects external formats and channels to the canonical content model.

```text
Input formats/sources
  (DOCX, Markdown, HTML, XML/JATS, PDF text extraction, JSON, API payloads)
        |
        v
 [Ingest] -> [Parse] -> [Map to Canonical] -> [Normalise] -> [Validate] -> [Enrich]
                                                                              |
                                                                              v
                                                                    Canonical Store
                                                                              |
                                                                              v
                                                         [Render/Package] -> [Publish/Export]
                                                                              |
                                                                              v
Output formats/channels
  (HTML, PDF, EPUB, DOCX, XML/JATS, JSON, feeds, web, archive packages)
```

## Fidelity and traceability baseline

The master architecture defines the required fidelity dimensions and the per-transformation fidelity/loss ledger. Every parser, mapping and renderer specification must trace to the [Master Requirements Catalogue](../specifications/MASTER-REQUIREMENTS-CATALOGUE.md) and [Traceability Matrix](../specifications/TRACEABILITY-MATRIX.md). A binary success flag is not sufficient evidence of a successful conversion.

## Transformation stages

| Stage | Purpose | Inputs | Outputs |
|---|---|---|---|
| Ingest | Accept source safely | file/stream/API payload | source artifact + metadata |
| Parse | Read source structure | source artifact | parsed intermediate representation |
| Map | Convert to canonical | parsed IR + mapping rules | canonical draft content |
| Normalise | Apply consistent structure/rules | canonical draft | normalised canonical content |
| Validate | Check schema/domain/publication rules | canonical content + rules | validation report |
| Enrich | Add derived/suggested metadata | canonical content + services | enriched content (reviewable) |
| Render | Produce output representation | canonical content + template | output artifact |
| Package | Bundle outputs/assets/metadata | artifacts + manifest | publishable package |
| Publish/Export | Deliver to channel or consumer | package | release/export record |

## Design rules

- **Canonical-first.** No direct format-to-format shortcut is the primary path unless explicitly approved as an optimisation with equivalent validation.
- **Loss visibility.** Any lossy mapping must be reported (dropped elements, approximated formatting, unmapped metadata).
- **Idempotency.** Same source + same mapping version + same config = same result.
- **Reproducibility.** Transformation jobs record source checksum, mapping version, config, engine version, and outputs.
- **Safe parsing.** Untrusted inputs are parsed in constrained environments; macros/scripts/active content are not executed.
- **Human review where needed.** Enrichment and lossy imports can produce suggestions requiring review.

## Mapping system

Mappings define how source structures correspond to canonical structures.

A mapping specification includes:

- source format and version
- target canonical type/schema version
- field/block mapping rules
- defaults and fallbacks
- validation rules
- loss/approximation rules
- test fixtures (input/expected output)

Mapping types:

- **Import mappings:** DOCX/HTML/Markdown/XML/JSON -> canonical
- **Export mappings:** canonical -> HTML/PDF/EPUB/DOCX/XML/JSON
- **Metadata mappings:** external metadata schemas -> canonical metadata profile

## Validation model

| Level | Examples | Blocking? |
|---|---|---|
| Structural | malformed source, unreadable file, invalid UTF-8 | Yes |
| Schema | missing required field, wrong type | Yes (for publish; configurable for draft import) |
| Domain | missing abstract for article type, invalid policy state | Configurable by domain pack |
| Accessibility | missing alt text, heading order issues, contrast metadata gaps | Configurable; blocking for designated channels |
| Publication/channel | missing channel metadata, unresolved asset, oversize package | Yes for target channel |

Validation reports must be machine-readable and human-readable.

## Enrichment

Enrichment adds value after canonicalisation. Examples:

- metadata extraction/suggestion (title, language, keywords)
- reference parsing and identifier lookup (via approved interfaces)
- taxonomy suggestions
- readability/quality signals
- accessibility issue detection

Rules:

- Enrichment is advisory unless a domain policy makes a specific check mandatory.
- External enrichment services are optional and must not be required for core publishing.
- AI-assisted enrichment (future) must be labeled, reviewable, and never silently authoritative.

## Rendering and packaging

Renderers produce channel-specific outputs from canonical content plus templates.

- **Web/HTML:** semantic HTML, accessible structure, metadata embedding.
- **PDF:** print-ready layout using templates; preserves accessibility tags where feasible.
- **EPUB:** structured package for reading systems.
- **DOCX:** editable output for round-trip workflows (lossy where noted).
- **XML (e.g., JATS-aligned):** standards-based structured export for domain packs that require it.
- **JSON:** canonical/API export.

Packages include: primary artifact(s), assets, metadata manifest, checksum, and provenance.

## Job model

Long-running transformations run as jobs.

Job record fields (conceptual): job_id, type, status, source_ref, target, config_version, mapping_version, started_at, completed_at, actor_ref, errors, warnings, output_refs.

States: `queued`, `running`, `succeeded`, `succeeded_with_warnings`, `failed`, `cancelled`.

Jobs must be observable and retryable when safe.

## Error handling

- Fail loudly with actionable errors.
- Preserve source artifacts and partial reports.
- Distinguish system failure from validation failure.
- Never publish an output that failed mandatory validation.

## Security considerations

- Treat all imported documents as untrusted.
- Disable active content (macros, scripts, remote fetches during parse unless explicitly allowed).
- Enforce size/time limits.
- Scan or isolate risky binaries as policy requires (implementation decision).
- Log transformation actions for audit.

## Expanded transformation architecture

See [Master Architecture](../architecture/MASTER-ARCHITECTURE.md), [Platform Structural Tree](../architecture/PLATFORM-STRUCTURAL-TREE.md) and [Universal Feature Catalogue](../specifications/UNIVERSAL-FEATURE-CATALOGUE.md) for module IDs, transformation fidelity, semantic diff, visual diff, migration and preservation capabilities.

## Extensibility

New formats are added by:

1. defining parser/renderer contract;
2. creating mapping spec and tests;
3. declaring supported features and known losses;
4. registering through configuration/domain pack where appropriate.

## Open questions

- Which formats are in the first supported set (recommendation: Markdown, DOCX, HTML, PDF export, JSON).
- Whether PDF import is text-extraction only in v1 or includes layout-aware reconstruction.
- Template engine choice (implementation decision).
