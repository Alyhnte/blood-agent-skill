---
name: blood
description: >-
  Complete mastery guide for writing, testing, profiling, debugging, and shipping
  Blood programming language code (anomalyco/blood, v0.0.25+). Use whenever a task
  touches `.blood` files, `package.blood`, `workspace.blood`, `package.lock`,
  `blood-lint.json`, Blood's store or CLI (`blood check`, `blood test`, `blood build`,
  `blood lint`, `blood pkg`, `blood profile`, `blood bench`, `blood rewrite`),
  `@derive`, Blood services/layers/effects, `std.*` or first-party `pkg/*` libraries
  (HTTP, SQL/bsqlite, UI/TUI, MCP, verify, FFI, WebAssembly), or Blood compiler
  diagnostics and runtime traps — even if the user does not explicitly ask for a skill.
---

# Blood Language Mastery

Blood is a statically typed, zero-GC, zero-hidden-RC, store-backed systems and application language compiling to native code and WebAssembly. Functions declare effects (`needs { ... }`) and typed failures (`fails { ... }`); services resolve at compile time; arithmetic and bounds are checked in both dev and release builds.

> **Pre-alpha notice:** No backward compatibility before 1.0. Cryptography (`std.crypto`, `std.hash.Blake3`, `pkg/bls`, `pkg/jwt`, `pkg/kzg`, `pkg/merkle`, `pkg/secp256k1`) and TLS (`pkg/tls`, `pkg/tls/io`, `pkg/http/tls`) are unaudited — **do not use them in production**.

## Fast Workflow

1. **Inner loop:** edit `.blood` files and run `blood test` (auto-syncs edits into the user-cache store; checks selected tests and everything they reach).
2. **Inspect live APIs anytime:** `blood guide <topic>`, `blood map --sig 'std.text.*'`, `blood show --docs std.Vec.get`. Never guess a signature when the binary answers offline.
3. **Finish gate (once at end):** `blood check` + `blood lint` (+ `blood build` for binaries). Never leave new items bare; mark exports `pub` and helpers `priv`.

## Write This, Not That (Anti-Muscle-Memory Table)

| Write (Blood) | Not (Rust / Go / TS habit) |
|---|---|
| `pub fn f()` / `priv fn g()` / `pub struct S { pub x: u64 }` | bare top-level items or fields |
| `@derive(Copy)` / `linear struct Handle { ... }` | `copy struct` / `impl Copy for ...` |
| `let i: u64 = 0`; `i += 1` | `let mut i = 0` (`old_syntax` error) |
| `loop (i: u64 = 0) { if i == n { break }; continue(i + 1) }` | `recur(...)` or unguarded infinite `loop` |
| `provide { std.mem.Arena } { ... }` | `region { ... }` |
| `s.len()`, `v.len()`, `m.len()` (note: `std.sys.Stat.len` is a field) | `s.len` |
| `v.get_view(i)` / `v.get_cloned(i)` (`v.get(i)` clones & fails `NotFound`; `v[i]` traps) | `v.get(i)?` when borrowing suffices |
| `.Some(x)`, `.None`, `.Ok(x)`, `.Err(e)` | `Some(x)` / `Option.Some { value: x }` |
| `if x is .Some(v) { ... }`, `let .Some(v) = x else { return }` | 2-arm `match` returning `bool` |
| `f() catch { E { .. } => v }`, `f() ?? v` | `catch { _ => () }` (swallows errors) |
| `f(mut x)`, `f(move x)` (dot-call `mut` receiver is automatic: `v.push(x)`) | `f(x)` for `mut` or `move` params |
| `fn f(x: T) -> U needs { S } fails { E }` | `needs`/`fails` before `-> U` |
| `std.u64.MAX`, `fail .BadInput` | `u64::MAX`, `fail MyError.BadInput` |
| `'\n'`, `x + 1`, `[]`, `Map.new()` (omit inferred types/suffixes) | `b'\n'`, `10u8` when inferred, `Vec.new<T>()` |
| `x.to_u64()`, `"hi $name (${u.age + 1})"`, `s.push(t)` | `x as u64`, `"$u.age"`, `s + t` |
| `xs.filter { x => x.ok }`, `A -> B`, `ensures { r => r > 0 }` | `\|x\| ...`, `\|A\| -> B` |
| `if (xs.any { x => x > 0 }) { ... }` or `if xs.any({ x => x > 0 }) { ... }` | unparenthesized brace closure in `if`/`while`/`for`/`match` |
| `retry() { work() }` or `retry { => work() }` | `retry { work() }` (zero-arg brace closure) |
| `// line` and `/// doc` (on its own line above target) | `/* block comment */` (refused) |
| `pub fn main() -> u8` (exit code); `std.os.args()[0]` (first arg, NOT argv0) | `std.os.exit(1)`; `args()[1]` |
| `std.sys.Stdio.write_out(s)?` (in `Host`); `dbg(expr)` (dev stderr) | `std.os.print` (requires FFI `Libc`) |
| `std.SecureMap<K, V>` for untrusted keys | `Map`/`Set`/`OrderedMap` (unseeded hash) |
| `let tail: view str = s[a..b]` (zero-alloc borrow) | `let tail = s[a..b]` (may allocate owned `str`) |
| `r#region`, `r#recur`, `r#test` for identifiers/fields | raw keyword names |

## Core Mental Model (6 Laws)

1. **No imports, no `::`:** Use qualified dot paths (`std.text.join`, `sql.sqlite.Memory`) or the 24 `@prelude` names (`Vec`, `Map`, `Set`, `Box`, `Option`, `Result`, `Ordering`, `NotFound`, `Malformed`, `Atomic`, `Mutex`, `Shared`, `Copy`, `Clone`, `Discard`, `Storable`, `Portable`, `Shareable`, `Show`, `Eq`, `Ord`, `Hash`, `Default`, `Arena`, `Gen`).
2. **Ownership without lifetimes:** Bare params borrow, `mut` borrows exclusively, `move` transfers ownership. `buf<T>` and `str` (23B inline SSO) are 24B zero-RC single-owner values. `view T` tracks origins automatically; no lifetime annotations exist.
3. **Affine by default, `linear` for must-consume resources:** Mark plain value types `@derive(Copy)` (keep `<= 64B`). Resources (`Fd`, `Task`, `Shared`, `Mutex`, `Channel`, `TempDir`) are `linear` and must be consumed via `defer`/`errdefer` or explicit `close`/`release`.
4. **Services & layers replace global state and mocks:** Functions list `needs { std.sys.Fs, std.sys.Clock }`. `main` wires `provide { std.sys.Host }`; tests swap in `provide { std.sys.MemFs, std.sys.Clock.Test, std.sys.Stdio.Capture, http.Call.Loopback, sql.sqlite.Memory, std.tasks.Tasks.Deterministic }`.
5. **Typed failures vs runtime traps:** Recoverable errors use `fails { E }` + `fail`/`?`/`??`/`try`/`catch`. Programming bugs (overflow, OOB, `utf8_boundary`, `requires`/`ensures` violations, `@budget` exceeded) trap (exit `101`; native `staticlib`/`cdylib` catches via `blood_last_trap_code()`).
6. **Check before hand-rolling:** Blood ships 34+ `std/` modules and 90 first-party `pkg/` libraries. Add packages with `blood pkg add <name>` (follow any printed `--caps` / `--allow-ffi` / `Grant` prompts, then `blood pkg lock`).

## Everyday `std` Quick Card

- **`str` / `std.text`:** `.len()`, `.byte(i)`, `.is_empty()`, `.starts_with(p)`, `.ends_with(p)`, `.contains(p)`, `.find(p)?`, `.trim()`, `.trim_view()`, `.split(sep)`, `.lines()`, `.replace(a, b)`, `mut .push(s)`, `.chars()`, `.is_char_boundary(i)`, `.floor_char_boundary(i)`. `std.text`: `join(xs, sep)`, `show(x)`, `push_u64`/`push_i64`, `from_utf8(v)?`, `from_utf8_slice(b)?`.
- **`std.bytes.Bytes`:** `Bytes.new()`, `with_capacity(n)`, `.len()`, `.view_of() -> [u8]`, `.to_str()?`, `Bytes.into_str(move b)?` (zero-copy), `Bytes.into_vec(move b)`, `mut .push_byte/push_str/push_bytes/push_u64/push_i64/push_u{16,24,32,64}_{le,be}/clear/write_spare`. Auto-borrows to `[u8]`.
- **`Vec<T>`:** `[]`, `Vec.with_capacity(n)`, `.len()`, `.is_empty()`, `mut .push(move x)`, `mut .pop()?`, `mut .clear()`, `mut .sort()`, `mut .sort_by { a, b => ... }`, `.get_view(i) -> Option<view T>`, `.get_cloned(i) -> Option<T>`, `.view_of() -> [T]`, `.slice_mut(a, b)`. Linear: `Vec.new_linear<T>()`, `push_linear`, `pop_linear`, `drain_with`.
- **`Map<K, V>` & `Set<T>`:** `Map.new()`, `mut .insert(move k, move v)`, `mut .remove(k)` / `shift_remove(k)`, `.get_view(k) -> Option<view V>`, `.lookup(k) -> Option<V>`, `.contains(k)`, `.keys_view()`, `.for_each { k, v => ... }`. Use `std.OrderedMap` (order-preserving remove), `std.SecureMap` (HashDoS-safe SipHash-1-3), `std.BTreeMap` (sorted, `caps: []`).
- **`std.json`:** `@derive(std.Json)` (`@std.Json(omit_empty, rename: "...", deny_unknown_fields)`), `std.json.encode(v)`, `std.json.decode<T>(s)?`, `std.json.Cursor.new(bytes)`, `format_pretty(s)?`.
- **`std.sys` (in `Host`):** `Fs.{read_text, read, write, list, exists, make_dir_all, open, close}`, `std.sys.write_text(p, s)?`, `Stdio.{read_in, read_all_bytes, write_out, eprintln}`, `Env.{var, arg}`, `Process.run(std.sys.command(cmd))`, `Clock.now()`, `Net`, `Poll`, `Signals`, `Dns`, `Random`.
- **`std.num` / `std.path` / `cli`:** `std.num.{parse_u64, parse_i64, parse_f64, min, max, clamp}`; `std.path.{join, parent, normalize, relative, OsPath}`; `@derive(cli.Command)` + `cli.parse<Args>(std.os.args())?`.

## Already Exists — Do Not Hand-Roll

- **In `std`:** `cli`, `std.json`, `bind.Pack`, `std.compress.{deflate,gzip,zstd}`, `std.url`, `std.uuid`, `std.mime`, `std.tasks`, `std.sync.{Channel,Mutex,Shared,Atomic,Semaphore,Barrier,Latch,SingleFlight,IoSlot,WaitFlag}`, `std.simd`, `std.sys.MemFs`, `std.sim.*`, `std.Tape`/`std.Draw`, `std.Redacted`, `std.Log`, `std.SoA`, `std.BTreeMap`, `std.BinaryHeap`, `std.SlotMap`, `std.BitSet`, `std.bigint.BigInt`, `std.crypto` *(unaudited)*.
- **In `pkg/` (`blood pkg add <name>`):**
  - **Web/Net/RPC:** `http` (`@derive(http.Api)`, router, client, H2/H3, SSE, WS, OpenAPI, Loopback), `grpc`, `quic`, `mcp` (`mcp.stdio`), `jsonrpc`, `html`, `tls` *(unaudited)*, `jwt` *(unaudited)*.
  - **Data/DB:** `sql` (`sql.sqlite`, `sql.pg`, `@derive(sql.Row, sql.Table, sql.Patch)`), `bsqlite`, `pg`, `redis`, `kv`, `arrow`, `parquet`, `gguf`.
  - **Ops/Resilience:** `config` (`.env` + TOML + `@derive(config.Config)`), `log` (`std.Log` sinks), `metrics` (Prometheus/OpenMetrics), `otel` (`otel.http`), `schedule` (backoff/jitter/cron), `cache` (LRU/TinyLFU/single-flight), `ratelimit` (GCRA), `pool`.
  - **Formats/Compression:** `toml`, `yaml`, `csv`, `xml`, `md`, `cbor`, `msgpack`, `proto` (`proto.gen`), `pdf`, `semver`, `brotli`, `lz4`, `snappy`, `xz`, `tar`, `zip`.
  - **Text/Dev/Verification:** `regex`, `diff`, `fuzzy`, `syntax`, `grammar`, `tree_sitter`, `git`, `walk`, `watch`, `verify` (model checking, liveness, linearizability, PBT), `lua`, `binfmt`, `abi`.
  - **UI/Media/Math:** `ui` (`ui.app`, `ui.web`, `ui.desktop`, `ui.terminal`), `tui`, `terminal`, `vt`, `ansi`, `pty`, `gpu`, `shader`, `color`, `motion`, `timeline`, `noise`, `materials`, `image`, `svg`, `mermaid`, `audio`, `flac`, `ffv1`, `math` (`math.tex`), `blas`, `kmeans`, `decimal`, `rational`, `uint`, `bitmap`, `graph`, `trie`, `sketch`, `time`.

## Reference Index (Load Only What You Need)

Every deep detail lives one level deep under `references/`. Read the specific file when working in that area:

| When working on... | Read |
|---|---|
| Exact syntax, keywords, literals, structs/enums, refined types, generics, traits, closures, control flow, visibility | [references/language.md](references/language.md) |
| Ownership errors (`live_view`, `view_escapes`, `mut_place_empty`), all 16 ownership rules, linear types, `Shared`/`Mutex`, clone elimination | [references/ownership.md](references/ownership.md) |
| Services, layers, `provide`, `fails`/`try`/`catch`, `defer`/`errdefer`, contracts, all `@attributes`, `@derive`, comptime & `std.meta` | [references/effects-and-metaprogramming.md](references/effects-and-metaprogramming.md) |
| Complete `std/` module map, `Bytes`/`SpareWriter`/UTF-8/SIMD scanners, `Reader`/`std.io`, `bind.Pack`, collections, `std.sys`/`std.os` | [references/stdlib.md](references/stdlib.md) |
| `Tasks`, `scope`/`fork`/`all`/`race`/`with_timeout`, cancellation, sync primitives, `test`, `MemFs`/`SimHost`, `std.Tape` fuzzing, `pkg/verify` | [references/concurrency-and-testing.md](references/concurrency-and-testing.md) |
| `package.blood`, `workspace.blood`, `Grant`/caps, `blood pkg`, ALL 90 `pkg/` packages + idiomatic HTTP/SQL/MCP/CLI/Config recipes | [references/packages-and-ecosystem.md](references/packages-and-ecosystem.md) |
| `extern service`, C FFI, `@export`/`@c_fn`, `abi.C`, `cdylib`/`staticlib`, all 20 `--target` triples, WebAssembly, Windows experimental notes | [references/ffi-wasm-targets.md](references/ffi-wasm-targets.md) |
| Native GPU UI (`pkg/ui`), Web/iOS/Android UI, terminal UI (`pkg/tui`, `pkg/terminal`), `Box` vs `Style`, motion, headless tests | [references/ui-and-tui.md](references/ui-and-tui.md) |
| All 19 CLI verbs, 13 global flags, 70 `blood lint` rules & `blood-lint.json`, `blood rewrite`, 94 `BLOOD_*` env vars, `profile`/`bench`/SIMD, VM vs Native | [references/cli-lint-perf.md](references/cli-lint-perf.md) |
| All 91 compiler diagnostic codes, all 21 runtime/VM traps, `callee_facts` cascade triage, subtle pitfalls, style/naming lexicon, language omissions | [references/diagnostics-and-traps.md](references/diagnostics-and-traps.md) |
