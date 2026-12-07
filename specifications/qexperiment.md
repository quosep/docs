# QExperiment — Reproducible Quantum Experiments

> **Status:** The initial Rust model, descriptive-analysis foundation, paired control-minus-treatment summaries, and QExperiment-SemVer-governed JSON import/export, and a QDB-compatible JSON result-payload adapter are implemented in [quosep/qexperiment](https://github.com/quosep/qexperiment). The JSON envelope carries a stable format identifier and the QExperiment SemVer; import validates both before validating the contained experiment. QDB persistence is performed by callers through QDB's result API; QExperiment does not depend on QDB or open database connections. Execution, direct persistence integration, and broader inferential statistics remain future work.

## 1. Purpose

QExperiment is Quosep's shared protocol for evaluating optimization transformations, shrinking strategies, simulation backends, and planning policies. It records what was compared, under which conditions, which correctness checks passed, what was measured, and how results were analyzed.

QExperiment is separate because experimental design and comparison semantics are cross-component responsibilities. It does not replace QCI, QProof, QOpt, QShrink, QSim, QPlanner, QDB, QReport, or QOrchestrator.

## 2. Ownership

QExperiment owns SemVer-governed experiment, arm, workload, environment, trial, observation, comparison, and analysis models; paired and repeated-trial protocols; correctness eligibility; descriptive/statistical summaries; and provenance references.

It does not own:
- circuit semantics or validation (QCI);
- theorem construction or proof trust (QProof);
- rewrite search/application or cost models (QOpt);
- failure-preserving reduction or the caller-owned failure predicate (QShrink);
- backend execution/capabilities (QSim/QCUDA);
- backend selection (QPlanner);
- durable storage (QDB);
- report rendering (QReport);
- job lifecycle and scheduling (QOrchestrator).

QExperiment may invoke component APIs through adapters, but must not duplicate their algorithms. QOrchestrator may schedule trial jobs; it does not define experiment semantics or statistical analysis.

## 3. Conceptual data model

The protocol should distinguish:

| Record | Responsibility |
|---|---|
| Experiment | Stable ID, question, hypothesis, analysis plan, lifecycle |
| Arm | Control or treatment configuration; support A/B and multi-arm comparisons |
| Workload | Immutable QCI/input snapshot, fingerprint, generator and parameters |
| Environment | Host/device, OS, runtime/compiler, drivers, dependencies, resource limits |
| Trial | One arm/workload replicate, seed, run order, warm-up/measurement classification |
| Observation | Raw metric values, correctness result, component output and execution status |
| Comparison | Declared relation and matched trial set |
| Analysis | Method identifier, included/excluded trials, summaries, uncertainty and limitations |
| ArtifactRef | Immutable references to QDB records, QReport outputs, logs or external artifacts |

Raw observations are authoritative. Aggregates must be reproducible from raw observations and the QExperiment SemVer-governed analysis method.

## 4. Experimental protocol

### 4.1 Declare the experiment

Before execution, record the question/hypothesis, changed factor, arms, workload family, correctness requirement, metrics and units, warm-up/repetition policy, run-order policy, budgets, analysis method, and exclusion rules. Post-hoc changes must be recorded as deviations.

### 4.2 Paired control/treatment runs

Where practical, each pair uses the same immutable workload and the same seed, shot count, backend/device, precision, resource budget, and environment. The intended difference between arms must be explicit.

Randomize or balance run order when cache state, thermal state, or background load could affect results. Label warm-up trials and apply the declared exclusion policy. If hardware, workload, seed, or execution mode differs, record the mismatch and do not describe the result as a controlled paired comparison.

Support multi-arm experiments so one baseline can be compared with several optimizers, backends, or planner policies.

### 4.3 Repetition and uncertainty

A single timing is one observation, not a reliable performance conclusion. Preserve individual measurements and report sample count and suitable descriptive statistics (at minimum median and spread; mean/standard deviation where meaningful). Confidence intervals, effect sizes, and hypothesis tests require documented assumptions and sample-size limitations.

Do not treat shots inside one simulator invocation as independent process-level performance trials. Do not silently remove outliers; declare exclusion rules or record deviations.

### 4.4 Correctness before performance

A treatment is eligible for a performance comparison only after its declared correctness requirement is satisfied. Evidence may include QProof theorem evidence with QProof SemVer, source revision, stable rule ID, and preconditions, QCI validation, differential comparison against a reference backend, a caller-owned QShrink oracle, or explicit approximation-error bounds.

These forms of evidence are not interchangeable. Sampled agreement is not a formal proof; a Lean theorem does not by itself prove a concrete Rust/CUDA implementation refines its model; a failure oracle establishes only the predicate it evaluates. Unknown, unsupported, or inconclusive correctness must remain visible and must not be counted as a successful speedup.

## 5. Initial experiment families

### QOpt rewrite impact

Compare an unchanged baseline with a selected rewrite or declared rewrite set. Record source/output fingerprints, candidate fingerprints, stable rule IDs, QProof SemVer, and QProof source revision, proof statuses, structural metrics, and execution measurements if relevant. Keep predicted cost-model changes separate from measured runtime/resource changes: fewer gates do not automatically mean faster execution.

### QShrink reduction impact

Compare shrink configurations or pre-processing strategies against the same original failing workload. Keep the exact failure predicate, oracle identity/configuration, seed policy, execution mode, and budgets fixed where possible. Record oracle calls, candidate counts, accepted/rejected reductions, elapsed time, final size, completion state, and minimization guarantee.

If QOpt runs before QShrink, declare it as a separate treatment arm and verify that the same caller-owned failure predicate is still being evaluated. A unitary identity does not automatically preserve an arbitrary external failure condition.

### QSim backend comparison

Compare only the intersection of declared backend capabilities and execution modes. Preserve workload, precision, seed derivation, and output interpretation. Record differential correctness separately from runtime, memory, and throughput.

### QPlanner policy comparison

Use the same registry snapshot, workload, execution request, and resource descriptors. Record selected backend, rejected candidates, reason codes, QPlanner SemVer and source revision, and measured execution outcomes separately.

## 6. Metrics and provenance

Use typed, unit-aware metrics such as wall-clock/CPU time, peak host/device memory, throughput, gate/operation counts, circuit depth/width, QOpt candidate/rewrite counts, QShrink oracle calls and reduction attempts, QSim numerical error, and QPlanner selection outcomes.

Every observation should reference the exact input fingerprint, QCI SemVer, component SemVer values and exact source revisions, configuration, seed, backend/device, environment snapshot, and execution status. Unknown metadata remains unknown; it must not be guessed.

QDB stores raw records and large artifacts. QReport presents summaries while retaining links to observations and analysis metadata. QExperiment must not become a second database or report renderer.

## 7. Statistical and causal-claim policy

An A/B label alone does not establish causality. A static cost estimate is a prediction, not a measured speedup. An uncontrolled before/after timing is observational, not randomized. Pairing and randomization reduce some confounding but do not eliminate all bias. Results apply to the sampled workloads and environment, not automatically to all circuits or hardware.

Reports must state sample size, variation/uncertainty, workload scope, environment, correctness status, and known confounders.

## 8. Integration

    QCI workload + immutable configuration
                     |
                     v
              QExperiment protocol
              /       |        \
         control   treatment   schedule
              \       |        /
                     v
           QOpt / QShrink / QSim / QPlanner
                     |
                     v
           correctness + raw observations
                     |
                     v
                 QExperiment
                  /       \
                 v         v
                QDB      analysis
                           |
                           v
                        QReport

QExperiment defines the comparison and its interpretation. Component repositories perform their own work; QDB stores evidence; QReport presents it. QOrchestrator is optional execution infrastructure.

## 9. Implementation order

1. Define SemVer-governed Rust models for experiments, arms, workloads, environments, trials, observations, and artifact references.
2. Maintain deterministic JSON serialization governed by QExperiment SemVer and stable identifiers without creating another QCI representation.
3. Implement a local paired-trial runner with explicit warm-up, repeat, order, and seed policies.
4. Preserve correctness outcomes, including unsupported and inconclusive states.
5. Add descriptive analysis over raw observations.
6. Use the QDB SemVer-governed result-payload contract for persistence and add QReport adapters through their owning component SemVer contracts.
7. Implement QOpt and QShrink adapters first, then QSim and QPlanner.
8. Extend confidence intervals/effect sizes with configurable levels, documented assumptions, and tests (the current paired summary exposes an approximate fixed 95% interval and paired Cohen's dz).
9. Add multi-arm and external-process execution after the local protocol stabilizes.

The first release should prioritize trustworthy provenance and correct comparison semantics over a large statistical API or distributed execution.
