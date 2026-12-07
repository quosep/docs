# Quantum Development Platform — Roadmap

> **Status:** Checkboxes record implementation status verified against the current repositories and their tests/docs; unchecked items are future work, not implied capabilities.  
> **Rule:** Each phase has explicit exit criteria. Do not advance by adding features while correctness contracts remain ambiguous.

## Phase 0 — Direction and semantic baseline

- [x] Define the platform as a modular Quantum Development Platform, not a universal emulator.
- [x] Record hard constraints around unsupported scale claims, simulation complexity, proof scope, and approximation.
- [x] Establish proposed component responsibilities and dependency direction.
- [x] Review and freeze the implemented straight-line `qci` semantic core; keep dynamic control and source metadata explicitly deferred.
- [x] Add canonical fixtures for gate ordering, indexing, and validation failures.

**Exit criteria:** the IR subset has unambiguous semantics, versioning rules, and executable conformance tests.

## Phase 1 — qshrink MVP (first flagship)

- [x] Define the synchronous sequential shrinker API contract over the implemented QCI SemVer 0.3.0 core.
- [x] Define the pluggable FAIL/PASS/INCONCLUSIVE oracle contract and baseline/inconclusive handling.
- [x] Implement operation/range deletion with validity-preserving candidate generation.
- [x] Record accepted/rejected reductions and oracle outcomes.
- [x] Support cancellation, call/time budgets, and best-known-result return.
- [x] Report completion state and the exact minimization guarantee.
- [x] Add tests where the failure is preserved, removed, or oracle execution is inconclusive.
- [x] Add opt-in output-directed backward causal-cone analysis for the supported QCI SemVer 0.3.0 straight-line core, including gate/control, measurement, reset, and barrier dependencies.
- [x] Gate causal-cone candidate acceptance on the caller-owned FailureOracle; reject PASS candidates and stop conservatively on unresolved INCONCLUSIVE outcomes.
- [x] Add causal-cone composition helpers for shared operations, intersection, and union.

**MVP implementation verified:** QShrink's Rust CI passes formatting, Clippy with warnings denied, and all-target tests (14 test functions, including a property-based generator covering all four QCI core operation variants). CI run [#21](https://github.com/quosep/qshrink/actions/runs/47317909909), commit `cfbb505fe362cbff2c88bd93210c4e28fdfbf12b`.

**Exit criteria:** on deterministic fixtures, the shrinker returns a valid failing circuit and, when it reports completion, a 1-minimal result relative to its enabled reduction operators. It never labels an interrupted run as fully minimized.

**Causal-cone implementation status:** The opt-in analysis and candidate pre-reduction are implemented in QShrink. The analyzer is limited to the modeled QCI SemVer 0.3.0 straight-line core and falls back to the full circuit with an incomplete-analysis marker when feature declarations are present. Its completeness flag is not a formal equivalence proof; the candidate is accepted only after the caller's FailureOracle returns FAIL. The cone pre-pass is not part of the atomic neighborhood used for the final 1-minimality claim.

## Phase 2 — Testing integration

- [x] Add property-based generation of valid QCI SemVer 0.3.0 circuits in QShrink tests (shared cross-component generators remain future work).
- [x] Add dev-only differential adapters for QSim's seeded trajectory reference and CPU stabilizer backend; verify mismatch detection and QShrink reduction with a test-only injected fault.
- [x] Add a versioned TOML regression fixture format for minimized counterexamples.
- [x] Persist the oracle identity/configuration, deterministic seed, shot count, threshold, and QCI/QSim/QShrink versions plus immutable source revisions.
- [x] Persist a minimal runtime/toolchain environment record and structured comparison diagnostics (adapter IDs, mismatch summary, and observed distributions).

**Exit criteria:** Met for the in-process v1 fixture: a deliberately introduced mismatch is reproduced and reduced into a stable regression fixture. External-process adapters and richer environment/log attachments remain future extensions.

## Phase 3 — qproof foundation

- [x] Formalize a deliberately small gate semantics.
- [x] Prove a small set of exact identities and inverses.
- [x] Define exact equality versus equality up to global phase.
- [x] Version rewrite-rule identifiers and preconditions.
- [x] Document the trusted computing base and unverified implementation layers.
- [x] Verify arbitrary-width computational-basis statevectors, local single-qubit operator embedding, embedded identity action, and generic sequence-context lifting.
- [x] Prove embedded-operator composition and instantiate n-qubit circuit-context preservation for all v1 rewrite rules.
- [x] Formalize QCI positive/negative control predicates, target-disjoint controlled single-qubit composition, and controlled v1 rewrite contexts for all six v1 rules.
- [x] Formalize arbitrary-angle Rx/Ry/Rz inverse pairs in arbitrary-width contexts and exact Rz angle composition; Rx/Ry composition and general symbolic rotation algebra remain deferred.
- [x] Export the canonical versioned rewrite catalog through a runtime-free Rust crate, with CI checking theorem-reference names against the Lean source and a separate Lean build/axiom audit.

**Verification status:** The current QProof `main` revision (`ed164b1584e8a1c8b35dc011a91642e8693cc80a`) passes Lean build, axiom audit, and Rust catalog checks in [QProof CI run 47779319946](https://github.com/quosep/qproof/actions/runs/47779319946). The accepted axiom set remains `propext`, `Classical.choice`, and `Quot.sound`.
**Exit criteria:** Met for the currently declared proof catalog: fixed single-qubit identities and controlled contexts, arbitrary-width CZ/SWAP involutions, controlled-SWAP cancellation under arbitrary prefix/suffix contexts, Rx/Ry/Rz inverse pairs, and Rz angle composition. Measurement, reset, noise, dynamic classical control, controlled-CZ, a general tensor-product algebra, and exhaustive Rust-to-Lean statevector refinement remain outside the verified scope.

## Phase 4 — qopt foundation

- [x] Generate proposal-only candidates using explicit, versioned QProof rule metadata.
- [x] Implement a bounded e-graph/equality-saturation core and QCI adapter with explicit resource limits, proof gating, structural extraction costs, and provenance.
- [ ] Add backend-aware cost estimates and uncertainty reporting.
- [x] Reject or visibly label candidates whose proof metadata is missing, stale, or incompatible; local proof status is Verified against the pinned QProof revision, which passed Lean compilation and the axiom-audit policy.
- [x] Add arbitrary-width QCI circuit-context proof gating for parameter-free I/X/Y/Z/H/S/Sdg single-qubit gates, including positive/negative controls with identical pair predicates; unsupported contexts remain Unavailable and untrusted catalogs remain Unverified.
- [x] Preserve source-operation indices and optional IDs; emit deterministic candidate fingerprints.

**Implementation status:** QOpt now provides deterministic proposal generation from a pinned QProof catalog, explicit fingerprint-selected application, and bounded QCI equality saturation. It revalidates requested fingerprints against the exact input, rejects overlapping or metadata-destructive selections, and returns new circuit values with rewrite and per-operation provenance. The E-graph adapter admits only rewrites with both local and circuit-context proof status Verified; graph/iteration limits and gate-count/two-qubit-count extraction costs are explicit. The current consumer uses the pinned QProof catalog, including the parameterized Rz-composition descriptor; QOpt generates and tests the corresponding proof-gated candidate under finite-angle, same-target, and identical-control preconditions. This does not imply that every parameterized rotation identity is implemented. Latest observed QOpt main CI passes in [run 47779330776](https://github.com/quosep/qopt/actions/runs/47779330776).
**Exit criteria:** The current QOpt MVP is implemented: deterministic candidate generation, fingerprint-selected application, bounded equality saturation, proof gating, and provenance. Backend runtime prediction, calibrated cost models, and hardware-aware cost estimates remain deferred.

## Phase 5 — qsim backend portfolio

- [x] Maintain a small CPU state-vector reference runner in QSim for tractable circuits.
- [x] Add seeded trajectory reference execution for measurement and reset in QSim.
- [x] Add an initial CPU stabilizer backend for a declared Clifford subset, with randomized differential sampling tests against the state-vector reference (performance optimization remains).
- [x] Add a synchronous multi-shot API with one-time circuit preflight and deterministic per-shot seed derivation.
- [ ] Prototype MPS/tensor-network execution for favorable structures.
- [ ] Evaluate decision diagrams and other representations experimentally.
- [x] Add QSim backend capability declarations and preflight checks.
- [x] Keep QSim execution and capability declarations independent of planner policy.
- [ ] Differential-test backends on overlapping tractable workloads.

**Exit criteria:** each backend publishes tested capabilities and benchmark evidence; QSim rejects unsupported execution requests before allocating execution state. Backend selection is handled by QPlanner.

## Phase 6 — qplanner MVP

- [x] Add side-effect-free QSim request compatibility checks for each execution mode.
- [x] Derive a reusable circuit profile from validated QCI without duplicating IR semantics.
- [x] Implement explicit backend selection with no fallback.
- [x] Implement deterministic automatic selection for the built-in QSim backends.
- [x] Return stable selection reasons and rejected-candidate explanations.
- [x] Preserve the caller's execution request without changing its semantics.
- [x] Test mode-specific incompatibility, no-compatible-backend, and deterministic selection cases.

**MVP implementation verified:** QSim Rust CI and QPlanner Rust CI pass formatting, Clippy with warnings denied, and all-target tests. The planner currently targets QSim's built-in StateVector and Stabilizer backends only.

**Exit criteria:** QPlanner never selects a backend whose QSim request preflight rejects the request, never changes execution semantics, and explains every automatic choice. Performance ranking and hard resource guarantees remain deferred.

## Phase 7 — optional acceleration and scale-out

- [x] Define the initial QCUDA state-vector backend contract and optional CUDA build policy.
- [x] Add an opt-in QCUDA Rust backend using CUDA Driver/NVRTC bindings and a generic state-vector gate kernel.
- [x] Add CPU-only preflight/capability tests and an ignored GPU differential test against QSim's reference runner.
- [ ] Run the differential test on real NVIDIA hardware and verify every supported gate/control case.
- [ ] Measure transfer overhead, temporary buffers, peak VRAM, and numerical behavior against the CPU reference.
- [ ] Add GPU support only for demonstrated useful workload classes.
- [ ] Define the multi-machine job, worker, failure, cancellation, and resource-accounting contracts.
- [ ] Prototype RDMA as the primary inter-node data plane for bulk buffers and remote execution.
- [ ] Add a semantics-preserving TCP/IP fallback for environments without RDMA support.
- [ ] Define capability negotiation, memory registration/ownership, completion handling, backpressure, and recovery.
- [x] Define and implement QCI rkyv archive profile v1 for compatible Rust process boundaries, with little-endian 16-byte-aligned payloads, structural validation and semantic round-trip tests.
- [ ] Verify cross-process and cross-architecture rkyv compatibility for Rust workers.
- [ ] Define the Cap'n Proto schema and conformance tests for cross-language workers.

**Exit criteria:** GPU/distributed additions have repeatable benchmark wins, explicit failure semantics, and no mandatory dependency imposed on CPU-only users. Distributed execution is not considered complete until RDMA and fallback paths pass cross-node correctness, failure, and resource-lifetime tests.

## Phase 8 — Shared QProof integrations

- [x] Establish QProof as a platform-wide formal verification foundation rather than a QOpt-only proof source (ADR 0007).
- [x] Define the separation between theorem applicability and QShrink's caller-owned failure oracle.
- [x] Publish one consumer-facing Rust rule catalog from QProof and migrate QOpt to its stable IDs, ordered patterns, replacements, and theorem references; QProof CI verifies Lean build/axiom audit, Rust catalog tests, and QCI-to-Lean conformance fixtures in [run 47480991905](https://github.com/quosep/qproof/actions/runs/47480991905), and QOpt CI passes in [run 47480470951](https://github.com/quosep/qopt/actions/runs/47480470951).
- [x] Add an opt-in QProof-backed, semantics-preserving rewrite reduction family to QShrink; every candidate still requires the existing failure oracle to reproduce FAIL; QShrink format, Clippy with warnings denied, and all-target tests pass in [run 47481212100](https://github.com/quosep/qshrink/actions/runs/47481016147).
- [x] Add initial QCI Rust-to-Lean conformance fixtures for supported gate names/operator mapping, operation-array order, and positive/negative control representation.
- [x] Check stable RuleId and rule-version alignment between the Rust catalog export and Lean catalog in [QProof CI run 47481308590](https://github.com/quosep/qproof/actions/runs/47481308590).
- [ ] Extend conformance fixtures to exhaustive target/control index bounds and broader QCI semantics.
- [x] Formalize arbitrary-width CZ and SWAP involutions and controlled-SWAP cancellation with arbitrary prefix/suffix context lifting.
- [ ] Extend the formal model to controlled-CZ, general controlled two-qubit operators, and a general tensor-product operator algebra.
- [ ] Formalize measurement and reset semantics before adding proof-aware shrinking or execution claims involving those operations.
- [ ] Define QSim reference-semantics and backend-refinement obligations; keep differential tests as separate implementation evidence.
- [ ] Evaluate QPlanner policy invariants and QOrchestrator lifecycle invariants for formalization after their contracts stabilize.

**Exit criteria:** Each consumer has a narrowly stated property, versioned theorem evidence, explicit preconditions, and a tested mapping from its implementation data to the formal model. No component reports Verified solely because a theorem exists. QShrink accepts a proof-backed reduction only when both theorem applicability and the caller's failure oracle return the required outcomes. The shared catalog crate is consumed by both QOpt and QShrink; Lean/Rust semantic conformance remains a separate exit criterion.

## Benchmark reporting

Every scale claim must identify the circuit family, generator/seed, logical width, operation count, structure metrics, backend, exact/approximate mode, precision, host/device budgets, observed peak memory, runtime, and completion status.

Keep separate results for:
- very large circuit representation and validation;
- large Clifford simulation;
- low-entanglement MPS/tensor-network workloads;
- large-circuit shrinking under a specified oracle;
- generic state-vector simulation at tractable sizes;
- optimizer candidate search and proof checking.

A successful result on one family must not be generalized to arbitrary circuits.

- [x] Add aggregated multi-shot classical-register counts and empirical probability lookup (sequential execution; deeper allocation optimization remains).


## Phase 9 — QReport LaTeX reporting

- [x] Establish QReport as the LaTeX report assembly/typesetting component, separate from execution and analysis.
- [x] Add a Rust report model for title/metadata, sections, paragraphs, lists, tables, display math, and quantikz wire-grid diagrams.
- [x] Escape ordinary text and make caller-authored LaTeX an explicit trusted-source type.
- [x] Enable quantikz and physics by default; allow braket as a mutually exclusive alternative because the notation packages overlap.
- [x] Keep TeX compilation outside the library boundary; document explicit caller-controlled latexmk invocation.
- [x] Add opt-in typed in-process adapters for QCI circuits, QSim outputs, QPlanner plans, QOpt applications, QProof audits, and QShrink results.
- [ ] Add versioned cross-language adapters for benchmark records and QOrchestrator jobs.
- [ ] Add richer QCI-to-quantikz generation and golden .tex fixtures.
- [ ] Add optional PDF compilation integration with an explicit, reproducible TeX toolchain.

**Implementation verified:** QReport currently emits LaTeX, versioned JSON v1, standalone HTML, and normalized CSV. Its opt-in typed adapters cover QCI, QSim, QPlanner, QOpt, and QShrink, including circuit metrics, selected rewrite provenance, and shrink traces. Its proof-audit view is derived from QOpt candidate results and does not invoke Lean or independently verify proofs. Latest observed QReport main CI passes in [run 47779373549](https://github.com/quosep/qreport/actions/runs/47779373549). TeX-engine compilation, PDF integration, benchmark adapters, QOrchestrator adapters, and a stable cross-language artifact schema remain pending.

**Exit criteria:** The in-process report assembly and typed component adapters are implemented; reproducible TeX-engine/PDF validation and versioned external artifact interchange remain future work.


## Phase 10 — quosep vertical integration

- [x] Establish the `cli` repository as the implementation home for the `quosep` executable; keep repository slug and executable name distinct.
- [x] Implement the first in-process QCI → QPlanner → QSim → QReport workflow.
- [x] Add `quosep validate --example bell` for QCI structural validation.
- [x] Add `quosep run --example bell` for StateVector, Trajectory, and aggregated Shots modes.
- [x] Preserve QPlanner's selected backend ID and execution request when dispatching through QSim.
- [x] Generate a QReport LaTeX artifact with circuit diagram, planner metadata, and execution result; use QReport's default quantikz + physics configuration.
- [x] Add unit and command-level end-to-end tests for QCI validation, planner/backend selection, statevector execution, aggregated stabilizer shots, and LaTeX report generation.
- [x] Document the bounded OpenQASM 3 import/export boundary and its explicit unsupported constructs.
- [x] Move typed in-process report adapters for QCI, QSim, QPlanner, QOpt/QProof, and QShrink into QReport's optional `platform-adapters` feature; quosep consumes those public adapters.
- [ ] Define stable versioned artifact schemas for cross-process and cross-language interchange.
- [x] Connect QOpt proposal generation to the pinned QProof v1 catalog; report stable rule IDs, theorem references, local/context proof statuses, source indices, and fingerprints.
- [x] Add explicit fingerprint-selected candidate application and bounded proof-gated QCI equality saturation; export new circuits with rewrite and per-operation provenance.
- [x] Connect QShrink to a caller-owned QSim trajectory oracle; preserve a deterministic measurement predicate and emit minimization status plus reduction trace.
- [x] Add explicit external QCUDA registration through the caller-owned QSim registry.
- [ ] Run the QCUDA differential/integration tests on real NVIDIA hardware and measure end-to-end performance.
- [x] Define and integrate the bounded QCI SemVer 0.3.0-compatible OpenQASM 3 interchange adapter into the `quosep` CLI (`validate --input`, `run --input`, and `export --format openqasm3`).
- [ ] Expand the accepted OpenQASM language subset as QCI semantics and conformance coverage grow.
- [ ] Add reusable cross-repository examples and end-to-end workflows.
- [ ] Stabilize the Rust integration before starting the Python SDK.
- [x] Establish QOrchestrator as the optional orchestration layer after local quosep workflows established a concrete job lifecycle need.

**Initial vertical slice verified:** The `quosep/cli` Rust CI passes formatting, Clippy with warnings denied (including all-feature compilation), unit tests, and command-level end-to-end tests in [run 47779382555](https://github.com/quosep/cli/actions/runs/47779382555), commit `e379a11cdbe9e7cc278720dbdcc447049c2c3f28`. The implementation includes Bell-circuit validation/execution/reporting, QOpt/QProof-backed proposal generation, QShrink reduction with a QSim trajectory oracle, and opt-in explicit QCUDA registration. The OpenQASM 3 adapter is now wired into `quosep validate --input`, `quosep run --input`, and `quosep export`; the adapter and CLI both pass formatting, Clippy, and tests in [CLI run 47597278704](https://github.com/quosep/cli/actions/runs/47597278704) and [adapter run 47597021920](https://github.com/quosep/openqasm3-layer/actions/runs/47597021920). It accepts only the documented QCI SemVer 0.3.0-compatible OpenQASM 3 subset, not arbitrary OpenQASM programs; it does not compile TeX to PDF, verify QCUDA on real hardware, or orchestrate distributed jobs.

**Exit criteria:** Partial. CPU execution/reporting, proof-gated QOpt proposal and selected-application workflows, bounded equality saturation, a deterministic QShrink/QSim oracle workflow, explicit QCUDA registration, typed QReport adapters, and the bounded OpenQASM 3 import/export path are implemented and CI-verified. The full platform integration remains incomplete until versioned artifact schemas, real-device QCUDA validation, broader user circuit interchange, and reusable cross-component workflows are implemented.


## Phase 11 — QOrchestrator single-node OTP core

- [x] Establish the Elixir/OTP application and one-for-all runtime supervision for Scheduler and Task.Supervisor.
- [x] Persist local job lifecycle records with DETS and synchronize writes.
- [x] Enforce configured bounds on active executor tasks and the pending admission queue, with persisted backlog refill.
- [x] Isolate worker failures and implement bounded exponential retry.
- [x] Implement local cancellation and recover queued/interrupted jobs after scheduler restart.
- [x] Add eight tests covering concurrency limits, queue backpressure, worker crashes, retries, cancellation, persistence, scheduler recovery, and full one-for-all supervisor restart after scheduler failure.
- [x] Document the explicit single-node and local-storage limitations.
- [x] Define the initial versioned Cap'n Proto job request/reply envelope and pin its QCI SemVer 0.3.0 schema dependency; schema compilation is verified in QOrchestrator CI.
- [x] Generate Rust Cap'n Proto bindings from the pinned QCI + QOrchestrator schemas and compile them in CI; verify the vendored QCI schema matches its pinned upstream revision.
- [x] Add Rust Cap'n Proto round-trip tests for `queryResult` requests and all result payload variants: state vector, trajectory, stabilizer, ordered detailed shots, aggregated counts, and external artifact descriptors.
- [x] Evaluate the available Erlang Cap'n Proto binding and record the decision not to adopt it as a production dependency without an OTP/schema compatibility audit (ADR 0008).
- [x] Add an isolated CI prototype that generates QCI and job BEAM modules, verifies bidirectional Rust↔BEAM `queryResult` fixtures, and decodes a Rust-produced nested state-vector result on Elixir 1.17.3 / OTP 27.2.
- [x] Implement injectable packet-4 Port transport primitives, request correlation/deadlines, and bounded frame validation; keep the codec pluggable and do not treat the CI-only BEAM parser as production-ready.
- [ ] Qualify or implement a production BEAM Cap'n Proto codec and Rust sidecar, then complete cross-language conformance.
- [ ] Implement the Rust executor adapter to QPlanner → QSim, optionally delegating local batches to Parallel.
- [ ] Add stable execution IDs, downstream idempotency, and explicit completion/cancellation arbitration across the process boundary.
- [ ] Define shared durable job ownership, leases/fencing, node membership, failure detection, and multi-node recovery before claiming distributed availability.
- [ ] Prototype RDMA bulk-data transport only after the control-plane protocol and buffer lifetime rules are stable.

**Implementation verified:** The v0.1 single-node OTP core is implemented with DETS persistence, bounded admission and concurrency, supervised tasks, retries, cancellation, and restart recovery. Rust Cap'n Proto bindings and round-trip tests cover request/result schemas and all current result payload variants. The CI-only BEAM probe covers bidirectional `queryResult`, BEAM-to-Rust submit/cancel/status and reply variants, and additional result payload decoding. The runtime also has an injectable packet-4 Port owner with serialized writes, request correlation/deadlines, pending-call failure, and bounded Cap'n Proto frame validation. The codec remains injected: the experimental `ecapnp` parser is not production-qualified, and no Rust sidecar executable or live QPlanner/QSim/Parallel executor adapter exists. Latest observed QOrchestrator main CI passes in [run 47779366847](https://github.com/quosep/qorchestrator/actions/runs/47779366847). Multi-node execution and distributed persistence remain unimplemented.
**Exit criteria:** The local scheduler is implemented and tested. Production cross-language execution remains incomplete until a qualified codec, Rust sidecar, QPlanner/QSim adapter, and full conformance/failure-injection coverage exist. Distributed execution remains incomplete until shared durable ownership and multi-node failure/cancellation tests pass.

## Phase 12 — QExperiment and research foundations

### Implemented baseline

- [x] Establish QExperiment as a dedicated cross-component repository boundary (ADR 0010).
- [x] Define the separation between QExperiment protocol, QDB persistence, QReport presentation, and QOrchestrator job execution.
- [x] Document paired control/treatment comparisons, repeated trials, run-order handling, correctness gates, raw observations, provenance, and statistical-claim limits.
- [x] Implement versioned Rust models for experiments, arms, workloads, environments, trials, observations, comparisons, analysis plans, and artifact references.
- [x] Validate identifiers/references, paired workload-and-replicate matching, seed/environment consistency, finite metric values, correctness eligibility, warm-ups, and explicit trial exclusions.
- [x] Implement descriptive summaries over raw observations, including count, mean, median, sample variance/standard deviation, minimum, and maximum.
- [x] Implement paired control-minus-treatment summaries, percentage change, an approximate fixed 95% confidence interval, and paired Cohen's dz where defined.
- [x] Implement versioned JSON import/export with a format identifier and schema version; reject unsupported protocol/document versions.
- [x] Add the QDB result-payload adapter for storing/restoring the versioned QExperiment document through caller-owned QDB operations. QExperiment does not open database connections or manage QDB transactions.
- [x] Integrate QProof's parameterized Rz-composition rule into QOpt candidate generation and tests, preserving the exact theorem/context references and structural preconditions.

**Verified implementation boundary:** QExperiment currently models and analyzes recorded observations; it does not execute workloads. The paired confidence interval is fixed at 95% and uses a large-sample approximation above 30 degrees of freedom. Configurable inferential statistics, hypothesis tests, randomized run-order generation, and distributed execution are not implemented. QDB persistence is available through the payload adapter and caller-owned QDB API; there is no direct QExperiment-to-QDB connection. QReport has general typed platform adapters, but a dedicated QExperiment analysis adapter is not yet complete.

### Next — connect experiments to component execution

- [ ] Implement a deterministic local trial runner with declared warm-up, repetition, seed derivation, randomized/balanced run order, budgets, cancellation, and deviation recording.
- [ ] Add QOpt rewrite-impact experiment adapters that capture baseline/treatment circuits, selected candidate fingerprints, QProof SemVer/source revision, theorem references, proof statuses, and structural metrics.
- [ ] Add QShrink reduction-impact adapters that record oracle calls, candidates, accepted/rejected reductions, elapsed time, output size, completion status, and minimization guarantee.
- [ ] Add a paired QOpt → QShrink comparison using the same original workload and the exact same caller-owned failure predicate/configuration. Treat theorem-backed circuit equivalence and failure-predicate preservation as separate correctness gates; do not assume one implies the other.
- [ ] Add QSim backend-comparison and QPlanner policy-comparison adapters over explicitly compatible workloads and requests.
- [ ] Add a dedicated QReport adapter for QExperiment summaries that preserves links to raw observations, analysis methods, exclusions, and uncertainty.
- [ ] Complete a versioned QDB persistence adapter/workflow for experiment snapshots and raw observations; retain the current caller-owned payload boundary and avoid making QExperiment a second database.
- [ ] Connect QExperiment trial execution to QOrchestrator through a versioned job payload and result contract. Reuse its job lifecycle/retry/cancellation semantics without moving experiment or statistical semantics into QOrchestrator.
- [ ] Qualify the production QOrchestrator codec and Rust sidecar before claiming cross-process QExperiment execution; the current Port owner and CI interoperability probe are not a live QPlanner/QSim executor bridge.
- [ ] Add end-to-end reproducibility tests that restore an experiment from QDB, reproduce the declared workload/configuration, and regenerate the same analysis from raw observations.

### Research track A — algebraic foundation for proof-guided optimization

- [ ] Define the exact scalar/global-phase convention for the selected Pauli/Clifford fragment before choosing its algebraic representation.
- [ ] Formalize the Pauli group, including generators, identity, inverses, multiplication, and relations.
- [ ] Formalize the single-qubit Clifford group with a documented generating set (for example H and S with Pauli elements) and prove closure/inverse properties.
- [ ] Prove the Clifford conjugation action on Pauli operators and connect it to the existing QProof matrix semantics.
- [ ] Define a canonical representation/normal form for the declared fragment and prove normalization soundness.
- [ ] Prove normal-form uniqueness and state precisely whether the representation is complete for the declared group/equivalence relation.
- [ ] Generate additional QProof rewrite families from the proved algebraic structure rather than adding isolated pattern rules.
- [ ] Integrate algebra-derived rules into QOpt's bounded E-graph with explicit exact-versus-global-phase eligibility and context proof gates.
- [ ] Compare algebra-derived normalization against the current local rewrite catalog for proof-checking cost, search size, and extracted circuit quality.

### Research track B — constraint solvers with explicit trust boundaries

- [ ] Evaluate one bounded Z3 problem first, such as QOpt candidate compatibility/selection or a QPlanner constraint instance, against the existing deterministic implementation.
- [ ] Keep Lean/QProof as the mathematical correctness authority; use Z3 for satisfiability/constraint search, and independently validate returned models/candidates before use.
- [ ] Document the SAT/UNSAT trust boundary, model validation, solver version/configuration, timeout/unknown outcomes, and reproducibility metadata.
- [ ] Evaluate MiniZinc only after a concrete QPlanner scheduling/resource-allocation problem and objective/constraints are specified; compare with the current deterministic policy.
- [ ] Build a bounded Alloy model for one stabilized QOrchestrator lifecycle or QDB provenance/relationship invariant, then check its scope and counterexamples against executable tests.
- [ ] Keep solver integrations optional and behind domain-level interfaces; do not make Z3, MiniZinc, and Alloy mandatory platform dependencies.

### Research track C — compositional semantics (later)

- [ ] Add category-theoretic compositional semantics as a separate abstraction layer while retaining the existing matrix semantics as the concrete model.
- [ ] Define circuit composition, tensor/parallel composition, identity, and dagger laws for a bounded typed circuit fragment.
- [ ] Specify a bounded ZX-calculus fragment with explicit generators, semantics, and rewrite rules.
- [ ] Prove soundness of each ZX rewrite in the declared fragment and state any completeness result only with its exact assumptions.
- [ ] Define and test a versioned translation between the ZX fragment and QCI; preserve unsupported constructs rather than silently approximating them.
- [ ] Use QExperiment to measure rewrite-search cost and resulting circuit quality after the formal semantics and translation are stable.

**Phase status:** The experiment model, validation, descriptive/paired analysis, versioned JSON, and QDB payload adapter are implemented. QOpt already consumes the QProof Rz-composition rule. The local experiment runner, component experiment adapters, QOpt–QShrink comparative workflow, direct QReport analysis adapter, and QOrchestrator execution bridge remain future work. Pauli/Clifford group formalization, solver integrations, category-theoretic semantics, and ZX-calculus are research work and are not claimed as implemented.

**Exit criteria:** QExperiment can execute or orchestrate a paired experiment from immutable inputs and recorded environment/configuration, distinguish formal correctness from empirical failure-predicate preservation and performance, regenerate summaries from raw observations, and preserve links to QDB/QReport artifacts. Algebraic milestones require kernel-checked definitions and proofs; solver milestones require explicit assumptions and independently validated models; category/ZX milestones require a bounded semantics and tested QCI mapping.

## Phase 13 — QDB SQLite persistence

- [x] Implement the public asynchronous SQLite-backed database facade for experiments, runs, ordered events, results, serialized reports, and opaque artifacts.
- [x] Add paginated/searchable reads, consistent experiment snapshots, and versioned self-contained experiment JSON export/import.
- [x] Add artifact byte-length/checksum verification, SQLite integrity checks, WAL checkpoint controls, and consistent backup/restore.
- [x] Separate SQLite connection, migration, transaction, row-decoding, and domain-query internals into backend modules.
- [x] Add an internal PostgreSQL connection/migration bootstrap and CI service fixture.
- [ ] Complete the PostgreSQL domain-query/transaction adapter and route the public Database facade through a backend-neutral contract.
- [ ] Verify full SQLite/PostgreSQL backend-contract parity.

**Current status:** The public API remains SQLite-only. The internal PostgreSQL module currently connects, applies migrations, and performs a health check; it is not a supported selectable backend. The QDB workflow first exposed a rustfmt difference, corrected in commit `6f5357bbdfce503998d74a281d1b8e943eab4335`; the next run passed formatting but exposed two compile errors in the internal PostgreSQL bootstrap, corrected in commit `3650c7beede75e92c837b10a11a844a24d1ef27e`. The corrected internal bootstrap passes formatting, the full test suite, and Clippy in [QDB CI run 47780258012](https://github.com/quosep/qdb/actions/runs/47780258012).

## Phase 14 — Project-level SemVer consistency

- [x] Establish the platform policy that public APIs and project-owned definitions are versioned by their owning project's SemVer, rather than by independent per-definition suffixes or fields (RFC 0001).
- [x] Migrate the initial QProof-centered dependency chain (QProof, QOpt, QShrink, pyquosep, QReport, CLI, and Shor) to project-level QProof version metadata and immutable source-revision provenance.
- [x] Inventory version-bearing identifiers and metadata across the Quosep organization repositories; record the first-pass findings in [versioning audit](../architecture/versioning-audit.md).
- [x] Classify observed occurrences as project-owned API/definition versioning or independently versioned compatibility boundaries, with rationale and source pointers in the audit. The audit explicitly records its first-pass scope and remaining migration work.
- [ ] Migrate remaining project-owned public API and definition versions to the owning project's SemVer; keep stable definition IDs free of embedded version suffixes where the suffix only duplicates project versioning.
- [ ] Retain independent versions where they represent separately evolvable contracts, including serialization/archive profiles, persisted artifact schemas, wire protocols, fingerprints, and algorithm/model revisions; document compatibility and migration rules for each.
- [ ] Ensure persisted results and cross-repository artifacts record the relevant project SemVer and immutable source revision, alongside any independent schema/protocol version required to decode them.
- [ ] Update specifications, generated documentation, fixtures, bindings, and compatibility tests; verify consumers reject genuinely incompatible schema/protocol versions without confusing them with project SemVer.

**Audit status:** The first-pass inventory and classification are recorded in [architecture/versioning-audit.md](../architecture/versioning-audit.md). It identifies QProof per-rule version fields as the remaining project-owned versioning candidate and records independent schema, protocol, archive, fingerprint, algorithm, migration, and caller-owned oracle versions that must not be blindly removed. It also identifies stale normative QProof/QOpt/QExperiment documentation that must be reconciled.

**Scope note:** This phase is an audit and targeted migration, not a blanket removal of every `_V1` suffix. A suffix that identifies an independently versioned schema, serialization format, protocol, fingerprint contract, or algorithm revision must remain unless its owning contract is deliberately redesigned.

**Exit criteria:** Every version-bearing identifier in the Quosep repositories has an explicit owner and classification. Project API/definition compatibility follows the owning project's SemVer; independent compatibility boundaries retain their own documented versioning. Persisted and exchanged artifacts carry enough version and source-revision metadata to identify both the implementation and the contract needed to interpret them.
