# Blood Language Reference (Syntax, Types, Traits, Closures, Control Flow & Visibility)

## Table of Contents
1. [Files, Namespaces, Comments & Formatting](#1-files-namespaces-comments--formatting)
2. [Keywords, Contextual Words & Punctuation](#2-keywords-contextual-words--punctuation)
3. [Literals, Numbers, Arithmetic & Conversions](#3-literals-numbers-arithmetic--conversions)
4. [Operator Precedence](#4-operator-precedence)
5. [Strings, Interpolation, Raw, Block & Tagged Strings](#5-strings-interpolation-raw-block--tagged-strings)
6. [Compound Types, Structs, Enums & Refined Types](#6-compound-types-structs-enums--refined-types)
7. [Functions, Generics, Traits & Impls](#7-functions-generics-traits--impls)
8. [Closures & Function Types](#8-closures--function-types)
9. [Control Flow & Concurrency Expressions](#9-control-flow--concurrency-expressions)
10. [Visibility & Sealing Rules](#10-visibility--sealing-rules)

---

## 1. Files, Namespaces, Comments & Formatting

- **Store-backed modules:** `.blood` files belong to a package. `namespace a.b` applies until the next `namespace` declaration or EOF (trailing `;` is unnecessary and stripped by `blood rewrite --pass namespace-semicolon`).
- **No imports:** Use qualified dot paths (`std.text.join`, never `::`) or bare `@prelude` names.
- **The 24 `@prelude` names:**
  - Structural markers: `Copy`, `Clone`, `Discard`, `Storable`, `Portable`, `Shareable`
  - Traits: `Show`, `Eq`, `Ord`, `Hash`, `Default`
  - Types & errors: `Option`, `Result`, `Ordering`, `Vec`, `Box`, `Map`, `Set`, `NotFound`, `Malformed`, `Atomic`, `Mutex`, `Shared`
  - Services: `Arena` (`std.mem.Arena`), `Gen` (`std.Gen`)
  - Scalar primitives (`u8`, `u16`, `u32`, `u64`, `i8`, `i16`, `i32`, `i64`, `f16`, `f32`, `f64`, `bool`, `str`) are prelude words, not reserved keywords.
- **Comments & shebang:**
  - `//` line comment to end of line.
  - `///` doc comment attached to the immediately following definition or member; must start on its own line and have a target.
  - `/* ... */` block comments are **refused** (`syntax_error`).
  - Optional UTF-8 BOM and `#!` shebang allowed only at byte 0 (`#!/usr/bin/env blood` runs `blood run --dev <file.blood>`).
- **Statement boundaries:**
  - Semicolons `;` are optional; prefer one statement per line without trailing `;`.
  - Empty block `{}` parses as `{ () }`.
  - Line-leading tight `-x` or `|x| ...` starts a new statement; put a space (`- x`, `| x`) to continue a binary operator across lines.
  - Naming: `UpperCamelCase` for types, variants, traits, services, layers; `snake_case` for functions, locals, fields, modules; `kebab-case` for app folders/packages.

---

## 2. Keywords, Contextual Words & Punctuation

- **Reserved keywords (29):**
  `_`, `namespace`, `priv`, `fn`, `struct`, `enum`, `const`, `test`, `requires`, `ensures`, `view`, `mut`, `move`, `let`, `if`, `else`, `match`, `loop`, `for`, `recur`, `continue`, `while`, `return`, `break`, `region`, `self`, `Self`, `true`, `false`
  - `region`, `recur`, `test` require raw escapes `r#region`, `r#recur`, `r#test` when used as identifiers or field names (including in literals and patterns).
  - `mut` and `move` are forbidden even after `.`; `Self` cannot be declared as a type name even as `r#Self`.
  - Max identifier length: 128 ASCII bytes (`[A-Za-z_][A-Za-z0-9_]*`).
- **Expression heads (11):** `assert`, `fail`, `try`, `provide`, `scope`, `fork`, `all`, `race`, `quote`, `race_ok`, `with_timeout` (usable as ordinary names when not opening `{` or `(`).
- **Type heads (5):** `dyn`, `buf`, `simd`, `String`, `Substring` (`buf`/`simd` are type heads before `<`; `String`/`Substring` are refused legacy names).
- **Contextual words (23):** `is`, `as`, `in`, `where`, `from`, `needs`, `fails`, `catch`, `extern`, `service`, `layer`, `bundle`, `default`, `trait`, `impl`, `type`, `linear`, `defer`, `copy`, `errdefer`, `shareable`, `pub`, `prop`.
- **Compound assignments:** `+=`, `-=`, `*=`, `/=`, `%=`, `|=`, `&=`, `^=`, `<<=`, `>>=`. No `+%`/`-%`/`*%` wrapping operators; no `_ = expr` (write `let _ = expr`).

---

## 3. Literals, Numbers, Arithmetic & Conversions

- **Integers:** decimal, `0x`/`0X`, `0o`/`0O`, `0b`/`0B`, `_` separators (never trailing before suffix). Suffixes: `u8`, `u16`, `u32`, `u64`, `i8`, `i16`, `i32`, `i64`. No `usize`/`isize`. Unsuffixed literals infer from context; unconstrained literals fail with `untyped_literal`.
- **Floats:** `1.0`, `1e3`, `1.2_f64`; suffixes `f32`, `f64` (`f16` exists as a scalar/SIMD lane type without a literal suffix).
- **ASCII char literals:** `'a'`, `'\n'`, `'\r'`, `'\t'`, `' '`, `'\0'`, `'\''`, `'\\'`. ASCII only (`<= 127`), inferred as integer (`let b: u8 = ','`). No `b'x'`.
- **Byte & C string literals:** `b"AB\x00"` lowers to `[u8; N]` (auto-borrows to `[u8]`, no `$` interpolation). `c"..."` produces `std.ffi.CStr`.
- **Checked arithmetic (dev AND release):**
  - `+`, `-`, `*`, unary `-`, `MIN / -1`, `MIN % -1`, `/ 0`, `% 0`, and `<<`/`>>` with `rhs >= bit_width` trap (`integer_overflow`, `division_by_zero`, `shift_out_of_bounds`).
  - `/` truncates toward zero; `%` takes LHS sign; `>>` is arithmetic on signed, logical on unsigned.
  - `@overflow(wrap)` on a `fn` wraps `+`, `-`, `*`, unary `-` and masks shift counts; `/ 0` and signed `MIN / -1` / `MIN % -1` **still trap**.
  - Per-op methods: `checked_add`/`checked_div` (fail `std.Overflow`/`std.DivByZero`), `wrapping_add`, `saturating_mul`, `rotate_left`/`rotate_right`, `reverse_bits`, `swap_bytes` (unsigned only).
- **Implicit widening (only 2 rules, unsigned `u8..u64` only):**
  1. Comparisons (`== != < <= > >=`) zero-extend the narrower unsigned operand.
  2. Shifts (`<<`, `>>`) with unsigned LHS zero-extend a narrower unsigned shift count.
  - Arithmetic, bitwise `& ^ |`, and signed types never widen implicitly.
- **Conversions (no `as` cast):**
  - `x.to_u64()`, `x.to_i32()`, `x.to_u8()`, `x.to_f64()`:
  - **Int-to-int:** unchecked, never traps; narrows by keeping low bits, widens by source signedness (signed sign-extends, unsigned zero-extends). Clamp signed values before converting to unsigned (`std.num.max(n, 0).to_u64()`).
  - **Float-to-int:** truncates toward zero, saturates to destination bounds, `NaN -> 0`, never traps (`to_i32_sat`/`to_u32_sat` aliases).

---

## 4. Operator Precedence

From tightest to loosest:
1. Unary prefix: `-x`, `!x`, `~x`
2. `*`, `/`, `%` (left)
3. `+`, `-` (left)
4. `<<`, `>>` (left)
5. `&` (left)
6. `^` (left)
7. `|` (left)
8. `<`, `<=`, `>`, `>=` (left; dispatches `std.Ord`)
9. `==`, `!=` (left; dispatches `std.Eq`)
10. `is` (postfix pattern test; tighter than `&&`, `||`, `??`)
11. `&&` (left)
12. `||` (left)
13. `??` (right-associative: `a ?? b ?? c` == `a ?? (b ?? c)`)
14. `=` and compound assignments (right)

Only `==`/`!=` (`Eq`) and `< <= > >=` (`Ord`) dispatch through traits. Arithmetic and bitwise operators are non-overloadable built-ins.

---

## 5. Strings, Interpolation, Raw, Block & Tagged Strings

- `str` is valid UTF-8 with 23-byte inline SSO. No `+` concatenation: use `s.push(t)`, `std.text.Builder`, or interpolation.
- **Interpolation:**
  - `"hi $name (${u.age + 1})"` — `$name` requires `std.Show` and stops at non-ident characters (`"$u.age"` interpolates `u` then literal `".age"` — write `"${u.age}"`).
  - `$scope`, `$in`, `$view`, `$self`, `$_x` work; bare `$_` and reserved keywords (`"$if"`, `"$true"`) are refused (write `"${true}"` / `"${r#if}"`).
  - Escape literal `$` with `$$` (not `\$`). `$` before non-ident/non-`{` is literal (`"$5"`).
- **Raw strings:** `r"..."`, `r#"..."#` (no escapes, no interpolation).
- **Block strings:** `"""` requires a newline right after opening `"""`, strips common indentation up to the closing `"""` column, and **still interpolates**.
- **Tagged strings:** `sql"SELECT * FROM t WHERE id = $id"`, `html"<p>$text</p>"` lower to `<tag>.begin(holes, static_bytes)` / `lit` / `finish` where `begin` carries `@interpolator`.

---

## 6. Compound Types, Structs, Enums & Refined Types

- **Built-ins:** scalars, `bool`, `str`, `()`, `[T]` (slice), `[T; N]` (fixed array, `N` is a `u32` literal), `(A, B)` (tuple, `.0`/`.1`), `buf<T>`, `simd<lane, width>` (`1 <= width <= 64`), `view T`, `fn(A) -> B`, closure `A -> B`. (`dyn Trait` is refused.)
- **Literals & comprehensions:**
  - `[]` creates empty typed `Vec`, `Map`, or `Set` (`[:]` refused).
  - `[x; N]` repeats a `std.Copy` value.
  - Comprehensions: `[x * 2 for x in xs]` and `[x.name.clone() for x in xs if x.ok]`.
  - Auto-borrowing: `[T; N]`, `str`, `Vec<T>`, `std.bytes.Bytes` auto-borrow to read `[T]`/`[u8]`; `mut [T; N]` coerces to `mut [T]`.
  - Range slicing: `a[i..j]`, `a[..j]`, `a[i..]`, `a[..]` (`[u8]` has no `.slice()` method).
- **Structs:**
  ```blood
  pub struct Line {
      pub sku: str
      pub qty: u64 = 1
  }
  let a = Line { sku: "x" }          // uses default qty = 1
  let b = Line { qty: 2, ..a }       // moves non-Copy fields from `a`
  let c = Line { sku, qty: 0 }       // field shorthand
  ```
  - Trailing labeled arguments fill a single trailing struct param: `list("ab", offset: 5)` == `list("ab", .{ offset: 5 })`. Labels never name individual function parameters.
  - Self-recursive structs are refused; break cycles with `Vec<T>` or `Box<T>` (not `Option<Self>`).
- **Enums (Rules P & P′):**
  ```blood
  @derive(Copy, Eq)
  pub enum Shape { Empty, Pt(u64, u64), Note { tag: str, score: u64 = 0 } }
  ```
  - Must have `>= 1` variant. Recursive enums are supported via uniquely owned heap cells.
  - **Rule P (positional variants):** `Shape.Pt(3, 4)` or `.Pt(3, 4)`. No `..` in positional patterns — write `.Pt(a, _)`.
  - **Rule P′ (single-field named variants):** sole field takes position 0 in expressions and patterns: `.Some(x)`, `.Ok(x)`, `.Err(e)`. Multi-field named variants require braces: `.Note { tag: "a", score: 1 }`. Unit variants take neither parens nor braces: `.None`, `.Empty`.
  - In expressions, bare `Some(x)`/`None`/`Ok(x)`/`Err(e)` are refused (`unbound_name`); always write `.Some(x)` or `Option.Some(x)`. In patterns, `.Some(v)`, `Option.Some(v)`, and bare `Some(v)` all work.
- **Refined types (no transparent type aliases):**
  ```blood
  pub type Percent = u64 where self <= 100
  ```
  - Bare `type X = T` without `where` is refused; use a wrapper `struct X { pub raw: T }`.
  - `Percent(n)` traps if broken; `Percent.check(n) -> Option<Percent>`. Unsigned literals and path-guarded values (`if n <= 100 { Percent(n) }`) are proved statically.
  - `@derive` is refused on refined types; write `impl` by hand.

---

## 7. Functions, Generics, Traits & Impls

- **Signature order:**
  ```blood
  pub fn f<T: Eq + Show>(x: T, mut out: Vec<u64>, n: u64 = 1) -> view str
      from { x }
      needs { std.sys.Clock }
      fails { std.NotFound }
      requires n > 0
      ensures { r => !r.is_empty() }
  { ... }
  ```
- **Companion methods:** `pub fn Line.total(l: Line) -> u64` is callable as `line.total()` or `Line.total(line)`.
- **Default parameters:** Trailing only on `fn` and `trait`; only a trailing closure or `@caller` param may follow defaulted params; forbidden on `mut`, `@caller`, or `@intrinsic` params.
- **`@caller`:** Only on the final parameter of a `fn`, typed as read `std.Site` (compiler-filled call site).
- **Generics & implicit `Discard`:**
  - Inline bounds only (`<T: Eq + Hash>`); **no `where` clause on functions**.
  - Trailing default type args (`<T = u64>`) allowed on `struct`, `enum`, `trait` (not `fn`/`impl`).
  - On `fn`, `impl`, and `trait`, bare `<T>` implicitly requires `std.Discard` (writing `<T: Discard>` is rejected as redundant). Use `<T: ?Discard>` to accept `linear` types.
  - On `struct`/`enum`, bare `<T>` has NO implicit `Discard` (`?Discard` rejected; `<T: Discard>` opts in).
- **Traits & Impls:**
  - Traits are **strictly pure**: `needs` on a `trait` op or `impl` is refused (`old_syntax`). Traits may declare `fails` and default method bodies.
  - No associated types, no generic trait methods, no `dyn Trait`.
  - Orphan impls, overlapping impls, and blanket `impl<T> Trait for T` are rejected (`impl<T> Trait for Vec<T>` is valid).
  - Structural marker traits (`Copy`, `Clone`, `Discard`, `Storable`, `Portable`, `Shareable`) cannot be manually implemented.
  - Detached derive stub: `@derive impl Trait for Type;`.

---

## 8. Closures & Function Types

- **Canonical brace closures (`v0.0.17`+):**
  - `{ x => x + 1 }`, `{ a, b => a + b }`, `{ (x: u64) -> u64 => x + 1 }`, `{ () -> u64 => 42 }`.
  - Explicit `-> R` requires parenthesized params; parenthesized params without `-> R` (`{ (x) => ... }`) are refused.
  - Same-line trailing closure: `xs.filter { x => x.ok }`, `v.row("bar", gap: 8.0) { v => ... }`. A newline before `{` does NOT attach.
  - Zero-arg: `retry() { work() }` or `retry { => work() }`; argument position `{ => work() }`. Bare `retry { work() }` is refused.
  - **Header rule:** In `if`, `while`, `for`, `match` headers, parenthesize brace closures: `if xs.any({ x => x > 0 }) { ... }` or `if (xs.any { x => x > 0 }) { ... }`.
  - Parameter modes: unannotated `{ v => ... }` inherits `mut` from expected param type; explicit `: T` is read-only unless `{ mut x: T => ... }`; `move` is always explicit (`{ move x: T => ... }`).
- **Types:**
  - Closure param types: `A -> B` (right-associative), `() -> R`, `(A, B) -> R`, `((A, B)) -> R` (tuple), `(mut T) -> R`, `(move T) -> R`, `A -> B from { x } fails E`.
  - Stored / returned function pointers: `fn(A) -> B` (must have **zero captures**, no `needs`, no `fails`, no `requires`).
  - Legacy `|x| expr` and `|A| -> B` still parse, but prefer brace closures and `A -> B`.

---

## 9. Control Flow & Concurrency Expressions

- **`if` / `else if` / `else`:** Expression; supports deep chains.
- **`match`:** Exhaustive expression; `pat [if pure_guard] => expr`; tuple scrutinees `match (a, b)`, `|` alternatives, struct/variant `{ a, .. }`. **No slice patterns (`[a, ..rest]`) and no range patterns (`0..10`).** Pattern guards must be pure and read-only.
- **`is`:** `expr is pat`; binds payload in true branch and RHS of `&&` (`if x is .Some(v) && v > 0`), or RHS of `||` after `!` (`!(x is .Some(v)) || ...`). Binds tighter than `??`. No tuple scrutinee in `is`. For named linear locals, use `if move x is .Some(v)`.
- **`let`, `let-else`, `let assert`:**
  - `let x = 0` is mutable by default (`let mut` is refused).
  - `let .Some(v) = x else { return }` — `else` branch must diverge.
  - `let assert .Some(v) = x` — desugars to `let .Some(v) = x else { assert false }`.
- **`for`:** `for i in 0..n`, `for i in 1..=n`, `for x in xs` (borrow), `for x in mut xs` (in-place edit; forbids aliasing `xs`), `for x in move xs` (consumes `Vec`). Walks ranges, arrays, slices, `Vec`, `std.Iter` (**not `Map`**). Optional `else { ... }` runs if loop finishes without `break val` (required when `break val` yields a value).
- **`while`:** `while cond { ... }` and `while expr is Pat { ... }`.
- **`loop` (stateful tail-loop):**
  ```blood
  let sum = loop (i: u64 = 0, acc: u64 = 0) {
      if i > n { break acc }
      continue(i + 1, acc + i)
  }
  ```
  `continue(...)` passes every state variable in order; stateful loops cannot fall through; loops with no `break`/`return` are refused (`infinite_loop_without_type`; use `while true { ... }` if truly diverging).
- **Structured concurrency:** `scope`, `scope(max_concurrency = N)`, `fork`, `all`, `race`, `race_ok`, `with_timeout(d)` (see `references/concurrency-and-testing.md`).

---

## 10. Visibility & Sealing Rules

- **Mark every item and struct field explicitly:** `pub` for exports, `priv` for internals. Bare top-level items currently parse as public (planned flip to private-by-default), and binary packages lint test-only bare/`pub` functions with `unwired_export`.
- **Same-package uniqueness:** One `p.helper` per package regardless of `pub`/`priv`.
- **Free `priv fn`:** Visible in its declaring file AND by bare short name in sibling files of the same package and namespace. Qualified `p.helper()` works only in its declaring file.
- **Associated `priv fn Type.method`:** Visible **only in its own file** — never from sibling files even in the same namespace. Use a free `priv fn` when sibling files (like `*_tests.blood`) need access.
- **`priv` struct fields:** Construction, struct updates (`..old`), struct patterns, writes, and `mut` borrows are restricted to the type's home (same package & namespace/companion). Plain reads may cross namespaces within the same package, never across user packages (`sealed_field_read`).
- **`linear struct` / `linear enum` sealing:** Construction, variant calls, and destructuring patterns are **sealed whole** to the type's exact home (same package + exact namespace), even if all fields are `pub` (`privacy_violation` / `sealed_field_write`).
