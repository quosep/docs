# Mathematical and Experimental Foundations

> **Status:** Research direction. QProof/QOpt already provide a formal foundation for selected rewrite rules. The QExperiment repository exists but is empty. The additional mathematical and solver work below is proposed, not implemented.

## 1. Distinct forms of evidence

| Evidence | Question | Owner |
|---|---|---|
| Formal proof | Does a property follow from explicit assumptions? | QProof |
| Constraint/model solving | Is there an assignment or bounded model satisfying constraints? | QPlanner/adapters |
| Differential/conformance testing | Does an implementation agree with a reference on tested inputs? | QSim/component tests |
| Controlled experiment | What changed under a reproducible comparison? | QExperiment |

These are complementary, not interchangeable. SMT SAT/UNSAT is not automatically a Lean theorem; sampled differential agreement is not a universal proof; performance measurement does not establish semantic correctness.

## 2. Group theory — first mathematical expansion

Group theory is the first recommended extension for QProof and QOpt because selected unitary gate families compose algebraically.

### 2.1 Pauli and Clifford groups

Begin with the Pauli group and Clifford group, with an explicit convention for global phases. A useful generating set includes H and S together with Pauli operations, or an equivalent documented set.

Formalize:
- composition, identity, and inverse laws for the declared fragment;
- generators and relations;
- the conjugation action of Clifford gates on Pauli operators;
- canonical/normal forms for the supported fragment;
- exact equality versus equality up to global phase;
- the boundary between unitary groups and non-unitary operations such as measurement and reset.

This can turn isolated rewrite rules into consequences of algebraic relations. Normal forms may support canonicalization, duplicate detection, and completeness statements bounded to a precisely declared fragment.

Do not claim completeness for all QCI operations without proving the generated group and equivalence relation. Measurement, reset, noise channels, and dynamic classical control are not ordinary elements of a unitary group.

### 2.2 QProof/QOpt use

QProof owns Lean definitions and theorems. Its consumer catalog exports stable rule IDs, versions, theorem references, assumptions, and equivalence strength. QOpt may use these relations for proof-gated rewriting, canonicalization, and equality saturation.

A normal-form algorithm must preserve QCI operation order and control semantics. It must not infer commutation unless a theorem establishes it. QExperiment measures candidate count, proof coverage, circuit size/depth, runtime, and memory; formal completeness and empirical usefulness remain separate claims.

## 3. Category theory and compositional semantics

A monoidal category is a useful long-term model:
- objects represent wire interfaces or quantum-system dimensions;
- morphisms represent circuit transformations;
- sequential composition represents circuit sequencing;
- tensor product represents independent/parallel composition;
- identity morphisms represent idle wires.

A dagger structure may capture adjoints for appropriate unitary morphisms. Compact-closed or dagger-compact structure may later help diagrammatic reasoning, but should be introduced only when its semantics and proof obligations are clear.

This can strengthen compositional theorems in QProof; it must not become a competing definition of QCI.

### ZX-calculus

ZX-calculus is a candidate diagrammatic language and rewrite system. Progression should be: define semantics for a bounded fragment; prove rewrite soundness; state the fragment and assumptions for any completeness claim; build a versioned and tested translation to/from QCI; then use QExperiment to measure rewrite-search cost and circuit quality.

ZX-calculus is a research direction, not a replacement for QCI or a guarantee that arbitrary diagrams can be rewritten efficiently.

## 4. Constraint solving and finite-state analysis

External solvers should sit behind optional adapters. Preserve solver identity/version, input constraints, models or unsat cores when available, and timeout/unknown status.

### Z3 / SMT

Z3 is a strong candidate for QPlanner resource/capability constraints, QOpt non-overlapping candidate selection and rewrite budgets, bounded scheduling, and metadata/protocol consistency checks.

UNSAT means no model exists under the encoded constraints and solver semantics; it is not a Lean proof of a broader quantum theorem. A SAT model is a candidate assignment that the owning component must validate.

### MiniZinc

MiniZinc is a candidate for declarative combinatorial optimization, particularly QPlanner scheduling/resource allocation when the variables and constraints are finite and optimization-oriented. Evaluate it against a direct Rust baseline and/or SMT on representative workloads. Keep the planner contract solver-independent.

### Alloy

Alloy is a candidate for bounded relational and state-transition modeling, including QOrchestrator job lifecycle, QDB relationships/provenance, and protocol invariants. It can find counterexamples within a selected scope. No counterexample in a finite scope is not an unbounded proof unless scope completeness is separately established.

### Solver policy

Do not make Z3, MiniZinc, and Alloy mandatory dependencies simultaneously. Select a tool per problem, compare with a simpler baseline, document licensing/runtime/packaging costs, and keep domain models solver-independent.

## 5. Recommended order

1. Group theory in QProof: Clifford/Pauli fragment, generators, relations, normal forms.
2. QExperiment: reproducible paired/repeated trials and provenance.
3. QOpt/QShrink experiments: measure rewrite impact and pre-optimization effects while preserving the exact failure predicate.
4. Z3: prototype one bounded QPlanner or QOpt constraint problem against the current baseline.
5. Alloy: model one QOrchestrator or QDB lifecycle/provenance invariant.
6. Category-theoretic semantics after algebraic and circuit-context contracts stabilize.
7. ZX-calculus for a bounded fragment after categorical semantics are established.
8. MiniZinc when a concrete QPlanner combinatorial problem justifies it.

This is a priority recommendation; QExperiment evidence may change the order.

## 6. Evidence labeling rule

Every mathematical or solver-backed capability must state its semantic domain, assumptions, evidence type (theorem, solver model, bounded counterexample search, test, or measurement), source revisions, QCI mapping, unsupported constructs, and owning component. No component may relabel one evidence type as a stronger guarantee.
