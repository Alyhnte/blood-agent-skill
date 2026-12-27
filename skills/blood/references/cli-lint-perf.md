# Blood CLI, Linting, Rewriting, Performance, SIMD, Env Vars & Runtime Defaults

## Table of Contents
1. [Complete CLI Reference (All 19 Verbs & 13 Global Flags)](#1-complete-cli-reference-all-19-verbs--13-global-flags)
2. [Cache, Daemon, LSP & `blood rewrite`](#2-cache-daemon-lsp--blood-rewrite)
3. [`blood lint`, `blood-lint.json` & All 70 Rules](#3-blood-lint-blood-lintjson--all-70-rules)
4. [Performance, Profiling, Benchmarking, Budgets & SIMD](#4-performance-profiling-benchmarking-budgets--simd)
5. [VM vs Native Differences & Runtime Defaults](#5-vm-vs-native-differences--runtime-defaults)
6. [Complete `BLOOD_*` Environment Variables](#6-complete-blood_-environment-variables)

---

## 1. Complete CLI Reference (All 19 Verbs & 13 Global Flags)

- **Direct script / shebang:** `blood script.blood [args...]` (or `#!/usr/bin/env blood`) dispatches to `blood run --dev script.blood -- [args...]`.
- **Global flags (13, accepted before or after verb):**
  `--db DIR` (mutually exclusive with `--slot`), `--slot NAME`, `--store-branch NAME`, `--json`, `--format=tty|compact|json`, `--color never|always|auto`, `--no-color`, `--frozen`, `--read-only-store`, `--self-profile`, `--self-profile-json`, `--self-profile-trace FILE`, `--all-errors`.
- **Exit codes:** `0` = ok/clean (including advice-only `lint` and `update --check` up to date); `1` = check/test/lint-warning/`--dead` findings OR `update --check` update available; `2` = CLI usage error, missing project/store, invalid `blood-lint.json`, unsupported OS (`rewrite` on Windows), zero matched tests.

### All 19 Verbs
| Verb | Purpose & Key Flags |
|---|---|
| `new` | `blood new [PATH] [--name PKG] [--lib \| --workspace]` |
| `load` | `blood load [--stage-only] DIR` (binds checkout to cache store) |
| `check` | `blood check [PATH\|SYM...] [--offline]` |
| `lint` | `blood lint [--fix [--dry-run]] [--dead [--entry NAME]...] [NAME\|FILE...]` |
| `test` | `blood test [TARGET...] [-k TEXT] [--exact] [--tag T] [--skip-tag T] [-x] [--all-reaching] [--list] [--last] [--failed] [--dev\|--release] [--guard[=underflow]] [--asan\|--tsan\|--ubsan] [--seed N\|--seeds N\|S:C\|--fuzz N\|Ns\|--replay TOK] [--trials N] [--shrink-probes N] [--engine vm\|native] [--trace T] [--timeout SEC] [--show-output] [--update] [--slowest N]` |
| `bench` | `blood bench [-k SUBSTR] [--samples N] [--warmup-ms MS] [--min-ms MS] [--hw] [--compare REF] [--save PATH\|NAME] [--sums TSV] [--twin NAME] [TARGET...]` |
| `show` | `blood show [--sig [--docs] \| --docs \| --callers [--kind calls\|types\|traits\|impls\|all] \| --expanded] [--all] SYM...` |
| `map` | `blood map [PATH\|GLOB...] [--in DIR] [--file PATH] [--sig] [--docs] [--deps] [--hotspots] [--smells] [--outline] [--kind fn\|type\|trait\|impl\|test] [--names] [--all] [--limit N]` |
| `build` | `blood build [ENTRY] [-o OUT] [--dev\|--release] [--emit exe\|dylib\|cdylib\|staticlib\|ir \| --export-rt] [--opt 0\|1\|2\|3\|s\|z] [--lto off\|thin\|full] [--pgo off\|generate[=DIR]\|use=PATH] [--asan\|--tsan\|--ubsan] [--symbols] [--emit-header PATH] [--rt-prefix NAME] [--state-type TYPE] [--target TRIPLE] [--std-store=DIR]` |
| `run` | `blood run [--dev\|--release] [--symbols] [--target TRIPLE] [ENTRY \| FILE.blood] [-- ARGS...]` |
| `profile` | `blood profile [ENTRY] [--lines] [--callers SUBSTR] [--fn SUBSTR --asm] [--alloc] [--heap-live] [--static] [--prove] [--profdata PATH] [--save TAG] [--compare TAG] [--against CMD --runs N] [--no-checksum] [-- ARGS...]` |
| `pkg` | `blood pkg add\|remove\|update\|lock\|fetch\|why\|info\|search` |
| `cache` | `blood cache prune [--max-gb N] [--dry-run]` (`--max-gb 0` clears all eligible cache) |
| `toolchain` | `blood toolchain install <ver> \| list \| default <ver> \| use <ver>` (`X.Y.Z`, no `v`) |
| `update` | `blood update [--check] [--offline]` (POSIX installs; Windows prints `install.ps1`) |
| `daemon` | `blood daemon start\|stop\|status\|serve [--stdio]` (POSIX only; opt-in `BLOOD_DAEMON=1`) |
| `lsp` | `blood lsp [--stdio]` (read-only LSP 3.17: diagnostics, hover, goto-def, symbols, folding) |
| `guide` | `blood guide [topic\|list]` (16 built-in offline topics) |
| `rewrite` | `blood rewrite (--to VER [--from VER] \| --pass NAME \| RULES.blood) [--apply] [--allow-dirty] [--in DIR] \| --list` (POSIX only) |

---

## 2. Cache, Daemon, LSP & `blood rewrite`

- **Cache location:** `~/.cache/blood` (`$XDG_CACHE_HOME/blood`; Windows `%LOCALAPPDATA%\blood\cache`; override `BLOOD_CACHE_DIR`). Auto-prunes to 85% once >10 GiB (`BLOOD_CACHE_MAX_GB`).
- **`blood rewrite` built-in passes (`--list`, POSIX only):**
  1. `namespace-semicolon` — strips trailing `;` on `namespace` lines
  2. `explicit-visibility` — adds `pub` to bare items/fields
  3. `bare-match-variant` — drops empty `{}`/`{ .. }` on leading-dot variants
  4. `leading-dot` — shortens `E.V` to `.V` where type-check stays clean
  5. `callable-type` — rewrites pipe closure types to `A -> R`
  6. `attribute-syntax` — rewrites `key = val` to `key: val` and drops empty `@attr()`
- Custom `Migration` files support `.Rename`, `.Replace`, `.Note`, `.Pass` (previews diffs by default; `--apply` requires clean Git tree unless `--allow-dirty`).

---

## 3. `blood lint`, `blood-lint.json` & All 70 Rules

### `blood-lint.json` (at manifest root)
```json
{
  "allow": ["bool_param_flag"],
  "affine": ["std.io.Reader"],
  "lexicon": true,
  "cache_keys": false
}
```
- **`--fix [--dry-run]`** autofixes **4 rules** (after in-memory re-check): `redundant_self_copy`, `needless_clone` (Warning only), `dead_provide_arena`, `needless_get_cloned`.
- **`--dead [--entry NAME]...`**: reports unreachable definitions (exit 1 on findings).

### Complete Active Lint Rules (64 active + 6 retired = 70 `RuleId`s)
- **Correctness / Warning (17 active):** `unused_local`, `empty_catch_swallow`, `todo_left_in_prod`, `unused_closure_param`, `silent_catch`, `assertless_test`, `conditional_assert`, `sleep_in_test`, `unwired_export`, `duplicate_match_arm`, `unsafe_text_push_byte`, `wildcard_enum_match`, `unchecked_hash_mul`, `blocking_sleep_in_task`, `irrefutable_let_assert`, `bare_interp_access`, `diverging_binary_operand`. *(Retired: `is_and_fallthrough`)*
- **Correctness / Advice (10 active):** `unused_pure_result`, `silent_try_discard`, plus 8 `cache_key_*` opt-in rules (`sort_in_hash`, `domain_literal`, `duplicate_domain`, `raw_blake3`, `push_str_in_hash`, `zero_hash_in_hash`, `truncated_digest`, `silent_some_pack`).
- **Perf / Warning (3 active):** `redundant_self_copy` *(fixable)*, `clone_in_loop`, `needless_clone` *(fixable)*.
- **Perf / Advice (12 active):** `checked_arith_in_wrap_helper`, `loop_transient_buffer`, `discarded_allocating_call`, `large_copy_struct` (`> 64B`), `redundant_overflow_wrap`, `remove_front_in_loop`, `clone_then_clear`, `needless_get_cloned` *(fixable)*, `eager_front_compact`, `reverse_pop_drain`, `while_push_grow`, `map_double_probe`. *(Retired: `silent_vec_append`)*
- **Style / Warning (4 active):** `feature_other`, `ambient_libc`, `lex_stutter_error`, `derive_output_concat`.
- **Style / Advice (19 active):** `bool_param_flag`, `shadowed_param`, `unmarked_copy`, `dead_provide_arena` *(fixable)*, `unused_needs`, `swappable_str_params`, `redundant_is_before_match`, `banned_knob_name`, `error_other_variant`, `multi_letter_generic`, `endian_suffix_missing`, `retired_std_alias`, `lex_stutter_type`, `lex_banned_suffix`, `lex_of_prefix`, `lex_make_constructor`, `manual_for_else`, `unused_fails`. *(Retired: `indexed_for_mut`, `ui_paired_open_end`, `ui_hoisted_style`, `ui_empty_button_box`)*

---

## 4. Performance, Profiling, Benchmarking, Budgets & SIMD

- **Benchmarks (`blood bench`):** Define `pub fn bench_name(mut b: std.perf.Bencher) -> u64` with **no** `needs`, `fails`, `requires`, or generics. Loop `while b.step() { ... }` and keep results live with `x.black_box()`.
- **Profiling (`blood profile`):** `--lines`, `--fn SUBSTR --asm`, `--alloc`, `--heap-live`, `--save TAG` / `--compare TAG` (exits `2` on regression), `--against CMD --runs N` (`N >= 6` even, interleaved paired ABBA runs).
- **In-code counters (`std.perf`):** `now_ns()`, `heap_allocs()`, `heap_bytes()`, `buffer_copies()` (cumulative per-thread — always take deltas!), `steps()` (VM only; `0` in native), `rss_bytes()`, `peak_rss_bytes()`, linear `HwCounters` / `PerfSampler`.
- **Build optimization flags:** `--opt 3`, `--lto thin` (Linux requires `ld.lld`), `--pgo generate` -> `--pgo use=merged.profdata`. Release builds keep checked arithmetic.
- **`@budget(max_steps, max_heap_allocs, max_buffer_copies)`:** Put on a private test wrapper around a hot function rather than directly on a hot leaf (cross-unit calls force TLS deadline save/restore frames and block auto-inlining). Arena memory is uncounted.
- **`@overflow(wrap)` / `@inline` / `@cold`:** Use `@overflow(wrap)` for wrapping integer kernels (e.g. hashes/checksums). Never combine `@inline*` and `@cold`.
- **SIMD (`std.simd`):** 28 vector namespaces: `boolx{2,4,8,16,32,64}`, `i8x{16,32,64}`, `u8x{16,32,64}`, `i16x{8,16}`, `u16x16`, `i32x{4,8,16}`, `u32x{4,8}`, `f16x{2,4,8}`, `f32x{2,4,8}`, `f64x{2,4}`. On `x86-64-v3`, prefer two `u8x32` + `boolx32.bitmask()` over `u8x64`. Runtime AVX-512 dispatch via `std.cpu.has_avx512_{v4,vnni,vbmi2,bitalg}()`.

---

## 5. VM vs Native Differences & Runtime Defaults

### VM (`--engine vm`) vs Native (`--engine native` / `blood build`)
| Aspect | BIR VM | Native Binary |
|---|---|---|
| `Tasks.Deterministic` | Cooperative fibers + virtual time (`SimClock`) | `fork` runs inline (`SimClock` stays `0`) |
| `PoolTasks` / real Host services | Refused by `--engine vm` | OS thread pool + live OS syscalls |
| `std.Tape` test params & `--fuzz` | Supported (shrinking + `bt1_` tokens) | Not as test param (`pkg/verify` runs natively) |
| `std.perf.steps()` | Counts VM steps | Always `0` |
| `@budget(max_steps)` | Counts `std` runtime/sync/task internals | Skips `std` runtime/sync/task internals |
| Heavy inner math loops (e.g. `exp`/`ln` in tests) | Can hit VM `StepBudgetExceeded (trap 7)` | Runs at native speed; precompute tables so VM tests also pass |
| `assert` failure (`RecordAsserts`) | Traps `AssertionFailed` | Writes stderr diagnostic and calls `_exit(1)` |

### Runtime Defaults (`docs/blood-defaults.md`)
- **Maps:** `Map`/`Set`/`OrderedMap` use unseeded hash -> use `std.SecureMap<K, V>` for untrusted keys (`BTreeMap` in `caps: []`).
- **Allocator:** Thread-local free lists (`<= 4 KiB`, ~202 KiB cap) + 16 KiB slabs for 32/64B; larger allocations go to system allocator. Debug switches (active in `--release` too): `BLOOD_RT_SCRUB=1` (`0xDD` poison), `BLOOD_RT_NOCACHE=1` (direct system allocator), `BLOOD_RT_GUARD=1` (guard pages).
- **CPU:** `x86-64-v3` (AVX2), `apple-m1`, Linux arm64 `armv8.2-a+dotprod+lse`, Wasm `simd128` -> override with `BLOOD_CPU=generic`.
- **macOS:** `15.0+` floor -> `MACOSX_DEPLOYMENT_TARGET=14.4`.

---

## 6. Complete `BLOOD_*` Environment Variables

- **Toolchain & offline:** `BLOOD_TOOLCHAIN` (`X.Y.Z` or `local`), `BLOOD_TOOLCHAIN_AUTO` (`0`|`1`), `BLOOD_TOOLCHAIN_REPO`, `BLOOD_RELEASE_URL`, `BLOOD_OFFLINE=1`.
- **Store & cache:** `BLOOD_CACHE_DIR`, `BLOOD_CACHE_MAX_GB`, `BLOOD_STD_STORE` (path or `0`), `BLOOD_PKG_CACHE`, `BLOOD_OBJ_CACHE`, `BLOOD_DB`, `BLOOD_QUERY_CACHE_MB`.
- **Compiler & linker:** `BLOOD_CC`, `BLOOD_DEV_CC`, `BLOOD_RELEASE_CC`, `BLOOD_LD`, `BLOOD_WASM_LD`, `BLOOD_USE_MOLD`, `BLOOD_CPU`, `BLOOD_MUSL_SYSROOT`, `BLOOD_LTO`, `BLOOD_NO_LTO`, `BLOOD_PGO_GENERATE`, `BLOOD_PGO_USE`, `BLOOD_KEEP_SYMS`, `BLOOD_BACKTRACE`.
- **Parallelism & daemon:** `BLOOD_JOBS`, `BLOOD_THREADS`, `BLOOD_DAEMON=1`, `BLOOD_DAEMON_IDLE_MS`, `BLOOD_DAEMON_MAX_MB`.
- **Testing & runtime debug:** `BLOOD_TEST_TIMEOUT_MS`, `BLOOD_TEST_VM=1`, `BLOOD_TEST_ALL_REACHING=1`, `BLOOD_NO_VERDICT_CACHE=1`, `BLOOD_RT_SCRUB=1`, `BLOOD_RT_NOCACHE=1`, `BLOOD_RT_GUARD=1`, `BLOOD_RT_GUARD_UNDERFLOW=1`.
- **Apple SDK overrides:** `BLOOD_{IOS,IOS_SIMULATOR,MACCATALYST,TVOS,TVOS_SIMULATOR,XROS,XROS_SIMULATOR,WATCHOS,WATCHOS_SIMULATOR}_SDK`.
