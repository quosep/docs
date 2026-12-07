# Quosep versioning audit

> **Status:** Migration inventory, updated 2026-12-08.
> **Policy:** [docs/AGENTS.md](../AGENTS.md) — component-level SemVer.
> **Scope:** Current default-branch source and documentation in the Quosep organization. This is a classification baseline, not a claim that every generated file, historical fixture, or every occurrence in every repository has been exhaustively enumerated.

## Decision summary

The owning component's SemVer is the sole authoritative semantic version for its public contracts, including APIs, rule catalogs, schemas, protocols, fingerprints, and algorithm behavior. Stable identifiers identify definitions and migration steps; they are not versions. Exact source revisions and build/environment metadata are provenance, not additional version schemes. External caller-owned systems may expose their own versions because those versions are not owned by Quosep.

Do not maintain independent versions for project-owned compatibility boundaries or algorithms. Use component SemVer and source SHA. Keep ordered migration identifiers and stable format/type identifiers as non-version identifiers. Caller-owned oracle versions remain external metadata.

## Findings

| Owner / repository | Observed identifier or field | Classification | Decision |
| --- | --- | --- | --- |
| QProof (quosep/qproof) | Lean descriptor version fields | Project-owned proof catalog definitions | **Migrated.** Removed per-rule version fields; QProof SemVer plus source SHA identifies the catalog snapshot. |
| QSim (quosep/qsim) | No independent runtime or backend version counter; component SemVer is exported as `QSIM_VERSION` for provenance | QSim-owned execution contract | **Aligned in 0.3.0.** Consumers record QSim SemVer and source SHA separately. |
| QPlanner (quosep/qplanner) | No independent planner-policy version counter; component SemVer is exported as `QPLANNER_VERSION` for provenance | QPlanner-owned planning contract | **Aligned in 0.2.1.** Consumers record QPlanner SemVer and source SHA separately. |
| QOpt (quosep/qopt) | RewriteCandidate.fingerprint_version; candidate fingerprint format revisions | QOpt-owned candidate identity encoding | **Migrated in 0.4.0.** Removed the independent field; fingerprint identity now includes QOpt SemVer and QProof SemVer. |
| QShrink (quosep/qshrink) | FINGERPRINT_VERSION, SHRINK_ALGORITHM_VERSION, result algorithm_version/fingerprint_version | QShrink-owned fingerprint and algorithm behavior | **Migrated in 0.4.0.** Removed independent fields; result and fingerprint identity use QShrink SemVer. |
| QShrink (quosep/qshrink) | OracleMetadata.version | Caller-owned external oracle identity/version | **Retain.** The oracle is supplied by the caller and is not owned/versioned by QShrink. |
| QCI (quosep/qci) | IR_VERSION and serialized Circuit.ir_version | QCI-owned semantic IR contract | **Migrated in 0.3.0.** Circuit.qci_version carries the exact component SemVer; old IR_VERSION is removed. |
| QCI (quosep/qci) | ARCHIVE_PROFILE_VERSION and archive magic/profile | QCI-owned binary archive contract | **Migrated in 0.3.0.** Independent archive profile counter/tag removed; archived Circuit.qci_version governs compatibility, while stable magic bytes only identify the encoding. |
| QOrchestrator (quosep/qorchestrator) | Cap'n Proto protocolVersion; job-control protocol v1 | QOrchestrator-owned wire contract | **Migrated in 0.3.0.** Replaced the integer protocol counter with `qorchestratorVersion` carrying QOrchestrator SemVer. |
| QExperiment (quosep/qexperiment) | PROTOCOL_VERSION / Experiment.protocol_version | QExperiment-owned protocol contract | **Migrated in 0.2.0.** Removed per-record protocol counter; the document carries QExperiment SemVer. |
| QExperiment (quosep/qexperiment) | DOCUMENT_SCHEMA_VERSION / JSON schema_version | QExperiment-owned serialized document contract | **Migrated in 0.2.0.** Replaced document schema counter with `qexperiment_version`. |
| QDB (quosep/qdb) | ReportRecord.schema_version; ExperimentExport.version; migration version (DatabaseHealth.schema_version) | QDB-owned persisted data contract and migration history | **Migrated in 0.2.0.** Export uses `qdb_version`; report records store producer `component_version`; health exposes `latest_migration_id`. SQL migration IDs remain ordered identifiers. |
| QReport (quosep/qreport) | Report schema ID/version passed through QDB-facing output | QReport-owned report document contract | **Migrated in 0.3.0.** `QREPORT_VERSION` / `qreport_version` govern the document; `QREPORT_SCHEMA_ID` remains a stable type identifier. |
| Shor (quosep/shor) | OracleMetadata.version for the Shor order-finding oracle | Caller-owned oracle implementation/configuration version | **Retain.** It identifies the experiment oracle, not a Shor API definition version. |
| pyquosep (quosep/pyquosep) | Python package __version__ from installed distribution metadata; forwarded QShrink metadata | Package SemVer plus forwarded component provenance | **Migrated in 0.3.0.** Python exposes QShrink SemVer and no longer forwards QShrink algorithm/fingerprint counters. |
| Rust component crates (qci, qsim, qplanner, qcuda, parallel, qopt, qshrink, qreport, qdb, qexperiment, cli, openqasm3-layer, shor) | Cargo [package].version | Owning package SemVer | **Keep.** This is the authoritative version for each Rust package's public API. |
| QOrchestrator (quosep/qorchestrator) | mix.exs project version | Owning application SemVer | **Keep.** This is QOrchestrator's package/application version, not its wire protocol version. |

## Documentation drift found

QProof's Lean descriptor version fields have been removed (QProof 0.3.0). QOpt 0.4.1 no longer exposes fingerprint-format counters and binds candidate fingerprints to QOpt SemVer plus QProof SemVer. QShrink 0.4.2 no longer exposes separate algorithm/fingerprint counters and binds circuit fingerprints to QShrink SemVer. PyQuosep 0.4.3 exposes owning component SemVer and its own package SemVer. QCI 0.3.0 now owns circuit/archive compatibility; downstream consumers have been repinned and their `ir_version` field accesses migrated. QOrchestrator 0.3.0, QExperiment 0.2.0, QDB 0.2.0, and QReport 0.3.0 now use their own component SemVer for wire/document contracts. Their CI validation is being completed.

## Repository coverage

The organization repository inventory at audit time includes: benchmarks, cli, demos, docs, examples, openqasm3-layer, parallel, pyquosep, qci, qcuda, qdb, qexperiment, qopt, qorchestrator, qplanner, qproof, qreport, qshrink, qsim, rfcs, shor, tutorial, quosep.github.io, and Quosep.jl.

Implementation-bearing repositories were checked for version-bearing source/documentation patterns and representative current source files. docs, rfcs, examples, demos, tutorials, and website repositories are documentation/consumer surfaces rather than owners of the core Rust/Elixir API contracts; they still need documentation and fixture updates where they duplicate old versioning language. Empty or non-implementation repositories at the time of review do not create additional runtime version authorities.

## Migration order

1. **Completed:** Remove QProof per-rule version fields, bump QProof to 0.3.0, and update QOpt/QShrink pins to the new catalog source.
2. **Completed:** QOpt/QShrink fingerprint and algorithm counters were removed in QOpt 0.4.1 and QShrink 0.4.2; pyquosep 0.4.3 exposes owning component SemVer and package provenance. QShrink's regression fixture no longer has an independent format_version.
3. **Completed:** QCI, QOrchestrator, QExperiment, QDB, and QReport now use their owning component SemVer for project-owned public contracts. Preserve ordered migration IDs and external caller-owned versions.
4. Update all consumers, fixtures, and docs in lockstep; retain exact Git commit provenance for reproducibility.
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
