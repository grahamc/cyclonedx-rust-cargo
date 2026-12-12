# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Unreleased

### Fixed

- JSON signatures with multiple signers or a signature chain are now written
  and read as `{"signers": [...]}` and `{"chain": [...]}`, the form in the
  schema. They were previously written as a bare array, which made the two
  variants identical and failed to parse schema-conformant documents. ([#908])
- Compositions now read and write their reference as `bom-ref`, as in the
  schema. It was written as `bomRef`, which failed schema validation, and a
  schema-conformant `bom-ref` was silently dropped.
- Model cards and component data (datasets) now read and write their reference
  as `bom-ref`. It was written as `bomRef`, which failed schema validation,
  and a schema-conformant `bom-ref` was silently dropped.
- Formulation workspace volumes now read and write `sizeAllocated`. It was
  written as `size_allocated`, which failed schema validation, and a schema-
  conformant `sizeAllocated` was silently dropped.
- Model card performance metrics now read and write `confidenceInterval`. It
  was written as `confidence_interval`, which failed schema validation, and a
  schema-conformant `confidenceInterval` was silently dropped.
- Data governance owners, stewards and custodians are now written as
  `{"organization": ...}` or `{"contact": ...}`, as in the schema. They were
  written with capitalized keys, which failed schema validation, and schema-
  conformant documents failed to parse.
- Model card dataset references are now written and read as `{"ref": "..."}`,
  as in the schema. They were written as a bare string, which failed schema
  validation, and schema-conformant references failed to parse.
- License `licensing` no longer writes `null` for unset fields, which made the
  output fail schema validation whenever only some licensing fields were set.
- Vulnerability affected versions without a `status` now parse, using the
  schema default `affected`. The field was required, so schema-conformant
  documents failed to parse.
- BOMs for 1.5 and later without a `version` now parse, using the schema
  default of 1. The field was required for every spec version, but the schema
  made it optional in 1.5.
- Formulation environment variables given as a property without a `value` now
  parse. The schema does not require the value, but the crate did, so schema-
  conformant documents failed to parse.
- Component evidence call stacks without `frames` now parse. The schema does
  not require the field, but the crate did.
- Signature algorithms given as a URI, which JSF allows, now parse and are
  written back unchanged. They failed to parse, and an unrecognized algorithm
  was written as `{"Unknown": "Unknown"}`.
- Validation now accepts signature algorithms given as an absolute URI, which
  JSF allows.
- The composition aggregate `incomplete_first_party_proprietary_only` is now
  recognized. It was misspelled in the parser, so documents using it failed
  validation.
- Service `data` entries now keep `name`, `description`, `governance`,
  `source` and `destination` (1.5 and later). Only `flow` and `classification`
  survived reading, because the legacy classification form was tried first and
  matched every entry.
- A license choice with both `license` and `expression` is now rejected when
  parsing JSON. The schema forbids it in every version; it used to be read as
  the expression, silently dropping the license.
- A vulnerability affected version with both `version` and `range`, or with
  neither, is now rejected when parsing JSON instead of silently keeping just
  one. An `UndefinedVersionRange` no longer leaks an internal
  `undefinedVersionRange` key into JSON output.
- Vulnerability rating scores are now stored as `f64`, so scores with more
  than about seven significant digits are no longer rounded.
  `Score::from_f64`, `Score::to_f64` and `From<f64>`/`Into<f64>` were added;
  `Score::from_f32(9.8)` still gives exactly `9.8`.
- Writing a 1.3 or 1.4 BOM from a 1.5+ `tools` object now converts its
  components and services to the legacy tools list (vendor, name, version,
  hashes, external references), like cyclonedx-go. It used to write `"tools":
  []`.
- `Bom::validate_version` now validates `formulation`, `annotations` and the
  root `signature`, and metadata validation now covers `manufacturer` and
  `lifecycles` (unknown phases are rejected). These sections were never
  validated.
- Vulnerability analysis `lastUpdated` is now validated; the check was looking
  at `firstIssued` instead.
- Composition aggregate validation now rejects
  `incomplete_first_party_proprietary_only` before 1.5 and rejects unknown
  aggregates in 1.6 and 1.7.
- External reference types are now checked against the spec version, for
  example `release-notes` needs 1.4, `model-card` 1.5, `rfc-9116` 1.6 and
  `patent` 1.7.
- Multi-line component `description` and `copyright`, service `description`,
  issue `description` and commit `message` no longer fail validation. These
  are free text: JSON allows any string, and XML normalizes the line breaks
  rather than rejecting them. The upstream `valid-license-expression-with-
  text-1.7` example now validates.
- URLs are now validated as IRI references, as every schema version specifies
  (`format: iri-reference`), so URLs with non-ASCII characters no longer fail
  validation.
- Line-wrapped base64 attachment content (whitespace between characters, as in
  MIME or PEM) no longer fails validation.
- Component `versionRange` (1.7) is now validated: it cannot be combined with
  `version`, it requires `isExternal: true`, and it must be 1 to 4096
  characters long.
- A BOM `version` of 0 now fails validation for spec version 1.5 and later,
  whose schemas require a minimum of 1.
- Vulnerability `rejected` timestamps, `cwes` (which start at 1) and
  `proofOfConcept` supporting material are now validated.
- The 1.7 crypto `algorithmFamily` and `ellipticCurve` are now validated
  against the CycloneDX cryptography registry (`cryptography-
  defs.schema.json`).
- An organizational entity `bom-ref` now fails validation before spec version
  1.5, where the schema does not have it.
- An affirmation signatory with a signature and also both an organization and
  an external reference now fails validation, since it matches both arms of
  the schema's `oneOf`.
- Validation now reports fields set for a spec version that does not have
  them, under a `spec_version` entry. That covers root, metadata, component
  and service fields added in 1.4 through 1.7, for example `citations` (1.7),
  component `tags` (1.6) or service `trustZone` (1.5). Writing such a BOM
  leaves those fields out, which used to happen silently.
- Component `authors` no longer fails validation before spec version 1.6. It
  is written as the legacy `author` string there, so nothing is lost; flagging
  it made `cargo cyclonedx` panic in debug builds for spec versions 1.3 to
  1.5.
- Date-times with a lowercase `t` or `z` separator, which RFC 3339 (the JSON
  schema `date-time` format) allows, now pass validation.
- A formulation workflow input or output must now have exactly one of
  `resource`, `parameters` (inputs only), `environmentVars` and `data`, as the
  schema's `oneOf` requires. JSON with several used to keep the first and
  silently drop the rest.
- A 1.7 certificate state or certificate extension that mixes properties of
  both `oneOf` arms is now rejected when parsing JSON instead of silently
  losing the second arm's properties.
- An IKEv2 transform list that mixes references and structured transforms now
  fails validation; the 1.7 schema allows a list of one or the other.
- Component `data` is now a list, as in the schema (an array in JSON, a
  repeated `<data>` element in XML). It was modeled as a single object, so
  schema-conformant documents failed to parse, including the upstream `valid-
  component-data` examples. **Breaking:** `Component::data` is now
  `Option<Vec<ComponentData>>`.
- Component data `sensitiveData` is now a list of strings, as in the schema.
  It was a single string, so schema-conformant documents failed to parse and
  repeated XML elements kept only the last one. **Breaking:**
  `ComponentData::sensitive_data` is now `Option<Vec<String>>`.
- Component evidence identities now support the `omniborId` and `swhid` fields
  added in 1.6. They failed validation, and they (and any other unrecognized
  field) were written back as the literal string `"unknown"`.
- Components now support `releaseNotes` (1.4 and later), with the new
  `models::release_notes` types. Release notes were not modeled at all, so
  they were silently dropped from every component when reading JSON or XML.
  **Breaking:** `Component` has a new `release_notes` field.
- Services now support `releaseNotes` (1.4 and later); they were silently
  dropped. **Breaking:** `Service` has a new `release_notes` field.
- JSON signatures now keep the JSF signer fields `keyId`, `publicKey`,
  `certificatePath` and `excludes`. Only `algorithm` and `value` were modeled,
  so the rest were silently dropped and signatures could no longer be verified
  after a round trip. **Breaking:** `Signer` has new fields, and there are new
  `PublicKey` and `KeyType` types.
- Organizational entities now support `address` (1.6 and later), with a new
  `PostalAddress` type. It was not modeled, so manufacturer, supplier and
  other organization addresses were silently dropped. **Breaking:**
  `OrganizationalEntity` has a new `address` field.
- Model card `considerations` are now read and written instead of being
  silently dropped. That covers users, use cases, technical limitations,
  performance tradeoffs, ethical considerations (`Risk`) and fairness
  assessments from 1.5, and 1.6 `environmentalConsiderations` with energy
  consumptions, energy providers and energy/CO2 measures. The new types are
  `EnvironmentalConsiderations`, `EnergyConsumption`, `EnergyProvider`,
  `EnergyMeasure` and `Co2Measure`, plus the `EnergyActivity`, `EnergySource`,
  `EnergyUnit` and `Co2Unit` enums, in both JSON and XML. Validation rejects
  unknown activities, sources and units, energy consumptions without a
  provider, negative or non-finite measures, and environmental considerations
  before 1.6. Component validation now descends into model cards, and model
  card `properties` are now read from XML.
- Score method `other` is now accepted in every spec version (new
  `ScoreMethod::Other`), unknown score methods are now rejected in 1.6 and
  1.7, and `CVSSv4` and `SSVC` are rejected before 1.5. **Breaking:**
  `ScoreMethod` has a new `Other` variant.
- Hash algorithms `Streebog-256` and `Streebog-512` (1.7) are now supported.
  They used to fail validation as unknown algorithms. **Breaking:**
  `HashAlgorithm` has new variants.
- Evidence `confidence` values are now stored as `f64`, so confidences with
  more than about seven significant digits are no longer rounded, and NaN now
  fails validation. `ConfidenceScore::from_f64` and `to_f64` were added;
  `ConfidenceScore::new(0.1)` still gives exactly `0.1`. **Breaking:** the
  public field of `ConfidenceScore` is now an `OrderedFloat<f64>`.
- Declarations conformance and confidence scores are now read and written as
  `f64` too, so they keep full precision.
- An empty `dependsOn: []` or `provides: []` is now kept when reading and
  writing JSON instead of being dropped. **Breaking:**
  `Dependency::dependencies` and `Dependency::provides` are now
  `Option<Vec<String>>`. XML cannot express an empty list, so there an empty
  list still reads as `None`.
- The JSON `$schema` keyword is now kept on `Bom::json_schema` and written
  back out. A CycloneDX schema URL is updated to the spec version being
  written (1.4 and 1.5 accept only their own URL), it is left out for 1.3, and
  any other value is kept for 1.6 and later. **Breaking:** `Bom` has a new
  public field.
- A workspace volume with no `mode` is now written without one, instead of
  gaining `"mode": "filesystem"`. **Breaking:** `Volume::mode` is now
  `Option<Mode>`.
- A JSON property with no `value` is now written back without one, instead of
  gaining `"value": ""`. **Breaking:** `Property::value` is now
  `Option<NormalizedString>`; `Property::new` still sets it. XML properties
  are unchanged and always read with a value.

## 0.9.0 - 2026-11-06

### Added

- Support for CycloneDX specification versions 1.6 and 1.7, including reading
  and writing both JSON and XML. ([#872])
- Added the 1.6 and 1.7 models and fields: BOM `declarations`, `definitions`
  and `citations`; component `manufacturer`, `authors`, `omniborId`, `swhid`,
  `cryptoProperties`, `isExternal`, `versionRange`, `patentAssertions` and
  `tags`; metadata `manufacturer` and `distributionConstraints`; service
  `tags` and `patentAssertions`; dependency `provides`; and license
  `acknowledgement` and expression `details`, `licensing` and `properties`.
  ([#872])
- Added `Bom::parse_json_value_with_version(value, version)` to parse a
  `serde_json::Value` with an explicit `SpecVersion`, supporting versions
  1.3–1.7. `parse_from_json` and `parse_json_value` continue to detect the
  version automatically.
- When writing CycloneDX 1.5 and earlier, `Component::authors` is now converted
  to the legacy `author` field when `author` is not explicitly set. ([#882])

### Changed

- Removed the version-specific `Bom` parsing and output methods. Pass a
  `SpecVersion` as the final argument to `parse_from_json_with_version`,
  `parse_from_xml_with_version`, `output_as_json`, or `output_as_xml` instead.
  ([#879])
- `ComponentEvidence::identity` is now `Option<Vec<Identity>>` because CycloneDX
  1.6 allows multiple identities; version 1.5 allows at most one. ([#872])
- Added public fields to the `Bom`, `Component`, `Occurrence`, `Dependency`,
  `ExternalReference`, `License`, `Metadata` and `Service` models for the 1.6
  and 1.7 fields. Code that constructs these structs with literals must add the
  new fields. ([#872])
- Added `SpecVersion::V1_6`, `SpecVersion::V1_7`,
  `Classification::CryptographicAsset` and the new 1.6/1.7
  `ExternalReferenceType` variants. Exhaustive matches over these enums must be
  updated. ([#872])
- Renamed `ExternalReferenceType::CondifiedInfrastructure` to
  `CodifiedInfrastructure`. It is now written as `codified-infrastructure`,
  the value in the schema, instead of `condified-infrastructure`. ([#886])
- Increased the MSRV (minimum supported Rust version) to 1.86. ([#881])

### Fixed

- Vulnerability analysis is now serialized with the `response` field name
  required by the schema, rather than `responses`. ([#869])
- XML output for formulation tasks now includes the required `taskTypes`, and
  formulation steps and `tools` with components and services are written in the
  element order the XSD requires. ([#889])
- XML element ordering now matches the XSD `xs:sequence` across all spec
  versions, and `proofOfConcept` is now written to XML. ([#872])
- Do not write JSON signatures into XML documents, which produced invalid XML
  that failed validation against the official schemas. ([#872])
- Fixed several XML round-trip bugs that also affected version 1.5: `bom-ref`
  was serialized as `bomRef` on occurrences, licenses and organizations;
  attachments wrote `encoding` twice; license licensing, evidence identity,
  occurrences and callstack were dropped; and annotation subjects were written
  as text. ([#872])
- JSON properties without a `value` are now parsed; a missing `value` defaults
  to an empty string, matching the schema. ([#887])
- Service dataflow XML now writes the description as the `description`
  attribute. ([#885])
- Validation rejects a `bom-ref` on a license or an SPDX license expression for
  spec versions 1.3 and 1.4, which do not define one. Such a BOM previously
  passed `validate_version` and was then written as output that the 1.4 schema
  rejects. ([#890])
- `ConfidenceScore` validation now correctly rejects values outside the
  0.0–1.0 range. ([#872])

## 0.8.1 - 2025-03-19

- Increased the MSRV to 1.85.0 ([#845])
- Updated the `spdx` crate to support additional SPDX expressions ([#845])
- Extended the invalid SPDX expression error to include the expression ([#844])
- Several `Option`al fields are not serialized when they're None ([#847], [#848], [#849])

## 0.8.0 - 2024-11-07

### Added

 - Support parsing of empty XML string tags ([#761])
 - Add spec version to `bom` struct and make validation honor it ([#767])

## 0.7.0 - 2024-08-06

### Changed

 - Made model types `pub` instead of `pub(crate)`, which allows client code to write more fields in SBOMs ([#758])
 - Removed `#[non_exhaustive]` from `SpecVersion`, which was a source of bugs in client code ([#749])
 - Switched from `packageurl` to `purl` crate as the PURL implementation ([#746])
 - Removed JSON schema validation from the public API and moved `jsonschema` to dev-dependencies to combat dependency bloat ([#750])

## 0.6.1 - 2024-06-04

### Added

 - A series of APIs that serialize and deserialize in the format specified with the `SpecVersion` enum ([#725])

### Fixed

 - Fixed a panic when parsing CycloneDX v1.5 from a `serde_json::Value` ([#723])

### Changed

 - Removed `--allow-dirty` flag from the publishing workflow so that the provenance of the package uploaded to crates.io can be established ([#724])

## 0.6.0 - 2024-05-22

### Added

 - Added support for CycloneDX version 1.5, necessitating a number of breaking changes to the API.
 - Added the ability to turn a `NormalizedString` into a `String` without cloning ([#707])
 - Added the ability to view a number of types as a `&str` to reduce the necessary cloning ([#708])
 - Added an ability to parse a `serde_json::Value` into a CycloneDX document ([#705])
 - Added automatic validation of generated JSON against the official CycloneDX schemas ([#653])

### Fixed

 - Added support for `external_references` field on `Tool` introduced in CycloneDX 1.4 but accidentally omitted from the parser ([#709])

### Changed

 - Introduced the `cyclonedx-bom-macros` crate with a proc macro to eliminate copy-pasted code between various spec versions
 - Multiple refactors to make the code simpler and easier to maintain

## 0.5.0 - 2024-02-21

### Changed

 - Added support for CycloneDX v1.4 ([#575]) ([#588])
 - Added a function to deserialize from JSON without knowing the spec version in advance ([#585])
 - Implemented `Display` and `AsRef<str>` for `NormalizedString` ([#550])
 - Turned specification version into an enum ([#583])
 - Made the toplevel `version` field required ([#618])
 - Made `dependencies.dependsOn` field optional ([#616])
 - The output of methods on `Validate` trait is no longer wrapped in a `Result` and can be used directly ([#606]) ([#609])

## 0.4.3 - 2023-11-13

### Added

- Added the ability to parse from and serialize to a `JsonValue` ([#518])
- Added `FromStr` implementations for `Purl` and `Cpe` to enable writing them ([#381])
- Made the field of the `Dependencies` struct public so that it could be read and written ([#504])
- Made the field of the `HashValue` struct public so that it could be read and written ([#519])

### Fixed

- Removed `#[deny(warnings)]` to avoid breakage in production if newer compilers add more warnings ([#530])

[#381]: https://github.com/CycloneDX/cyclonedx-rust-cargo/pull/381
[#504]: https://github.com/CycloneDX/cyclonedx-rust-cargo/pull/504
[#518]: https://github.com/CycloneDX/cyclonedx-rust-cargo/pull/518
[#519]: https://github.com/CycloneDX/cyclonedx-rust-cargo/pull/519
[#530]: https://github.com/CycloneDX/cyclonedx-rust-cargo/pull/530
[#550]: https://github.com/CycloneDX/cyclonedx-rust-cargo/pull/550
[#575]: https://github.com/CycloneDX/cyclonedx-rust-cargo/pull/575
[#583]: https://github.com/CycloneDX/cyclonedx-rust-cargo/pull/583
[#585]: https://github.com/CycloneDX/cyclonedx-rust-cargo/pull/585
[#588]: https://github.com/CycloneDX/cyclonedx-rust-cargo/pull/588
[#606]: https://github.com/CycloneDX/cyclonedx-rust-cargo/pull/606
[#609]: https://github.com/CycloneDX/cyclonedx-rust-cargo/pull/609
[#616]: https://github.com/CycloneDX/cyclonedx-rust-cargo/pull/616
[#618]: https://github.com/CycloneDX/cyclonedx-rust-cargo/pull/618
[#653]: https://github.com/CycloneDX/cyclonedx-rust-cargo/pull/653
[#705]: https://github.com/CycloneDX/cyclonedx-rust-cargo/pull/705
[#707]: https://github.com/CycloneDX/cyclonedx-rust-cargo/pull/707
[#708]: https://github.com/CycloneDX/cyclonedx-rust-cargo/pull/708
[#709]: https://github.com/CycloneDX/cyclonedx-rust-cargo/pull/709
[#723]: https://github.com/CycloneDX/cyclonedx-rust-cargo/pull/723
[#724]: https://github.com/CycloneDX/cyclonedx-rust-cargo/pull/724
[#725]: https://github.com/CycloneDX/cyclonedx-rust-cargo/pull/725
[#746]: https://github.com/CycloneDX/cyclonedx-rust-cargo/pull/746
[#749]: https://github.com/CycloneDX/cyclonedx-rust-cargo/pull/749
[#750]: https://github.com/CycloneDX/cyclonedx-rust-cargo/pull/750
[#758]: https://github.com/CycloneDX/cyclonedx-rust-cargo/pull/758
[#761]: https://github.com/CycloneDX/cyclonedx-rust-cargo/pull/761
[#767]: https://github.com/CycloneDX/cyclonedx-rust-cargo/pull/767
[#844]: https://github.com/CycloneDX/cyclonedx-rust-cargo/pull/844
[#845]: https://github.com/CycloneDX/cyclonedx-rust-cargo/pull/845
[#847]: https://github.com/CycloneDX/cyclonedx-rust-cargo/pull/847
[#848]: https://github.com/CycloneDX/cyclonedx-rust-cargo/pull/848
[#849]: https://github.com/CycloneDX/cyclonedx-rust-cargo/pull/849
[#869]: https://github.com/CycloneDX/cyclonedx-rust-cargo/pull/869
[#872]: https://github.com/CycloneDX/cyclonedx-rust-cargo/pull/872
[#879]: https://github.com/CycloneDX/cyclonedx-rust-cargo/pull/879
[#881]: https://github.com/CycloneDX/cyclonedx-rust-cargo/pull/881
[#882]: https://github.com/CycloneDX/cyclonedx-rust-cargo/pull/882
[#885]: https://github.com/CycloneDX/cyclonedx-rust-cargo/pull/885
[#886]: https://github.com/CycloneDX/cyclonedx-rust-cargo/pull/886
[#887]: https://github.com/CycloneDX/cyclonedx-rust-cargo/pull/887
[#889]: https://github.com/CycloneDX/cyclonedx-rust-cargo/pull/889
[#890]: https://github.com/CycloneDX/cyclonedx-rust-cargo/pull/890
[#908]: https://github.com/CycloneDX/cyclonedx-rust-cargo/pull/908
