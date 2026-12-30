# Changelog

All notable changes to this specification are listed here.
The format follows [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/),
and versions follow [Semantic Versioning 2.0.0](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.2.20] - 2026-12-30

### Added

- The terms of the registry capability (22 terms): back-off, take-over, bill of materials, build record, business record, circuit breaker, completion, fixture data, fixture stand-in, log shard, management interface, message broker, module matrix, proof of concept, Quarkus stream, readiness check, row, runtime module, stub, support matrix, test clock and test fixture.

### Changed

- The outbox now allows at most one per capability, not one per application, in English and in French.

## [0.2.19] - 2026-12-25

### Added

- The terms of the capability specification (14 terms): capability, capability id, block, Quarkus extension, extension capability name, port, provider type, consumer type, assembly, reference assembly, deployment mode, override route, outbox and open-source software steward.

## [0.2.18] - 2026-12-16

### Added

- The terms of the consolidation round of the application specifications (6 terms): closure coding, deemed decision, holder declaration, main target, presumed receipt and refresh frequency.

### Changed

- The closure reason now covers a case and an application file as well as an issue.

## [0.2.17] - 2026-12-14

### Added

- The terms of the integrations specification (21 terms).

## [0.2.16] - 2026-12-11

### Added

- The terms of the permits specification (27 terms).

## [0.2.15] - 2026-12-10

### Added

- The terms of the service requests specification (29 terms).

## [0.2.14] - 2026-12-08

### Added

- The terms of the case specification (30 terms).

### Changed

- The definition of case, which now covers cases that no application opened.

## [0.2.13] - 2026-12-05

### Added

- The terms of the appointments specification (34 terms).

## [0.2.12] - 2026-11-26

### Added

- The terms of the applications specification (17 terms).

## [0.2.11] - 2026-11-22

### Added

- The terms and abbreviations of the fees specification (4 abbreviations, 30 terms).

### Changed

- Broader definition of deploying body, which the fees specification also uses for the body that runs the payments of its fees.

## [0.2.10] - 2026-11-18

### Added

- The terms and abbreviations of the code specification (12 abbreviations, 17 terms) and of the registry specification (8 abbreviations, 32 terms).

### Changed

- Broader definitions of asset, entitlement and jurisdiction profile, which the registry specification uses beyond the decisions specification.

## [0.2.9] - 2026-11-16

### Added

- Term base: the abbreviations DMN, OECD and TCK, and the terms Algorithmic Impact Assessment, cliff edge, counterfactual value, dated parameter, decision contract, decision record, decision service, decision type, degree of automation, deploying body, dual review, effective date, engagement evidence, frozen corpus, fundamental rights impact assessment, impact level, jurisdiction profile, principal reason, reason code, record time, result kind, review step, rule provider, rule version and rules as code, for the decisions specification.

## [0.2.8] - 2026-11-11

### Added

- Term base: the abbreviations AMP, CFTA, LCOM, LCOP, OSI and RCTI, and the terms clause module, clause pack, conformance class, conformance statement and homologation, for the procurement specification.

## [0.2.7] - 2026-11-11

### Added

- Term base: the abbreviations eIDAS, ETSI and TSA, and the terms checkpoint, evidence record, inclusion proof, mirror, monitor, seal, time stamp, transparency log, trust anchor and witness, for the signed records and transparency log specification.

## [0.2.6] - 2026-11-10

### Added

- Term base: the abbreviations CGCD, OCEL, OCSF and OTLP, and the terms legal hold and privacy impact assessment, for the observability specification.
- Term base: the terms access token, authorization engine and identity provider, for the identity and access specification.

## [0.2.5] - 2026-11-08

### Added

- Term base: the abbreviations ASVS, CVE, CVSS, NIST, OSV, SBOM and SSDF, and the term vulnerability, for the security specification.

## [0.2.4] - 2026-11-08

### Added

- Term base: the abbreviation BDD and the term test double, for the testing specification.

## [0.2.3] - 2026-11-07

### Added

- Term base: the abbreviations OWL, SHACL, SQL and XML, for the data models specification.

### Changed

- Term base: the definition of party now covers every person or organization a system records, not only registry holders.

## [0.2.2] - 2026-11-05

### Added

- Term base: the abbreviations CSV, JSON-LD, RDF and SKOS, for the vocabularies specification.

## [0.2.1] - 2026-11-05

### Added

- Term base: the abbreviations ARIA, BPMN, CSS and UML, for the accessibility, diagrams and style specifications.

## [0.2.0] - 2026-11-04

### Changed

- WRT-030 now requires US spelling, with the Merriam-Webster dictionary as the reference, instead of Canadian spelling and TERMIUM Plus. This is a change of rule: English text must now use US spelling. Most standards bodies and open-source projects write in US English, so readers and tools expect it. French usage under WRT-031 is unchanged.
- Pages link each outside standard where they name it, and list their sources in a References section.
- Code blocks name their language.
- The WRT-011 table now heads its first column "English keyword".
- The index, the skill, the README, AGENTS.md and publiccode.yml now say US English instead of Canadian English.
- English text and the English fields of the term base use US spelling, such as "license" in the CSL and entitlement definitions.
- The repository turns on the References and US spelling checks in `.fpsot-checks`.

## [0.1.2] - 2026-11-04

### Added

- Term base: 20 abbreviations and one term for the naming, data types, internationalization and RESTful API specifications: ASCII, CORS, HSTS, HTTP, HTTPS, IANA, ICU, IETF, JSON, OWASP, PO, REST, TLS, URI, UTC, UTF-8, UUID, WGS 84, XLIFF and locale. Entries without a Grand dictionnaire terminologique record keep the English full form in French, as BCP and CSL already do.

## [0.1.1] - 2026-11-03

### Fixed

- Term base: CLDR stands for "Unicode Common Locale Data Repository".
- Term base: the French full forms of RFC, SSH, SVG and URL now spell the abbreviation out, such as "document RFC (Request for Comments)".
- Comparison data: the Canada WRT-001 row cites the Canada.ca Content Style Guide, which sets the sentence length. The Canada and Québec WRT-032 rows are "looser": neither bans what FPSOT bans in full, and Québec still allows the generic masculine.

## [0.1.0] - 2026-11-02

### Added

- Prose rules WRT-001 to WRT-008 and WRT-050.
- Requirement keywords WRT-010 to WRT-012, with the French keyword table.
- Term rules WRT-020 and WRT-021, and the shared term base with its LinkML model.
- Language rules WRT-030 to WRT-033.
- Interface text rules WRT-040 and WRT-041.
- Comparison with Canada and Québec.
