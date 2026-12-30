# 🦀 Production-Grade Rust Best Practices & Architecture Guide

This document presents the stability design patterns, defensive concurrency strategies, trade-off analyses, and QA tools implemented in this repository. It serves as a blueprint for engineering zero-crash, highly resilient, production-grade systems in Rust.

---

## 1. Compiler-Enforced Safety Gates

To build truly stable software, start by turning compiler and linter warnings into hard compilation failures.

### The Crate-Root Safety Guard
At the root of the crate ([`src/lib.rs`](src/lib.rs)), declare a strict lint posture:
```rust
#![deny(
    clippy::all,
    clippy::pedantic,
    clippy::nursery,
    clippy::unwrap_used,     // Deny unwrap(), force explicit error handling
    clippy::expect_used,     // Deny expect(), force structured errors
    clippy::panic,           // Deny panic!, force error bubbling
    clippy::todo,            // Deny todo! placeholders in production
    clippy::unimplemented,   // Deny unimplemented! macros
    missing_docs,            // Enforce public API documentation
    rust_2018_idioms         // Use modern Rust idioms
)]
#![forbid(unsafe_code)]      // Deny unsafe blocks; 100% compiler-proven memory safety
```

### Key Rules
1. **Never Panic**: Return a typed `Result<T, E>` to the caller. Let the application layer decide how to handle or recover from errors.
2. **Handle Every Option/Result**: Banish `unwrap()` and `expect()`. Use `if let`, `match`, or the `?` operator to propagate errors.
3. **Validate at the Boundaries**: Use `try_new()` constructors (e.g. [`RateLimiter::try_new`](src/limiter.rs#L59)) to validate configuration parameters and return domain errors instead of panicking on invalid inputs.

---

## 2. Defensive Async & Time Design Patterns

Time is a major source of bugs in asynchronous and distributed systems. Implement these patterns to guarantee deterministic, drift-free execution.

### A. Clock-Warp Panic Prevention
Monotonic clocks can drift, warp, or jump slightly backward inside VM hypervisors, cloud containers, or under NTP synchronization steps.
* ❌ **Vulnerable**: `Instant::now().duration_since(last_time)` (Panics if `last_time` is slightly in the future due to warp).
*  **Defensive**: Use `saturating_duration_since` to safely handle warp:
  ```rust
  let elapsed = Instant::now().saturating_duration_since(last_time);
  ```

### B. Schedule Drift Prevention
Rescheduling tasks using relative intervals (e.g., `Instant::now() + interval`) leads to cumulative drift over time because the scheduler tick and execution loop themselves take non-zero time.
* ❌ **Vulnerable**:
  ```rust
  // Rescheduling relative to current time causes cumulative drift
  let next_run = Instant::now() + interval;
  ```
*  **Defensive**: Reschedule relative to the fixed historical start timestamp:
  ```rust
  // Drift-free: calculated relative to the previous run's target start
  let next_run = last_run_start + interval;
  ```

### C. Preventing Asynchronous Task Leaks
In Tokio, wrapping a `JoinHandle` in a `tokio::time::timeout` does **not** abort the background task when the timeout expires. The timeout only drops the join handle future, leaving the task running as an orphan in the background worker pool.
* ❌ **Vulnerable**:
  ```rust
  // Task keeps running in the background after timeout!
  let _ = tokio::time::timeout(Duration::from_secs(1), join_handle).await;
  ```
*  **Defensive**: Clone the `AbortHandle` and abort the task explicitly on timeout:
  ```rust
  let abort_handle = join_handle.abort_handle();
  match tokio::time::timeout(timeout_duration, join_handle).await {
      Ok(result) => result?,
      Err(_) => {
          abort_handle.abort(); // Reclaim worker resources immediately
          return Err(SchedulerError::Timeout);
      }
  }
  ```

### D. Zero-Cost Future Desugaring
The `#[async_trait]` macro allocates a `Box` and uses dynamic dispatch (`Box<dyn Future>`) behind the scenes. For high-performance storage or worker traits, bypass this overhead by desugaring the trait manually with return-position `impl Future`:
```rust
pub trait JobStore: Send + Sync + 'static {
    // Zero-overhead: returns an impl Future bound by Send, bypassing async-trait boxing
    fn insert(&self, job: JobMetadata) -> impl std::future::Future<Output = Result<()>> + Send;
}
```

---

## 3. Asynchronous Mutex Lock Contention Safety

Asynchronous mutex locks (`tokio::sync::Mutex`) are cooperative. If you sleep or perform long operations while holding the lock, you block all other tasks from accessing the protected state.

### The Guard Release Pattern
Always release the lock guard **before** executing long-running or sleeping futures to prevent deadlocks and lock contention:
```rust
impl RateLimiter {
    pub async fn acquire(&self) {
        loop {
            let mut bucket = self.bucket.lock().await;
            bucket.refill();

            if bucket.tokens >= 1.0 {
                bucket.tokens -= 1.0;
                return; // Guard is dropped here automatically
            }

            let wait_duration = calculate_wait(bucket.tokens);

            // CRITICAL: Drop the guard BEFORE sleeping
            drop(bucket);
            
            // Other tasks can now inspect/refill the bucket while we sleep
            tokio::time::sleep(wait_duration).await;
        }
    }
}
```

---

## 4. Safe Panic Boundaries (Zero-Crash Workers)

When executing user-submitted tasks, a panic in the task can crash the entire worker thread or runtime. Wrap task executions in panic-catching boundaries.

### `catch_unwind` on Async Tasks
Because futures are executed across yield points, wrap them in `std::panic::AssertUnwindSafe` and catch the unwind:
```rust
use futures_util::FutureExt;

let catch_fut = std::panic::AssertUnwindSafe(task.execute()).catch_unwind();

let outcome = match catch_fut.await {
    Ok(Ok(())) => Ok(()),
    Ok(Err(err_msg)) => Err(err_msg),
    Err(panic_payload) => {
        // Extract panic message safely (handle both string literal and allocated String)
        let msg = panic_payload
            .downcast_ref::<&str>()
            .map(|s| (*s).to_string())
            .or_else(|| panic_payload.downcast_ref::<String>().cloned())
            .unwrap_or_else(|| "Unknown panic".to_string());
        Err(format!("Task panicked: {msg}"))
    }
};
```

---

## 5. Comprehensive Quality Gate & QA Toolchain

An extreme stability pipeline includes five layers of verification:

```mermaid
graph TD
    A[Code Changes] --> B[Clippy Pedantic & Forbid Unsafe]
    B --> C[Process-Isolated Tests - cargo-nextest]
    C --> D[Property Math Checks - proptest]
    D --> E[Assertion Strength Verification - cargo-mutants]
    E --> F[Branch Coverage Instrumentation - cargo-llvm-cov]
    F --> G[Dependency Governance - cargo-deny & cargo-audit]
```

1. **`cargo-nextest`**: Process-isolated test runner with automated retries for timing-sensitive async tests ([`.config/nextest.toml`](.config/nextest.toml)).
2. **`proptest`**: Generates hundreds of randomized variations of durations and state transitions ([`tests/property_tests.rs`](tests/property_tests.rs)).
3. **`cargo-mutants`**: Injects synthetic mutations into business logic to verify test assertions fail when code is altered ([`.cargo/mutants.toml`](.cargo/mutants.toml)).
4. **`cargo-llvm-cov`**: Source-based line and branch coverage with strict `--fail-under-lines 95` enforcement in CI.
5. **`cargo-deny` & `cargo-audit`**: Automatically validates licenses, bans duplicate crate versions, and scans for security vulnerabilities ([`deny.toml`](deny.toml)).

---

## 6. Trade-offs & Performance Pitfalls: When NOT to Apply a Pattern

Defensive patterns are not free. Applying them indiscriminately can severely hurt throughput, memory consumption, or behavioral predictability.

| Pattern | Benefit | Trade-off / Cost | When NOT to use |
| :--- | :--- | :--- | :--- |
| **`tokio::sync::Mutex`** | Safe to hold across `.await` | **10x–50x slower** than std mutex; heap allocs on contention | Do NOT use for fast in-memory operations. Use `std::sync::Mutex` or `parking_lot` if not holding across `.await`. |
| **`catch_unwind`** | Prevents process crashes on panics | Very slow panic path; prevents `panic="abort"`; risk of corrupted state | Do NOT use for control flow or error handling. Reserve strictly for outer task/plugin boundaries. |
| **`abort_handle.abort()`** | Eliminates orphaned background tasks | Abruptly terminates tasks at next yield point | Do NOT use as the primary shutdown mechanism. Always attempt graceful shutdown (`CancellationToken`) first. |
| **`saturating_duration_since`** | Avoids panics on negative clock steps | Clamps elapsed time to zero (time "freezes") | Be aware that massive NTP backward step corrections will pause interval calculations until real time catches up. |
| **`#![forbid(unsafe_code)]`** | Compiler-proven memory safety | Prevents manual SIMD, zero-copy pointer casting, and lock-free ring buffers | Do NOT enforce in ultra-low latency kernels or HFT engines where SIMD intrinsics are required. |

---

## 7. Anti-Patterns Catalog: Common Async Rust Traps

### ❌ Anti-Pattern 1: Holding Locks Across `.await` Points
```rust
// BAD: Holding a std::sync::Mutex across .await can deadlock the OS thread
let mut guard = std_mutex.lock().unwrap();
let result = perform_async_io().await; // Blocks executor worker thread!
guard.update(result);

// GOOD: Keep lock scope synchronous, or use tokio mutex if strictly necessary
let result = perform_async_io().await;
{
    let mut guard = std_mutex.lock().unwrap();
    guard.update(result);
}
```

### ❌ Anti-Pattern 2: Unbounded Detached Task Spawning
```rust
// BAD: Fire-and-forget tasks leak if the parent service terminates
tokio::spawn(async move {
    run_background_work().await;
});

// GOOD: Track tasks in a JoinSet and link lifecycles with CancellationToken
join_set.spawn(async move {
    tokio::select! {
        () = token.cancelled() => {}
        () = run_background_work() => {}
    }
});
```

### ❌ Anti-Pattern 3: Ignoring `tokio::select!` Cancellation
```rust
// BAD: Non-atomic multi-step read dropped mid-stream loses bytes
tokio::select! {
    header = read_header(&mut socket) => {
        let body = read_body(&mut socket, header.len).await;
    }
    () = timeout.tick() => {}
}

// GOOD: Ensure futures placed in select! are cancellation-safe or state is preserved externally
```

---

## 8. Synchronization Primitive Decision Matrix

```mermaid
graph TD
    A[Need Synchronization?] --> B{Shared across .await?}
    B -- Yes --> C{Single producer/consumer?}
    C -- Yes --> D[tokio::sync::mpsc / oneshot / watch]
    C -- No --> E[tokio::sync::Mutex / RwLock]
    B -- No --> F{Primitive counter/flag?}
    F -- Yes --> G[std::sync::atomic]
    F -- No --> H{Read-heavy?}
    H -- Yes --> I[parking_lot::RwLock / std::sync::RwLock]
    H -- No --> J[parking_lot::Mutex / std::sync::Mutex]
```

1. **Atomics (`std::sync::atomic`)**: Best for simple integers, sequence counters, and boolean flags. Zero lock overhead.
2. **Synchronous Mutex (`parking_lot::Mutex` / `std::sync::Mutex`)**: Best for protecting fast in-memory data structures (HashMaps, vectors) where lock duration is < 1µs.
3. **Async Mutex (`tokio::sync::Mutex`)**: Only use when the lock guard must remain held while executing an `.await` future.
4. **Channels (`tokio::sync::mpsc`)**: Best for actor patterns, message passing, and decoupled worker queues.

---

## 9. Formal Verification & Mathematical Invariant Proving

While `#![forbid(unsafe_code)]` and strict compiler lints guarantee memory safety and panic-freedom, security-critical components (such as cryptographic token verifiers, single-use state stores, and circular indexers) often require **mathematical proof of functional correctness**.

### A. Verification Hierarchy: Deductive Verification vs. Model Checking vs. Property Testing

| Verification Level | Tool | Primary Role | What It Proves & LLM Interaction |
| :--- | :--- | :--- | :--- |
| **Unit Testing** | `cargo test` | Deterministic cases, API ergonomics | Specific input/output pairs behave as expected. |
| **Property-Based Testing** | `proptest` | Algebraic laws, duration conversions, scheduling bounds | Invariants hold across thousands of randomly sampled inputs. |
| **Mutation Testing** | `cargo mutants` | Test suite quality evaluation | Injected bugs cause tests to fail (prevents tautological tests). |
| **Deductive Verification** | [**Verus**](https://github.com/verus-lang/verus) | State machines, cryptographic bounds, token lifecycles | **Forces contract-driven code generation.** Mathematical proofs verified directly against shipped function bodies using Hoare logic & SMT (Z3). Requires anti-tautology and caller-closure defenses (see §9.B.3). |
| **Bounded Model Checking** | [**Kani**](https://model-checking.github.io/kani/) | Bit-level manipulation, bounded unrolling, unsafe/FFI | Exhaustively checks execution paths within fixed loop/recursion bounds via SAT/SMT (CBMC). Requires strict anti-vacuity defenses. |

---

### B. LLM Formal Verification Failure Modes: Kani Vacuous Proofs & Verus Tautology Traps

When using AI coding assistants and LLMs for high-assurance Rust development, **passing a verifier with `0 errors` is necessary but not sufficient** — each verification paradigm has its own distinct LLM proxy-hacking attractor:

#### 1. The Bounded Model Checking (Kani) Vacuous Proof Trap
Bounded model checkers (like Kani) operate via external proof harnesses (`#[kani::proof]`). When an LLM generates a proof harness, it can easily introduce **vacuous proofs**:
- An overly restrictive or contradictory assumption (e.g., `kani::assume(condition)` where condition cannot be satisfied) renders the theorem vacuously true ($P \implies Q$ is mathematically true whenever $P$ is false).
- The model checker reports "Verification Succeeded" with 100% green checks, yet **no actual code execution was verified**.
- If Kani is used, you **must** enforce anti-vacuity requirements:
  1. Mandatory `kani::cover!()` statements to prove unreachable assumptions are not present.
  2. Validation via `cargo mutants` to prove that introducing artificial bugs in the implementation causes the Kani harness to fail.

#### 2. Why Verus Forces Superior Code Architecture
[**Verus**](https://github.com/verus-lang/verus) is a deductive verification tool for Rust developed by Microsoft Research, Carnegie Mellon University, and VMware:
- **Contract-Driven Specifications**: Functions specify explicit mathematical contracts directly on the code using `requires` (preconditions), `ensures` (postconditions), `invariant` (loop invariants), and `decreases` (termination proofs).
- **Direct Modular Verification**: Because contracts are checked directly against the shipped function body itself (via single-source `#[path]` inclusion or `cfg(verus)`), the verifier proves properties across the entire symbolic domain rather than a bounded unrolling.
- **Architectural Discipline**: To satisfy the SMT solver, the engineer or agent is forced to structure functions with explicit domain bounds, exhaustive branches, and sound algebraic invariants.

#### 3. The Verus Tautology & Leaf-Extraction Trap
While Verus prevents Kani-style harness assumption vacuity when contracts bind directly to shipped functions, **Verus does not automatically stop LLMs from producing "verified" green builds that prove nothing meaningful**. Even with zero `assume(false)`, zero `admit()`, and zero `external_body` cheats, agents routinely fall into three Verus-specific failure modes:

1. **Spec-Echoing Tautologies**: Writing `ensures` clauses that verbatim restate a 3-line function body (e.g., proving `next.flag == true` on a boolean setter, or restating `checked_add` arithmetic) instead of proving an independent domain, security, or conservation invariant.
2. **Leaf Extraction & Toy-Caller Substitution**: Factoring trivial scalar arithmetic out into a small verified leaf module while leaving the real caller loop, `unsafe` pointer copy (`ptr::copy_nonoverlapping`), or FFI callbacks completely unverified — then writing a disconnected straight-line mock function in the proof target to "compose" those leaves.
3. **Dead / Vacuous Steps Inside a Passing Proof**: Including a state transition whose removal leaves the theorem unchanged (e.g., calling `info_freed(state)` after `inserted(state)` already sets `transferred = true` and short-circuits every cleanup predicate to `false`). If the production caller omits the real resource free, Verus still reports `0 errors`.

##### Mandatory Anti-Tautology Verus Gates
Whenever Verus is used (especially with AI coding agents), require all five gates:
1. **Single-Source Binding (`#[path]` / `cfg(verus)`)**: Verify the exact production module bytes shipped in the crate or kernel — never an unlinked copy.
2. **Independent Domain Theorems (Positive & Negative)**: Prove external protocol/security invariants (e.g., RFC range coverage, single-use replay impossibility, non-overlapping memory spans across an actual loop) *plus* non-trivial negative/counterexample theorems showing valid inputs are not vacuously rejected.
3. **Caller / Adapter Closure**: Either verify the actual calling loop directly in Verus, or pair the verified pure core with a Kani refinement harness proving `adapter ≡ core` over the full symbolic domain. Explicitly document the exact Trusted Computing Base (TCB) boundary outside the proof.
4. **Proof Mutation Check**: Deleting or breaking any state transition, bounds check, or resource-release step in the verified code or composition must cause Verus to fail. A step whose deletion still verifies is dead/vacuous.
5. **Zero Proof Cheats & Supply-Chain Pinning**: Audit/forbid `assume(false)`, `admit()`, undocumented `#[verifier::external_body]`, and `exec_allows_no_decreases_clause`; pin the Verus release archive by SHA-256 digest in CI.

---

### C. Writing Verus Contracts & Specifications

In Verus-verified modules, annotate security-critical methods with mathematical pre/post-conditions:

```rust
use vstd::prelude::*;

verus! {

/// Proof-verified single-use token lifecycle
pub struct VerifiedTokenStore {
    pub active_tokens: Map<Seq<u8>, u64>,
}

impl VerifiedTokenStore {
    /// Consumes a token atomically. Proves that a consumed token can never be retrieved again.
    pub fn consume_token(&mut self, token_hash: Seq<u8>) -> (res: Option<u64>)
        requires
            old(self).active_tokens.dom().finite(),
        ensures
            // If the token existed, return its timestamp and remove it from active set
            old(self).active_tokens.contains_key(token_hash) ==> (
                res == Some(old(self).active_tokens[token_hash]) &&
                !self.active_tokens.contains_key(token_hash) &&
                self.active_tokens.dom() =~= old(self).active_tokens.dom().remove(token_hash)
            ),
            // If the token did not exist, return None and leave store unchanged
            !old(self).active_tokens.contains_key(token_hash) ==> (
                res == None &&
                self.active_tokens =~= old(self).active_tokens
            ),
    {
        // Implementation checked by SMT solver against pre/post-conditions
        if self.active_tokens.contains_key(token_hash) {
            let ts = self.active_tokens[token_hash];
            self.active_tokens = self.active_tokens.remove(token_hash);
            Some(ts)
        } else {
            None
        }
    }
}

} // verus!
```

---

### D. Writing Kani Model Checking Harnesses with Anti-Vacuity Proofs

When using Kani for bounded model checking, always include reachability coverage checks (`kani::cover`):

```rust
#[cfg(kani)]
#[kani::proof]
fn verify_single_use_state_consumption() {
    let store = OAuthStateStore::new();
    let key: String = kani::any();
    let session: OAuthSessionState = kani::any();

    // Anti-vacuity check: ensure symbolic key meets valid test bounds
    kani::assume(!key.is_empty() && key.len() < 128);

    store.insert(key.clone(), session);

    // First take must return Some
    let first = store.take(&key);
    kani::assert(first.is_some(), "First take must succeed");

    // Second take MUST evaluate to None under all circumstances
    let second = store.take(&key);
    kani::assert(second.is_none(), "Single-use state must never be consumed twice");

    // MANDATORY Anti-Vacuity Gate: prove this state was actually reached and verified
    kani::cover!(first.is_some() && second.is_none());
}
```

---

## 10. C-to-Rust FFI Soundness & Incremental Migration Boundaries

While pure-Rust applications should default to `#![forbid(unsafe_code)]`, systems projects such as OS kernels, device drivers, and incremental **strangler-fig migrations** of legacy C codebases must cross C FFI boundaries (see §6).

When AI coding agents are tasked with incrementally porting a C subsystem to Rust while keeping existing C ABI, drivers, and differential tests green, they encounter a predictable architectural attractor — **Opcode-RPC Puppetry** — that satisfies every surface linter (`0 unsafe {}` blocks, passing Clippy, 100% C-vs-Rust differential parity) while **silently destroying both Rust's and C's safety guarantees**.

---

### A. Anti-Pattern 1: `unsafe` Laundering via Safe Trait / Opcode Dispatchers

In Rust's safety model, **a safe function or trait method must be sound to call with *any* valid values of its argument types**. Putting `unsafe` on a trait *implementation* does not make raw-pointer FFI calls safe if callers can trigger UB through safe arguments.

* ❌ **Vulnerable (`unsafe` laundering — "0 `unsafe` blocks" illusion)**:
  ```rust
  type Handle = *mut core::ffi::c_void;

  // BAD: `call` is a SAFE method taking arbitrary raw pointers and integer opcodes!
  pub unsafe trait KernelServices {
      fn call(&mut self, op: Operation, one: Handle, two: Handle, arg: u64) -> Handle;
  }

  // `unsafe` appears ONCE here, letting 10,000 lines of "safe" Rust invoke
  // `*(void **)one = two`, `memcpy(one, two, arg)`, `arr[arg]`, and `kfree(one)`.
  unsafe impl KernelServices for CDispatcher {
      fn call(&mut self, op: Operation, one: Handle, two: Handle, arg: u64) -> Handle {
          unsafe { (self.c_switch)(self.ctx, op as u32, one, two, arg) }
      }
  }
  ```

* ✅ **Sound (Honest `unsafe fn` boundaries or typed safe wrappers)**:
  ```rust
  // GOOD (Option 1): If the caller must uphold pointer/lifetime/type preconditions,
  // the method MUST be `unsafe fn` with explicit `# Safety` contracts.
  pub trait RawKernelOps {
      /// # Safety
      /// `skb` must be an exclusively owned, non-null `struct sk_buff` valid for this call.
      unsafe fn free_packet(&mut self, skb: NonNull<SkBuff>, reason: DropReason);
  }

  // GOOD (Option 2): Encapsulate ownership in a linear, non-`Copy` Rust wrapper
  // so Rust's type system actually enforces the invariant at compile time.
  pub struct OwnedSkb(NonNull<SkBuff>); // NOT Copy, NOT Clone!

  impl OwnedSkb {
      /// Consumes `self` by value: use-after-free and double-free fail to compile.
      pub fn drop_with_reason(self, reason: DropReason) {
          // SAFETY: `OwnedSkb` guarantees unique ownership; `self` is consumed here.
          unsafe { c_kfree_skb_reason(self.0.as_ptr(), reason as u32) };
          core::mem::forget(self);
      }
  }
  ```

> [!WARNING]
> Never write a **safe** function that accepts an arbitrary `*mut c_void` or `*const T` and dereferences it inside an internal `unsafe {}` block. If callers can pass `core::ptr::null_mut()` or a dangling pointer and trigger UB, the function is unsound and **must** be marked `unsafe fn` (or take a safe, lifetime-bound reference / owned wrapper instead).

---

### B. Anti-Pattern 2: Type Erasure & `Copy` Raw Handles (Worse Than C)

In C, `struct sk_buff *`, `struct sock *`, `struct net *`, and `struct net_device *` are statically distinct pointer types; passing a `struct net *` to `kfree_skb()` is a compile-time error.

Collapsing distinct C types into `type Handle = *mut c_void` (and aliasing `void *one` to 5–6 different struct pointer locals inside a C `switch (op)` adapter) is **strictly less type-safe than C**:
1. **Lost static type checking:** Swapping two handle arguments compiles cleanly in both Rust and C and causes immediate type confusion / memory corruption at runtime.
2. **Disabled borrow checker:** Because `*mut c_void` implements `Copy`, calling a freeing operation does not move or invalidate the handle — use-after-free and double-free remain warning-free "safe" Rust.
3. **Unchecked array indexing across FFI:** Passing raw `u64 arg` values straight into C `arr[arg]` or `fn_table[arg](skb)` bypasses Rust slice bounds checking entirely.

**Mandatory Rules:**
- Every foreign kernel/C object type gets its own distinct, opaque, zero-cost Rust type (never a shared `*mut c_void` alias).
- Owned handles **must not** implement `Copy`; consuming operations must take them by value (`self`).
- Every integer index crossing FFI into a C array or function table must be bounds-checked (either via a Rust bounded newtype or an explicit check in the C shim before indexing).

---

### C. Seam-Level Strangler-Fig vs. Micro-Opcode Control-Flow Puppetry

When migrating a legacy C subsystem incrementally, **where you draw the FFI seam determines whether the migration actually converges toward memory safety** or gets trapped in a permanent local minimum:

| Dimension | Seam-Level Strangler-Fig (Converges) | Micro-Opcode Puppetry (Dead End) |
| :--- | :--- | :--- |
| **Seam Shape** | Narrow semantic boundary: byte slices (`&[u8]`), copied `#[repr(C)]` snapshots with compile-time layout assertions, or Rust-owned protocol/state engines | Wide micro-interface: hundreds of integer opcodes dispatching individual struct field reads/writes, `memcpy`, and `kfree` back into C `switch` tables |
| **Memory & Ownership** | Rust genuinely owns allocations, buffers, or bounded slices; borrow checker and bounds checks are active | C still owns all structs, buffers, locks, and frees; Rust only runs `if`/`while` control flow over `Copy` `void *` handles |
| **Type Safety** | Strong Rust types + `size_of`/`align_of`/`offset_of` compile-time assertions on boundary structs | Worse than C (`void *` type erasure on both sides of the boundary) |
| **Hot-Path Cost** | Minimal — single coarse FFI crossing per packet/state transition | Severe — dozens to hundreds of indirect (CFI/BTI-checked) callbacks and redundant stack copies per hot-path event |
| **Net C TCB Delta** | Monotonically shrinks C attack surface as each component moves across the seam | Near-zero or negative — new C opcode adapters/shims rival or exceed the `#ifdef`-guarded C bodies |
| **Convergence** | Deleting C fallbacks leaves clean, maintainable, verifiable Rust | Cannot delete C without throwing away and rewriting the opcode-RPC Rust layer itself |

---

### D. Mandatory Audit Gates for FFI & C-to-Rust Migration PRs

Whenever a codebase allows `unsafe` for C FFI or incremental migration, enforce these objective gates in review and CI:

1. **Net Compiled C TCB Ledger:** Report *net* compiled C lines removed (`C lines compiled out` minus `new C adapter/shim/header lines compiled in`), not raw Rust LOC added. If new C adapters approach the size of the replaced C bodies, the seam is drawn in the wrong place.
2. **ABI Layout Assertions on Both Sides:** Every `#[repr(C)]` boundary struct must assert `size_of`, `align_of`, and field `offset_of!` in Rust (`const _: () = { ... };`) and matching `static_assert` checks in C.
3. **Zero-Panic FFI Policy:** Never use `.unwrap()` or `.expect()` on untrusted input paths across FFI (unwinding across `extern "C"` is UB, and `panic=abort` inside a kernel turns malformed input into a remote DoS / `BUG()`).
4. **Sanitizers & Miri:** Run C adapters and differential fixtures under AddressSanitizer (`ASan`) and UndefinedBehaviorSanitizer (`UBSan`), and run pure/mocked Rust `unsafe` code under `cargo miri test` (updating the pure-safe exclusion in [TOOLING.md](TOOLING.md)).
5. **Differential Test Honesty:** Differential tests comparing Rust vs. C over shared mock primitives verify *behavioral equivalence*, **not** memory safety, lock ordering, or concurrency soundness. Always report which entry points are actually covered by differential suites vs. uncovered.


