# Research Landscape

- **Status:** Foundation draft
- **Last updated:** 2026-12-17
- **Purpose:** Summarise relevant products, standards, protocols, and domain needs that inform PUBLORE.

## Method and limits

This is a desk-research foundation summary based on well-known products and standards. It is not exhaustive and does not include proprietary internal assessments of External Identity and Commercial Platform or Optional Research Intelligence Service. Claims should be validated during product/architecture review.

## Product landscape

### Publishing and CMS platforms

| Product | Strengths (relevant) | Limitation for PUBLORE vision |
|---|---|---|
| WordPress | Widely adopted web publishing, plugin ecosystem | Web-page-centric; complex multi-domain canonical modeling requires heavy customization |
| Drupal | Structured content types, workflows, taxonomy | Can be powerful but configuration complexity grows quickly |
| Ghost | Simple publishing experience | Limited enterprise/workflow/transformation scope |
| Craft CMS | Structured content modeling | Primarily CMS; not a full transformation/governance ecosystem |

### Scholarly publishing platforms

| Product | Strengths (relevant) | Limitation for PUBLORE vision |
|---|---|---|
| Open Journal Systems (OJS / PKP) | Mature journal workflow, scholarly metadata | Academic-journal-centric; not a universal domain-pack platform |
| Janeway | Journal publishing platform | Domain-specific to journals/publishing |
| DSpace | Repository/archival for scholarly outputs | Repository-oriented, not full editorial/transformation ecosystem |
| PubPub | Open publishing and collaboration | Focused use case; not universal enterprise/public-sector foundation |

### Knowledge management

| Product | Strengths (relevant) | Limitation for PUBLORE vision |
|---|---|---|
| Confluence | Team knowledge, collaboration | Wiki-centric; portability and structured canonical model limits |
| Notion | Flexible documents/databases | Proprietary model; governance/transformation depth varies |
| SharePoint | Enterprise document management | Microsoft ecosystem lock-in risk; complex to model as universal publishing core |

### Document transformation / authoring

| Product/Tool | Strengths (relevant) | Limitation for PUBLORE vision |
|---|---|---|
| Pandoc | Broad format conversion | Conversion engine, not full publishing/workflow/governance platform |
| LaTeX toolchain | High-quality typesetting | Specialist authoring; steep learning curve |
| Adobe InDesign | Professional layout | Layout-first, proprietary workflows |
| Markdown editors/static site tools | Simple authoring and publishing | Limited workflow/governance/multi-domain needs |

## Standards and protocols

### Content and metadata

| Standard | Relevance to PUBLORE |
|---|---|
| HTML5 | Web output and semantic structure |
| Markdown (CommonMark) | Authoring/import/export format |
| DOCX (OOXML) | Common authoring interchange format |
| PDF / PDF-A | Fixed-layout output and archival profile candidate |
| EPUB 3 | Reflowable digital publication format |
| JATS (Journal Article Tag Suite) | Scholarly article XML structure and interchange |
| Dublin Core | General metadata vocabulary |
| JSON-LD / schema.org | Machine-readable web metadata |
| XML / JSON Schema | Schema definition and validation |

### Identifiers and scholarly infrastructure

| Standard/system | Relevance |
|---|---|
| DOI | Persistent identifier for published outputs |
| ORCID | Researcher identifier (external reference) |
| ROR | Organisation identifier (external reference) |
| ISBN/ISSN | Book/serial identifiers |
| OAI-PMH | Metadata harvesting protocol (evaluation) |

### Accessibility and web

| Standard | Relevance |
|---|---|
| WCAG | Accessibility requirements for web outputs |
| WAI-ARIA | Accessible rich web semantics where needed |
| EPUB Accessibility | Accessibility for EPUB outputs |
| RSS/Atom/JSON Feed | Syndication formats |

### Security and integration

| Standard | Relevance |
|---|---|
| OAuth 2.0 / OpenID Connect | Delegated identity context (with External Identity and Commercial Platform as authority) |
| TLS | Transport security |
| OpenAPI | API contract documentation |
| Webhook signing patterns (HMAC) | Event authenticity |

## Domain needs summary

| Domain | Key needs | PUBLORE implication |
|---|---|---|
| Academic/open publishing | peer review, citations, identifiers, JATS/PDF/HTML, issue structures | Strong workflow + scholarly domain pack |
| Enterprise knowledge | ownership, review dates, classification, search, controlled updates | Governance, taxonomy, access control, knowledge pack |
| Public sector | accessibility, provenance, plain language, retention, public trust | Accessibility, audit, retention, publication controls |
| Education | reusable modules, structured lessons, multi-format delivery | Component reuse, packaging, domain pack |
| Research organisations | reports, metadata richness, discoverability, versioning | Canonical model + metadata + optional Optional Research Intelligence Service integration |

## Patterns PUBLORE should adopt

- Canonical internal model with format-specific import/export.
- Schema-driven content types and metadata.
- Workflow engine with auditable state transitions.
- Domain packs/configuration over forks.
- Standards-based outputs and identifiers.
- API-first integration with explicit contracts.
- Async jobs for heavy transformations.

## Patterns PUBLORE should avoid

- Making one format (e.g., HTML or DOCX) the source of truth.
- Hard-coding academic assumptions into the core.
- Tight coupling to external system databases.
- Requiring optional intelligence services for core publishing.
- Opaque transformations with no validation/loss report.

## Implications for roadmap

- Start with a narrow but real vertical slice (one domain pack, limited formats).
- Prove the canonical model and transformation pipeline early.
- Add a second non-academic pack to validate universality.
- Treat standards compliance as targeted profiles, not blanket claims.

## Sources (names)

- PKP/Open Journal Systems documentation (https://pkp.sfu.ca/software/ojs/)
- Pandoc documentation (https://pandoc.org/)
- W3C WCAG (https://www.w3.org/WAI/standards-guidelines/wcag/)
- W3C HTML (https://html.spec.whatwg.org/)
- JATS (NISO) (https://jats.nlm.nih.gov/)
- Dublin Core Metadata Initiative (https://www.dublincore.org/)
- DOI Foundation (https://www.doi.org/)
- ORCID (https://orcid.org/)
- schema.org (https://schema.org/)
- OpenID Foundation / OAuth 2.0 (https://openid.net/, https://oauth.net/2/)
