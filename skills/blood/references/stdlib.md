# Blood Standard Library (`std/`) Reference

## Table of Contents
1. [Complete `std/` Module Map](#1-complete-std-module-map)
2. [`str`, `std.text` & UTF-8](#2-str-stdtext--utf-8)
3. [`std.bytes.Bytes`, `SpareWriter`, SIMD Scanners & `Reader`](#3-stdbytesbytes-sparewriter-simd-scanners--reader)
4. [Collections (`Vec`, `Map`, `Set`, `BTree`, `Heap`, `Arena`, `BitSet`)](#4-collections-vec-map-set-btree-heap-arena-bitset)
5. [Structured Data (`std.json`, `bind.Pack`, `std.url`, `std.compress`)](#5-structured-data-stdjson-bindpack-stdurl-stdcompress)
6. [Streaming I/O (`std.io`), `std.sys`, `std.os`, `std.path`, `std.time`, `std.Log`, `cli`](#6-streaming-io-stdio-stdsys-stdos-stdpath-stdtime-stdlog-cli)

---

## 1. Complete `std/` Module Map

Query live signatures anytime via `blood map --sig 'std.text.*'` or `blood show --docs std.Vec.get`.

| Area | Modules / Namespaces | Key Types, Traits, Services & Layers |
|---|---|---|
| **Core & Numbers** | `std`, `std.num`, `std.ord`, `std.bits` | `Show`, `Eq`, `Ord`, `Hash`, `Default`, `Ordering`, `Overflow`, `DivByZero`, `NotFound`, `Malformed`, `NonZeroU{8..64}`, `NonMaxU{8..64}`, `std.num.{min,max,clamp,by_key,parse_u64,parse_i64,parse_f64}`, `checked_*`, `wrapping_*`, `saturating_*`, `black_box` |
| **Option / Result / Iter** | `std`, `std.iter` | `Option<T>`, `Result<T, E>`, `Iter<T>`, `Range`, `InclusiveRange`, `std.iter.filter_map_fold` |
| **Collections** | `std`, `std.vec`, `std.map`, `std.btree`, `std.heap`, `std.arena`, `std.bit` | `Vec<T>`, `VecDeque<T>`, `Map<K,V>`, `Set<T>`, `OrderedMap<K,V>`, `SecureMap<K,V>`, `BTreeMap<K,V>`, `BTreeSet<T>`, `BinaryHeap<T>`, `Reverse<T>`, `Arena<Id,T>`, `SlabArena`, `SlotMap<T>`, `IdSet`, `Worklist`, `std.SoA`, `FieldPatch<T>`, `BitFlags`/`Flags<E>`, `BitSet`/`BitSet64`/`BitSet128`/`BitMatrix` |
| **Bytes, Text & Enc** | `std.bytes`, `std.text`, `std.enc`, `std.utf16`, `std.parse` | `Bytes`, `Span`, `SpareWriter`, `Reader`, `Hits`, `ByteSet`, `Ascii`, `Char`, `Builder`, `Decoded`, `Chars`, `CharIndices`, `Base64`, `Base32`, `hex`, `percent`, `parse_f{32,64}[_bytes]` |
| **Data & Web** | `std.json`, `bind`, `std.url`, `std.mime`, `std.uuid` | `@derive(std.Json, std.JsonSchema)`, `Value`, `Doc`, `Cursor`, `Framer`, `Writer`, `@derive(bind.Pack)`, `bind.Reader`, `std.url.{Url,Builder}`, `std.Uuid`, `std.mime` |
| **Compression** | `std.compress.{deflate,gzip,zstd}` | `deflate`, `gzip.{Decoder,Reader,decompress}`, `zstd.{Encoder,Decoder,Dict,EncodeOptions,DecodeOptions}` |
| **Crypto & Hash** *(⚠️ unaudited)* | `std.hash`, `std.crypto` | `Xxh64`, `Fnv64`, `WyHash`, `Hasher` trait; **pre-alpha unaudited:** `Blake3`, `AesGcm*`, `chacha20_poly1305_*`, `Ed25519`, `X25519`, `Sha*`, `Sha3_*`, `Blake2*`, `Hmac*`, `Hkdf`, `Pbkdf2`, `Scrypt`, `Argon2`, `SipKey`, `ct_*`, `linear Secret<T>`, `std.Redacted<T>` |
| **Math, BigInt, SIMD** | `std.math`, `std.bigint`, `std.simd`, `std.cpu`, `std.rand` | `std.f{32,64}.*`, `std.bigint.BigInt`, 28 `std.simd.*` vector types, `std.cpu.has_avx512_*`, `std.rand.Rng`, `std.sys.Random` |
| **Memory, FFI, OS, IO** | `std.mem`, `std.ffi`, `std.os`, `std.path`, `std.fs_ops`, `std.io` | `std.mem.Arena`, `Box<T>`, `replace`/`swap`/`take`/`volatile_zero`/`trim_heap`, `linear ReadMap`, `MmapTable`, `Ptr`/`MutPtr`/`CStr`/`CFn`, `linear Fd`/`DirFd`/`Errno`/`Libc`, `OsPath`, `FdLineReader`, `StdinLineReader`, `StdoutWriter` |
| **System & Time & Log** | `std.sys`, `std.time`, `std.log` | `Host` (13 live layers), `Fs`, `Stdio`, `Env`, `Process`, `Net`, `Unix`, `Dns`, `Poll`, `Signals`, `Clock`, `Tty`, `Random`, `TlsRoots`, `Uring`, `TimerHeap`, `ShBuilder`, `AtomicFile`, `Caps`, `Threads`, `Date`/`Timestamp`/`Duration`/`Instant`, `std.Log` |
| **Concurrency & Testing** | `std.tasks`, `std.sync`, `std.cell`, `std.r#test`, `std.tape`, `std.sim` | `Tasks`, `PoolTasks`, `Tasks.Deterministic`, `Atomic`, `Mutex`, `Shared`, `Channel`, `Semaphore`, `Barrier`, `Latch`, `SingleFlight`, `IoSlot`, `WaitFlag`, `TempDir`, `MemFs`, `Tape`, `Draw`, `Gen`, `SimHost`, `SimFs`, `SimNet` |
| **CLI, Meta, Perf** | `cli`, `std.meta`, `std.perf`, `std.hot` | `@derive(cli.Command, cli.Value)`, `std.meta.{Schema,Builder,DerivePlan}`, `Bencher`, `HwCounters`, `PerfSampler`, `now_ns`, `heap_allocs` |

---

## 2. `str`, `std.text` & UTF-8

- `str` is valid UTF-8 with 23-byte inline SSO.
- **Avoid `str.clear()` in pure/cached tests:** `str.clear()` calls `std.rt.str_clear` which taints `Pure` tests to uncacheable `HostEffectful`. Use a fresh `let buf: str = ""` or reuse `std.bytes.Bytes` (`b.clear()` only resets `b.len = 0`).
- **Hoist byte view:** Repeated `s.byte(i)` checks inline-vs-heap each time; hoist `let b: [u8] = s` once in hot loops.
- **Zero-alloc slicing:** Write `let tail: view str = s[a..b]` (without `: view str`, slices `> 23B` can allocate). `s[a..b]` traps `utf8_boundary` if splitting a multi-byte scalar; check with `s.is_char_boundary(i)` / `s.floor_char_boundary(i)`.
- **Key methods:**
  - `.len() -> u64`, `.byte(u64) -> u8`, `.is_empty() -> bool`
  - `.starts_with(str)`, `.ends_with(str)`, `.contains(str)` -> `bool`
  - `.find(str)` / `.find_from(str, u64) -> u64 fails { NotFound }`
  - `mut .push(str)`, `.trim() -> str`, `.trim_view() -> view str`
  - `.split(str) -> Vec<str>`, `.split_views(str) -> Vec<view str>`, `.lines() -> Vec<str>`, `.lines_views() -> Vec<view str>`, `.replace(str, str) -> str`
  - `.chars() -> std.text.Chars` (iterates `u32` code points), `std.text.decode_char(str, u64) -> std.text.Decoded`
  - `std.text.join(Vec<str>, str) -> str`, `std.text.show<T: Show>(T) -> str`, `push_u64(mut s: str, u64)`, `push_i64(mut s: str, i64)`
  - `std.text.from_utf8(Vec<u8>)` / `from_utf8_slice([u8]) -> str fails { Malformed }`, `from_utf8_lossy([u8]) -> str`
  - `std.text.Builder`: `Builder.new()`, `push_str`, `push_show`, `push_utf8`, `finish(move b) -> str`, `into_bytes(move b) -> Bytes`, `zeroize()`.

---

## 3. `std.bytes.Bytes`, `SpareWriter`, SIMD Scanners & `Reader`

### `std.bytes.Bytes`
16-byte aligned buffer with **8 zeroed guard bytes** for safe SWAR loads. Auto-borrows to `[u8]`. Cannot be indexed directly with `b[i]`; use `b.view_of()`, `b.byte(i)`, `b.set(i, v)`, `b.slice_mut(a, b)`.
- **Construction & capacity:** `Bytes.new()`, `Bytes.with_capacity(cap)`, `Bytes.zeroed(len)`, `.len()`, `.is_empty()`, `.cap()`, `mut .clear()`, `mut .truncate(len)`, `mut .resize(len, fill)`, `mut .reserve(spare)`, `mut .consume(count)` (drops prefix; adjust saved `Span` offsets manually), `mut .zeroize()`.
- **Zero-copy transfers:**
  - `Bytes.from_vec(move v: Vec<u8>) -> Bytes`
  - `Bytes.into_vec(move b) -> Vec<u8>`
  - `Bytes.into_str(move b) -> str fails { std.Malformed }` (validates UTF-8, zero copy) / `into_str_lossy(move b)`
  - `std.text.into_bytes(move s: str) -> Bytes`
  - Copying conversions: `b.to_str()?`, `std.bytes.of_str(s) -> Vec<u8>`.
- **Appending & framing (also on `Vec<u8>`):**
  - `push_byte`, `push_bytes([u8])`, `push_str`, `push_u64`/`push_i64` (decimal text), `push_scalar(cp)`, `push_hex(x, width, std.enc.Case)`
  - `push_u{16,24,32,64}_{le,be}(v)` and in-place `put_u{16,24,32,64}_{le,be}(at, v)`
  - `copy_from_slice`, `copy_within`.
- **Uninitialized spare writes (`SpareWriter`):**
  ```blood
  let n = b.write_spare(256) { mut w =>
      w.push_bytes(b"hdr")
      w.copy_within(3, 3)   // LZ back-reference copy
  }
  ```

### SIMD / SWAR Slice Scanners (dot-callable on `[u8]`)
- `std.bytes.validate_utf8(d) fails { Malformed }`, `is_valid_utf8(d)`, `is_ascii(d)`.
- `find_byte(d, from, to, needle)`, `find_byte2`, `find_byte3`, `find`, `find_non_ascii` -> absolute `u64` or `to` (`requires from <= to && to <= d.len`).
- `find_byte_opt`, `rfind_byte`, `rfind`, `starts_with`, `ends_with`, `eq_ignore_ascii_case`, `count_byte`, `trim_ascii`, `common_prefix_len`.
- `mask64`, `mask64_{2,3,4}`, `ByteSet.{of, range, union, find_first, find_first_not}`.
- **Zero-alloc line iteration:**
  ```blood
  let at: u64 = 0
  while at < src.len() {
      let start = at
      let end = std.bytes.next_line(src, mut at)
      let line = src[start..end]
  }
  ```
- Unaligned endian loads/stores: `std.bytes.load_{u,i}{16,24,32,64}_{le,be}(bytes, at)`, `store_u{16,32,64}_{le,be}_slice(mut dst, at, v)`.

### `std.bytes.Reader` (Zero-Alloc `@derive(Copy)` Cursor)
- `Reader.new(bytes: [u8])`, `.pos()`, `.remaining()`, `.is_empty()`, `.view_of()`, `.peek_u8() -> Option<u8>`.
- `mut .u8()`, `.u{16,32,64}_{le,be}()`, `.i{8,16,32,64}_{le,be}()`, `.bool()` (`0`/`1` only), `.take(n) -> Option<[u8]>`, `.skip(n)`, `.seek(at)`.
- Copy the `Reader` value to bookmark/rewind; cursor is untouched on `.None`. For LEB128 use `bind.read_uleb128` or `binfmt`.

---

## 4. Collections (`Vec`, `Map`, `Set`, `BTree`, `Heap`, `Arena`, `BitSet`)

- **`Vec<T>` (prelude):** `[]`, `Vec.new<T>()`, `Vec.with_capacity(n)`, `Vec.filled(n, move v)`.
  - Borrow: `v[i]` (traps OOB), `v.get_view(i) -> Option<view T>`, `v.view_of() -> [T]`, `v.slice_mut(a, b) -> mut [T]`, `v.find_index(p)`.
  - Mutate: `push(move x)`, `pop() -> T fails { NotFound }`, `truncate(n)`, `clear()`, `retain(p)`, `sort()`, `sort_by { a, b => ... }`, `append_move(mut v, move other)`, `append_copy`, `std.Vec.replace`/`take`.
  - Linear: `Vec.new_linear<T>()`, `push_linear`, `pop_linear`, `drain_with`.
  - **No `Vec.first()`, `Vec.last()`, or `Vec.iter()`** — use `v.get_view(0)`, `for x in v`, `for x in mut v`, `for x in move v`.
- **`VecDeque<T>`:** O(1) `push_front`/`push_back`/`pop_front`/`pop_back` — use instead of `Vec.remove(0)`.
- **`Map<K, V>` & `Set<T>` (prelude; `K/T: Eq + Hash`):**
  - Unseeded hash (deterministic, comptime-safe, **NOT HashDoS-safe**). Keeps insertion order until `.remove` (`mut .shift_remove(k)` preserves order).
  - `Map.new()`, `mut .insert(move k, move v)`, `mut .remove(k) -> Option<V>`, `.len()`, `.contains(k)`, `.get_view(k) -> Option<view V>`, `.get_view_str(s)`, `.keys_view()`, `.values_view()`, `.for_each { k, v => ... }`, `.for_each_mut`, `.into_entries()`.
  - `Map<Vec<u8>, V>`: `index_of_slice_opt(bytes)` + `with_value_mut` avoids key allocations.
  - Set algebra (`std/algebra/`): `Map.{union_with, intersection_with, difference}`, `Set.{union, intersection, difference, symmetric_difference}`.
- **Security & Ordering alternatives:**
  - `std.SecureMap<K, V>`: SipHash-1-3 with random key (`needs { std.sys.Random }`) — use for untrusted keys (and `SecureMap<T, ()>` for sets).
  - `std.OrderedMap<K, V>`: preserves insertion order across `.remove`.
  - `std.BTreeMap<K, V>` / `std.BTreeSet<T>`: sorted, worst-case O(log n), pure (`caps: []`).
- **Specialized containers:** `std.BinaryHeap<T>` (+ `Reverse<T>`), `std.arena.Arena<Id, T>`, `std.SlabArena`, `std.SlotMap<T>`, `std.BitSet`/`BitSet64`/`BitSet128`/`BitMatrix`, `std.Flags<E>` (`@derive(std.BitFlags)`), `@derive(std.SoA)`.

---

## 5. Structured Data (`std.json`, `bind.Pack`, `std.url`, `std.compress`)

- **`std.json`:**
  - `@derive(std.Json)` + `@std.Json(omit_empty, rename: "...", alias: "...", rename_all: "camelCase", default, flatten, raw, transparent, tag: "type", deny_unknown_fields)`.
  - `std.json.encode<T: std.Json>(v) -> str`, `std.json.decode<T: std.Json>(s) -> T fails { std.json.Bad }`.
  - Pretty print: `format_pretty(s)?`, `format_pretty_with(s, PrettyOptions { indent: 2, max_output: 0 })?`, `encode_pretty_into(v, opts, mut bytes)`.
  - Zero-alloc traversal: `std.json.Cursor.new(bytes)` (`.field(name)?`, `.as_u64()?`, etc.) or `Value.get_view(k)` / `Value.at_view(i)` (avoid `Value.get`/`at` which clone subtrees).
- **`bind.Pack`:**
  - Compact positional binary codec (`@derive(bind.Pack)`). Canonical unsigned varints for `u16..u64`, ZigZag for `i8..i64`.
  - Encode into `buf<u8>`: `let packed: buf<u8> = std.buf.new<u8>()`; `v.pack(mut packed)` (note: `pack` takes `mut buf<u8>`, not `std.bytes.Bytes`).
  - Decode from `[u8]`: `let raw = std.buf.view_of(packed)`; `let r = bind.reader(raw)?` (`MAX_PACK_BYTES = 16 MiB`, `MAX_DEPTH = 200`); `let out = bind.Pack.unpack<T>(raw, mut r)?`; `bind.finished(raw, r)?`. Wrap persistent files with `bind.expect_header(raw, mut r, magic, version)`.
- **`std.url` / `std.enc` / `std.uuid`:**
  - `std.url.Url`, `std.url.Builder`, WHATWG parsing & IDNA.
  - `std.enc.{Base64, Base32, hex, percent}`.
  - `std.Uuid`, `std.uuid.Sequence`.
- **`std.compress`:** Pure Blood `std.compress.deflate`, `std.compress.gzip`, and `std.compress.zstd` (full encode/decode with reusable `CompressScratch`/`DecompressScratch` and zstd `Dict`).

---

## 6. Streaming I/O (`std.io`), `std.sys`, `std.os`, `std.path`, `std.time`, `std.Log`, `cli`

- **Streaming I/O (`std.io`):**
  - `linear FdLineReader` (`needs { std.sys.Fs }`), `StdinLineReader` (`needs { std.sys.Stdio }`), `StdoutWriter` (64 KiB buffered, `needs { std.sys.Stdio }`).
  - `TransformStatus` + `TransformStep` for sans-I/O slice codecs.
- **`std.sys` (all 13 live layers bundled in `std.sys.Host`):**
  - `Fs`: `read_text(p)`, `read(p) -> Vec<u8>`, `read_into(p, mut b)` (appends — call `b.clear()` first), `write(p, v)`, `std.sys.write_text(p, s)`, `list(p)`, `exists(p)`, `make_dir_all(p)`, `open(p, OpenHow) -> std.os.Fd`, `close(move fd)`, `AtomicFile`, `Fs.Lock`, `mmap_ro_os`/`mmap_shm_ro_fd`.
  - `Stdio`: `read_in(mut bytes) -> u64` (`0` = EOF), `read_all_bytes(cap) -> Bytes`, `write_out([u8])`, `write_err_bytes([u8])`, `eprintln(str)`.
  - `Env`: `var(name) -> Option<str>`, `arg(i) -> Option<str>`. Helper `std.os.args() -> Vec<str> needs { std.sys.Env }` returns arguments starting at **index 0** (does NOT include program name).
  - `Process`: `run(std.sys.command(cmd)) -> std.sys.Output fails { IoError, Nonzero }`, `std.sys.spawn_io` (non-waiting), `ShBuilder`.
  - `Net` / `Unix` / `Dns` / `Poll` / `Signals` / `Uring` / `TimerHeap`: on non-blocking sockets, use `Net.send_from(fd, tx, from) -> u64` (never `Net.send`, which hides partial counts on `WouldBlock`).
  - `Clock`: `Clock.now()` (monotonic ns), `std.time.{Date, Timestamp, Duration, Instant, Timer, parse_rfc3339}`.
  - **Excluded from `Host`:** `std.sys.Caps` (`caps_snapshot()`), `std.sys.HostTelemetry`, `std.sys.Threads` (`Thread<T>`), `std.os.Libc` (FFI).
- **`std.path`:** `join`, `parent() fails { NotFound }`, `normalize`, `relative(base, p)`, `OsPath.from_str`.
- **`std.Log`:** Defaults to `std.Log.Null`. `std.Log.{trace, debug, info, warn, error}`, structured `Field`, linear `Span`. Wire sinks from `pkg/log` (`log.Stderr`, `log.File`, `log.Filter.By`, `log.Ring`).
- **`cli` (`std/cli/`):** `@derive(cli.Command)` + `@derive(cli.Value)` + `cli.parse<Args>(std.os.args())?` + `cli.report(err)`.
