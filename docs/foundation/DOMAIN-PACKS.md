# Domain Packs

- **Status:** Foundation draft
- **Last updated:** 2026-12-17
- **Purpose:** Define how PUBLORE supports different industries without rewriting the core.

## Expanded global domain catalogue

The industry portfolio and candidate domain-pack IDs are maintained in the [Global Domain Pack Catalogue](../specifications/DOMAIN-PACK-CATALOGUE.md). That catalogue covers sector examples, pack maturity levels, configuration layering and prioritisation. It is a proposal register, not a claim that every pack has been implemented or validated.

## Concept

A **domain pack** is a configurable bundle that adapts the PUBLORE core to a specific domain. The core provides the canonical model, transformation, workflow engine, publishing, and governance primitives. Domain packs provide the domain-specific meaning.

## What a domain pack can define

| Element | Examples |
|---|---|
| Content types | journal article, book chapter, policy brief, report, lesson plan, case file, knowledge article |
| Metadata profiles | JATS-like article metadata, Dublin Core profile, internal policy metadata |
| Controlled vocabularies | subject taxonomies, document statuses, contributor roles |
| Validation rules | required abstract, mandatory identifiers, accessibility rules |
| Workflow templates | peer review, editorial approval, legal review, compliance publication |
| Templates/rendering | HTML article template, PDF report template, EPUB book template |
| Transform mappings | import/export mappings for domain formats |
| Permissions/policy hooks | who can publish, who can approve, retention category (enforced with identity system) |
| Forms and data capture | structured intake forms, field schemas, consent notices, submission validation and routing |
| UI labels/navigation (future) | domain terminology and views |

## What a domain pack must not do

- Modify core source code (in future implementation it should be configuration/extension, not fork).
- Bypass governance, audit, or validation controls.
- Require direct access to another system's internal database.
- Make ordinary publishing depend on Optional Research Intelligence Service.
- Claim ownership of identity/billing/commercial administration.

## Pack manifest (conceptual)

```yaml
id: publore.domain.academic-publishing
name: Academic Publishing
version: 0.1.0
status: draft
core_compatibility: ">=0.1 <1.0"
description: "Scholarly publishing workflows and metadata."
content_types:
  - article
  - review
  - issue
  - book_chapter
metadata_profiles:
  - scholarly-article-v1
vocabularies:
  - contributor-roles
  - publication-types
workflows:
  - editorial-peer-review
  - direct-editorial-publish
templates:
  - html-article
  - pdf-article
mappings:
  - docx-to-article
  - article-to-jats-xml
  - article-to-html
validations:
  - scholarly-minimum-metadata
  - accessibility-basic
dependencies: []
```

The manifest format is illustrative; final schema is an implementation decision.

## Initial domain pack candidates

| Pack | Primary users | Typical content | Priority note |
|---|---|---|---|
| Academic & Open Publishing | journals, publishers, research orgs | articles, issues, books, preprints | Initial application (per vision) |
| Enterprise Knowledge | companies, teams | policies, SOPs, knowledge base articles, reports | High value; tests non-academic universality |
| Public Sector Information | agencies, municipalities | notices, regulations, public reports, forms guidance | Tests accessibility/governance demands |
| Education Publishing | schools, training orgs | lessons, modules, assessments, course materials | Tests structured reuse and packaging |
| Research Outputs & Reports | institutes, think tanks | reports, datasets descriptions, briefs | Adjacent to academic; must not require Optional Research Intelligence Service |

Priority order is an open decision (OD-006).

## Domain pack lifecycle

1. **Propose:** define domain problem, users, content types, rules.
2. **Model:** map to canonical model; identify extensions.
3. **Configure:** schemas, vocabularies, workflows, templates, mappings.
4. **Validate:** test with representative content and edge cases.
5. **Review:** completeness, security, accessibility, boundary review.
6. **Approve:** record decision and version.
7. **Maintain:** versioned updates with migration notes.

## Configuration layering

```text
Core defaults
  -> Organisation profile
      -> Domain pack
          -> Project/collection overrides
              -> Item-level exceptions (audited)
```

More specific layers override less specific layers only where allowed by policy. Security and mandatory compliance rules cannot be weakened by lower layers.

## Interoperability with standards

Domain packs should reference relevant standards where appropriate:

- Academic: JATS, DOI metadata, ORCID identifiers (as external refs), Dublin Core, Crossref-style metadata concepts
- Web publishing: HTML5, RSS/Atom/JSON Feed, schema.org
- Accessibility: WCAG, EPUB Accessibility
- Documents: DOCX, PDF/A (where applicable), Markdown
- Archival/packaging: BagIt-like packaging concepts (evaluation), METS/MODS concepts where relevant

Standards adoption is selective and must be documented per pack.

## Example: Academic & Open Publishing pack (foundation profile)

**Content types:** article, review, editorial, issue, book, chapter.

**Minimum metadata:** title, contributors, abstract, language, publication date, identifiers (when available), licence/rights.

**Workflow:** draft -> author revision -> editorial review -> peer review (optional by journal policy) -> decision -> copyedit -> production -> publish.

**Outputs:** HTML article page package, PDF, EPUB (for books/long-form), JATS-aligned XML export, metadata JSON.

**Integrations (optional):** DOI registration, repository deposit, indexing feeds - all via approved interfaces.

## Example: Enterprise Knowledge pack (foundation profile)

**Content types:** policy, procedure, guideline, knowledge article, announcement.

**Minimum metadata:** title, owner, department, effective date, review date, version, classification.

**Workflow:** draft -> subject review -> compliance/legal review (as required) -> approve -> publish -> periodic review.

**Outputs:** HTML, PDF, searchable knowledge index.

**Governance:** retention and review-date enforcement; access classification.

## Related specifications

- [Global Domain Pack Catalogue](../specifications/DOMAIN-PACK-CATALOGUE.md)
- [Master Requirements Catalogue](../specifications/MASTER-REQUIREMENTS-CATALOGUE.md)
- [Platform Structural Tree](../architecture/PLATFORM-STRUCTURAL-TREE.md)

## Risks and controls

| Risk | Control |
|---|---|
| Pack sprawl/inconsistency | Pack manifest schema, review gate, naming conventions |
| Core fork by stealth | "No core fork" rule; extensions via declared hooks only |
| Overfitting to academic domain | Maintain at least one non-academic pack profile in planning |
| Unmanageable config | Layering rules, validation, defaults, audited overrides |
