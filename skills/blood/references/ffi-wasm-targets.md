# Blood FFI, C Libraries, WebAssembly, Cross-Compilation & Windows

## Table of Contents
1. [FFI Manifest (`ffi: Ffi { ... }`) & Allowlists](#1-ffi-manifest-ffi-ffi----allowlists)
2. [Calling C (`extern service`)](#2-calling-c-extern-service)
3. [Exporting Blood to C (`@export`, `@c_fn`, `abi.C`, `cdylib`/`staticlib`)](#3-exporting-blood-to-c-export-c_fn-abic-cdylibstaticlib)
4. [Complete Target Matrix & Cross-Compilation](#4-complete-target-matrix--cross-compilation)
5. [WebAssembly (`wasm32-unknown-unknown`, `wasm32-wasip1`)](#5-webassembly-wasm32-unknown-unknown-wasm32-wasip1)
6. [Windows Experimental Support (`windows-x64`, `windows-arm64`)](#6-windows-experimental-support-windows-x64-windows-arm64)

---

## 1. FFI Manifest (`ffi: Ffi { ... }`) & Allowlists

Required in `package.blood` for `extern service`, `@export`, `@c_fn`, and `std.os.Libc` (`std.os.Libc` alone uses `ffi: Ffi {}`).

```blood
ffi: Ffi {
    symbols: ["stats_*", "exact_fn", "@indirect", "_Block_copy", "mySelector:", "NSString"]
    common: Link {
        c_sources: ["stats.c"]
        include_dirs: ["."]
        c_flags: ["-std=c23", "-O2"]
        libs: ["z"]
        lib_dirs: ["vendor/lib"]
        frameworks: []
        ld_flags: ["-pthread"]
    }
    macos: Link { frameworks: ["Foundation"] }
    linux: Link { libs: ["dl"] }
    windows: Link { ld_flags: ["-Wl,/SUBSYSTEM:WINDOWS"] }
}
```
- **`symbols`:** Exact C name or trailing `*` prefix glob. Must cover every `extern service` symbol, `@export`/`@c_fn`, Obj-C selector/class, `"_Block_copy"` for `@objc_block`, and exact `"@indirect"` (never matched by `*`).
- **Path confinement:** `c_sources`, `include_dirs`, `lib_dirs` must stay strictly inside the package (no `/`, `~`, `..`, `\`, `:`, symlinks, nested packages). Blood clears `CPATH` and `C_INCLUDE_PATH` when compiling native C packages.
- **Flag allowlists:**
  - `c_flags`: `-std=*`, `-O*`, `-D*`, `-U*`, `-W*`, `-I<pkg-or-sys-dir>` (joined, no space), `-fPIC`, `-fvisibility=hidden`, `-fobjc-arc`, `-fno-objc-arc`, `-fno-strict-aliasing`, `-ffp-contract=off`, `-fno-fast-math`, `-pthread`, `-g`, `-w`. Refuses `-Xclang`, `-fplugin`, `-load`, `-fuse-ld`, `@file`.
  - `ld_flags`: native `-pthread`, `-L<dir>`, `-Wl,-rpath,<dir>` (macOS allows `@loader_path`/`@executable_path`/`@rpath`; Linux `$ORIGIN` refused); Windows adds `-Wl,/SUBSYSTEM:WINDOWS` and `-Wl,/DELAYLOAD:<name>.dll`; Wasm adds `--allow-undefined`, `--export-memory`, `-L<dir>`.
- **Direct dep FFI `provide` shortcut:** Root `main` or tests can `provide { DirectDep.Service }` without their own `ffi:` block if the direct `Dep` has `allow_ffi: true` (does NOT work in helpers/closures/forked tasks, `test_deps`, transitive `Grant`s, `@indirect`, `std.os.Libc`, or `std.Unsafe`).

---

## 2. Calling C (`extern service`)

```blood
extern service Stats {
    fn mean(xs: [f64]) -> f64 = "stats_mean"
    fn each(xs: [f64], visit: fn(f64, mut Above), mut ctx: Above) = "stats_each"
    fn raw_read(fd: i32, @ptr mut buf: [u8], n: u64) -> i64 = "read" fails { std.os.Errno }
    @indirect fn word(f: u64, context: Option<std.ffi.MutPtr<()>>, word: [u8])
}
```
- **Slices:** `x: [T]` / `mut x: [T]` pass `(const T *, size_t)` / `(T *, size_t)`. `@ptr x: [T]` / `@ptr x: Option<[T]>` pass raw `T *` (`.None` = `NULL`).
- **Structs & Enums:** Flat `@repr(C)` structs and `@repr(C, uN|iN)` enums pass `s: S` as `const S *`, `mut s: S` as `S *`, `move s: S` as `S` by value. `@repr(transparent)` passes by value unless `mut`. Returns are by value.
- **Keep buffers alive across C calls:** Blood drops after last use; if C retains a pointer, pin with `defer keep(v)` (`priv fn keep<T>(_v: T) {}`).
- **Strings:** `std.ffi.CStr` (`const char *`), static `c"..."`, or `CStr.from_str`/`from_bytes` (`needs { std.mem.Arena }`, `fails { std.Malformed }` on interior NUL).
- **`errno`:** Declaring `fails { std.os.Errno }` converts negative return values into thread-local errno automatically.
- **Raw pointers & opaque handles:**
  - `std.ffi.{Ptr, MutPtr}` (`raw`/`null`/`is_null` safe; `from_raw`/`read`/`write`/arithmetic require `std.Unsafe` + local `ffi`).
  - Opaque handle: `@repr(transparent) pub struct H { priv raw: u64 }`. Non-`Option` handle traps on `NULL`; use `Option<H>`.
- **Obj-C blocks (Darwin):** `@objc_block("once"|"repeatable")` produces linear `objc.ObjcBlock<...>` / `OnceBlock` (release via `objc.block_release`).

---

## 3. Exporting Blood to C (`@export`, `@c_fn`, `abi.C`, `cdylib`/`staticlib`)

```blood
@export("words_tidy")
pub fn tidy(text: [u8], mut out: [u8]) -> u64 { ... }
```
- Must be non-generic, no `fails`, `needs` only non-`@indirect` `extern service`s.
- A needs-free `@export` in a local package can wire `provide { ... }` internally (even `std.Unsafe`).
- **Slices & NULL checks:** `(NULL, 0)` is an empty slice; `(NULL, n > 0)` traps; `mut` slices must be disjoint. Non-optional `CStr`/`Ptr`/`MutPtr`/struct args trap on `NULL` — accept nullable pointers via `Option<...>`. Cannot return a slice: use caller-buffer sizing (call with `(NULL, 0)` to query length, then fill).
- **Thread safety & trap firewall:**
  - Any OS thread may call exported functions concurrently without `blood_thread_enter()`. Per-thread state frees automatically on thread exit (or manually between calls via `blood_thread_leave()`).
  - Native `staticlib`/`cdylib` entries (except `@c_fn(..., signal_safe: true)`) catch traps and return 0/void (skipping `defer`s). Immediately inspect `blood_last_trap_code()` (`0` = ok) and `blood_last_trap_msg()` on the same thread before the next call.
  - Traps inside a plain Blood callback passed to C abort the process (exit 101).
  - Loading two Blood libraries in one process: pass a distinct `--rt-prefix NAME` to each build (renames `NAME_last_trap_code`/`msg`, `NAME_thread_enter`/`leave`).
- **Headers & ABI (`abi.C`):**
  - `@derive(abi.C)` on `@repr(C)` structs/enums or non-generic `fn`/`extern service` generates C11 declarations (`abi.C.c_decl`, `abi.c_header`).
  - Build commands:
    ```sh
    blood build PKG --emit cdylib --emit-header out.h -o libfoo.so
    blood build PKG --emit staticlib --emit-header out.h -o libfoo.a
    blood build app.tick --dev --emit dylib --state-type app.State -o tick.dylib
    ```
  - `staticlib` supports Apple arm64 and Linux x86-64/arm64 (glibc/musl) and is refused if the package or an `allow_ffi` dep specifies `libs`/`lib_dirs`/`frameworks`/`ld_flags` for that target.

---

## 4. Complete Target Matrix & Cross-Compilation

| Short Name | Canonical LLVM Triple | `--emit` Outputs | Status / Notes |
|---|---|---|---|
| `macos-arm64` | `aarch64-apple-darwin` | `exe`, `cdylib`, `staticlib`, `dylib`, `ir` | CI-tested (macOS 15.0 floor; `MACOSX_DEPLOYMENT_TARGET>=14.4`) |
| `macos-x64` | `x86_64-apple-darwin` | `exe`, `cdylib`, `dylib`, `ir` | Cross-compile only (no `staticlib`) |
| `linux-x64` | `x86_64-unknown-linux-gnu` | `exe`, `cdylib`, `staticlib`, `dylib`, `ir` | CI-tested (glibc 2.27+) |
| `linux-arm64` | `aarch64-unknown-linux-gnu` | `exe`, `cdylib`, `staticlib`, `dylib`, `ir` | Release CI (QEMU-smoked) |
| *(triple only)* | `x86_64-unknown-linux-musl` / `aarch64-unknown-linux-musl` | `exe`, `staticlib`, `ir` | Cross-compile (`musl-dev` or `BLOOD_MUSL_SYSROOT`) |
| `windows-x64` | `x86_64-pc-windows-msvc` | `exe`, `cdylib`, `dylib`, `ir` | Experimental; CI-tested |
| `windows-arm64` | `aarch64-pc-windows-msvc` | `exe`, `cdylib`, `dylib`, `ir` | Experimental; cross-compile only |
| `wasm32-unknown` (`wasm32`) | `wasm32-unknown-unknown` | `exe`, `cdylib`, `ir` | CI-tested; needs `wasm-ld` |
| `wasm32-wasi` (`wasi`/`wasip1`) | `wasm32-wasip1` | `exe`, `cdylib`, `ir` | Cross-compile (`Stdio` only); needs `wasm-ld` |
| `ios-arm64`, `ios-sim-arm64`, `maccatalyst-arm64` | `arm64-apple-ios17.4[*]` | `staticlib`, `ir` | macOS host + Xcode SDK |
| `tvos-arm64`, `tvos-sim-arm64`, `visionos-arm64`, `visionos-sim-arm64` | `arm64-apple-{tvos17.4,xros1.1}[*]` | `staticlib`, `ir` | macOS host + Xcode SDK |
| `watchos-arm64`, `watchos-sim-arm64` | `arm64-apple-watchos{26.0,10.4-simulator}` | `staticlib`, `ir` | macOS host + Xcode SDK |
| `android-arm64` | `aarch64-unknown-linux-android28` | `exe`, `cdylib`, `dylib`, `ir` | Android NDK API 28+ (`ANDROID_NDK_HOME`) |

- **CPU flags (`BLOOD_CPU`):** Default is `x86-64-v3` (AVX2), Linux arm64 `armv8.2-a+dotprod+lse`, Apple `apple-m1`, Wasm `simd128+bulk-memory+mutable-globals+sign-ext+nontrapping-fptoint`. Use `BLOOD_CPU=generic` for older CPUs (and `BLOOD_CPU=no-simd128` for non-SIMD Wasm).
- **Linux cross-compile wrappers:** Name `BLOOD_CC` wrapper `clang` or `<triple>-clang` (no `.sh` suffix!).

---

## 5. WebAssembly (`wasm32-unknown-unknown`, `wasm32-wasip1`)

```sh
blood build app.main --target wasm32-wasip1 -o app.wasm
blood build PKG --target wasm32-unknown-unknown --emit cdylib -o app.wasm
```
- Requires `wasm32`-capable Clang + `wasm-ld` (override via `BLOOD_CC` / `BLOOD_WASM_LD`).
- Single-threaded (`Tasks.width() == 1`); WASI supports `std.sys.Stdio` only; freestanding omits `.blood_blame` so `--gc-sections` yields very small `.wasm` modules.
- **JS interop:**
  - `u32` arrives signed in JS (`x >>> 0`); `u64` arrives as `BigInt`.
  - Refresh typed array views after `memory.grow`.
  - Scratch allocation: `const ptr = e.blood_alloc(n, 16) >>> 0` (`0` = fail) and `e.blood_free(ptr, n)`. Call `__wasm_call_ctors()` once if exported.
  - Pass `0`/`1` for `bool`.
  - Imports via `extern service` + `ffi.symbols` + `common: Link { ld_flags: ["--allow-undefined"] }`.

---

## 6. Windows Experimental Support (`windows-x64`, `windows-arm64`)

- Native MSVC/UCRT target (`x86_64-pc-windows-msvc`), zero MinGW/POSIX shim. Links with `lld-link.exe`, embeds UTF-8 + long-paths + per-monitor DPI manifest, and embeds PE icon + `VERSIONINFO` directly from `Package.windows`.
- **Prerequisites:** Windows 10/11 x64 (`BLOOD_CPU=x86-64` without AVX2), Clang 16+ & `lld-link.exe`, Visual Studio C++ Build Tools + Windows 10/11 SDK.
- **Install / Update:** Run `install.ps1` (installs to `%LOCALAPPDATA%\Programs\Blood\bin`).
- **Known Windows limitations in `0.x`:**
  - `blood toolchain install`/`default`/auto-download are unavailable; `blood update` prints `install.ps1` steps.
  - `blood rewrite` (exits 2) and `blood daemon` are POSIX-only (Linux/macOS).
  - `ui.desktop` lacks notifications and stored credentials.
  - `windows-arm64` is cross-compile only.
  - Clone Blood repos with `-c core.autocrlf=false -c core.eol=lf -c core.symlinks=false`.
