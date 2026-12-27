# blood-agent-skill

Complete, compiler-verified **Agent Skill** for the [Blood programming language](https://github.com/anomalyco/blood) (`v0.0.25+`), designed so AI coding agents can write, test, lint, profile, debug, and ship 100% functional Blood code across native targets and WebAssembly.

## What's Inside

Built using **progressive disclosure** (`SKILL.md` = 100 lines + 10 deep, one-level-deep reference modules distilled directly from Blood's compiler source, standard library, guides, and all 90 first-party `pkg/` libraries):

| File | Coverage |
|---|---|
| [`skills/blood/SKILL.md`](skills/blood/SKILL.md) | Core mental model (6 laws), inner loop & finish gate, anti-muscle-memory cheat table, everyday `std` quick card, anti-reinvention `pkg/` map, and reference router |
| [`references/language.md`](skills/blood/references/language.md) | All 29 keywords, 11 expr heads, 23 context words, literals, numeric widening/conversions, operator precedence, strings/interpolation/tagged strings, structs/enums (Rules P & P′), refined types, generics & implicit `Discard`, `v0.0.17`+ brace closures, control flow, visibility & sealing |
| [`references/ownership.md`](skills/blood/references/ownership.md) | All 16 ownership rules (`ownership-spec.md`), borrow/`mut`/`move`, arg-0 `mut` eval order, field-disjoint & path-precise locking, `view T` & `from { ... }`, zero-RC layouts (`buf<T>`, 23B `str` SSO, `Box<T>`), `linear` types, `Shared`/`Mutex`, linear `Vec`, arena, clone-elimination ladder & silent-clone trap table |
| [`references/effects-and-metaprogramming.md`](skills/blood/references/effects-and-metaprogramming.md) | `service`, `layer`, forwarding `..`, stateful layers, `bundle`, `provide`, `std.sys.Host`, `fails`/`?`/`??`/`try`/`catch`, `defer`/`errdefer`, `requires`/`ensures` contracts, effect polymorphism, all 26+ compiler attributes, all `std`/`pkg` `@derive(...)` macros, `const` comptime & `std.meta` + `quote` |
| [`references/stdlib.md`](skills/blood/references/stdlib.md) | Complete 34+ `std/` module map, 24 `@prelude` symbols, `str`/`std.text`, `Bytes`/`SpareWriter`/SIMD scanners/`Reader`, collections (`Vec`, `Map`, `SecureMap`, `OrderedMap`, `BTree`, `SlotMap`, `BitSet`), `std.json`, `bind.Pack`, `std.compress`, `std.io`, `std.sys`, `std.os`, `std.path`, `std.Log`, `cli` |
| [`references/concurrency-and-testing.md`](skills/blood/references/concurrency-and-testing.md) | `Tasks` (`PoolTasks`, `Tasks.Deterministic`, `OffPoolTasks`), `scope`/`fork`/`all`/`race`/`race_ok`/`with_timeout`, `CancelToken`/`CancelSource`, parallel combinators, `Atomic`/`Mutex`/`Shared`/`Channel`/`Semaphore`/`Barrier`/`Latch`/`SingleFlight`/`IoSlot`/`WaitFlag`, `test` blocks, `MemFs`/`TempDir`/`Stdio.Capture`/`std.sim`, `std.Tape` property testing & fuzzing, `pkg/verify` (BFS model checking, Tarjan liveness, conformance, linearizability, statecharts) |
| [`references/packages-and-ecosystem.md`](skills/blood/references/packages-and-ecosystem.md) | `package.blood`, `workspace.blood`, `package.lock`, all 10 `Cap`s, `Dep`, root `Grant`s, `Windows` PE metadata, `blood pkg`, **complete catalog of all 90 top-level + 28 nested `pkg/` packages**, and idiomatic recipes (CLI, `@derive(http.Api)`, `@derive(sql.Table)` + SQLite/PG, MCP stdio, Config/Log/Metrics/Cache/Schedule, Reactor+Pipe) |
| [`references/ffi-wasm-targets.md`](skills/blood/references/ffi-wasm-targets.md) | `ffi: Ffi { ... }` allowlists, `extern service`, `@ptr`/`CStr`/`errno`/`Ptr`/`MutPtr`/opaque handles/Obj-C blocks, `@export`/`@c_fn` (`signal_safe`, trap firewall, `--rt-prefix`), `@derive(abi.C)`, `cdylib`/`staticlib`/`dylib`, all 20 `--target` triples, WebAssembly (`wasm32-unknown-unknown`, `wasm32-wasip1`), and Windows experimental details |
| [`references/ui-and-tui.md`](skills/blood/references/ui-and-tui.md) | Native GPU UI (`pkg/ui`, `ui.app.run`, `Runner`, `View<Msg>`, `Box` vs `Style`, sRGB `Color`, motion/springs, text fields & editors, headless testing), Web/iOS/Android UI, `pkg/tui`, and `pkg/terminal` |
| [`references/cli-lint-perf.md`](skills/blood/references/cli-lint-perf.md) | All 19 CLI verbs, 13 global flags, cache/daemon/LSP, `blood rewrite` & `Migration` files, all 70 `blood lint` rules & `blood-lint.json` & 4 autofix rules, `blood profile`, `blood bench`, `@budget`, `@overflow`, 28 `std.simd` types, VM vs Native differences, runtime defaults, and `BLOOD_*` env vars |
| [`references/diagnostics-and-traps.md`](skills/blood/references/diagnostics-and-traps.md) | All 91 compiler diagnostic codes, all 21 runtime/VM traps (`BirTrapKind`), `callee_facts` cascade triage, subtle pitfalls, house style & naming lexicon (`"lexicon": true`), and language omissions |

## Installation

### Via `skills` CLI (Antigravity, Claude Code, Codex, Cursor, OpenCode, etc.)

```sh
npx skills add Alyhnte/blood-agent-skill
```

### Manual Installation

Copy or symlink `skills/blood/` into your agent's skills directory (for example `~/.agents/skills/blood` or `~/.claude/skills/blood`):

```sh
git clone https://github.com/Alyhnte/blood-agent-skill.git
cp -r blood-agent-skill/skills/blood ~/.agents/skills/blood
```

## Live Compiler Verification

The [`verify/`](verify/) package compiles, lints (`"lexicon": true`), and passes all tests against `blood 0.0.25`:

```sh
cd verify
blood check
blood lint
blood test --all-reaching
```

## Disclaimer

Blood itself is early pre-alpha software with no backward compatibility before 1.0, and its cryptography/TLS packages are unaudited (not for production). This repository provides agent documentation and verified examples for [anomalyco/blood](https://github.com/anomalyco/blood).

## License

MIT
