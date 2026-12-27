# Blood Diagnostics (All 91 Codes), Runtime Traps (All 21), Style/Naming Lexicon & Gaps

## Table of Contents
1. [Diagnostic Triage & JSON Envelopes](#1-diagnostic-triage--json-envelopes)
2. [All 91 Compiler Diagnostic Codes](#2-all-91-compiler-diagnostic-codes)
3. [All 21 Runtime & VM Traps](#3-all-21-runtime--vm-traps)
4. [Subtle Pitfalls & Real-World Gotchas](#4-subtle-pitfalls--real-world-gotchas)
5. [House Style & Naming Lexicon](#5-house-style--naming-lexicon)
6. [What Blood Intentionally Omits / Does Not Have Yet](#6-what-blood-intentionally-omits--does-not-have-yet)

---

## 1. Diagnostic Triage & JSON Envelopes

- **Fix the first error, ignore `callee_facts` echoes:** `[lower] unsupported construct: callee_facts` means a callee failed earlier — always fix the root diagnostic first.
- Syntax errors stop at the **first refusal** per file. Checker errors can emit multiple diagnostics with hints and labels.
- **JSON shapes:**
  - `blood --json check` / `load .`: `{"ok": bool, "diagnostics": Vec<str>}`
  - Workspace/manifest refusal (exit 1): `{"route": "query-v2", "ok": false, "error": "workspace_refused", "message": "..."}`
  - Pre-store / CLI error (exit 2): `{"ok": false, "error": "<code>", "message": "..."[, "verb": "...", "flag": "..."]}` (`no_project`, `no_store`, `cache_inside_checkout`, `missing_command`, `unknown_command`, `retired_command`, `unknown_flag`, `missing_value`, `missing_operand`, `extra_operand`, `bad_operand`).
  - `blood --json lint`: `{ schema_version: 1, count, errors, warnings, advice, findings }`.

---

## 2. All 91 Compiler Diagnostic Codes

1. **Syntax, Lex & Names (7):**
   - `syntax_error` (no `/* */`, raw escape `r#region`/`r#recur`/`r#test`, parenthesize brace closures in `if`/`while`/`for`/`match` headers)
   - `unclosed_delimiter`, `unterminated_string`
   - `old_syntax` (`let mut`, `as`, `@budget(k = v)`, `needs` on `trait`/`impl`, `copy struct`, `recur`)
   - `unbound_name` (check spelling; use `.Some(x)`/`.None` for values)
   - `duplicate_definition`
   - `reserved_copy` (cannot define user method named `copy`/`clone`/`to_owned`)
2. **Types, Literals, Calls & Layout (15):**
   - `type_mismatch`, `invalid_operator`, `unknown_field`, `missing_struct_field`, `extra_struct_field`, `invalid_index_type`
   - `untyped_literal` (add type annotation `let x: u64 = 5` or suffix `5u64`), `literal_out_of_range`
   - `argument_arity_mismatch`, `type_argument`, `dot_call` (`.copy()` retired -> `.clone()`)
   - `invalid_const_expression`, `invalid_repr`, `invalid_copy` (e.g. `@derive(Copy)` with `str`/`Vec`/`linear`), `extern_signature`
3. **Traits & Derives (5):**
   - `trait_impl`, `derive_attr` (`@derive(Clone)` refused), `orphan_impl`, `overlapping_impl`, `blanket_impl`
4. **Visibility & Sealing (3):**
   - `privacy_violation`, `sealed_field_read`, `sealed_field_write` (also covers external construction/destructuring of `linear` types)
5. **Ownership, Borrowing, Regions & Concurrency (24):**
   - `invalid_place`, `cannot_mutate_immutable_borrow`, `moved_read_param`, `use_after_move`, `move_from_index` (use `std.Vec.take`/`replace` or `std.mem.replace`)
   - `invalid_inout_argument`, `aliased_call_arguments`, `call_aliases`, `aliased_loop_source`, `convention_mismatch`
   - `live_view`, `view_escapes`, `mut_place_empty`, `copy_of_handle`, `not_copyable`, `ownership_uncertified`
   - `linear_copy`, `linear_not_consumed`, `loop_move_capture`, `second_class_closure`
   - `region_escape_return`, `region_escape_assign`, `region_escape_loop_control`, `worker_violation`
6. **Control Flow, Patterns, Contracts & Defer (13):**
   - `totality_violation`, `contract_violation_static`
   - `loop_arity_mismatch`, `loop_break_type_mismatch`, `for_break_value_without_else`, `loop_fallthrough`, `infinite_loop_without_type`
   - `non_exhaustive_match`, `unreachable_match_arm`, `refutable_let`, `let_else_falls_through`, `invalid_pattern_guard`
   - `jump_out_of_defer`, `block_expand`
7. **Effects, Services & Failures (11):**
   - `service_wiring`, `layer_service_mismatch`, `layer_captures_borrow`
   - `missing_provider`, `ambiguous_provider`, `provider_cycle`, `effect_kind_mismatch`
   - `invalid_error_type`, `unhandled_failure`, `undeclared_failure`, `unreachable_catch_arm`
8. **Store, Meta & Misc (13):**
   - `store_error`, `internal_error`, `unsupported_def_kind`, `unsupported_type`, `unsupported_pattern`, `invalid_intrinsic_signature`, `not_built_yet`, `missing_runtime`, `emit`, `manifest_refused`, `test_engine_unavailable`, `typed_hole`, `dbg_in_external`

---

## 3. All 21 Runtime & VM Traps

Built binaries exit **`101`** on traps (and **`1`** on uncaught `fail`); `blood test` reports `blood trap: <code>` and exits `1`.

| # | Trap Name | Cause / Fix |
|---|---|---|
| 0 | `integer_overflow` | Checked `+ - *`, unary `-`, signed `MIN / -1`, `MIN % -1` (even in `--release`). Use `@overflow(wrap)` or `checked_*`/`wrapping_*` |
| 1 | `division_by_zero` | `/ 0` or `% 0` (traps even under `@overflow(wrap)`) |
| 2 | `shift_out_of_bounds` | `<<` / `>>` with `rhs >= bit_width` |
| 3 | `bounds_check` | `v[i]` / `s[i]` / `put_u*` OOB. Use `v.get_view(i)` or `v.get(i)?` |
| 4 | `requires_violation` | Caller violated a `fn`'s `requires` precondition (or refined type constructor `T(x)`) |
| 5 | `ensures_violation` | Callee violated its `ensures` postcondition |
| 6 | `arena_out_of_memory` | Exceeded task scratch arena inside `provide { std.mem.Arena }` |
| 7 | `step_budget_exceeded` | Hit `@budget(max_steps)` or VM test step limit (e.g., expensive `exp`/`ln` inside tight VM loops) |
| 8 | `assertion_failed` | `assert` was false (or `NULL` passed to non-optional FFI handle) |
| 9 | `utf8_boundary` | `s[a..b]` split a multi-byte UTF-8 scalar, or invalid UTF-8 from C |
| 10 | `heap_budget_exceeded` | Hit `@budget(max_heap_allocs)` |
| 11 | `callback_off_thread` | Non-thread-safe callback invoked off its owning thread |
| 12 | `host_memory_limit` | Exceeded VM host memory ceiling (64 MiB comptime) |
| 13 | `host_depth_limit` | Exceeded VM call/recursion stack depth |
| 14 | `buffer_copy_budget_exceeded` | Hit `@budget(max_buffer_copies)` |
| 15 | `host_step_limit` | Exceeded VM host step ceiling |
| 16–19 | `empty_read`, `use_after_free`, `double_free`, `change_under_view` | Ownership runtime trap slots (`empty_read`/`change_under_view` reserved) |
| 20 | `deadlock` | All VM fibers parked/joining with none sleeping (`blood.eval.fiber_deadlock`) |

---

## 4. Subtle Pitfalls & Real-World Gotchas

- **`str.clear()` taints `Pure` tests to `HostEffectful`:** `std.text.clear` calls a runtime helper that disables verdict caching. Prefer `let s: str = ""` (zero-alloc SSO `<= 23B`) or `std.bytes.Bytes.clear()`.
- **Private associated methods are file-scoped:** `priv fn Type.helper(...)` cannot be called from sibling `*_tests.blood` files in the same namespace. Use a free `priv fn helper(...)` instead.
- **`for x in vec` inside `defer`:** Triggers `aliased_loop_source` if the enclosing scope mutates `vec`. Use `for i in 0u64..vec.len()` or `while (try vec.pop()).ok() is .Some(x)`.
- **No guaranteed tail-call elimination:** Use stateful `loop (s = init) { ... continue(next) }` for unbounded loops.
- **`match` copies enum payloads:** For secret material needing `volatile_zero`, use a flat non-`Copy` struct or `std.crypto.Secret<T>`, never a `match`-copied enum payload.
- **`std.sys.Stat.len` vs `.len()`:** `st.len` is a struct field (`u64`), whereas `str`, `Vec`, `Map`, `Bytes`, and slices use `.len()`.
- **`std.sys.Net.send` on non-blocking sockets:** Hides partial byte counts on `WouldBlock`; always use `Net.send_from(fd, tx, from) -> u64`.
- **`--read-only-store needs an accepted head`:** Run `blood check` once before `--read-only-store`.

---

## 5. House Style & Naming Lexicon

Enable `{"lexicon": true}` in `blood-lint.json` to lint public API names automatically:
- **No stutter:** `csv.parse_row` (not `csv.parse_csv_row`); `service Fs` (not `service FsService`); `sql.Error` (not `sql.SqlError` or `*Err`).
- **Ownership verbs:** `as_*` borrows (zero copy), `to_*` borrows & allocates owned, `into_*` consumes receiver, `from_*` constructs/validates (never `try_from_*` — just declare `fails`). `_into` writes into a caller-supplied destination buffer.
- **Mutation & removal:** In-place mutation gets the short name (`xs.sort()`); `remove(i)` preserves order while `swap_remove(i)` explicitly signals giving up order; `take()` empties a slot; `pop()` shortens; builders end with `finish()`.
- **Lookup & predicates:** `get_view` borrows (`Option<view T>`), `get_cloned` clones (`Option<T>`), `get` clones & fails `NotFound`; reserve `try_*` for non-blocking/non-growing ops (`try_send`, `try_with`, `Vec.try_push`). Predicates: `is_*`, `has_*`, `contains`.
- **Companions & options:** `Owner.Companion` (`Record.Kind`, `Client.Request`); spell out `Options` (per-call defaults), `Config` (long-lived settings), `Context` (request data — never hidden services); never abbreviate to `Opts`/`Cfg`/`Ctx`.
- **Fluent config:** `with_*` borrows a `Copy` receiver and `move`s an owning receiver; for single-field tweaks use `Config { field: v, ..base }`.
- **Build DSLs:** Put builder first (or receiver), options next, trailing closure callback last.
- **Make invalid states unrepresentable:** Prefer `@derive(Copy) pub enum Door { Open, Closed, Locked }` over two booleans.

---

## 6. What Blood Intentionally Omits / Does Not Have Yet

- No imports or `::` paths (use dot paths or the 24 `@prelude` names).
- No `dyn Trait`, no associated types, no generic trait methods (use an `enum`, `<T: Trait>`, or a `service` + `layer`).
- No `as` casts (use `.to_u64()`, `.to_i32()`, `.to_f64()`).
- No arithmetic or bitwise operator overloading (only `Eq` `==`/`!=` and `Ord` `< <= > >=`).
- No `/* */` block comments, no `let mut`, no `String`/`Substring`, no `usize`/`isize`, no `b'x'`.
- No slice patterns (`[a, ..rest]`), no range patterns (`0..10`), no positional rest patterns (`Pt(a, ..)` -> `Pt(a, _)`).
- No `Vec.first()`, `Vec.last()`, `Vec.iter()`, or `Map.iter()` (use `get_view(0)`, `for x in v`, `m.for_each`, `m.keys_view()`).
- No stored capturing closures yet (Rule 15); stored `fn(A) -> B` must be capture-free, needs-free, fails-free, and requires-free.
