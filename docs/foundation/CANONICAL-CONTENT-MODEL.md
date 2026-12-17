# Canonical Content Model

- **Status:** Foundation draft
- **Last updated:** 2026-12-17
- **Purpose:** Define the canonical internal representation for PUBLORE content.

## Why a canonical model

PUBLORE must accept, manage, transform, and publish content across many formats and domains. A canonical model provides one stable representation so that:

- imports map diverse inputs into a known structure;
- validation and workflows operate on consistent objects;
- exports/renderers produce outputs from the same source of truth;
- domain packs extend the model without forking it.

## Design principles

- **Semantic over presentational.** Store meaning and structure first; presentation is a rendering concern.
- **Structured but extensible.** Core fields are stable; extensions come through typed metadata and domain packs.
- **Versioned.** Every meaningful change is traceable.
- **Linkable.** Content can reference other content, assets, people, organisations, places, and external identifiers.
- **Portable.** The model can be serialised to documented formats (e.g., JSON, XML) without loss of core meaning.

## Core entities

| Entity | Description | Key fields (conceptual) |
|---|---|---|
| Work | The logical intellectual/operational item across versions | work_id, type, title, language, domain_pack, status, created_at, owner_scope |
| Expression/Version | A specific version of a Work | version_id, work_id, version_label, state, content_body, metadata, created_by_ref, created_at |
| Component | Reusable structured block (section, table, figure, abstract, clause) | component_id, type, body, attributes, order, parent_id |
| Asset | Binary/supporting file (image, data file, supplementary material) | asset_id, media_type, filename, checksum, size, storage_ref, rights |
| Metadata Profile | Structured descriptive/admin metadata | profile_id, schema_ref, fields, identifiers |
| Relation | Typed link between entities | relation_id, from_id, to_id, relation_type, direction, provenance |
| Collection | Grouping of works (issue, series, knowledge base, dossier) | collection_id, type, title, ordering, rules |
| Publication | A publishable release of a work/version to a channel | publication_id, version_id, channel, published_at, status, access_policy |
| Term | Taxonomy/category term | term_id, scheme, label, parent, external_id |

## Content body model

The canonical body is a structured tree of components/blocks, not a format-specific blob.

Representative block types:

- structural: section, heading, paragraph, list, list_item, blockquote
- data: table, row, cell, code_block, math
- media: figure, image_ref, media_ref, caption
- scholarly/enterprise: abstract, citation, footnote, reference_entry, clause, definition
- metadata blocks: title_block, contributor_block, identifier_block

Each block may carry:

- `id` (stable within version)
- `type`
- `attributes` (typed key/values)
- `children` / `text` / `inline marks`
- `provenance` (source mapping info where relevant)

Inline marks include emphasis, strong, link, citation reference, code, sub/sup, footnote ref, and custom domain marks.

## Metadata model

Metadata is split into layers:

| Layer | Examples | Notes |
|---|---|---|
| Core descriptive | title, subtitle, abstract/summary, language, keywords, dates | Required baseline for all works |
| Contributor | authors/editors/owners, affiliations, roles, contributor IDs | Person IDs are external references when owned by another system |
| Identifier | internal ID, DOI/handle/ISBN/ISSN/URI where applicable | External identifiers stored as typed values |
| Rights/access | licence, copyright, access level, embargo | Rights metadata stored; enforcement via policy/workflow |
| Provenance | source system, import job, original format, checksum | Supports audit and transformation traceability |
| Domain extension | journal article metadata, policy clause type, learning objective, case number | Provided by domain packs |

## Identifier strategy

- Every core entity gets a stable internal PUBLORE ID (format decided at implementation).
- External identifiers are stored as typed (`scheme`, `value`, `status`, `source`).
- Internal IDs are never replaced by external IDs; external IDs map to internal entities.
- Deduplication rules are domain-pack/configurable.

## Versioning model

| State | Meaning |
|---|---|
| draft | Editable working version |
| in_review | Under editorial/review workflow |
| approved | Approved for publication but not yet released |
| published | Publicly or internally released version |
| corrected | Published version superseded by a correction |
| retracted/withdrawn | Removed from active use with recorded reason |
| archived | Preserved, not active |

Rules:

- Published versions are immutable; changes create a new version.
- A Work may have multiple versions; one or more may be published depending on channel/policy.
- Relations between versions (supersedes, corrects, translates, derives_from) are explicit.

## Relationship model

Common relation types:

- `part_of` / `has_part`
- `references` / `is_referenced_by`
- `supersedes` / `is_superseded_by`
- `corrects` / `is_corrected_by`
- `translation_of` / `has_translation`
- `derived_from`
- `related_to` (typed, with caution)

Relations must carry provenance and be queryable.

## Validation

Validation occurs at multiple levels:

- **Schema validation:** required fields, types, controlled vocabularies.
- **Structural validation:** allowed blocks, nesting, required components.
- **Domain validation:** domain-pack rules (e.g., article must have abstract; policy must have effective date).
- **Publication validation:** channel-specific readiness (e.g., accessibility checks, required metadata, asset resolution).

## Serialisation

The canonical model must support serialisation to:

- JSON (primary machine interchange)
- XML (where standards require, e.g., JATS/TEI-aligned exports)
- Markdown/text derivatives (loss-aware)

Serialisation formats must be versioned and documented.

## Extensibility rules

- Core entities/fields change only through recorded decisions.
- Domain packs may add: content types, metadata fields, vocabularies, validation rules, block types (registered), workflows, templates.
- Extensions must declare namespace, schema, and compatibility.
- Unknown extensions must be preserved during round-trips where possible (no silent drop).

## Open questions

- Final internal ID format (UUID/ULID/other) - implementation decision.
- Storage strategy for large bodies (document store vs relational + blob vs hybrid) - implementation decision.
- Degree of real-time collaborative editing in canonical form - roadmap decision.
