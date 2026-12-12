# Quosep Documentation

This repository is the documentation source of truth for the Quosep Quantum Development Platform.

## Documentation

- [Platform direction](vision/platform-direction.md) — product scope, goals, constraints, component responsibilities, and development order.
- [Architecture overview](architecture/overview.md) — system boundaries and component relationships.
- [QCI specification](specifications/qci.md) — shared quantum-circuit representation and semantics.
- [QExperiment specification](specifications/qexperiment.md) — design-only protocol for reproducible control/treatment experiments, trial records, correctness gates, analysis, and provenance.
- [QDB specification](specifications/qdb.md) — current SQLite persistence API, data model, transaction guarantees, and PostgreSQL implementation boundary.
- [Mathematical and experimental foundations](architecture/mathematical-and-experimental-foundations.md) — group theory, category theory/ZX-calculus, Z3, MiniZinc, Alloy, and evidence boundaries.
- [QShrink design](specifications/qshrink.md) — failure-oracle contract, reduction operators, and minimization guarantees.
- [QSim design](specifications/qsim.md) — simulation backends, execution contracts, capabilities, and diagnostics.
- [QPlanner design](specifications/qplanner.md) — circuit analysis, backend selection, plan explanations, and selection policy.
- [QOrchestrator design](specifications/qorchestrator.md) — job lifecycle, bounded scheduling, retries, cancellation, supervision, and distributed evolution.
- [Roadmap](roadmap/roadmap.md) — proposed phases and exit criteria.
- [Package publication runbook](release/package-publication.md) — crates.io/PyPI preparation gates, dependency order, and release records.
- [ADR 0010](decisions/0010-qexperiment-and-research-evidence.md) — dedicated QExperiment ownership and platform-wide research evidence boundaries.
- [ADR 0001](decisions/0001-serialization-and-distributed-execution.md) — accepted rkyv, Cap'n Proto, and RDMA architecture decisions.
- [Archived backend draft](archive/backends-draft-0.1.md) — historical draft retained for reference; not normative.

## Authority and status

The platform direction defines the overall scope and hard constraints. Component specifications refine it and must not silently contradict it. If a conflict is found, record and resolve it explicitly rather than silently changing semantics.

Each component specification states its current implementation status and distinguishes implemented behavior from design targets. A capability or scale objective described as planned/deferred is not evidence that it has been implemented, tested, or achieved; use the linked component repository and its current CI history for the latest implementation evidence.

## Repository boundaries

This repository owns platform-wide direction, architecture, specifications, and roadmap. Component repositories own implementation details, build instructions, API references, and component-specific testing documentation.

Cross-component decisions that change contracts or architectural boundaries should be recorded as Architecture Decision Records (ADRs) under [decisions/](decisions/).

## Contributing

Keep normative requirements explicit (for example, MUST/SHOULD/MAY), state implementation status honestly, and update affected cross-component documents when a contract changes. Avoid duplicating component implementation documentation here.

## Mathematical notation

Use GitHub-flavored Markdown math delimiters for all mathematical content:

- Inline math MUST be enclosed by a single dollar sign on each side.
- Display math MUST be enclosed by double dollar signs on separate lines.

## License

CC BY 4.0
- Do not leave equations as bare prose or parenthesized pseudo-math.
- Define symbols near their first use, use consistent subscripts and operators, and distinguish mathematical variables from literal identifiers using code formatting.
- Keep units attached to quantities and state assumptions needed to interpret an equation.
- Archived documents are included in this notation policy, while their historical and non-normative status remains explicit.
