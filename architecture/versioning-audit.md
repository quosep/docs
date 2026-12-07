# Quosep versioning audit

> **Status:** First-pass repository-wide inventory and classification, 2026-12-07.
> **Policy:** [RFC 0001 — Project-level SemVer](https://github.com/quosep/rfcs/blob/main/rfcs/0001-project-level-semver.md).
> **Scope:** Current default-branch source and documentation in the Quosep organization. This is a classification baseline, not a claim that every generated file, historical fixture, or every occurrence in every repository has been exhaustively enumerated.

## Decision summary

Project-owned public APIs and definitions use the owning project's SemVer. Stable identifiers identify the definition; they do not encode a second version number. Persisted/exchanged artifacts may additionally carry the project's immutable source revision.

Keep a separate version when it identifies a compatibility boundary or algorithm whose evolution is independent of the implementation package: semantic IR schemas, wire protocols, archive/serialization layouts, persisted document schemas, database migrations, algorithm contracts, fingerprint encodings, or caller-defined oracle implementations.

## Findings

| Owner / repository | Observed identifier or field | Classification | Decision |
| --- | --- | --- | --- |
| QProof (quosep/qproof) | Lean RuleDescriptor.version : Nat, plus versions on ParameterizedRuleDescriptor, MultiQubitRuleDescriptor, and ControlledRuleDescriptor; Rust catalog mirrors per-rule versions | Project-owned proof catalog definitions | **Migrate.** Keep stable RuleId/stable names and theorem references. Use QProof SemVer + source SHA for the catalog snapshot; remove per-rule version fields when the catalog contract is migrated. |
| QOpt (quosep/qopt) | RewriteCandidate.fingerprint_version; candidate fingerprint format revisions | Fingerprint encoding contract | **Retain.** A fingerprint version identifies canonical bytes/hash inputs, not QOpt's public API version. It may evolve independently when the fingerprint format changes. |
| QShrink (quosep/qshrink) | FINGERPRINT_VERSION, SHRINK_ALGORITHM_VERSION, result algorithm_version/fingerprint_version | Fingerprint and algorithm contracts | **Retain.** These describe output identity and minimization algorithm semantics, which may change independently of crate SemVer. |
| QShrink (quosep/qshrink) | OracleMetadata.version | Caller-owned external oracle identity/version | **Retain.** The oracle is supplied by the caller and is not owned/versioned by QShrink. |
| QCI (quosep/qci) | IR_VERSION and serialized Circuit.ir_version (1.0) | Cross-component semantic IR schema | **Retain.** QCI's crate SemVer is not a substitute for the version of persisted circuit meaning. |
| QCI (quosep/qci) | ARCHIVE_PROFILE_VERSION and archive magic/profile | Binary archive compatibility boundary | **Retain.** rkyv layout, alignment, endianness, and decoding compatibility are separate from QCI crate SemVer. |
| QOrchestrator (quosep/qorchestrator) | Cap'n Proto protocolVersion; job-control protocol v1 | Cross-process wire protocol | **Retain.** Request/reply compatibility is negotiated independently of the Elixir application's SemVer. |
| QExperiment (quosep/qexperiment) | PROTOCOL_VERSION / Experiment.protocol_version | Experiment semantics protocol | **Retain.** This is the portable experiment model's contract. |
| QExperiment (quosep/qexperiment) | DOCUMENT_SCHEMA_VERSION / JSON schema_version | Serialized document schema | **Retain.** The JSON envelope can evolve independently of the experiment protocol and crate API. |
| QDB (quosep/qdb) | ReportRecord.schema_version; ExperimentExport.version; SQLite/PostgreSQL migration version (DatabaseHealth.schema_version) | Persisted document schema and database schema migrations | **Retain.** These versions govern stored data and migration compatibility, not QDB's public Rust API. Confirm naming/documentation distinguishes the separate scopes. |
| QReport (quosep/qreport) | Report schema ID/version passed through QDB-facing output | Persisted report document schema | **Retain.** Report document compatibility is distinct from QReport crate SemVer. |
| Shor (quosep/shor) | OracleMetadata.version for the Shor order-finding oracle | Caller-owned oracle implementation/configuration version | **Retain.** It identifies the experiment oracle, not a Shor API definition version. |
| pyquosep (quosep/pyquosep) | Python package __version__ from installed distribution metadata; exported QShrink algorithm/fingerprint metadata | Package SemVer plus forwarded independent contracts | **Keep.** Python package version belongs to pyquosep; forwarded algorithm/fingerprint fields retain their QShrink contract meaning. |
| Rust component crates (qci, qsim, qplanner, qcuda, parallel, qopt, qshrink, qreport, qdb, qexperiment, cli, openqasm3-layer, shor) | Cargo [package].version | Owning package SemVer | **Keep.** This is the authoritative version for each Rust package's public API. |
| QOrchestrator (quosep/qorchestrator) | mix.exs project version | Owning application SemVer | **Keep.** This is QOrchestrator's package/application version, not its wire protocol version. |

## Documentation drift found

The current implementation has already moved to project-level QProof version metadata, but the normative docs still describe the older per-rule scheme:

- [specifications/qproof.md](../specifications/qproof.md): section 4 still says each rule carries an integer version and changing preconditions/equivalence strength requires a new rule version.
- [specifications/qopt.md](../specifications/qopt.md): candidate requirements and fingerprint descriptions still refer to rule versions and an older catalog-revision field.
- [specifications/qexperiment.md](../specifications/qexperiment.md): experiment evidence examples still refer to rule versions and catalog revisions.

These documents must be reconciled with RFC 0001 and the migrated QProof/QOpt/QShrink implementation. Do not remove fingerprint format versions or QCI/wire/document schema versions as part of that documentation update.

## Repository coverage

The organization repository inventory at audit time includes: benchmarks, cli, demos, docs, examples, openqasm3-layer, parallel, pyquosep, qci, qcuda, qdb, qexperiment, qopt, qorchestrator, qplanner, qproof, qreport, qshrink, qsim, rfcs, shor, tutorial, quosep.github.io, and Quosep.jl.

Implementation-bearing repositories were checked for version-bearing source/documentation patterns and representative current source files. docs, rfcs, examples, demos, tutorials, and website repositories are documentation/consumer surfaces rather than owners of the core Rust/Elixir API contracts; they still need documentation and fixture updates where they duplicate old versioning language. Empty or non-implementation repositories at the time of review do not create additional runtime version authorities.

## Migration order

1. Remove QProof per-rule version fields from Lean descriptors and the Rust catalog; keep stable RuleIds, theorem references, exact preconditions, and equivalence strength. Bump QProof SemVer according to RFC 0001 and regenerate consumers.
2. Update QOpt/QShrink and Python bindings/tests to consume only QProof SemVer + source revision for proof-catalog provenance. Keep candidate fingerprint format versions and QShrink algorithm version.
3. Update QProof, QOpt, and QExperiment specifications and examples so normative requirements match the new model.
4. Review QCI, QOrchestrator, QExperiment, QDB, and QReport schema/protocol compatibility independently; retain their versions unless their own compatibility contracts are deliberately redesigned.
5. Add a repository-level check or review checklist that prevents new project-owned definitions from acquiring redundant _Vn/version fields.

## Evidence pointers

- [QProof Lean rule descriptors](https://github.com/quosep/qproof/blob/main/QProof/Rules.lean)
- [QProof Rust catalog](https://github.com/quosep/qproof/blob/main/src/lib.rs)
- [QOpt candidate and catalog metadata](https://github.com/quosep/qopt/blob/main/src/lib.rs)
- [QShrink algorithm and fingerprint metadata](https://github.com/quosep/qshrink/blob/main/src/lib.rs)
- [QCI IR and archive profile](https://github.com/quosep/qci/blob/main/src/lib.rs)
- [QOrchestrator job schema](https://github.com/quosep/qorchestrator/blob/main/schemas/job.capnp)
- [QExperiment protocol and document schema](https://github.com/quosep/qexperiment/blob/main/src/lib.rs)
- [QDB persisted schema/migration metadata](https://github.com/quosep/qdb/blob/main/src/lib.rs)
