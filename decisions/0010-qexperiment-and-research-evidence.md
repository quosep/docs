# ADR 0010: Dedicated Experiment Protocol and Research Evidence Boundaries

- **Status:** Accepted
- **Date:** 2026-12-07

## Context

Quosep components can propose optimizations, prove selected identities, shrink failing circuits, execute backends, select plans, persist results, and render reports. Comparing these capabilities without a shared protocol risks inconsistent baselines, missing provenance, incomparable workloads, and unsupported performance claims.

The platform also intends to expand its mathematical foundation and evaluate external constraint/modeling tools. This requires clear boundaries between theorem proving, constraint solving, testing, and empirical measurement.

## Decision

1. Establish QExperiment as a dedicated cross-component repository: [quosep/qexperiment](https://github.com/quosep/qexperiment).
2. QExperiment owns versioned experiment descriptions, control/treatment arms, trial protocols, observation/comparison models, correctness eligibility, statistical summaries, and provenance references.
3. QExperiment does not replace QDB, QReport, QProof, QOpt, QShrink, QSim, QPlanner, or QOrchestrator.
4. Use paired and repeated control/treatment comparisons where practical. Preserve raw observations, workload identity, environment, configuration, run order, seeds, and analysis method.
5. Require a separate correctness gate before interpreting performance. Do not equate theorem evidence, SAT/UNSAT results, differential tests, and measurements.
6. Prioritize group-theoretic foundations for a declared Clifford/Pauli fragment in QProof/QOpt. Treat category theory and ZX-calculus as later compositional research directions.
7. Evaluate Z3, MiniZinc, and Alloy through optional adapters. This ADR does not mandate them as platform-wide dependencies.

The repository has been created but is currently empty. This ADR accepts the architectural boundary, not an implemented schema or API.

## Consequences

- QExperiment is the common comparison protocol for QOpt rewrite impact, QShrink reduction strategies, QSim backend comparisons, and QPlanner policy comparisons.
- QDB remains the durable evidence store; QReport remains the presentation layer.
- QOrchestrator may schedule trial jobs but does not own experiment semantics or statistical analysis.
- Claims must identify workload scope, correctness status, environment, repetitions, and uncertainty.
- Mathematical and solver results must be labeled by their actual evidence strength and assumptions.
- Adapters and serialized schemas must be versioned.

## Related documents

- [QExperiment specification](../specifications/qexperiment.md)
- [Mathematical and experimental foundations](../architecture/mathematical-and-experimental-foundations.md)
- [Platform architecture](../architecture/overview.md)
- [Roadmap](../roadmap/roadmap.md)
- [QProof](../specifications/qproof.md)
- [QOpt](../specifications/qopt.md)
- [QReport](../specifications/qreport.md)
- [QDB](https://github.com/quosep/qdb)
- [QExperiment repository](https://github.com/quosep/qexperiment)
