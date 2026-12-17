# PUBLORE Standards Adoption and Compatibility Matrix

- **Status:** Research-based evaluation baseline
- **Version:** 0.1
- **Last updated:** 2026-12-17
- **Research checked:** 2026-12-17
- **Purpose:** Select standards by use case, maturity, fit, licence, version and testability.
- **Implementation status:** Not authorised

## 1. Adoption rule

PUBLORE must not implement every available standard. It should adopt standards where they solve a concrete interoperability, preservation, accessibility or domain-exchange problem.

Each standard adoption decision must record:

- Exact standard and version.
- Owning authority.
- Intended use case.
- Normative versus informative status.
- Required conformance scope.
- Mapping to the canonical model.
- Extension strategy.
- Licensing and implementation implications.
- Test suite and fixtures.
- Version upgrade and deprecation approach.

A reference appearing in this table is not proof that PUBLORE conforms to it.

## 2. Content structure and domain exchange

| Standard/reference | Current/source observation | Candidate PUBLORE use | Recommendation | Guardrail |
|---|---|---|---|---|
| HTML Living Standard | WHATWG maintains the web platform standard | Semantic web rendering and import | Adopt for web output | Do not make DOM/HTML the canonical source model |
| CommonMark | CommonMark specification defines a standard Markdown syntax | Text authoring and interchange | Adopt a named supported profile | Document unsupported extensions and round-trip loss |
| OOXML / DOCX | ECMA-376 / ISO/IEC 29500 family | Office document interchange | Support through tested adapters | DOCX features vary; do not promise perfect round-trip |
| PDF | ISO 32000 family | Stable-layout reading and distribution | Support output and controlled extraction | PDF is not a semantic source model; PDF/A is a separate preservation profile |
| EPUB | W3C/DAISY EPUB specifications | Reflowable digital publications | Evaluate for publication export | Validate accessibility and package conformance |
| XML | W3C XML family | Structured exchange and domain profiles | Adopt selectively | XML parsing must be hardened against XXE and entity expansion |
| JSON | IETF RFC 8259 | API and canonical serialization | Adopt | Define schema, versioning and numeric/date handling |

## 3. Scholarly and technical content standards

| Standard/reference | Source/version observation | Candidate use | Recommendation | Guardrail |
|---|---|---|---|---|
| NISO JATS | ANSI/NISO Z39.96-2024, JATS 1.4; NISO states approval in October 2024 | Journal article authoring, publishing and interchange | High-priority scholarly adapter | Maintain profile-specific mapping and conformance tests |
| DITA | OASIS Darwin Information Typing Architecture; topics/maps support reuse and specialization | Technical documentation, procedures and product manuals | High-priority technical-content evaluation | Verify current OASIS release and exact conformance scope at implementation time |
| DocBook | OASIS technical-document schema family | Books, manuals and technical documentation | Evaluate as an interchange profile | Avoid imposing its model on all domains |
| TEI P5 | TEI Guidelines; official release page identified P5 4.12.0, updated 28 July 2026 | Scholarly editions, archival texts and research corpora | Specialist adapter candidate | Use only where text encoding needs justify it |
| MathML | W3C mathematical markup | Equations and formula interchange/rendering | Evaluate for mathematical content | Define support and fallback per renderer |
| JATS BITS | NISO/NLM book interchange tag set | Scholarly books and chapters | Evaluate with JATS roadmap | Do not conflate journal articles with book structures |

## 4. Metadata, identifiers and provenance

| Standard/reference | Role | Recommendation | Guardrail |
|---|---|---|---|
| Dublin Core Terms | General descriptive metadata | Core mapping candidate | Preserve source vocabulary and qualifiers |
| Schema.org / JSON-LD | Public web discovery metadata | Adopt for public structured metadata | Use only terms that accurately describe the resource |
| W3C PROV-DM | Domain-neutral provenance model for entities, activities and agents | Adopt concepts for provenance graph and export | Map PUBLORE events carefully; avoid claiming formal conformance without tests |
| Crossref REST API | Scholarly metadata and DOI-related records | Optional scholarly metadata adapter | Respect service policies, source attribution and record authority |
| ORCID | Researcher identifier ecosystem | External author identifier integration | Do not treat identifier possession as identity verification |
| ROR | Research organisation identifiers | Affiliation/organisation reference | Keep external registry data distinct from verified affiliation |
| DOI | Persistent identifier system | Registration/deposit integration through eligible providers | Registration is a service/eligibility relationship, not just a format feature |
| PREMIS 3.0 | Digital preservation metadata model | Preservation profile evaluation | Apply when archival/preservation requirements justify it |

## 5. Annotation, media and preservation

| Standard/reference | Role | Recommendation | Guardrail |
|---|---|---|---|
| W3C Web Annotation Data Model | Anchored annotations and selectors | Adopt concepts for comments, highlights and review annotations | Anchor stability must be tested after content edits |
| IIIF Image API 3.0 | Interoperable image delivery | Adapter for cultural heritage and high-resolution media | Optional profile, not core requirement |
| IIIF Presentation API 3.0 | Compound object and presentation descriptions | Adapter for digitised books, manuscripts, collections and media | Maintain mapping to canonical assets and sequence |
| IIIF Authorization Flow API 2.0 | Access-controlled IIIF resources | Optional for protected collections | Must align with PUBLORE access policy |
| PREMIS 3.0 | Preservation events, objects, rights and agents | Optional archival metadata exchange | Confirm mapping and retention obligations |
| METS | Digital object packaging and structural metadata | Evaluate for repository/archival packages | Avoid duplicate package concepts without use-case evidence |

## 6. API, identity and event contracts

| Standard/reference | Role | Recommendation | Guardrail |
|---|---|---|---|
| OpenAPI | HTTP API contract description | Adopt for public and partner APIs | Current source identified OpenAPI 3.2.1, dated 10 September 2026; pin supported version |
| JSON Schema | JSON data structure validation | Adopt for schemas and domain pack manifests | Official site identifies 2020-12 as current specification; pin dialect per schema |
| OAuth 2.0 | Delegated authorisation framework | Evaluate for external authorisation | Correct profiles and threat protections required |
| OpenID Connect | Authentication identity layer | Evaluate for federated identity | Keep identity provider and PUBLORE author profile distinct |
| Webhooks | Event notification pattern | Adopt signed, retryable, idempotent delivery | Define signatures, replay protection and retry policy |
| CloudEvents | Event envelope standard | Evaluate for portable event contracts | Do not force adoption if local event needs are smaller |
| ActivityPub | W3C federated social protocol | Future distribution/federation option | ActivityPub 1.1 was published as a First Public Working Draft in December 2026; treat 1.1 as draft, not a stable requirement. The 1.0 Recommendation remains a separate baseline |

## 7. Accessibility and globalisation standards

| Standard/reference | Role | Recommendation | Guardrail |
|---|---|---|---|
| WCAG 2.2 | Web accessibility success criteria | Target WCAG 2.2 AA for public experiences | Requires automated and manual assessment; do not claim compliance without evidence |
| WAI-ARIA | Accessible semantics for web controls | Use where native HTML semantics are insufficient | Prefer native semantic elements first |
| EPUB Accessibility | Accessible EPUB publication guidance | Apply to EPUB export profile | Test each generated package |
| BCP 47 language tags | Language identification | Adopt for document and interface language metadata | Preserve language at relevant content-node level |
| Unicode | Character encoding and text representation | Mandatory foundation | Test normalization, combining marks, scripts and bidirectional text |
| CLDR | Locale data | Evaluate for dates, numbers, currencies and pluralisation | Pin locale data versions for reproducibility |

## 8. Research findings that affect architecture

1. JATS is a strong scholarly interchange candidate, but it is not a universal content model.
2. DITA's topic and map concepts are relevant to technical publishing and reuse, but should not dictate academic or general article modelling.
3. PROV provides domain-neutral provenance concepts that can be mapped to documents, transformations, contributors and review activities.
4. IIIF is valuable for image-rich and compound digital objects, especially libraries, archives and cultural heritage. It is an adapter profile, not a mandatory core dependency.
5. Web Annotation concepts are useful for stable comments and review annotations.
6. WCAG 2.2 should influence editor and output design from the start, rather than being added at the end.
7. OpenAPI and JSON Schema support contract-first interfaces and machine-readable validation.
8. ActivityPub federation should remain optional because protocol implementation creates moderation, abuse, privacy and operational obligations.
9. Preservation standards matter for public archives, research outputs and records-heavy enterprises. Preservation features require a separate retention and custody model.

## 9. Standards decision states

- **Adopt:** selected for a specific defined profile.
- **Evaluate:** likely useful; architecture or implementation spike required.
- **Optional adapter:** useful for a subset of customers or domains.
- **Monitor:** immature, changing or not yet justified.
- **Reject:** unsuitable for the stated use case; rationale required.

## 10. Primary sources

- NISO JATS: https://www.niso.org/standards-committees/jats
- JATS 1.4 publication: https://www.niso.org/publications/z3996-2024-jats
- JATS authoring 1.4: https://jats.nlm.nih.gov/articleauthoring/1.4/
- DITA specification resources: https://www.oasis-open.org/standards/
- TEI Guidelines: https://www.tei-c.org/release/doc/tei-p5-doc/en/html/
- W3C PROV-DM: https://www.w3.org/TR/prov-dm/
- Schema.org releases: https://schema.org/version/latest/
- Crossref REST API: https://www.crossref.org/documentation/retrieve-metadata/rest-api/
- W3C Web Annotation: https://www.w3.org/TR/annotation-model/
- IIIF APIs: https://iiif.io/api/
- PREMIS 3.0: https://www.loc.gov/standards/premis/v3/
- OpenAPI Specification: https://spec.openapis.org/oas/
- OpenAPI 3.2.1: https://spec.openapis.org/oas/v3.2
- JSON Schema: https://json-schema.org/specification
- WCAG 2.2: https://www.w3.org/TR/wcag/
- ActivityPub Recommendation: https://www.w3.org/TR/activitypub/
- ActivityPub 1.1 Working Draft: https://www.w3.org/TR/2026/WD-activitypub11-20261210/

## Related documents

- [Research Landscape](RESEARCH-LANDSCAPE.md)
- [Master Architecture](../architecture/MASTER-ARCHITECTURE.md)
- [Internationalisation and Accessibility](../specifications/INTERNATIONALISATION-ACCESSIBILITY-AND-LOCALISATION.md)
