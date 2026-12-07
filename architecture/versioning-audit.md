# Quosep versioning audit

> **Status:** Migration inventory, updated 2026-12-08.
> **Policy:** [RFC 0001 — Project-level SemVer](https://github.com/quosep/rfcs/blob/main/rfcs/0001-project-level-semver.md).
> **Scope:** Current default-branch source and documentation in the Quosep organization. This is a classification baseline, not a claim that every generated file, historical fixture, or every occurrence in every repository has been exhaustively enumerated.

## Decision summary

The owning component's SemVer is the sole authoritative semantic version for its public contracts, including APIs, rule catalogs, schemas, protocols, fingerprints, and algorithm behavior. Stable identifiers identify definitions and migration steps; they are not versions. Exact source revisions and build/environment metadata are provenance, not additional version schemes. External caller-owned systems may expose their own versions because those versions are not owned by Quosep.

Do not maintain independent versions for project-owned compatibility boundaries or algorithms. Use component SemVer and source SHA. Keep ordered migration identifiers and stable format/type identifiers as non-version identifiers. Caller-owned oracle versions remain external metadata.

## Findings

| Owner / repository | Observed identifier or field | Classification | Decision |
| --- | --- | --- | --- |
| QProof (quosep/qproof) | Lean descriptor version fields | Project-owned proof catalog definitions | **Migrated.** Removed per-rule version fields; QProof SemVer plus source SHA identifies the catalog snapshot. |
| QOpt (quosep/qopt) | RewriteCandidate.fingerprint_version; candidate fingerprint format revisions | QOpt-owned candidate identity encoding | **Migrate.** Bind fingerprint identity to QOpt SemVer and source SHA; remove the independent fingerprint version. |
| QShrink (quosep/qshrink) | FINGERPRINT_VERSION, SHRINK_ALGORITHM_VERSION, result algorithm_version/fingerprint_version | QShrink-owned fingerprint and algorithm behavior | **Migrate.** Govern these contracts with QShrink SemVer and source SHA; remove independent version fields. |
| QShrink (quosep/qshrink) | OracleMetadata.version | Caller-owned external oracle identity/version | **Retain.** The oracle is supplied by the caller and is not owned/versioned by QShrink. |
| QCI (quosep/qci) | IR_VERSION and serialized Circuit.ir_version | QCI-owned semantic IR contract | **Migrate.** Use QCI SemVer in serialized provenance and remove the independent IR version after updating all producers, consumers, fixtures, and adapters together. |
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

These documents must be reconciled with RFC 0001 and the migrated QProof/QOpt/QShrink implementation. Remove project-owned duplicate version fields as part of the migration; retain migration IDs and external caller-owned version metadata.

## Repository coverage

The organization repository inventory at audit time includes: benchmarks, cli, demos, docs, examples, openqasm3-layer, parallel, pyquosep, qci, qcuda, qdb, qexperiment, qopt, qorchestrator, qplanner, qproof, qreport, qshrink, qsim, rfcs, shor, tutorial, quosep.github.io, and Quosep.jl.

Implementation-bearing repositories were checked for version-bearing source/documentation patterns and representative current source files. docs, rfcs, examples, demos, tutorials, and website repositories are documentation/consumer surfaces rather than owners of the core Rust/Elixir API contracts; they still need documentation and fixture updates where they duplicate old versioning language. Empty or non-implementation repositories at the time of review do not create additional runtime version authorities.

## Migration order

1. Remove QProof per-rule version fields from Lean descriptors and the Rust catalog; keep stable RuleIds, theorem references, exact preconditions, and equivalence strength. Bump QProof SemVer and update pinned consumers.
2. Update QOpt/QShrink and Python bindings/tests to consume only QProof SemVer + source revision for proof-catalog provenance. Replace QOpt/QShrink fingerprint and algorithm versions with component SemVer and source provenance.
3. Update QProof, QOpt, and QExperiment specifications and examples so normative requirements match the new model.
4. Migrate QCI, QOrchestrator, QExperiment, QDB, and QReport schema/protocol fields to their owning component SemVer; preserve migration IDs and exact source provenance.
5. Add repository-level checks that prevent new project-owned duplicate version fields.

## Evidence pointers

- [QProof Lean rule descriptors](https://github.com/quosep/qproof/blob/main/QProof/Rules.lean)
- [QProof Rust catalog](https://github.com/quosep/qproof/blob/main/src/lib.rs)
- [QOpt candidate and catalog metadata](https://github.com/quosep/qopt/blob/main/src/lib.rs)
- [QShrink algorithm and fingerprint metadata](https://github.com/quosep/qshrink/blob/main/src/lib.rs)
- [QCI IR and archive profile](https://github.com/quosep/qci/blob/main/src/lib.rs)
- [QOrchestrator job schema](https://github.com/quosep/qorchestrator/blob/main/schemas/job.capnp)
- [QExperiment protocol and document schema](https://github.com/quosep/qexperiment/blob/main/src/lib.rs)
- [QDB persisted schema/migration metadata](https://github.com/quosep/qdb/blob/main/src/lib.rs)
