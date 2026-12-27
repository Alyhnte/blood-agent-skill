# Blood Concurrency, Synchronization, Testing, Fuzzing & Model Checking (`pkg/verify`)

## Table of Contents
1. [Structured Concurrency (`std.tasks`)](#1-structured-concurrency-stdtasks)
2. [Cancellation & Timeouts](#2-cancellation--timeouts)
3. [Parallel Combinators](#3-parallel-combinators)
4. [Synchronization Primitives (`std.sync`)](#4-synchronization-primitives-stdsync)
5. [Testing, Assertions, Snapshots & Test Layers](#5-testing-assertions-snapshots--test-layers)
6. [Property Testing, Shrinking & Deterministic Simulation (`std.Tape`, `std.sim`)](#6-property-testing-shrinking--deterministic-simulation-stdtape-stdsim)
7. [Model Checking, Liveness & Linearizability (`pkg/verify`)](#7-model-checking-liveness--linearizability-pkgverify)

---

## 1. Structured Concurrency (`std.tasks`)

Functions using concurrency declare `needs { std.tasks.Tasks }`. `main` provides a runtime layer; tests swap in deterministic fibers.

### `Tasks` Layers
- **`std.tasks.PoolTasks`:** Work-stealing OS thread pool (`width()` = CPU count or `BLOOD_THREADS` in `1..=4096`, clamped by `carrier_limit()` and Linux CPU quotas; 8 MiB stack per carrier). Blocking on channels, `Mutex`, and most `std.sys` waits lends the worker slot while carriers remain; `std.os` / `Bytes.read_from_fd` / C FFI calls keep the slot.
- **`std.tasks.Tasks.Deterministic`:**
  - Under `blood test --engine vm`: cooperative fibers with virtual time (`std.tasks.sleep` + `std.tasks.SimClock` advance `std.sys.Clock` together; `carrier_limit() == 64`).
  - Under native builds: `fork` runs inline (first `race` arm can beat a shorter sleep; `SimClock` stays at 0). Always run virtual-time `Tasks.Deterministic` tests on `--engine vm`.
- **`std.rt.OffPoolTasks`:** Native blocking/off-pool layer.
- **Wasm (`wasm32`):** Single-threaded (`width() == 1`); `Channel.recv` waiting on a later task will never wake; `recv_timeout` returns `Timeout` immediately.

### Structured Constructs
- **`scope { ... }` / `scope(max_concurrency = N) { ... }`:** Waits for all child tasks before returning. `N` must be a compile-time integer literal (use `for_n_bounded` for runtime limits).
- **`fork { expr } -> Task<T, E>` (linear handle):**
  - `Task.id(t) -> u64`, `Task.is_finished(t) -> bool` (non-blocking; do not spin), `Task.join(move t) -> Result<T, E>`, `Task.join_ok(move t) -> T` (when infallible), `Task.cancel(move t)` (scope joins on exit).
- **`all { a(), b() }`:** Runs arms concurrently, returns tuple; first failure cancels and joins siblings, then propagates.
- **`race { arm1, arm2 }`:** First result cancels siblings and joins all before returning.
- **`race_ok { arm1, arm2 }`:** First **success** cancels siblings (failures do not cancel siblings); ideal for hedged requests.
- **`std.tasks.sleep(d: std.time.Duration) needs { Tasks } fails { Cancelled }`**.

```blood
test "faster replica wins deterministically" {
    provide { std.tasks.Tasks.Deterministic } {
        let winner = race {
            { std.tasks.sleep(std.time.millis(40))?; "primary" },
            { std.tasks.sleep(std.time.millis(10))?; "replica" },
        }
        assert winner == "replica"
    }
}
```

---

## 2. Cancellation & Timeouts

- **`with_timeout(d) { ... }`:** Fails `std.tasks.Timeout`. `d <= 0` fails immediately without running the body; `d > 0` requires concurrent `Tasks` (VM fibers or native `PoolTasks`).
- **`CancelToken` (`Copy`, scope-bound):** `std.tasks.scope_token()`, `std.tasks.scope_cancelled() -> bool`, `tok.cancel()`, `tok.is_cancelled()`, `tok.wait()`, `tok.wait_timeout(ns) -> bool`.
- **`CancelSource` (owned handle):** `CancelSource.new()`, `share()`, `token() -> CancelToken from { s }`, `cancel()`, `is_cancelled()`, `close(move s)`.
- **What cancellation wakes:** `sleep`, `CancelToken.wait`, `WaitFlag.wait_cancel`, `Channel.recv`/`send` (return closed while channel stays open), `wait_any` (native only — not woken on VM fibers), and `std.sys.Net`/`Unix` waits (except inside `defer`/`errdefer`, failing with `IoError { kind: .Other { code: std.os.ECANCELED } }`).
- **What cancellation does NOT wake:** `Semaphore.acquire`, `Latch.wait` (use `*_timeout`), `Barrier.wait` (no timeout).

---

## 3. Parallel Combinators

All `needs { std.tasks.Tasks }`; closures may only access `shareable` services/state (`Atomic`, `Mutex`, `Shared`):
- `par_map<T: ?Discard, U>(items: [T], f: T -> U from {}) -> Vec<U>` (order-preserving)
- `par_for<T>(items: [T], f: T -> () from {})` (visits all items even if cancelled)
- `parallel_for(workers: u64, f: u64 -> () from {})` / `run_workers<T>(workers, f) -> Vec<T>`
- `par_map_dynamic<T: Shareable, U: Portable>(items: [T], chunk_len: u64, f) -> Vec<U>` (work-stealing)
- `par_for_chunks_mut<T: Portable>(mut items: [T], chunk_len: u64, f: (u64, mut [T]) -> () from {})` (`chunk_len == 0` traps)
- `for_n_bounded<T: Portable>(n, max_concurrency, f) -> Vec<T>` / `for_n_unordered(n, max_concurrency, f)`
- `all_n<T, E>(n, max_concurrency, f) -> Result<Vec<T>, E>` / `race_n_ok<T, E>(n, max_concurrency, f) -> Result<T, E>` (all `requires max_concurrency > 0`; `race_n_ok` requires `n > 0`).

---

## 4. Synchronization Primitives (`std.sync`)

| Type | Kind | Key APIs & Notes |
|---|---|---|
| `Atomic<T>` *(prelude)* | Affine (`int`/`bool`) | `Ordering.{Relaxed,Acquire,Release,AcqRel,SeqCst}`; `new`, `load`, `store`, `swap`, `compare_exchange`, `fetch_{add,sub,and,or}`, `std.sync.fence`, `Vec.zeroed_atomic_u{32,64}(n)` |
| `Mutex<T>` *(prelude)* | `linear`, inline | `Mutex.new(move v)`, `m.with { mut v => ... }` (forwards `fails E`), `try_with`, `into_inner`. Re-entry/poison trap; `fail` unlocks cleanly |
| `Shared<T>` *(prelude)* | `linear`, atomic RC | `Shared.new`/`share`/`release`/`release_with`/`try_unwrap`; mutex shortcuts `new_mutex`/`with_mutex`/`try_with_mutex`/`release_mutex`/`release_mutex_with`/`try_unwrap_mutex`; atomic `new_atomic`/`release_atomic` |
| `Channel<T>` / `Sink<T>` / `Receiver<T>` | `linear`, MPMC FIFO | `Channel.new(cap)` (`0` = unbounded) / `unbounded()`; `try_send`/`send` (`Result<(), SendError<T>>`), `try_recv`, `recv() fails { ChannelClosed }`, `recv_timeout(ns)`, `drain(mut out)`. `Channel.close(ch)` borrows (wakes waiters); `Channel.release(move ch)` / `close_drain` / `into_vec` consumes. `ch.sink()` -> `Sink.share`/`release` (last sink closes) |
| `Semaphore` | Owned | `new(permits)`, `acquire`/`try_acquire`/`acquire_timeout`, `release`, `with_permit`/`try_with_permit` |
| `Barrier` / `Latch` | Owned | `Barrier.new(parties)` (`wait() -> bool` leader; no timeout). `Latch.new(count)` (`count_down`, `wait`, `wait_timeout`, `arrive_and_wait`) |
| `SingleFlight<K, V, E>` | `linear` | `new`, `share`, `release`, `forget`, `run_shared`, `run_cloned` (coalesces concurrent misses; `fail` retries next waiter; `.Err` broadcasts) |
| `IoSlot` & `wait_any` | `linear` | Multiplex `io(fd, interest)`, `timer(at_ns)`, `inbox()`, `chan(rx)` with `wait_any(mut slot, sources, deadline_ns) needs { std.sys.Poll }` |
| `WaitFlag` | `linear` | fd-free signal: `new`, `notify_all`, `is_set`, `wait_timeout`, `wait_cancel`, `close(move f)` |
| `CachePadded<T>` / `Pinned` / `Cell<T>` | Layout/thread markers | `@align(128)` `CachePadded<T>` (`.value`), 0-byte `!Portable + !Shareable` `std.Pinned`, single-thread `std.cell.Cell<T>` (`Copy`) |
| `std.sys.Threads` | Excluded from `Host` | Raw OS threads: `linear Thread<T>` (`Thread.spawn`, `join`, `id`, `is_finished`) |

---

## 5. Testing, Assertions, Snapshots & Test Layers

### `test` Blocks & Attributes
- `test "name" { ... }` — `provide` and `?` are allowed; `fails` is inferred (do not write `needs`/`fails` on `test`).
- `test "name" (seed: u64) { ... }` — sweeps seeds `0..8` by default.
- `test "name" (seed: u64, mut t: std.Tape) { ... }` — VM-only property test with automatic shrinking and `bt1_` replay token.
- Attributes: `@tag("slow")`, `@skip("reason")`, `@timeout(ms: 500)`, `@target(os: "linux" | "macos" | "windows" | "wasm")`.
- **Assertions:** `assert cond`, `std.r#test.assert_eq(label, got, want)`, `assert_eq_str`, `expect(got, snapshot)` (rewritten in place by `blood test --update`, native engine), `std.r#test.skip(reason)`.
  - `assertless_test` lint requires `assert`, `fail`, `?`, or a call prefixed with `assert`/`expect`/`check`/`verify`.
- **Debug output:** `dbg(expr)` prints to stderr and returns `expr` (suppressed on Wasm / `--release`; banned in external deps).
- **Trap testing (`std/test/trap.blood`):** `expect_trap`, `expect_trap_kind(TrapKind.*)` (POSIX fork-based).

### Built-In Test & Mock Layers
| Layer | Controls / Usage |
|---|---|
| `std.sys.MemFs` | In-memory `Fs` (`provide { std.sys.MemFs } { std.sys.write_text("a.txt", "hi")? ... }`) |
| `std.r#test.TempDir` | Linear real temp dir: `TempDir.with_prefix("app")` + `defer td.close_quiet(move td)` |
| `std.sys.Clock.Test` / `Clock.Fixed` | `Clock.TestControl.{advance, set_step, reset, reading}`; `std.tasks.SimClock` (ties Clock to VM fiber time) |
| `std.sys.Env.Test` / `Env.Fixed` / `Env.Empty` | `Env.TestControl.{set, unset, push_arg, clear_args, set_hostname}` |
| `std.sys.Stdio.Capture` / `Stdio.Null` | `Stdio.CaptureControl.{feed_text, stdout_text, stderr_text, clear_stdout}` |
| `std.sys.Dns.Memory`, `Signals.Test`, `Poll.Test`, `Process.Test`, `TlsRoots.Test` | Deterministic replacements for remaining `Host` services |

### Key `blood test` Flags
- `blood test [TARGET...] [-k TEXT] [--exact] [--tag A,B] [--skip-tag X] [-x] [--all-reaching] [--list] [--last] [--failed]`
- `--dev` (default `-O0`) / `--release` (`-O3`), `--guard[=underflow]`, `--asan` | `--tsan` | `--ubsan`
- `--seed N` | `--seeds START:COUNT` | `--fuzz N|Ns` (VM) | `--replay bt1_...` | `--trace TEST|TOKEN`
- `--engine vm|native`, `--timeout SEC|TEST=SEC`, `--show-output`, `--update`, `--slowest N`
- Exits `2` on zero matched tests. Set `BLOOD_NO_VERDICT_CACHE=1` to bypass cached pure-test verdicts.

---

## 6. Property Testing, Shrinking & Deterministic Simulation (`std.Tape`, `std.sim`)

- **`std.Tape`:** `t.pick(n)` (`n >= 1`), `t.uint_span(lo, hi)`, `t.int_span(lo, hi)`, `t.bool()`, `t.draw<T: std.Draw>()`, `t.bytes(max)`, `t.ascii(max)`, `t.utf8(max)`, `t.vec(max) { ... }`, `t.assume(cond)`, `t.reject()`, `t.show(name, val)`.
  - `@derive(std.Draw)` generates structured random inputs (`MAX_DEPTH = 8`, `MAX_STR_SCALARS = 32`, `MAX_VEC_LEN = 16`).
  - Failed `assert` automatically shrinks via `std.tape.ShrinkCursor` (ShortLex) and prints a reproducible `--replay bt1_...` command.
- **`std.sim` (Deterministic Fault Injection):**
  - `std.sim.SimHost` bundles `{ SimClock, SimRandom, std.sys.SimFs, SimNet, SimPoll, SimSysEnv, Stdio.Null, Process.Test }` backed by stateful stores `{ SimTapeStore(), SimClockStore(), SimNetStore(), SimDisk(), SimEnvStore() }`.
  - `std.sim.Env` controls virtual time (`advance`), network faults & partitions (`set_net_faults`, `partition`, `heal`), and crash-consistency disk faults (`disk_crash`, `disk_faults`, `sim_fs_cut_sweep()`).

---

## 7. Model Checking, Liveness & Linearizability (`pkg/verify`)

Add with `blood pkg add verify` (pure Blood, `caps: []`). Unifies finite-state BFS, temporal liveness, conformance/refinement, linearizability, PBT, and simulation under one `Proof<A>` verdict (`Proved`, `Bounded`, `Sampled`, `Violated`, `Unknown`) and `bt1_` tokens.

- **Define a `Model<S, A>`:** implement `init`, `actions(m, s, mut out)`, `step(m, s, a) -> Option<S>`, `check(m, s, mut out)` (optional `Symmetric<S>.canonical` for symmetry folding via `sp.fold()`, and `Named<A>` for stable witnesses).
- **Bind & run:** `let sp = verify.spec<MyModel, State, Act>(MyModel {})`
  - **Exhaustive BFS safety:** `sp.explore(opts)` (`try_explore` for pure `Proof<A>`).
  - **Temporal liveness (Tarjan SCCs, weak/strong fairness):** `sp.liveness(temp, opts)` — `Eventually`, `AlwaysEventually`, `EventuallyAlways`, `LeadsTo` (exact space required for `Proved`).
  - **Conformance & refinement against real `Sut<S, A>`:** `sp.conform(...)`, `sp.refine(...)` / `refine_out(...)` (replays every reachable edge + illegal actions).
  - **Linearizability (Wing–Gong + Lowe memo):** `sp.linearizable(calls, LinearOptions { .. })` over `Call.completed` / `Call.indeterminate`.
  - **PBT, differential & simulation:** `verify.property`, `verify.compare`, `verify.simulate`, `ReachTracker` (`always`, `sometimes`, `reachable`, `maximize`, `minimize`), `SwarmMask`.
  - **Mutation gate:** `verify.breaks(mutant, proof, opts)` / `assert_all_break` (ensures every injected mutant produces `Violated`).
  - **Statecharts:** `@derive(verify.Statechart)` + `sp.render_statechart()` -> Mermaid `stateDiagram-v2`.
