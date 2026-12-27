# Blood Effects, Services, Error Handling, Contracts, Attributes & Metaprogramming

## Table of Contents
1. [Services, Layers, Bundles & `provide`](#1-services-layers-bundles--provide)
2. [Failures, `?`, `??`, `try`/`catch` & `Result` vs `fails`](#2-failures---trycatch--result-vs-fails)
3. [`defer` & `errdefer`](#3-defer--errdefer)
4. [Contracts (`requires` / `ensures`)](#4-contracts-requires--ensures)
5. [Effect Polymorphism](#5-effect-polymorphism)
6. [Complete Compiler Attributes Reference](#6-complete-compiler-attributes-reference)
7. [Complete `@derive(...)` Macros Reference](#7-complete-derive-macros-reference)
8. [Comptime Execution & `@deriver` (`std.meta` + `quote`)](#8-comptime-execution--deriver-stdmeta--quote)

---

## 1. Services, Layers, Bundles & `provide`

Blood models side effects and dependencies as **compile-time resolved services** — zero dynamic vtables, trivial test substitution.

### Declaring Services, Layers & Bundles
```blood
pub service Greeter default Greeter.Plain {
    fn greet(name: str) -> str
}

pub shareable service Cache {        // thread-safe service callable from parallel tasks
    fn get(key: str) -> Option<str>
}

pub layer Greeter.Plain: Greeter {
    fn greet(name: str) -> str { "hi $name" }
}

// Forwarding wrapper layer (`..` delegates omitted ops to outer `Greeter`):
pub layer Greeter.Loud: Greeter needs { Greeter } {
    fn greet(name: str) -> str { "${Greeter.greet(name)}!" }
    ..
}

// Stateful layer with resource cleanup:
pub layer Db.Live(move path: str): Db needs { std.sys.Fs } fails { std.sys.IoError } {
    let fd: std.os.Fd = std.sys.Fs.open(path, .Read)?
    defer std.sys.Fs.close_quiet(move fd)
    fn query(id: u64) -> str { ... }
}

pub bundle Quiet = { std.sys.Clock.Fixed, Greeter.Plain }
```
- **Naming:** `Service.Impl` (both `UpperCamelCase`); `.Live` for real host, `.Memory` for in-memory, `.Fixed`/`.Test`/`.Capture`/`.Stub` for test layers.
- **Layer rules:**
  - Multi-service layers (`layer L: A, B`) cannot duplicate services, cannot have colliding op names, and cannot use `..`.
  - Forwarding `..` must appear once, last before `}`, targeting a single non-empty non-foreign Blood service listed in `needs`.
  - Stateful layer params accept read borrow (`view`) or `move` — **never `mut`** (`layer_captures_borrow`). Stateful `let name: T = expr` bindings require explicit types and drop LIFO.
  - Layer `defer`/`errdefer` must be a single direct non-generic call (no blocks/nested call args); `errdefer` cannot fail. `provide` auto-releases untaken linear `Shared`/`Mutex` fields (`Shared<Mutex<linear T>>`, `Channel`, `Sink` still need explicit `defer` helper).
  - Layer ops may narrow or omit a service op's `fails` row, never widen it; ops cannot declare their own `needs`.

### `provide { ... } { body }` Resolution
- Single-service layers are written bare (`provide { std.sys.Clock.Fixed }`); `S = L` disambiguates multi-service layers.
- Distinct-service dependencies inside one `provide { ... }` are **topologically sorted** automatically and torn down LIFO.
- Same-service wrappers chain left-to-right above the base regardless of base position: `provide { S.Live, S.Auth, S.Log }` puts `S.Log` closest to `body`.
- **Self-logging avoidance:** When wiring `otel.http.LogSink`, put `std.Log.Null` and `http.Client` in an **outer** `provide` and `LogSink` in an **inner** `provide` so the exporter never logs back into itself.
- **`std.sys.Host` (roots-only):** Lazily charges package capabilities for the demanded subset of 13 live layers: `Fs`, `Clock`, `Process`, `Net`, `Unix`, `Dns`, `Poll`, `Signals`, `Env`, `Stdio`, `Tty`, `Random`, `TlsRoots`.
  - **NOT in `Host`:** `std.tasks.Tasks` (`PoolTasks`/`Tasks.Deterministic`), `std.os.Libc`, `std.Unsafe`, `std.sys.Caps`, `std.sys.HostTelemetry`, `std.sys.Threads`, `std.Log` (defaults to `std.Log.Null`), `std.mem.Arena`.
- **Capability roots & auto-wiring:**
  - Roots (`main`, `test`, and needs-free local-`ffi` `@export`/`@c_fn`) may wire host layers. Helpers must declare `needs { ... }` for any host service they provide (`service_wiring`).
  - Top-level non-`priv`, non-generic, parameterless `main` auto-wires `default` layers (excluding `std.mem.Arena` and `std.Unsafe`) when the default layer is stateless, parameterless, infallible, and within package `caps`.

---

## 2. Failures, `?`, `??`, `try`/`catch` & `Result` vs `fails`

- **`fails { E1, E2 }`:** Error types must be structs or enums satisfying `std.Discard` (`invalid_error_type` for primitives, type params, or linear types). `test`/`prop` blocks infer `fails` automatically (writing `needs`/`fails` on `test` is a syntax error).
- **`fail`:** `fail TooBig { n }` or implicit `fail .NotFound` / `fail .Bad(42)` (infers unique matching variant in `fails`).
- **`?` propagation:**
  - On failing calls: propagates error into enclosing `fails` / `try` / `test`.
  - On `Result<T, E>`: returns `.Err(e)` early if enclosing fn returns `Result<_, E>`; otherwise raises `e` into `fails { E }` (`E` must be a valid error type, not `str`).
  - On `Option<T>`: only in a fn returning `Option<_>`, returns `.None` early.
- **`??` coalescing:** Turns any failure OR `.None` into the RHS fallback (right-associative).
- **`try` / `catch`:**
  - `try f()` or `try { ... }` (without `catch`) converts a single failure type into `Result<T, E>`.
  - `try { ... } catch { ... }` and postfix `expr catch { ... }` must exhaustively cover all failure types or end with `_ => ?` (re-propagate) or `_ => fallback`. `|` combines patterns with matching bindings.
  - Final catch-all binder `e => ...`: if 1 error type remains, `e` has that concrete type (`"$e"` works); if multiple remain, `e` can only be re-raised via `fail e`.
  - Avoid swallowing errors (`catch { _ => () }` triggers `empty_catch_swallow`/`silent_catch`).
- **When to use `Result<T, E>` vs `fails { E }`:** Use `fails { E }` for almost all fallible functions. Use `Result<T, E>` only for stored outcomes (e.g., `Task.join`), returning unconsumed `move` inputs on failure (e.g., `Channel.try_send` -> `SendError<T>`), or explicit generic callbacks.
- Uncaught failure in `main` prints `blood failure:` + trace to stderr and exits `1`.

---

## 3. `defer` & `errdefer`

- `defer action` runs LIFO on normal exit, `return`, `?`, `fail`, `break`, and `continue`. **Not run on traps.**
- `errdefer action` / `errdefer { ... }` runs only on failure exit (`?` / `fail`) and **cannot fail**.
- `defer close(move fd)?` propagates failure on normal exit; during failure unwinding, the original failure wins.
- Jumping out of a `defer` (including `Option`/`Result` `?`) is refused (`jump_out_of_defer`).
- **Pitfall:** Do not write `for x in vec` inside `defer` if the enclosing scope mutates `vec` (`aliased_loop_source`); use `for i in 0u64..vec.len()` or `while (try vec.pop()).ok() is .Some(x)`.

---

## 4. Contracts (`requires` / `ensures`)

- Allowed on free functions only (not `trait`/`impl`, `service`/`layer`, or `@intrinsic`).
- Syntax (no commas between clauses):
  ```blood
  pub fn clamp_idx(i: u64, len: u64) -> u64
      requires len > 0
      ensures { r => r < len }
  { if i < len { i } else { len - 1 } }
  ```
- Clauses must be pure, total `bool` expressions (no recursion, closures, failing/mutating calls, `mut`/`move`, or loops other than `for x in xs` and `for i in a..b` -> `totality_violation` / `contract_violation_static`).
- Runtime: failed `requires` traps `requires_violation` (blames caller); failed `ensures` (skipped on `fail`) traps `ensures_violation` (blames callee). Also feeds the bounds prover and LLVM optimizer.

---

## 5. Effect Polymorphism

- Higher-order functions forward closure failures using the type variable `fails E`:
  ```blood
  pub fn map_try<T, U>(xs: [T], f: T -> U fails E) -> Vec<U> fails E { ... }
  pub fn with_lock<T>(f: () -> T fails E) -> T fails { E, LockError } { ... }
  ```
- Closure parameter types cannot name concrete failure sets (only `fails E`). Traits are pure (no `needs`; may declare `fails`).

---

## 6. Complete Compiler Attributes Reference

Attributes use `@path` or `@path(arg, key: value)` — colons only (`key = value` is `old_syntax`; Rust `#[...]` is refused). Custom attribute text capped at 65,536 bytes.

| Attribute | Targets | Exact Syntax & Constraints |
|---|---|---|
| `@derive(...)` | `struct`, `enum`, `fn`, `service`, `impl ...;` | Trait path list. Once per item. `Copy` only on non-`linear` `struct`/`enum`. `Clone` refused. Detached: `@derive impl T for X;`. |
| `@deriver(...)` | `trait` | Positional `fn_path` OR `expand_derives: [T1, ...]` (max 64). Optional: `attrs: AttrStruct`, `attr_owner: OtherTrait`, `uses: [Def, ...]`, `outputs: ["default", "struct {T}.X", ...]`, `forward_derives: ["{T}.X"]`. |
| `@repr(...)` | `struct`, `enum` | Struct: `C`, `(C, nopad)`, `(C, union)`, `transparent` (1 non-`()` field, no `@align`). Enum: `u8..u64`/`i8..i64` (fieldless) or `(C, uN\|iN)` (tagged union; bare `@repr(C)` on enum refused). |
| `@align(N)` | `struct`, `enum`, struct field | Power of two `1 <= N <= 2^29`. Disallowed on `@repr(transparent)` and union fields. |
| `@overflow(mode)` | `fn` | `wrap` or `trap` (default `trap`). |
| `@budget(...)` | `fn`, `const` | `max_steps: N`, `max_heap_allocs: N`, `max_buffer_copies: N`, `runtime: true\|false` (`runtime` requires `max_heap_allocs`, forbidden on `const`). Const caps: 500M steps, 10M allocs. |
| `@inline` / `@inline(always)` / `@inline(never)` | `fn` | Inlining + trailing-block splicing control. Mutually exclusive with `@cold`. |
| `@cold` | `fn` | LLVM `cold noinline`. Mutually exclusive with `@inline*`. |
| `@export("sym")` | top-level `fn`, `const` | Exports C symbol (or macro in `--emit-header` for `const`). |
| `@c_fn("sym" [, signal_safe: true])` | top-level `fn` | C callback thunk (`std.ffi.CFn<F>`). `signal_safe` omits trap firewall/TLS/arena (forbids `provide`, tasks, `@budget`). |
| `@target(os: "...")` | `extern service`/op, `@export`/`@c_fn`, `test`, `prop` | `"linux"`, `"macos"`, `"windows"`, `"wasm"`. |
| `@interpolator` | top-level `fn` | Marks `begin(holes: u64, static_bytes: u64)` for `tag"..."` strings. |
| `@ptr` | `extern service` param | Passes slice as raw C pointer (`Option<[T]>` -> `NULL` on `.None`). |
| `@objc("sel:")`, `@objc_super("sel:")`, `@objc_class("Cls")`, `@objc_block("once"\|"repeatable")`, `@c_symbol("sym")`, `@indirect` | `extern service` op | FFI dispatch modes (replaces `= "sym"`). |
| `@caller` | final `fn` param | Must be read `std.Site`; compiler-filled call site. |
| `@todo("b1234")` | `fn` | Task marker matching `b[0-9]{1,10}`. |
| `@skip("reason")` | `test`, `prop` | Skip test with non-empty reason. |
| `@timeout(secs: N)` / `@timeout(ms: N)` | `test`, `prop` | Positive `u64` timeout. |
| `@tag("a", "b")` | `test`, `prop` | Repeatable lowercase `[a-z0-9_-]{1,128}` tags (max 256 distinct). |
| `@trials(N)` / `@seed(S)` | `prop` | `1 <= N <= 1_000_000` (default 100); `u64` seed. |
| `@prelude`, `@lang(...)`, `@intrinsic(...)`, `@interior_mut`, `@target_feature(x86: "...")` | `std`/compiler only | Restricted to trusted `std`/compiler packages. |

---

## 7. Complete `@derive(...)` Macros Reference

### Built-in & `std` Derives
- **`Copy`:** Built-in structural marker (non-`linear` `struct`/`enum` with copyable fields).
- **`Eq`, `Ord`, `Hash`, `Show`:** Standard structural impls (`Eq`/`Ord` compare enum tags first).
- **`Default`:** Struct defaults or enum variant marked `@std.Default(default)`.
- **`std.Json` & `std.JsonSchema`:** Field/type attr `@std.Json(...)`: `omit_empty`, `rename`, `alias`, `rename_all`, `rename_all_fields`, `default`, `flatten`, `raw`, `transparent`, `tag`, `deny_unknown_fields`.
- **`std.Name`, `std.FromName`, `std.Variants`, `std.EnumTag`, `std.arena.Ordinal`, `std.Enum`:** Enum reflection; `@std.Name(text: "...")` overrides variant name. `std.Enum` expands `[std.Name, std.FromName, std.Variants, std.arena.Ordinal]`.
- **`std.BitFlags`:** `1u64 << ordinal` flags for fieldless enums.
- **`std.SoA`:** Generates Structure-of-Arrays container `{T}.SoA`, `.View`, `.Ref`, `.Iter`, `new`/`with_capacity`/`push`/`pop`/`swap_remove`/`get_view`/`iter`.
- **`std.Draw`:** Generates `std.Tape` property-test generator.
- **`bind.Pack`:** Canonical positional binary serialization (`pack(x, mut out: buf<u8>)` / `unpack(bytes: [u8], mut r: bind.Reader)`).
- **`cli.Value`:** `@cli.Value(name, alias, case_insensitive, hidden)` + `{T}.parse`.
- **`cli.Command`:** `@cli.Command(...)`: header (`name`, `about`, `version`, `after_help`), role (`positional`, `root`, `flag`, `count`, `last_wins`, `exclusive`, `arity`, `default_missing`, `delimiter`), spellings (`short`, `long`, `alias`, `negatable`, `negate`, `negate_help`, `expand`), relations (`allow_hyphen_values`, `trailing_var_arg`, `prescan`, `early_exit`, `env`, `require`, `conflicts`), docs (`section`, `help`, `default`, `value_name`, `hidden`, `short_help`, `complete`).

### First-Party `pkg/` Derives
- **`abi.C`, `abi.Metal`, `abi.Wgsl`, `abi.Hlsl`, `abi.Swift`:** Layout & declaration codegen (`abi.C` also works on `extern service` and `@export` fns).
- **`config.Config`:** `@config.Config(key: "server.port", env: "PORT")`.
- **`http.Api`, `http.Route`, `http.ParamValue`, `http.Query`:** Generates `{Svc}.Http.App`, `{Svc}.Http.Client`, `{Svc}.Http.Routes`, `{Svc}.Http.contract().openapi()`.
- **`sql.Row`, `sql.Table`, `sql.Patch`, `sql.Params`:** `@sql.Row(column: "...")`; `@sql.Table(name, pk, column, unique, sql_type, default_expr)` generates `create_table_sql`, `Cols`, `c()`, `find`/`insert`/`update`/`delete`.
- **`ui.Choice`:** Generates `count`, `index`, `from_index`, `label` for UI pickers.
- **`verify.Statechart`:** `@verify.Statechart(label, initial, terminal, phase, to, via)` for Mermaid state diagrams.

---

## 8. Comptime Execution & `@deriver` (`std.meta` + `quote`)

Blood runs compile-time code on the deterministic BIR VM (never reads host clock):

1. **`const` initializers:** Evaluated at compile time and baked into `.rodata` (arrays up to `1_048_576` items). Eligible read-only slices/indexes of baked `const` arrays emit zero-copy `.rodata` GEPs.
   - Default limits: **50M steps, 1M allocs, 64 MiB**. Override via `@budget(...)` up to **500M steps, 10M allocs**.
2. **Custom `@deriver` metaprogramming:**
   ```blood
   @deriver(derive_my_trait, attrs: MyAttrs, uses: [std.text.join], outputs: ["default"])
   pub trait MyTrait { fn tag(x: Self) -> str }

   pub fn derive_my_trait(schema: std.meta.Schema) -> std.meta.DerivePlan fails { std.meta.Refused } {
       // Inspect schema.shape (Struct/Enum/Trait/Fn/Service/Refined), fields, variants, attrs, layout.
       // Construct hygienic AST via `std.meta.Builder` and `quote { ... }` (`$x`, `..$xs`, `$t.$v`, `$(expr)`).
       // Return DerivePlan.Emit / Define / Items / Refuse { field, reason }.
   }
   ```
   - Generated definitions pass the exact same type and ownership checks as hand-written code.
   - **Sealed capabilities:** `Def` handles only reference `Schema.defs`, items listed in `@deriver(..., uses: [...])`, and sibling `emitted_def(i)`.
3. **Comptime nondeterminism rejections:** Any `const` or `@deriver` transitively calling `BufPushWithinCap`, `CpuHas`, `VolatileLoad`, or `VolatileStore` is statically rejected.
