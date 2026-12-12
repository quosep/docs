# Package publication runbook

This document defines the release preparation and publication sequence for the independently versioned Quosep Rust crates and the Python distribution.

## Scope

- Rust components are published to crates.io under their existing crate names.
- The Python binding is published to PyPI as `pyquosep`.
- Publishing is a deliberate maintainer action. CI may validate and build distributions, but ordinary pushes MUST NOT publish packages.
- A package MUST NOT be published until its source revision, component version, package contents, dependency availability, and release notes have been reviewed.
- Do not create or upload a release merely to test the workflow. Registry publication is a public release action, not a CI smoke test.

## Registry constraints

### crates.io

Every normal dependency of a published crate must be resolvable from crates.io. A Git dependency may be retained for repository development only when the manifest also declares the corresponding registry `version`; the registry package is resolved through that version after publication.

Before publishing a crate:

1. Confirm the package name and version are available and correct.
2. Confirm `license`, `repository`, `description`, `readme`, and package contents.
3. Run `cargo package --list` and inspect the result.
4. Once all registry dependencies are available, run `cargo package --no-verify` to assemble the distributable archive without compiling the extracted archive.
5. Run `cargo package` / `cargo publish --dry-run` when all registry dependencies are available.
6. Publish dependencies before dependents. Do not publish a dependent while any required Quosep crate version is absent from crates.io.

The Rust repositories have a manual-dispatch `.github/workflows/publish.yml` workflow. It validates a stable SemVer tag against `Cargo.toml` and assembles the crate archive by default. The publish job is gated by the exact input `publish`, uses the `crates-io` GitHub environment, and obtains a short-lived credential through `rust-lang/crates-io-auth-action` (OIDC); no long-lived registry token is stored in the workflow. Configure a matching crates.io Trusted Publisher for each crate after its first version has been published. crates.io requires that initial publication before a Trusted Publisher can be registered. Protect the GitHub `crates-io` environment with reviewer approval and release restrictions before enabling the publish path.

A published crate version is immutable. Treat the final review as mandatory; corrections require a new version.

### PyPI

The Python distribution is built with maturin and published as `pyquosep` under the approved PyPI organization `quosep` (organization approval is already complete). The Python project version in `pyproject.toml` and the Rust extension crate version in `Cargo.toml` are separate package metadata values and MUST NOT be synchronized automatically. The Python distribution version is controlled by PEP 621 metadata in `pyproject.toml`.

Before publishing:

1. Build both the source distribution and platform wheels.
2. Install and test the built wheel in a clean environment.
3. Validate the distribution metadata with `twine check`.
4. Confirm that all Quosep Rust crate dependencies required by the source build have already been published.
5. Configure PyPI Trusted Publishing for the exact repository and release workflow, then verify the GitHub `pypi` environment configuration. Organization approval does not by itself configure a publisher for a project; each distribution needs its own project-level trusted-publisher association.

For the current `pyquosep` project, the intended GitHub Trusted Publisher configuration is:

- Owner: `quosep`
- Repository: `pyquosep`
- Workflow filename: `publish.yml`
- GitHub environment: `pypi`

The GitHub workflow grants `id-token: write` only to the isolated upload job and uses the PyPA publishing action without long-lived PyPI credentials. The workflow is manual-dispatch only, builds and validates distributions for the selected existing tag, and uploads only when the operator enters the exact confirmation value `publish`. Protect the `pypi` environment with required reviewer approval and restrict deployments to the intended release tags before enabling uploads.

Use PyPI Trusted Publishing (OIDC) rather than long-lived API tokens. The publishing job should be isolated from build jobs and receive only the permissions required to upload the already-built distributions.

## Dependency publication order

The following stages are a practical topological order for the current component graph. Components within a stage may be released independently when their dependencies are available.

1. **Foundations:** `qci`, `qproof`, `qdb`, `qexperiment`.
2. **QCI consumers:** `qsim`, `qcec`, `openqasm3-layer`.
3. **Optimization:** `qshrink`, then `qopt`. `qshrink` depends on `qci` and `qproof` (and has a versioned `qsim` dev-dependency); `qopt` depends on `qci`, `qproof`, and `qcec`.
4. **Execution and planning:** `qplanner`, `parallel`, `qcuda` (each requires `qci` and `qsim`).
5. **Reporting:** `qreport` (optional integrations reference `qplanner`, `qopt`, `qshrink`, and `qexperiment`).
6. **Python binding:** `pyquosep` after the Rust packages it consumes are available on crates.io.

This is an operational ordering, not a substitute for checking each crate's actual `Cargo.toml` dependency graph at release time. Optional normal dependencies also need published registry versions when included in a published manifest.

## Release candidate inventory (snapshot: 2026-12-12)

The following versions are read from the current default-branch manifests. They are candidate versions only; they are not yet associated with release tags or registry uploads.

| Repository | Registry package | Candidate version | Current `main` commit |
|---|---|---:|---|
| `qci` | `quosep-qci` | `0.4.0` | `1da3b393f966` |
| `qproof` | `quosep-qproof-catalog` | `0.3.0` | `934403724b84` |
| `qdb` | `quosep-qdb` | `0.2.0` | `54ff1e1edb1e` |
| `qexperiment` | `quosep-qexperiment` | `0.2.0` | `06ce95f9d2dd` |
| `qsim` | `quosep-qsim` | `0.4.0` | `2715c305e525` |
| `qcec` | `quosep-qcec` | `0.2.0` | `6cf701cbdbf0` |
| `openqasm3-layer` | `quosep-openqasm3-layer` | `0.1.2` | `713e998ecae0` |
| `qshrink` | `quosep-qshrink` | `0.4.4` | `9937e8d29aca` |
| `qopt` | `quosep-qopt` | `0.4.2` | `5b0fda227466` |
| `qplanner` | `quosep-qplanner` | `0.3.0` | `18c7c96219a3` |
| `parallel` | `quosep-parallel` | `0.1.4` | `f67863a2434f` |
| `qcuda` | `quosep-qcuda` | `0.1.4` | `7e018b23985c` |
| `qreport` | `quosep-qreport` | `0.4.1` | `0eaf185b92e6` |
| `pyquosep` | PyPI: `pyquosep` | `0.2.2` | `fa6afbab7824` |

The `pyquosep` Rust extension crate is independently versioned as `0.5.1`; it is not the PyPI distribution version. Commit values in the table are abbreviated for readability; use the full Git SHA from the repository when creating a tag.

A Git reference and GitHub Releases inventory check on 2026-12-12 found no release tags or GitHub Releases in any of the 13 Rust component repositories or in `pyquosep`. Therefore, no `vX.Y.Z` release tag is ready for the manual publishing workflows yet. Before creating tags, freeze each repository's release commit, verify its package version and dependency graph, and confirm that the commit's CI is green. Create each tag only on that reviewed commit.

The observed CI runs for `pyquosep` (run 48911117787), `qexperiment` (run 48911557099), and `qcec` (run 48911561750) completed successfully. The `pyquosep` run covered the Python test matrix and the Linux/macOS/Windows wheel matrix for CPython 3.9, 3.11, and 3.13. This is CI validation only; it did not create tags or upload packages.

## Current preparation gates

All 13 Rust crate repositories currently in the Quosep release set run `cargo package --list` in CI and have a guarded, manual-dispatch crates.io publishing workflow. The dependency-independent foundations `qci`, `qdb`, `qexperiment`, and `qproof` run `cargo package --no-verify` to assemble an archive without compiling the extracted package. `qexperiment` retains its existing format-on-CI workflow, so both package-list and archive-assembly checks allow the formatter's working-tree changes. QProof's QCI reference is a dev-dependency without a registry version; Cargo excludes such Git dev-dependencies from the published manifest. Crates with unpublished Quosep registry dependencies currently run the package-file-list check but defer archive assembly until those dependencies are available from crates.io:

- `qsim`
- `qcuda`
- `qopt`
- `qplanner`
- `qreport`
- `qshrink`
- `parallel`
- `qcec`
- `openqasm3-layer`

The PyPI organization `quosep` has been created and approved. The `pyquosep` project-level Trusted Publisher and GitHub environment protection still need to be configured before any upload. The manual-dispatch publishing workflow is present, but it has not been used to upload a distribution.

The `pyquosep` CI builds a maturin source distribution and test wheel, validates metadata, installs the wheel, checks typing metadata and optional Qiskit integration, and runs the Python test suite across Python 3.9, 3.11, and 3.13. A separate matrix builds Linux, macOS, and Windows wheels for those three CPython versions. The run observed on 2026-12-12 completed successfully across the full matrix.

These checks do not themselves publish anything and do not prove that every downstream dependency is already available on a registry. The QExperiment README now documents the crates.io installation form (`quosep-qexperiment = "0.2"`) for use after its release; the repository-development Git form remains available. Each component's CI must pass on the exact commit intended for release. The archive-assembly check skips compilation of the extracted archive; it does not replace a full `cargo package` or `cargo publish --dry-run` once registry dependencies are available. Crates with unpublished Quosep dependencies cannot pass archive assembly yet because Cargo resolves the registry dependency graph during packaging.

## Release record

For every published component, record:

- component name and SemVer;
- source repository and immutable commit SHA;
- registry URL and published artifact/version;
- release date;
- dependency versions used;
- CI workflow run for the release commit;
- any compatibility notes or migration instructions.

The component's SemVer remains the authoritative compatibility version. Commit SHAs and build details are provenance, not additional version schemes.
