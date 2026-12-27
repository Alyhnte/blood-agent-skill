# Blood Ownership, Borrowing, Linear Types & Zero-RC Memory

## Table of Contents
1. [Parameter Conventions & Nominal Ownership Kinds](#1-parameter-conventions--nominal-ownership-kinds)
2. [All 16 Ownership Rules](#2-all-16-ownership-rules)
3. [Zero-RC Memory Layouts](#3-zero-rc-memory-layouts)
4. [Linear Types, `Shared<T>`, `Mutex<T>` & Linear `Vec`](#4-linear-types-sharedt-mutext--linear-vec)
5. [Arena Allocation (`provide { std.mem.Arena }`)](#5-arena-allocation-provide--stdmemarena-)
6. [Clone-Elimination Ladder & Silent-Clone Traps](#6-clone-elimination-ladder--silent-clone-traps)

---

## 1. Parameter Conventions & Nominal Ownership Kinds

Blood enforces memory safety at compile time with **no garbage collector, no hidden reference counts, and no lifetime annotations**. The compiler infers view origins and per-function effect/mutation/lending summaries automatically.

### Parameter Conventions
| Signature | Call Site | Semantics |
|---|---|---|
| `x: T` | `f(x)` | Read borrow; writing -> `cannot_mutate_immutable_borrow`; moving out -> `moved_read_param` |
| `mut x: T` | `f(mut x)` (automatic on dot receiver: `v.push(x)`) | Exclusive mutable borrow |
| `move x: T` | `f(move x)` (or implicit move on last use / sink) | Transfers ownership; caller loses `x` (`use_after_move` until reassigned) |

### Nominal Ownership Kinds (Declared Once on Type)
- **`@derive(Copy)`:** Bitwise copy (`copy struct`/`copy enum` is retired). Cannot contain `str`, `buf<T>`, `Vec<T>`, `linear`, or `@interior_mut` (`invalid_copy`). Keep `<= 64` bytes (`large_copy_struct` lint).
- **`linear struct` / `linear enum`:** Must be consumed **exactly once** on every control-flow path (`linear_not_consumed`, `linear_copy`). Mutually exclusive with `Copy`. Sealed to its declaring home (same package + namespace) for construction and destructuring.
- **Affine (default, unmarked):** Move semantics; duplicate explicitly with `.clone()`.

---

## 2. All 16 Ownership Rules

Rules 1–14 and 16 are enforced by `compiler/own/`; Rule 15 is design-only (not yet built).

1. **Signature states argument access:** Read params cannot be mutated or moved out; `mut` must be written in both signature and non-dot call sites.
2. **Moved value is gone:** After `keep(move s)`, reading `s` triggers `use_after_move` until `s` is reassigned as a whole.
3. **Non-lexical lifetimes (NLL) — loan ends at last use:**
   ```blood
   let w = v[0]
   let n = w.len()      // last use of `w`
   v.push("next")       // OK; using `w` after this is `live_view`
   ```
4. **Field-disjoint locking:** A live view of `g.name` allows mutating sibling `g.score`; mutating `g.name` triggers `live_view`.
5. **Path-precise `mut` calls:** Calling `advance(mut g)` only conflicts with views of the specific fields `advance` actually mutates. If `advance` writes only `g.score`, a view of `g.name` survives the call.
6. **Element as a place:** `rows[i].n = 5` mutates in place. `let r = rows[i]` is a view (mutating `rows[i].n` while `r` is live is `live_view`); mutating a local copy leaves `rows` unchanged.
7. **Arg-0 `mut` evaluation order:** For `v.push(v.len())` or `v.push(wipe(mut v))`, when arg 0 is a local, `mut` param, or field of one, remaining arguments evaluate left-to-right **before** arg 0 is locked as `mut`. Indexed arg 0 (`xs[0]`) and later-position `mut` args lock from the start. Passing aliasing places with a `mut` triggers `call_aliases` or `aliased_call_arguments`.
8. **Temporarily empty `mut` place:** You may move `p.a` out and refill `p.a` before exiting (no `mem::replace` needed for simple fields); leaving it empty on any exit triggers `mut_place_empty`.
9. **Whole-struct move:** After `move p`, you may reassign all of `p`, but assigning a single field `p.a = ...` is `use_after_move`.
10. **No move from index:** `move v[0]` is refused (`move_from_index`). Use `v[0].clone()`, `std.Vec.take(mut v, i)?`, `std.Vec.replace(mut v, i, move x)?`, or `std.mem.replace(mut v[i], move x)` (`Copy` elements copy directly).
11. **Returned view tracks source origins:**
    ```blood
    fn pick(a: view str, b: view str, first: bool) -> view str {
        if first { a } else { b }
    }
    ```
    Locks both `a` and `b` in the caller while the returned view is live. Returning a view into a local triggers `view_escapes`.
    - Optional `from { a, b }` sets the explicit origin ceiling.
    - **Bodiless `trait`/`service` op elision:** Explicit `from { ... }` stays verbatim (empty `from {}` on ref-return is refused). If omitted, borrows nothing if 0 params lend, the sole lending param if 1, or unique non-`move` `Self` on `trait` ops; otherwise ambiguous and requires `from { p }`.
    - Note: Returning `-> str` from `s[0..1]` still lends `s` unless cloned (`s[0..1].clone()`).
12. **Arena confinement:** Slices allocated under `provide { std.mem.Arena }` cannot escape via return (`region_escape_return`), outer assignment (`region_escape_assign`), or `break`/`continue` (`region_escape_loop_control`).
13. **`view T` struct fields:** Keep their lender live even after moving or cloning the holding struct.
14. **`Vec<view T>` vs `Vec<T>`:** `Vec<view str>` holds views (e.g. `std.text.split_views`); `Vec<str>` holds owned strings only.
15. **[Not yet built] Stored capturing closures:** Capturing closures can only be passed directly to `T -> R` call parameters. Only capture-free, needs-free, fails-free, requires-free closures/functions can be stored or returned as `fn(T) -> R` (`second_class_closure` / `unsupported:closure`).
16. **Block-scope escape:** A view cannot outlive the block owning its source if read afterward (`view_escapes`). Conditional early-return lending (Polonius-style: `if n.first() is .Some(v) { return v }; n.vals.push("x")`) works.

---

## 3. Zero-RC Memory Layouts

- **`buf<T>`:** 24 bytes on 64-bit `{ ptr, len, cap }`. Single owner, zero RC, no CoW.
- **`Vec<T>`:** Wraps one `buf<T>` (24 bytes).
- **`str`:** 24 bytes with **23-byte inline SSO** (`<= 23` bytes allocate zero heap memory). Static (`cap == 0`) and borrowed text are never freed in place.
- **`Box<T>`:** 8-byte uniquely owned single heap cell (`Box.new(x)`, `.view()` borrows, `.get()` clones, `.set(x)`, `.take()`).
- **`Map<K, V>`:** 5 buffers + growth counter (unseeded hash; use `std.SecureMap<K, V>` for untrusted keys).
- **Recursive enums:** Headerless, uniquely owned heap cells; stackless deep `.clone()`.
- **Cloning views/slices:** `view T` and `[T]` implement `Copy`/`Clone` by copying only the pointer/slice header. Call `.to_owned()` on `view T` or `.to_vec()` on `[T]` for an owned copy.
- **Last-use drop & C pointers:** Blood drops values after their last use (not end of block). When C retains a pointer into a Blood buffer, pin it with `defer keep(v)` (`priv fn keep<T>(_v: T) {}`).

---

## 4. Linear Types, `Shared<T>`, `Mutex<T>` & Linear `Vec`

Built-in linear types: `std.sync.Shared<T>`, `std.sync.Mutex<T>`, `std.sync.Channel<T>`, `std.sync.Sink<T>`, `std.sync.Receiver<T>`, `std.os.Fd`, `std.os.DirFd`, `std.ReadMap`, `std.tasks.Task<T, E>`, `std.r#test.TempDir`, `kv.KvDb`, `metrics.Registry`, `http.BoundServer`, `http.WorkerPool`.

### `Shared<T>` & `Mutex<T>` (Atomic RC, Linear)
```blood
let shared = std.sync.Shared.new_mutex<Vec<u64>>([])
defer std.sync.Shared.release_mutex(move shared)

// Inside fork { ... }, share explicitly:
let h = shared.share()
let t = fork {
    defer std.sync.Shared.release_mutex(move h)
    std.sync.Shared.with_mutex(h) { mut xs => xs.push(42) }
}
Task.join_ok(move t)
```
- For `T: Discard`: `Shared.new`/`release`, `new_mutex`/`release_mutex`, `new_atomic`/`release_atomic`.
- For linear payloads (`T: ?Discard + Portable`): `Shared.release_with(move s) { move v => ... }`, `Shared.release_mutex_with(move s) { move v => ... }`, or `Shared.try_unwrap_mutex(move s) -> Result<T, Shared<Mutex<T>>>`.
- `Shared.with_mutex` and `Mutex.with` forward `fails E` and unlock cleanly on ordinary `fail`/`?`. Re-entry or poison traps.
- `Atomic<T>` is affine (not linear).

### Linear `Vec` & Slot Swapping (`T: ?Discard`)
```blood
let fds = Vec.new_linear<std.os.Fd>()
defer Vec.drain_with(move fds) { move fd => std.sys.Fs.close(move fd) ?? () }
fds.push_linear(move fd)
```
- `Vec.new_linear<T>()`, `push_linear`, `pop_linear`, `Vec.drain_with(move v) { move x => ... }`.
- Slot replacement without `move v[i]`:
  - `std.Vec.replace(mut v, i, move x)` (`Discard`, `fails { NotFound }`)
  - `std.Vec.take(mut v, i)` (`?Discard`, `fails { NotFound }`)
  - `std.mem.replace(mut v[i], move x)` (`?Discard`, infallible O(1), traps OOB)
  - `std.mem.take(mut x)` / `std.mem.swap(mut a, mut b)`

### `match move` & Partial Reads
- Plain `match x` borrows `x`. Use `match move x` to consume a linear payload or move out of an `Option`.
- If you need both a `Copy` field and a moved struct, read the `Copy` field first (`let n = item.count`) before moving `item`.

---

## 5. Arena Allocation (`provide { std.mem.Arena }`)

```blood
provide { std.mem.Arena } {
    let scratch = std.slice.new<u8>(4096)
    // freed in bulk on block exit; uncounted by @budget(max_heap_allocs)
}
```
- Replaces retired `region { ... }`.
- Functions returning arena slices declare `needs { std.mem.Arena }`.
- Arena slices cannot escape the `provide { std.mem.Arena }` block via return, outer assignment, or loop control (`region_escape_*`).
- Do not open an unused `provide { std.mem.Arena }` (`dead_provide_arena` lint, autofixable).

---

## 6. Clone-Elimination Ladder & Silent-Clone Traps

Climb this ladder from top to bottom before writing `.clone()`:
1. **Borrow:** `view`, `get_view`, `get_view_str`, `view_of`, `keys_view`, `values_view`, `items_view`, `for_each`, `Map.push_entry`.
2. **Move / swap:** `Vec.append_move`, `into_entries`, `std.mem.{take, replace, swap}`, push + `truncate(saved)` in recursive traversals.
3. **Own a view:** `.to_owned()` / `.to_vec()`.
4. **Duplicate an owner:** `.clone()` only when both copies must stay alive.

### Silent-Clone Trap Table (Shortest Name Often Clones!)

| Clones / Allocates | Prefer (Zero-Copy / Move) | Why |
|---|---|---|
| `Vec.append_cloned(mut v, more)` | `Vec.append_move(mut v, move more)` / `append_copy` | `append_move` steals `more` in O(1) when `v` is empty |
| `Vec.slice(v, a, b)` | `v.view_of()[a..b]` / `v.slice_mut(a, b)` | `Vec.slice` allocates a new `Vec` |
| `v.get(i)` | `v.get_view(i)` or `v[i]` | `Vec.get` clones & fails `NotFound` (`std.buf.get` borrows & traps) |
| `v.find(p)` | `v.find_index(p)` or `for x in v` | `find` clones matched element |
| `v.filter(p)` | `v.retain(p)` or `for` loop | `filter` clones every kept item |
| `Map.get`, `get_str`, `lookup*` | `m.get_view(k)`, `m.get_view_str(k)` | `get`/`lookup` clone value on hit (`get(k) ?? d` still clones on hit!) |
| `Map.keys/values/entries` | `keys_view()`, `values_view()`, `values_view_mut()`, `for_each`, `into_entries()` | `keys`/`values`/`entries` clone into new `Vec` |
| `OrderedMap.get`, `key_at`, `value_at` | `get_view(k)`, `key_view_at(i)`, `value_view_at(i)`, `for_each`, `into_entries()` | All short names clone |
| `Set.items()` | `s.items_view()` or `s.for_each` | `items()` clones into `Vec` |
| `std.json.Value.get/at` | `Value.get_view(k)` / `Value.at_view(i)` or `std.json.Cursor` | `Value.get` clones entire matched JSON subtree |
| `let tail = s[a..b]` | `let tail: view str = s[a..b]` | Without `: view str`, `s[a..b]` may allocate an owned `str` (`> 23B`) |
| `b.to_str()?.clone()` | `b.to_str()?` or `Bytes.into_str(move b)?` | `to_str()` already owns; `into_str` is zero-copy |
| `v.remove(0)` in loop | `VecDeque.pop_front`, `for x in move v`, or `v.reverse()` + `pop()` | `remove(0)` is O(n) (`remove_front_in_loop` lint) |

- **Borrowed keys:** `contains`, `contains_str`, `contains_bytes`, `remove`, and `shift_remove` already borrow their key — never `.clone()` keys passed to them.
- **Byte-slice lookup in `Map<Vec<u8>, V>`:** use `m.index_of_slice_opt(slice)` + `with_value_mut` to avoid allocating a temporary `Vec<u8>`.
- **Never stamp `// hand:` comments** on clones.
