# Blood Packages, Manifests, Capabilities & First-Party `pkg/` Ecosystem

## Table of Contents
1. [`package.blood`, `workspace.blood` & `package.lock`](#1-packageblood-workspaceblood--packagelock)
2. [Capabilities (`Cap`), `Dep`, `Grant` & `blood pkg`](#2-capabilities-cap-dep-grant--blood-pkg)
3. [Complete Catalog of All 90 First-Party `pkg/` Packages (+ 28 Subpackages)](#3-complete-catalog-of-all-90-first-party-pkg-packages--28-subpackages)
4. [Ready-to-Adapt Idiomatic Patterns (CLI, HTTP, SQL, MCP, Ops, Formats, Reactor)](#4-ready-to-adapt-idiomatic-patterns-cli-http-sql-mcp-ops-formats-reactor)

---

## 1. `package.blood`, `workspace.blood` & `package.lock`

Manifests are pure Blood data literals (no item syntax, no `$` interpolation, no `..` update, no unknown/duplicate fields, regular files only, max 16 MiB).

### `package.blood`
```blood
Package {
    name: "my-app"                           // REQUIRED (<=128 ASCII [A-Za-z0-9_.-]; apps kebab-case, libs snake_case / dot-chained)
    version: "0.1.0"                         // Optional SemVer (default "0.1.0")
    src: "src"                               // Optional relative subdir (default "")
    entry: "my_app.main"                     // Optional default `pub fn main()` for `blood run`/`build`
    caps: [.Clock, .Env, .Fs, .Net, .Stdio]  // Optional ceiling; [] = pure; omitted = all local host caps
    test_caps: [.Env, .Fs]                   // Optional extra caps for tests & local test_deps
    toolchain: "0.0.25"                      // Optional root-only compiler pin X.Y.Z (no leading 'v'; rejected inside workspace)
    ffi: Ffi { ... }                         // Optional C/FFI config (see references/ffi-wasm-targets.md)
    windows: Windows {                       // Optional PE icon & VERSIONINFO (no ffi or rc.exe needed)
        icon: "assets/app.ico"
        product: "My App"
        description: "Fast Blood app"
        company: "Acme"
        copyright: "Copyright 2026"
    }
    batches: [Batch { name: "tests", marks: [.Test, .Leaf], include: ["**/*_tests.blood"] }]
    unloaded: ["scratch/*.blood"]            // Excluded pathspecs (unmatched spec fails closed)
    deps: [
        Dep { name: "http", source: .Blood, caps: [.Clock, .Fs, .Net, .Process, .Random, .Scheduler] }
        Dep { name: "shared", source: .Path { path: "../shared" } }
        Dep { name: "ext", source: .Git { url: "github:owner/ext", tag: "v0.1.0" } }
    ]
    test_deps: [Dep { name: "verify", source: .Blood }]
    grants: [                                // Root-only transitive authority approvals (put in workspace.blood if workspace)
        Grant { via: ["http", "tls.io"], caps: [.Fs, .Net] }
    ]
}
```
- Without `batches`, Blood automatically puts `*_tests.blood`, `*_test.blood`, `*_spec.blood`, `tests.blood`, and `tests/**` into an inferred `[.Test, .Leaf]` batch skipped by ordinary builds.

### `workspace.blood`
```blood
Workspace {
    members: ["libs/*", "apps/*"]            // REQUIRED (`*` = 1 level, `**` = recursive)
    default: ["apps/cli"]                    // Optional subset of members
    grants: [Grant { via: ["http", "tls.io"], caps: [.Fs, .Net] }]
    toolchain: "0.0.25"                      // Root-only compiler pin (overrides package.blood)
}
```

### `package.lock` & `std-store`
- `package.lock` uses MVS (highest minimum version, no SAT solver) and BLAKE3 content digests. Fetched packages stay in read-only `~/.cache/blood/v1/pkgs` (`%LOCALAPPDATA%\blood\cache\v1\pkgs` on Windows) and are never copied into the checkout.
- `blood` ships with precompiled `std-store/`. Override via `BLOOD_STD_STORE=DIR` (build custom with `blood build --std-store DIR`; `BLOOD_STD_STORE=0` disables).

---

## 2. Capabilities (`Cap`), `Dep`, `Grant` & `blood pkg`

- **Exact 10 `Cap` values:** `.Fs`, `.Net`, `.Process`, `.Env`, `.Stdio`, `.Tty`, `.Clock`, `.Random`, `.Db`, `.Scheduler`. (`Ffi`, `Unsafe`, `Poll`, `Time` are NOT valid `Cap` words.)
- **Default-deny external packages:**
  - Direct external `Dep` gets at most `Dep.caps` narrowed by its own `caps`.
  - Transitive deps needing caps/FFI/callbacks require a root `Grant { via: ["direct", ..., "target"], caps: [...], allow_ffi: bool, allow_callbacks: [...] }` (exactly one `Grant` per target).
  - `allow_ffi: true` runs **trusted native code** (not a sandbox). `allow_callbacks` requires `allow_ffi: true`.
  - Go-style `internal/` boundary: `<dir>/internal/*` packages cannot be imported from outside `<dir>`.
- **`blood pkg` commands:**
  ```sh
  blood pkg search [QUERY...]                          # offline search of built-in catalog
  blood pkg add <SPEC> [--test] [--caps C1,C2] [--allow-ffi] [--allow-callback SYM] [--tag T|--branch B|--rev R] [--path SUBDIR] [--dry-run] [--offline]
  blood pkg remove <NAME> [--test] [--dry-run]
  blood pkg update [NAME] [--dry-run] [--offline]      # updates package.lock only
  blood pkg lock [--offline]
  blood pkg fetch [--offline]                          # supports --frozen
  blood pkg why <NAME>
  blood pkg info <NAME>
  ```
  - When `blood pkg add` prompts for `--caps`, `--allow-ffi`, or root `Grant`s, re-run with the printed flags, paste the `Grant`s, and run `blood pkg lock`.
  - Publishing: push a `--lib` repo to Git and tag `v0.1.0`; consumers run `blood pkg add github:owner/repo@v0.1.0`.

---

## 3. Complete Catalog of All 90 First-Party `pkg/` Packages (+ 28 Subpackages)

*(⚠️ = early pre-alpha unaudited crypto/TLS — do not use in production.)*

### Networking, HTTP, RPC & Protocols
| Package | Subpackages | Caps / FFI | Key APIs |
|---|---|---|---|
| `http` | `http.h3` (FFI `quic`), `http.tls` (⚠️) | `[.Clock,.Fs,.Net,.Process,.Random,.Scheduler]` | `@derive(http.Api)` / `http.Route` -> `{Svc}.Http.{App,Client}`, `ApiContract.openapi()`, `http.Client.{Host,Reactor,Stub}`, `ClientRequest`, `HttpStream`, `H2Socket`, `sse_writer`, `websocket`, `http.Exchange` (`WorkerPool`, `Outcome.Pipe`), `http.Call.Loopback`, `TestReq` |
| `grpc` | — | `[.Clock,.Fs,.Net,.Process,.Random,.Scheduler]` (⚠️ TLS) | HTTP/2 gRPC: `Channel`, `CallOptions`, `Status`, `Metadata`, affine `Receiver<T,D>`, `ServerConnection`, `serve_reactor`; codegen via `proto.gen` |
| `quic` | — | `[.Net,.Clock,.Fs]`, **FFI** (`ngtcp2`+OpenSSL) | Varint/header wire, sans-I/O `Connection`, UDP `Client`/`Server` |
| `jsonrpc` | — | `[]` | Sans-I/O JSON-RPC 2.0 `Request`/`Response`/`Server<H>`/`Client` |
| `mcp` | `mcp.stdio` (`[.Stdio]`) | `[]` | Sans-I/O Model Context Protocol server (`Schema`, `Tool`, `Catalog`, `Session`, `Event.CallTool`); `mcp.stdio.Runner` |
| `tls` ⚠️ | `tls.io` (`[.Fs,.Net]`) | `[.Fs]` | Pure-Blood sans-I/O TLS 1.3 + X.509 (`TrustStore`, `Client`, `TlsServer`); `tls.io.Stream` |
| `jwt` ⚠️ | — | `[]` | JWS `HS256`/`HS384`/`HS512`/`EdDSA`: `sign_typed`, `verify_typed<T>`, `Claims`, `Validation` |
| `redis` | — | `[.Clock,.Fs,.Net,.Random]` (⚠️ TLS) | Pure-Blood RESP2/RESP3 `Client`, pipelines, pub/sub |
| `pg` | — | `[.Clock,.Fs,.Net,.Random]` (⚠️ crypto/TLS) | PostgreSQL v3.0 wire `Conn`, SCRAM-SHA-256, pipelines, COPY, LISTEN/NOTIFY |
| `html` | — | `[]` | WHATWG entity decoding, context-aware `html"..."` & `html.strict"..."` interpolators, escapers |

### Databases, Storage & Columnar Data
| Package | Subpackages | Caps / FFI | Key APIs |
|---|---|---|---|
| `sql` | `sql.sqlite` (`[.Clock,.Fs,.Stdio]`), `sql.pg` (`[.Clock,.Fs,.Net,.Random]` ⚠️) | `[.Clock]` | `sql.Db`, `sql"..."` bound interpolator, `@derive(sql.Row, sql.Table, sql.Patch, sql.Params)`, `tx_write`, `sql.InTx(tx.id())` savepoints, `sql.Migration`, `sql.{ReadOnly,QueryBudget,SlowLog,Recorder}`, `sql.sqlite.{Memory,MemoryWith,Open}`, `sql.pg.{Pool,Pooled,Open}` |
| `bsqlite` | `bsqlite.cabi` (**FFI**), `bsqlite.acid` | `[.Clock,.Fs,.Stdio]` | Pure-Blood SQLite 3 engine (B-tree, WAL, FTS5, JSON1, window fns, triggers, FK) |
| `kv` | — | `[.Fs]` | Pure-Blood LSM-tree KV (`KvDb`, WiscKey blobs, Bloom filters, MVCC snapshots, WAL) |
| `arrow` | — | `[]` | Pure-Blood Apache Arrow arrays, `RecordBatch`, zero-copy `BatchLayout`, IPC Stream/Feather v2 |
| `parquet` | — | `[]` | Pure-Blood read-only Parquet reader (`UNCOMPRESSED`/`SNAPPY`/`ZSTD`/`GZIP`), row-group pruning |
| `core` (`blood_core`) | — | `[]` | Shared content-addressed digest/store/cache/query workspace core |

### Config, Observability, Caching & Resilience
| Package | Subpackages | Caps / FFI | Key APIs |
|---|---|---|---|
| `config` | — | `[.Env,.Fs]` | `.env` + TOML + env layered `Loader`, `@derive(config.Config)`, `std.Redacted<T>` secret-safe errors |
| `log` | — | `[.Clock,.Env,.Fs,.Stdio]` | `std.Log` sinks: `Stderr`, `File` (rotating JSONL), `Ring`, `Filter.By(Spec.from_env)`, `With`, `SpanTracker` |
| `metrics` | — | `[]` | Lock-free linear Prometheus/OpenMetrics `Registry`, `Counter`, `Gauge`, `Histogram`, `*Vec` |
| `otel` | `otel.http` (`[Host-subset]`) | `[.Clock,.Env,.Random]` | W3C `TraceContext`/`Baggage`, samplers, OTLP Protobuf/JSON; `otel.http.{Exporter,LogSink}` |
| `schedule` | — | `[.Clock]` | Composable retry/repeat (`exponential`, `fibonacci`, `.jittered`, `.capped`, `.with_recurs`, `RetryBudget`), `cron` |
| `cache` | — | `[]` | `Lru`, `Cache` (`Lru`/`TinyLfu`, max_entries/weight/TTL/TTI), `ShardedCache`, single-flight `Loading` |
| `ratelimit` | — | `[]` | Exact 128-bit GCRA/token-bucket `Limiter`, `AtomicLimiter`, `KeyedLimiter`, `ShardedKeyedLimiter` |
| `pool` | — | `[]` | Bounded linear-safe `Pool<T>` & `KeyedPool<K, T>` (`?Discard`) |

### Formats, Parsing, Text & Compression
- **Structured formats (`caps: []`, zero FFI):** `toml` (TOML 1.1/1.0 parse, path query, comment-preserving edit, format), `yaml` (YAML 1.2.2 zero-copy tape `Doc` + emit), `csv` (RFC 4180/TSV `Cursor` & `StreamReader`), `xml` (bounded incremental XML 1.0 scanner), `md` (CommonMark+GFM -> HTML5/ANSI), `cbor` (RFC 8949), `msgpack`, `proto` + `proto.gen` (proto3 + gRPC codegen), `pdf` (parse/extract/split/merge), `semver` (SemVer 2.0 + Cargo `VersionReq`).
- **Text & code:** `regex` (`caps: []`, UCD 16.0.0 `Matcher`, `Scanner`, `PikeWork`, PCRE backrefs/lookaround), `fuzzy` (`caps: []`, Smith-Waterman), `syntax` (`caps: []`, 13-language zero-alloc lexer), `diff` (**FFI** C ABI, unified diff + 3-way merge), `grammar` (**FFI** C ABI, LLM constrained-decoding DFA/JSON Schema/EBNF).
- **Compression & archives (`caps: []`, zero FFI):** `brotli`, `lz4`, `snappy`, `xz`, `tar`, `zip` (gzip/deflate/zstd live in `std.compress`).

### UI, Terminal, GPU, Graphics & Media
- **UI & Terminal:** `ui` (**FFI**, `allow_callbacks: ["blood_ui_live_relayout_cb"]`; subpkgs `ui.tokens`, `ui.authority`, `ui.doc`, `ui.handoff`, `ui.render_plan`, `ui.app`, `ui.web`, `ui.android`, `ui.desktop` [**FFI**], `ui.terminal` [**FFI**], `ui.examples`), `tui` (`[.Env]`, **FFI** via `terminal`), `terminal` (`[.Env]`, **FFI**), `vt` (`[]`, VT500/xterm + Kitty/Sixel), `ansi` (`[]`), `pty` (**FFI** POSIX / pure Win32 ConPTY).
- **GPU, Shaders & Design:** `gpu` (`[]`, `Gpu.Sim`), `shader` (`[]`, WGSL/MSL reflection & CPU interpreter), `color` (`[]`, Oklab/LUTs), `motion` (`[]`, closed-form springs), `timeline` (`[]`, ns timebase), `noise` (`[]`, Perlin/simplex/Worley/curl), `materials` (`[]`, OpenPBR catalog).
- **Images, Diagrams & Audio/Video (`caps: []`):** `image` (+ `image.cabi` **FFI**; PNG/JPEG/GIF/BMP/PPM/QOI/WebP), `svg`, `mermaid` (Mermaid -> SVG/text), `audio` (+ `audio.sfx`, DSP/synths/WAV/LUFS), `flac`, `ffv1`.

### Math, ML, Data Structures, Crypto & Time
- **Math/ML (`caps: []` except `kmeans` `[.Scheduler]`):** `math` (+ `math.tex` LaTeX/TeX layout), `blas` (+ `blas.cblas` **FFI** Accelerate/OpenBLAS), `gguf` (zero-copy LLM GGUF v2/v3 reader), `kmeans`, `decimal` (96-bit money `Decimal`), `rational`, `uint` (`U128`/`U256`/`U512`).
- **Data structures (`caps: []`):** `bitmap` (SIMD Dense/Roaring/Roaring64), `graph` (`DiGraph`/`UnGraph`/`Csr*`, Dijkstra/A*/Tarjan SCC), `trie` (RadixMap + CIDR `IpTable`), `sketch` (Bloom/Cuckoo/HLL/CountMin/KLL).
- **Crypto (⚠️ unaudited pre-alpha) & Time:** `merkle` (`[]`), `bls` (**FFI** `libblst`), `kzg` (**FFI** `libblst`), `secp256k1` (**FFI**), `time` (`[.Fs]`, TZif v1–v4 timezones).

### Filesystem, Dev Tools, Scripting, Verification & Low-Level Interop
- `walk` (`[.Env,.Fs]`, **FFI** Darwin `getattrlistbulk`; `.gitignore` + parallel `par_walk`), `watch` (+ `watch.cabi`, `[.Clock,.Env,.Fs]`, **FFI**; cross-platform FS watcher), `git` (+ `git.config`, `[.Env,.Fs]`; pure read-only Git), `verify` (`[]`, model checking/liveness/linearizability/PBT), `lua` (`[]`, sandboxed Lua 5.1 VM), `tree_sitter` (`[.Random]`, incremental GLR runtime), `binfmt` (`[]`, ELF/Mach-O/PE/DWARF), `abi` (+ `abi.export_tests`, `@derive(abi.C/Metal/Wgsl/Hlsl)`), `objc` (**FFI** Darwin Foundation), `jni` (**FFI** `@indirect` JNI 1.6).

---

## 4. Ready-to-Adapt Idiomatic Patterns (CLI, HTTP, SQL, MCP, Ops, Formats, Reactor)

### Pattern A: Testable CLI (`std.cli` + `Stdio.Capture` + `MemFs`)
```blood
namespace myapp

@derive(cli.Command)
pub struct Args {
    @cli.Command(short: "n", help: "Repetitions", default: "1")
    pub count: u64,
    @cli.Command(positional: true, help: "Names")
    pub names: Vec<str>,
}

pub fn run(args: Args) needs { std.sys.Stdio } fails { std.sys.IoError } {
    for name in args.names {
        for _ in 0..args.count { std.sys.Stdio.write_out("hello, $name\n")? }
    }
}

pub fn main() -> u8 needs { std.sys.Env, std.sys.Stdio } {
    try { run(cli.parse<Args>(std.os.args())?)?; 0 } catch {
        std.sys.IoError { .. } => 1,
        u => cli.report(u),
    }
}

test "cli capture" {
    let parsed = cli.parse<Args>(["-n", "2", "ada"])?
    provide { std.sys.Stdio.Capture } {
        run(parsed)?
        assert std.sys.Stdio.Capture.stdout_text()? == "hello, ada\nhello, ada\n"
    }
}
```

### Pattern B: HTTP API (`@derive(http.Api)`) + Loopback Test + Stubbed Outbound Client
```blood
@derive(std.Json, Eq, Show)
pub struct Note { pub id: u64, pub text: str }

@derive(http.Api)
service Notes {
    @http.get(path: "/notes/{id}")
    fn get(id: u64) -> Note fails { std.NotFound }
}

layer Notes.Memory: Notes {
    fn get(id: u64) -> Note fails { std.NotFound } {
        if id == 1 { Note { id: 1, text: "milk" } } else { fail std.NotFound {} }
    }
}

test "loopback api + client stub" {
    provide { Notes.Memory, Notes.Http.App, http.Call.Loopback } {
        let client = Notes.Http.Client { base: "http://local" }
        assert client.get(1)?.text == "milk"
    }
    provide { http.Client.Stub(.empty()) } {
        http.ClientStubCtrl.on_get("/notes/1", 200, r#"{"id":1,"text":"milk"}"#)
        let res = http.Client.execute(http.ClientRequest.get("https://ex.com/notes/1"))?
        assert res.filter_status_ok()?.json<Note>()?.text == "milk"
    }
}
```
- Graceful server shutdown: `http.listen(8080)?` + `std.sys.Signals.open([.Int, .Term])?` + `http.serve_on_signals(...)`.
- High-concurrency proxy/SSE gateway (`examples/llm-gateway`): `http.Exchange` reactor with `BodyPlan.Discard` for fast routes, `BodyPlan.Worker {}` on a bounded `http.WorkerPool` returning `http.Outcome.Pipe { upstream: move req }` so `PipeLane.Live` splices 1,000+ slow SSE streams on the reactor thread; prewarm DNS via `http.HostLookup.Cached` + `prewarm`.

### Pattern C: SQL (`@derive(sql.Table)` + `sql"..."` + Savepoints + In-Memory SQLite)
```blood
@derive(sql.Table, Eq, Show)
@sql.Table(name: "items")
pub struct Item { pub id: i64, @sql.Table(unique: true) pub name: str }

pub fn add_and_count(name: str) -> i64 needs { sql.Db } fails { sql.Error } {
    sql.tx_write { mut tx =>
        let _ = tx.exec(sql"INSERT INTO items(name) VALUES($name)")?
        provide { sql.InTx(tx.id()) } { sql"SELECT count(*) FROM items".scalar<i64>()? }
    }?
}

test "sqlite memory with migrations" {
    let migrations: Vec<sql.Migration> = [
        sql.Migration { version: 1, name: "init", up: Item.create_table_sql(.Sqlite) },
    ]
    provide { std.sys.Clock.Live, sql.sqlite.MemoryWith(.{ migrations }) } {
        assert add_and_count("alpha")? == 1
    }
}
```
- Production SQLite: `sql.sqlite.Open("app.db", .{ readers: 4, busy_ms: 2_000 })`.
- Production PostgreSQL: `sql.pg.Pool.open_url(url)?` + `defer pool.close()` + `provide { sql.pg.Pooled(pool) }` (set `stmt_cache: .Off` behind PgBouncer).

### Pattern D: MCP Server over Stdio (`pkg/mcp` + `pkg/mcp/stdio`)
```blood
let schema = mcp.Schema.parse(r#"{"type":"object","properties":{"name":{"type":"string"}},"required":["name"]}"#)?
let catalog = mcp.Catalog.new(tools: [mcp.Tool.new("greet", "Say hello.", move schema)])?
let session = mcp.Session.new(mcp.Session.Config.new("greet", "0.1.0"), move catalog)?
let runner = mcp.stdio.Runner.new()
while runner.next(mut session)? is .Some(event) {
    match move event {
        .CallTool(call) => {
            let out = match try call.decode<GreetArgs>() {
                .Ok(a) => mcp.Tool.Result.text("Hello, ${a.name}!"),
                .Err(bad) => mcp.Tool.Result.error(bad.format()),
            }
            let _ = session.reply_tool(call.id, move out)
        }
        _ => ()
    }
}
```

### Pattern E: Config + Log + Metrics + Cache + Retry Schedule
- `config.Loader.new().with_defaults(...).with_toml_file("app.toml", true).with_dotenv_file(".env", true).with_env_keys([...]).decode<AppConfig>()?` (use `std.Redacted<str>` for secrets).
- `provide { std.Log.Null } { provide { log.Stderr(...) } { provide { log.Filter.By(log.Filter.Spec.from_env("BLOOD_LOG")) } { ... } } }`.
- `metrics.Registry.with_prefix("app")?` (linear — `defer reg.close()`).
- `cache.Cache.new<K, V>(cache.Config { max_entries: 1024, policy: .TinyLfu, ttl_ns: 60_000_000_000 })?` (explicit `now_ns`).
- `schedule.exponential(50_000_000).capped(2_000_000_000)?.with_recurs(4)?.jittered(.Full)?`.
