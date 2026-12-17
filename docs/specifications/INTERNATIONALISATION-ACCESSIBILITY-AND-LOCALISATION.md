# PUBLORE Internationalisation, Accessibility and Localisation Architecture

- **Status:** Proposed cross-cutting specification
- **Version:** 0.1
- **Last updated:** 2026-12-17
- **Purpose:** Prevent English-only, left-to-right and single-jurisdiction assumptions from entering the core.
- **Implementation status:** Not authorised

## 1. Globalisation principle

PUBLORE is intended for global use. Global readiness is not achieved by translating interface labels alone. It requires the content model, editor, workflows, search, rendering, identifiers, date handling, metadata, domain packs and operational policies to support language and regional variation.

Internationalisation is a core architectural concern. Localisation is applied through versioned language and regional resource packs.

## 2. Language and text model

The canonical model must preserve:

- BCP 47 language tags where applicable.
- Script and language distinctions.
- Unicode text without lossy normalisation.
- Text direction at document, block and inline levels where needed.
- Original and translated language relationships.
- Transliteration separately from source text.
- Locale-aware dates, numbers and units.
- Language-specific metadata and alternate titles.

Do not assume one document contains one language. Support mixed-language paragraphs, quotations, citations, code and embedded material.

## 3. Right-to-left and mixed-direction support

The experience and rendering layers must support:

- Arabic, Urdu, Persian, Hebrew and other right-to-left scripts.
- Bidirectional paragraphs containing Latin names, numerals, URLs, equations and citations.
- Correct cursor movement, selection, punctuation and inline direction.
- Mixed-direction tables, forms, navigation and metadata.
- Locale-specific numerals where selected.
- Font fallback and shaping requirements.
- Mirrored layout only where semantically and culturally appropriate.

Do not simply reverse text or mirror every interface component.

## 4. Locale and regional data

Store machine timestamps in a timezone-aware, unambiguous form. Render according to user or publication locale. Preserve original source dates where the meaning differs from publication time.

Use explicit units and unit systems. Support conversion without losing the source value, unit, precision or measurement context.

Address formats, names, calendars, numerals, currencies, decimal separators and paper sizes must be localised through profiles, not hard-coded assumptions.

## 5. Translation lifecycle

A translation is a linked derivative, not an unrelated copy.

Track:

- Source document and revision.
- Target language/locale.
- Translation provider or human translator where declared.
- Segment/node alignment.
- Translation memory reference where applicable.
- Review state.
- Stale segments caused by source changes.
- Release relationships.
- Quality and approval evidence.

Machine translation must be labelled as assisted/generated according to policy. High-impact, safety, clinical, legal or regulatory material requires domain-appropriate human validation.

## 6. Accessibility architecture

Target WCAG 2.2 AA for public web experiences unless a stricter requirement applies. This is a design target, not a compliance claim.

Accessibility must cover:

- Semantic heading hierarchy.
- Keyboard operation and visible focus.
- Screen-reader labels and landmarks.
- Alternative text for meaningful images.
- Captions and transcripts for media.
- Accessible tables and header associations.
- Reading order and language declaration.
- Contrast and non-colour-only meaning.
- Accessible authentication and forms.
- Error identification and recovery.
- Reflow, zoom and responsive layout.
- Accessible exported documents where supported.
- Reduced-motion preferences and accessible interactions.

Automated checks are insufficient on their own. Manual assistive-technology and user testing must be planned.

## 7. Accessibility metadata

The canonical model should support accessibility-related properties on content and assets, including alternative descriptions, captions, transcript references, language, reading order, table semantics and accessibility notes.

Validation results must identify missing, questionable or not-applicable criteria. The platform must not fabricate alt text or captions and present them as verified.

## 8. Localisation packs

A localisation pack may contain:

- Interface messages.
- Help and instructional text.
- Date, number and unit formats.
- Locale-specific vocabulary.
- Search tokenisation configuration.
- Typography and font requirements.
- Directionality rules.
- Template translations.
- Regional metadata labels.

A localisation pack must declare the application version it supports and the completeness of its translations.

## 9. Jurisdiction and legal caution

A locale is not a legal jurisdiction. Jurisdiction-specific rules require separate packs, expert review, effective dates and source references. Language selection must never be treated as proof of legal compliance or data residency.

## 10. Acceptance scenarios

- An Arabic or Urdu article can mix RTL text with English acronyms and URLs without corrupting reading order.
- A translated article identifies the exact source revision.
- A source revision marks affected translation segments as requiring review.
- A screen-reader user can navigate the authoring and reading experiences.
- A table remains structurally meaningful in HTML and supported export formats.
- Date rendering changes by locale without changing the underlying timestamp.
- Unsupported accessibility features are reported rather than falsely marked compliant.

## Related documents

- [Master Architecture](../architecture/MASTER-ARCHITECTURE.md)
- [Master Requirements Catalogue](MASTER-REQUIREMENTS-CATALOGUE.md)
- [Standards Adoption Matrix](../research/STANDARDS-ADOPTION-MATRIX.md)
