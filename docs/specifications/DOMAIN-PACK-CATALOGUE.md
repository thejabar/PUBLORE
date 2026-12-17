# PUBLORE Global Domain Pack Catalogue

- **Status:** Proposed domain portfolio
- **Version:** 0.1
- **Last updated:** 2026-12-17
- **Purpose:** Map global industries to configurable document, workflow, metadata and governance profiles.
- **Implementation status:** Not authorised

## 1. Purpose and limits

A domain pack adapts PUBLORE to a field of work. It is a declarative bundle of content schemas, metadata profiles, vocabularies, workflow definitions, validation rules, output profiles, templates, localisation resources and integration profiles.

The catalogue is deliberately broad. It does not claim that all listed domain packs are built, legally compliant or suitable for every organisation. Every pack requires discovery with domain experts, jurisdictional analysis, security review and conformance tests.

A pack is not a separate product fork. It operates on the same core and declares its compatibility requirements.

## 2. Domain pack model

Every pack must declare:

- Stable pack identifier and semantic version.
- Domain, sub-domain and intended user groups.
- Supported PUBLORE core/schema versions.
- Content types and schema definitions.
- Required and optional metadata.
- Vocabulary and terminology references.
- Workflow profiles and role requirements.
- Validation rules with severity and evidence.
- Output and interchange profiles.
- Rights, privacy, retention and security considerations.
- External identifiers and integrations.
- Localisation resources.
- Dependencies, licences, provenance and trust status.
- Test fixtures and conformance results.
- Upgrade, deprecation and migration notes.

Packs are declarative by default. Executable extensions require a separate signed extension mechanism and security approval.

## 3. Global domain portfolio

### 3.1 Knowledge, education and research

| Pack ID | Domain pack | Example document types | Special considerations |
|---|---|---|---|
| DP-EDU | Education and Learning | Lesson, course unit, learning resource, assessment brief, study guide | Learning outcomes, accessibility, versioning, LMS exchange |
| DP-HED | Higher Education | Dissertation, thesis, programme handbook, academic report | Institutional templates, assessment workflows, authorship |
| DP-RES | Research Organisations | Research report, protocol, dataset description, technical brief | Provenance, data links, funder and organisation metadata |
| DP-SCH | Scholarly Publishing | Journal article, review, editorial, book chapter, proceedings | JATS profiles, peer review, corrections, identifiers |
| DP-LIB | Libraries and Archives | Catalogue record, finding aid, archival description, digitised item | Preservation metadata, rights, authority records |
| DP-TRN | Training and Professional Development | Training module, competency guide, certification material | Competency mapping, controlled release, assessment evidence |

### 3.2 Healthcare and life sciences

| Pack ID | Domain pack | Example document types | Special considerations |
|---|---|---|---|
| DP-HLT | Healthcare Knowledge | Clinical guideline, patient education resource, care pathway | Clinical governance, review dates, patient privacy, source evidence |
| DP-PHA | Pharmaceuticals | Product information, technical dossier section, safety communication | Jurisdictional regulatory review, controlled versions, evidence |
| DP-BIO | Biotechnology | Research protocol, laboratory method, study report | Experiment provenance, equipment/reagent references, data lineage |
| DP-MED | Medical Devices | Instructions for use, technical file section, safety notice | Device/model applicability, change control, market-specific requirements |
| DP-PUBH | Public Health | Health advisory, surveillance report, policy brief | Timeliness, evidence grade, translation and accessibility |

### 3.3 Finance, legal and professional services

| Pack ID | Domain pack | Example document types | Special considerations |
|---|---|---|---|
| DP-BNK | Banking and Financial Services | Policy, product disclosure, client communication, risk report | Jurisdictional rules, approval chain, customer confidentiality |
| DP-INS | Insurance | Policy wording, claims guidance, underwriting manual | Product/version applicability, controlled distribution |
| DP-ACC | Accounting and Audit | Audit report, working-paper index, accounting policy | Evidence references, restricted workpapers, retention |
| DP-LEG | Legal Services | Legal memorandum, contract, case note, policy | Privilege, confidentiality, jurisdiction and matter boundaries |
| DP-CNS | Consulting and Advisory | Client report, proposal, assessment, recommendation | Client confidentiality, reusable methodology, deliverable rights |
| DP-PRF | Professional Associations | Practice standard, guidance note, member bulletin | Committee approval, edition history, public/private member access |

### 3.4 Energy, engineering and built environment

| Pack ID | Domain pack | Example document types | Special considerations |
|---|---|---|---|
| DP-OIL | Oil and Gas | Technical procedure, operations manual, safety case section | Asset/site applicability, controlled revisions, safety review |
| DP-ENE | Energy and Utilities | Operating instruction, grid report, environmental notice | Critical infrastructure controls, jurisdictional oversight |
| DP-CON | Construction | Specification, method statement, inspection report, handover record | Project/asset links, drawing references, revision status |
| DP-REA | Real Estate | Property report, valuation narrative, market publication | Location metadata, rights, data freshness, jurisdiction |
| DP-AER | Aerospace and Aviation | Maintenance publication, service bulletin, procedure | Applicability by model/configuration, strict revision control |
| DP-AUT | Automotive | Service manual, parts bulletin, technical service information | Model/variant applicability, diagrams, release tracking |
| DP-MIN | Mining and Extractives | Site procedure, technical report, rehabilitation plan | Site context, safety and environmental review |
| DP-ENG | Engineering and Technical Services | Design basis, calculation report, engineering instruction | Units, equations, drawing links, approval and revision control |

### 3.5 Manufacturing, supply chain and operations

| Pack ID | Domain pack | Example document types | Special considerations |
|---|---|---|---|
| DP-MFG | Manufacturing | Work instruction, quality manual, process specification | Product/line applicability, controlled copies |
| DP-FOO | Food Production | Food safety plan, specification, quality procedure | Hazard analysis references, traceability, jurisdiction |
| DP-LOG | Logistics and Supply Chain | Operating procedure, shipment guide, supplier specification | Partner exchange, location/time, version applicability |
| DP-AGR | Agriculture | Field guide, crop protocol, research bulletin | Location, season, species, language |
| DP-RET | Retail and Commerce | Product content, catalogue, customer guidance | Product variants, channel syndication, claims review |
| DP-HOS | Hospitality and Tourism | Service guide, destination content, operating manual | Localisation, seasonal updates, public accessibility |

### 3.6 Technology, media and communications

| Pack ID | Domain pack | Example document types | Special considerations |
|---|---|---|---|
| DP-SWD | Software and Developer Documentation | API reference, release notes, tutorial, runbook | Versioned code examples, OpenAPI, release compatibility |
| DP-IT | IT Services and Operations | Knowledge article, incident guide, service procedure | Operational classification, ownership, review reminders |
| DP-TEL | Telecommunications | Network procedure, service guide, technical report | Product/network applicability, controlled diagrams |
| DP-MED | Media and Journalism | Article, interview, transcript, investigation package | Source protection, correction records, rights |
| DP-ENT | Entertainment and Creative Industries | Script, production bible, press kit, catalogue | Contributor credits, rights, version and media links |
| DP-PUB | General Publishing | Book, magazine, newsletter, editorial collection | Editions, pagination, ISBN/ISSN references, rights |
| DP-MKT | Marketing and Communications | Campaign brief, brand guide, product story, announcement | Brand control, approval, audience and channel variants |

### 3.7 Government, non-profit and public interest

| Pack ID | Domain pack | Example document types | Special considerations |
|---|---|---|---|
| DP-GOV | Government and Public Administration | Policy, consultation, public notice, guidance | Accessibility, lawful publication, records and retention |
| DP-INT | International Organisations | Programme report, policy paper, multilingual publication | Multilingual authorship, permissions, formal approvals |
| DP-NGO | NGOs and Civil Society | Impact report, field guidance, programme brief | Donor requirements, safeguarding, sensitive data |
| DP-ENV | Environment and Sustainability | Environmental assessment, monitoring report, sustainability disclosure | Data provenance, methods, reporting frameworks |
| DP-HR | Human Resources | Employee handbook, job framework, policy | Restricted employee data, jurisdictional overlays |
| DP-DEF | Defence and Controlled Environments | Controlled technical publication, authorised procedure | Export control, classification, access segregation; not a default public pack |

### 3.8 Emerging and specialist sectors

The universal framework should also allow new packs for space systems, robotics, quantum technology, climate technology, digital assets, public utilities, smart cities, cultural heritage, sports organisations, scientific instruments and other emerging fields.

These are candidate domains, not a claim that a suitable schema or regulatory pack already exists.

## 4. Domain configuration layers

Resolve configuration in this order:

1. Core platform constraints.
2. Global domain profile.
3. Industry/sub-industry pack.
4. Jurisdiction overlay.
5. Organisation overlay.
6. Publication, project or product profile.
7. User-level preferences where policy permits.

A lower layer may specialise or tighten requirements. It must not override non-negotiable security, privacy or audit constraints.

Conflicts must be detected and reported. Silent override is prohibited.

## 5. Pack maturity levels

| Level | Meaning | Required evidence |
|---|---|---|
| L0 - Concept | Candidate domain identified | Problem statement and stakeholder map |
| L1 - Modelled | Content types and metadata mapped | Schema draft and terminology sources |
| L2 - Configured | Workflow, rules and outputs described | Pack manifest and configuration review |
| L3 - Tested | Conformance fixtures pass | Automated and expert review report |
| L4 - Validated | Target users and relevant domain experts accept it | User validation and governance evidence |
| L5 - Maintained | Versioning, support and change management operational | Maintainer, support policy and release record |

No pack may be marketed as compliant or production validated solely because it reaches L3.

## 6. Initial pack prioritisation criteria

Do not choose a pack only because it is easy to model. Score candidate packs against:

- Clear initial user demand.
- Reuse of universal platform primitives.
- Document format coverage.
- Workflow complexity.
- Regulatory and safety risk.
- Availability of domain experts.
- Availability of representative test fixtures.
- Demonstration of cross-industry reuse.
- Integration dependencies.
- Support and maintenance cost.

A suggested validation sequence is: Open/Academic Publishing, Enterprise Knowledge, Technical Documentation, Education, then one selected regulated or specialised domain after expert review. This is a proposal, not an approved release commitment.

## 7. Domain pack governance

Each pack must have:

- Named maintainer and reviewer.
- Source and licence register for imported vocabularies.
- Compatibility declaration.
- Security review.
- Test suite.
- Version and changelog.
- Deprecation policy.
- Migration guide.
- Explicit jurisdictional limitations.
- Approval state.

## Related documents

- [Domain Packs foundation](../foundation/DOMAIN-PACKS.md)
- [Platform Structural Tree](../architecture/PLATFORM-STRUCTURAL-TREE.md)
- [Master Requirements Catalogue](MASTER-REQUIREMENTS-CATALOGUE.md)
- [Universal Feature Catalogue](UNIVERSAL-FEATURE-CATALOGUE.md)
