# QDB — Persistence Specification

 > **QDB SemVer:** `0.2.0` (component SemVer governs public exports and persistence contracts).
> **Status:** The public asynchronous Rust API is implemented on SQLite. PostgreSQL schema migrations and an internal connection/migration bootstrap exist, but PostgreSQL is not a supported selectable backend: the public `Database` facade remains SQLite-only and PostgreSQL domain operations/facade dispatch are not implemented.
> **Implementation:** [quosep/qdb](https://github.com/quosep/qdb)
> **Backend migration contract:** [qdb/docs/backend-contract.md](https://github.com/quosep/qdb/blob/main/docs/backend-contract.md)

## 1. Responsibility

QDB persists Quosep experiment metadata, execution history, results, serialized reports, and opaque artifacts. It owns storage, retrieval, transactional persistence guarantees, and database maintenance capabilities.

QDB does not execute circuits, schedule jobs, optimize or shrink circuits, verify mathematical claims, or render reports. QExperiment owns experiment protocol semantics; QOrchestrator owns job lifecycle; QReport owns report assembly and rendering. QDB stores their records and artifacts without claiming those components' responsibilities.

## 2. Public data model

The public API currently distinguishes:

| Record | Stored information |
|---|---|
| Experiment | Stable ID, name, optional description, metadata, creation/update timestamps |
| Run | Experiment ID, lifecycle status, configuration, start/completion timestamps |
| Event | Run ID, ordered sequence, event type, JSON payload, occurrence timestamp |
| Result | Run ID, name, JSON payload, creation timestamp |
| Report | Run ID, stable schema ID, producer component SemVer, format, serialized document, creation timestamp |
| Artifact | Run ID, name, media type, optional checksum, byte length, binary payload |

Runs transition from running to completed, failed, or cancelled. Events, results, reports, and artifacts are retained as separate append-oriented records. Completing a run and appending its lifecycle event are one transaction.

## 3. Implemented SQLite API

The public `Database` facade provides asynchronous operations for:

- **Experiments:** create, retrieve, paginated list, case-insensitive name search, consistent experiment snapshots, and QDB-SemVer-governed export.
- **Runs:** create, retrieve, list by experiment, filter by status, and transition to completed, failed, or cancelled.
- **Events:** append and retrieve ordered run history.
- **Results:** append JSON records and retrieve by run or exact record name.
- **Reports:** append serialized report documents with schema identifier, producer component SemVer, and format; retrieve by run or search by schema/format.
- **Artifacts:** store bytes, optionally calculate SHA-256, list metadata without loading bytes, retrieve payloads, search metadata, and verify stored byte length/checksum.
- **Experiment interchange:** export/import a self-contained `quosep.qdb.experiment` document carrying QDB SemVer. Exports include artifact bytes encoded with standard base64; import is transactional and validates byte lengths and supported SHA-256 checksums.
- **Snapshots:** read an experiment and its runs/events/results/reports/artifact metadata in one SQLite transaction. Large artifact bytes are fetched separately.
- **SQLite maintenance:** integrity and latest-migration-ID health checks, WAL checkpoint modes, consistent backup via `VACUUM INTO`, and validated restore into a new file.

List ordering, search matching, checksum interpretation, pagination edge cases, and transaction behavior are defined in the component README and API tests. Snapshot and export reads provide a consistent point-in-time view. Import conflicts or invalid data roll back the complete import.

## 4. Backend boundary and current PostgreSQL status

SQLite is the only supported public backend. The public `DatabaseConfig` currently configures a SQLite file and connection-pool limit. Internal modules separate SQLite connection/migration setup, transactions, row decoding, and domain query groups; this is an internal organization, not yet a pluggable backend interface.

The repository also contains:

- PostgreSQL-specific ordered migrations, currently matching the logical three-step SQLite migration history;
- an internal PostgreSQL adapter that opens a connection pool, applies those migrations, and reports the latest applied migration ID;
- CI migration tests against PostgreSQL 16, including fresh-install and legacy-schema upgrade paths.

These are bootstrap and migration-validation capabilities only. The adapter is not exposed through `DatabaseConfig`, does not implement the public CRUD/snapshot/export/import contract, and is not selected by the public facade. PostgreSQL must therefore be described as planned/in progress, not as a supported backend.

The SQLite and PostgreSQL migration histories preserve ordered migration IDs. The 0003 migration converts legacy numeric report schema versions into the explicit sentinel `0.0.0+legacy-schema.N`, which means the original producer SemVer was not recorded; it does not claim that the producer was actually at that version.

The accepted backend contract is documented in [qdb/docs/backend-contract.md](https://github.com/quosep/qdb/blob/main/docs/backend-contract.md). A backend-neutral asynchronous contract should be introduced only when both concrete backends can implement the complete domain API. SQLite-specific maintenance operations must remain explicitly backend-specific rather than being misrepresented as portable database operations.

## 5. Required invariants

Any future backend must preserve:

- foreign-key ownership from runs to experiments and records to runs;
- stable record IDs and timestamps across export/import;
- ordered event history;
- append-oriented event/result/report/artifact records;
- artifact byte-length and optional checksum integrity;
- atomic run finalization together with its lifecycle event;
- transactional, all-or-nothing experiment imports;
- consistent point-in-time snapshots and exports.

Backend-specific physical types may differ. Normalize values into the existing public domain types at the backend boundary.

## 6. Validation and current CI note

The repository has a shared backend-contract test suite for public domain behavior and separate PostgreSQL migration tests. The first post-documentation run exposed a rustfmt difference in `src/backend/postgres.rs`; it was corrected in commit `6f5357bbdfce503998d74a281d1b8e943eab4335`. The next run passed formatting but exposed two compile errors in the internal PostgreSQL bootstrap; those were corrected in commit `3650c7beede75e92c837b10a11a844a24d1ef27e`. These failures occurred in the internal bootstrap, not in the public SQLite domain API. The corrected bootstrap passed formatting, the full test suite, and Clippy in [QDB CI run 47780258012](https://github.com/quosep/qdb/actions/runs/47780258012). This verifies the internal connection/migration bootstrap and current SQLite behavior; it does not make PostgreSQL a supported public backend.

## 7. Explicit non-goals

The current release does not provide:

- a selectable PostgreSQL backend or backend-neutral database trait;
- MySQL support;
- distributed replication, consensus, or multi-node transactions;
- automatic report rendering or circuit execution;
- QExperiment trial scheduling or statistical analysis;
- a generic blob storage service or external artifact transport.
