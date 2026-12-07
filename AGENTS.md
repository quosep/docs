# AGENTS.md

## Scope

The mathematical-notation and Markdown authoring rules apply to every Markdown document in this repository, including files in subdirectories and archived documents. They also apply to this file. The versioning policy is the normative project-wide policy for every Quosep component repository; component maintainers MUST follow it even when implementing changes outside this documentation repository.

## Versioning policy

Quosep uses the owning component's Semantic Version (SemVer) as the single authoritative version for that component and its public contracts. Do not introduce independent version counters for APIs, rule catalogs, protocol revisions, schemas, or other artifacts owned by the same component when the component's SemVer can express the compatibility change.

### Component versions

- Each independently released Quosep component MUST maintain its own SemVer version.
- The component's release version is authoritative for its public API, behavior, and compatibility contract.
- Apply SemVer normally:
  - MAJOR for incompatible changes to a released public contract, including changes to the meaning or guarantees of existing public mathematical rules.
  - MINOR for backward-compatible public functionality additions.
  - PATCH for backward-compatible bug fixes that do not change the intended meaning of existing public contracts.
- While a component is in 0.y.z, its public contract is not yet considered stable; breaking changes may occur before 1.0.0. Still use increments consistently and document notable compatibility changes.
- A component MUST NOT bump its version merely because an internal file, function, class, private algorithm, or implementation detail changed, unless that change affects its released public contract.
- Consumers MUST declare dependency constraints against the owning component's SemVer rather than an independent API or catalog version.

### No duplicate version schemes

- Do not add independent API versions, rule-catalog revisions, protocol revisions, schema versions, or per-artifact version counters when those artifacts are governed by their owning component's SemVer.
- Stable identifiers such as Rule IDs, theorem names, database migration identifiers, and artifact IDs are identifiers, not versions. Keep them stable where their identity and meaning remain stable; do not append version suffixes solely to duplicate the component version.
- When a public contract changes incompatibly, update the owning component's MAJOR version and document the change. Do not create a second version stream to avoid making the component release reflect that incompatibility.
- Database migrations may retain ordered, immutable migration identifiers so they can be applied exactly once and tracked. These identifiers describe migration steps; they are not an independent schema-versioning scheme. Schema compatibility is governed by the database component's SemVer and its documented migration path.
- If a format is standardized or externally governed by a specification that requires its own version field, retain that field only where interoperability requires it. Document why it is necessary and how it relates to the owning component's SemVer.

### Reproducibility and provenance

- SemVer identifies a released component contract; it does not uniquely identify a particular source checkout or build.
- Experiments, reports, and persisted provenance SHOULD record the exact component SemVer and, when available, the Git commit SHA used for each component.
- Record relevant build settings, toolchain details, runtime/backend details, and experiment configuration when they materially affect reproducibility.
- A Git commit SHA or build identifier is provenance, not another semantic version.
- SemVer build metadata MUST NOT be used as a substitute for commit provenance or as a way to communicate compatibility; build metadata does not affect SemVer precedence.

### Documentation requirements

- Document a component's current SemVer and compatibility guarantees in that component's own release metadata and user-facing documentation where applicable.
- When describing a dependency, identify the component and its SemVer constraint. Avoid copying a second, independently maintained version number for a subcomponent of that dependency.
- When documenting a breaking change, state which public contract changed, the required component version transition, and any migration or upgrade steps.
- Do not claim that matching version numbers alone guarantee reproducibility; include commit and environment provenance when needed.

## Mathematical notation

All mathematical expressions MUST use GitHub-flavored Markdown math delimiters:

- **Inline mathematics MUST use** a single dollar sign on each side: `$...$`.
  - Example: `The energy is $E = mc^2$.`
- **Display mathematics MUST use** double dollar signs on their own lines, with a blank line before and after the math block:
  ```markdown
  $$
  \sum_{i=1}^{n} i = \frac{n(n+1)}{2}
  $$
  ```

The following alternatives are prohibited:

- Parenthesized delimiters: `\\(...\\)`.
- Bracketed display delimiters: `\\[...\\]`.
- Dollar signs inside backticks as a substitute for math delimiters, such as `$...$`.
- Fenced math blocks such as `\`\`\`math`.

## Authoring requirements

- Use the single-dollar and double-dollar forms consistently; do not mix math delimiter conventions.
- Keep display equations on separate lines. Do not place prose on the delimiter lines.
- Leave blank lines around display equations so Markdown parsers recognize them as standalone blocks.
- Escape a literal dollar sign inside a mathematical expression as `\\$`.
- When a dollar sign is intended as ordinary text outside a math expression, format or escape it so it cannot be mistaken for a math delimiter.
- Preserve the mathematical meaning when changing notation. Do not alter equations, assumptions, definitions, or surrounding technical claims merely to satisfy this formatting rule.
- Define symbols close to their first use, use consistent subscripts and operators, and distinguish mathematical variables from literal identifiers using code formatting.
- Keep units attached to quantities and state assumptions needed to interpret an equation.
- When editing an existing document, convert non-conforming mathematical delimiters to the required dollar-sign form where practical.

## Validation

Before finishing a Markdown change, check the edited content for prohibited delimiters and malformed dollar-sign pairs. Confirm that every inline expression uses `$...$` and every display expression uses a standalone `$$` block.
