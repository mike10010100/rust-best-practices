# Crate Quality & Stability Tooling Guide

This document outlines the tools, lints, and testing utilities integrated into this project to ensure production-grade stability, security, and correctness.

---

## 1. Integrated Quality Gates

The following tools and configurations are active in the codebase and run automatically in our CI pipeline:

### Compile-Time Guards & Lints
* **Forbid Unsafe**: Declared via `#![forbid(unsafe_code)]` in the crate root. The compiler will reject any attempt to compile `unsafe` blocks, ensuring 100% memory safety.
* **Strict Clippy Lints**: We deny all warnings, pedantic, and nursery lints. In particular, we forbid panicking constructs (`unwrap_used`, `expect_used`, `panic`, `todo`, `unimplemented`).

### Dependency Governance & Security
* **[`cargo-deny`](deny.toml)**: Validates licenses, bans duplicate crate versions to avoid binary bloat, and blocks unauthorized registries.
* **`cargo-audit`**: Automatically scans our `Cargo.lock` file against the RustSec Advisory Database to block compilation if any of our dependencies have active security advisories (CVEs) or are yanked.

### Testing & Verification
* **[`cargo-nextest`](.config/nextest.toml)**: A modern, process-isolated test runner. Configured with `[profile.default]` (`retries = 2`, `fail-fast = true`) to handle minor async/Tokio scheduling jitter in CI, and `[profile.mutants]` (`retries = 0`, `fail-fast = true`) so mutation runs don't waste retries on genuine kills. In CI, always install prebuilt, publicly attested binaries via `taiki-e/install-action` rather than compiling from source with `cargo install`. Because `cargo-nextest` does not execute doctests, always keep `cargo test --doc` alongside it.
* **[`proptest`](tests/property_tests.rs)**: Property-based testing framework. Generates 500+ random variations of input durations and schedules to verify that type conversions and job scheduling boundaries are mathematically sound.
* **[`cargo-mutants`](.cargo/mutants.toml)**: Mutation testing framework. Automatically injects logical bugs into our source code to verify that our tests actually fail when code is modified. **Config path gotcha**: `cargo-mutants` only auto-loads `.cargo/mutants.toml` (a root `mutants.toml` is silently ignored). Configured with `test_tool = "nextest"` and run with `NEXTEST_PROFILE=mutants` so killed mutants fail fast with zero retries.
* **`cargo-llvm-cov`**: Generates source-based line and branch coverage using LLVM compiler instrumentation. Combine test execution and coverage into a single pass (`cargo llvm-cov clean --workspace`, `cargo llvm-cov nextest --all-features --workspace --lcov --output-path lcov.info`, `cargo llvm-cov report --fail-under-lines 95`) instead of running `nextest` and then re-running the suite under plain `cargo llvm-cov`.

---

## 2. Running the Tools Locally

Use these commands to run quality checks on your local machine:

| Check | Command | Purpose |
| :--- | :--- | :--- |
| **Lints & Style** | `cargo clippy --all-targets --all-features -- -D warnings` | Enforce clean code rules |
| **All Tests** | `cargo nextest run --all-targets --all-features` | Process-isolated unit, integration, and property tests |
| **Doc-Tests** | `cargo test --doc` | Execute runnable rustdoc examples (`nextest` skips doctests) |
| **Coverage** | `cargo llvm-cov clean --workspace && cargo llvm-cov nextest --all-features --workspace --lcov --output-path lcov.info && cargo llvm-cov report --fail-under-lines 95` | Single-pass test + coverage gate |
| **Vulnerabilities** | `cargo audit` | Scan dependencies for CVE advisories |
| **Governance** | `cargo deny check` | Verify licenses, bans, and sources |
| **Mutation Testing** | `NEXTEST_PROFILE=mutants cargo mutants` | Test assertion strength with zero-retry `nextest` kills |

---

## 3. High-Assurance & Formal Verification Tools

For mission-critical components, cryptographic encoders, or security-sensitive state machines, incorporate formal verification:

### `verus` (Deductive Formal Verification Engine) — *Recommended for LLMs*
* **What it is**: [Verus](https://github.com/verus-lang/verus) is a deductive verification framework for Rust (Microsoft Research / CMU / VMware) powered by the Z3 SMT solver. It verifies mathematical specifications (`requires`, `ensures`, `invariant`, `decreases`, `ghost`) directly against shipped function bodies.
* **Why it is Recommended for AI/LLM Development**:
  - Verus **forces LLMs to write superior code** when contracts bind directly to the shipped production implementation (via `#[path]` single-source inclusion or `cfg(verus)`) rather than an unlinked model copy.
  - Verifies invariants across the full symbolic domain rather than a fixed loop unrolling bound.
* **Important LLM Caveat (Tautology & Leaf-Extraction Trap)**:
  - Even without `assume(false)` or `external_body` cheats, LLMs can produce vacuous green Verus runs (`0 errors`) by (1) writing `ensures` clauses that merely echo trivial 3-line setters or `checked_add` wrappers verbatim, (2) extracting trivial scalar leaves while leaving the real caller loop / `unsafe` pointer copy unverified behind a toy mock composition, or (3) including dead proof steps whose deletion still passes Z3.
  - **Mandatory Policy**: Bind proofs to shipped source bytes, pin the Verus release archive by SHA-256, prove independent domain/security theorems (including negative counterexamples), close the adapter-to-core boundary (directly or with Kani refinement), and verify that mutating/deleting any step in the verified logic breaks the proof.
* **When to use**:
  - Proving single-use token consumption and replay prevention in state stores.
  - Proving exact cryptographic challenge transformations (PKCE S256, DPoP thumbprints) and RFC range/protocol invariants.
  - Proving absence of state corruption across concurrent, sharded data structures or parser loops.

### `cargo-kani` (Bounded Model Checker)
* **What it is**: [Kani](https://model-checking.github.io/kani/) is a bounded model checker developed by Amazon / AWS using CBMC and SMT solving.
* **When to use**:
  - Exhaustively checking bit-level operations, arithmetic overflow freedom, and bounded unrolling over symbolic inputs.
* **Important LLM Caveat (Vacuous Proof Trap)**:
  - When LLMs generate Kani harnesses (`#[kani::proof]`), they risk creating **vacuous proofs** via over-constrained or contradictory `kani::assume()` statements that report 100% success without verifying code paths.
  - **Mandatory Policy**: All Kani harnesses generated by LLMs must include `kani::cover!()` reachability checks and pass mutation testing (`cargo mutants`).

---

## 4. Evaluated & Excluded Tools

We evaluated the following tools but chose not to incorporate them into the default standard CI loop for the reasons detailed below:

### `miri` (MIR Interpreter)
* **Rationale for Exclusion**: Miri checks for undefined behavior (UB) and memory aliasing violations. Since this reference crate enforces `#![forbid(unsafe_code)]`, the compiler already guarantees safe memory operations, and Miri runs thousands of times slower than native execution.
* **When to use (Mandatory for FFI / `unsafe` crates)**: Whenever a project permits `unsafe` code or C-to-Rust FFI boundaries (see [`BEST_PRACTICES.md` §10](BEST_PRACTICES.md#10-c-to-rust-ffi-soundness--incremental-migration-boundaries)), running `cargo miri test` on pure/mocked `unsafe` modules alongside `ASan`/`UBSan` on C adapters becomes mandatory — not optional.

### `cargo-tarpaulin` (Alternative Coverage)
* **Rationale for Exclusion**: Tarpaulin is a line-coverage tool that relies on Linux-specific `ptrace` system calls. This makes it platform-dependent and prone to crashing in Docker containers or containerized CI agents. `cargo-llvm-cov` is preferred as it is cross-platform, faster, and provides LLVM source-level accuracy.

### `cargo-fuzz` (Fuzz Testing)
* **Rationale for Exclusion**: Fuzz testing is designed to feed random byte streams to string or binary parsers to detect boundary panics. Because strongly typed APIs take structured types, durations, and closures rather than raw unvalidated bytes, fuzzer mutational algorithms are ineffective. Property testing (`proptest`) provides structured, typed boundary coverage.

### `cargo-semver-checks` (API Version Control)
* **Rationale for Exclusion**: Checks API changes against published crates on crates.io to prevent SemVer breakage. This is essential for public, open-source libraries, but unnecessary for internal application projects or private crates.

### `cargo-udeps` (Unused Dependency Scanner)
* **Rationale for Exclusion**: Finds unused dependencies in `Cargo.toml`. While useful, it requires building on the Rust `nightly` compiler toolchain. We prioritize keeping our CI pipelines anchored to the `stable` toolchain for maximum predictability.

### `cargo-geiger` (Unsafe Scoping)
* **Rationale for Exclusion**: Geiger counts unsafe blocks in a crate and its dependencies. Since unsafe code is forbidden in our own crate, Geiger is redundant; dependency-level vulnerabilities are already caught by `cargo-deny` and `cargo-audit`.

