# Blood Native UI (`pkg/ui`), Web UI (`pkg/ui/web`), Terminal UI (`pkg/tui`) & `pkg/terminal`

## Table of Contents
1. [Architecture & Manifest Setup](#1-architecture--manifest-setup)
2. [Native GPU UI (`pkg/ui` & `pkg/ui/app`)](#2-native-gpu-ui-pkgui--pkguiapp)
3. [Motion, Text Fields, Editors & Headless UI Testing](#3-motion-text-fields-editors--headless-ui-testing)
4. [Terminal UI (`pkg/tui`) & Low-Level `pkg/terminal`](#4-terminal-ui-pkgtui--low-level-pkgterminal)

---

## 1. Architecture & Manifest Setup

- **`pkg/ui`:** Retained GPU-drawn UI for desktop (macOS Metal/AppKit/CoreText, Linux Wayland/XCB/wgpu-native v29/Vulkan/HarfBuzz/FreeType/Fontconfig, Windows Win32/DirectComposition/D3D12/DirectWrite), iOS (`ui.ios.Surface<Msg>`), Android (`pkg/ui/android`), and Web (`pkg/ui/web` 12-plane WASM adapter).
- **`pkg/tui`:** Whole-cell integer retained-frame terminal UI built over slab-free `pkg/terminal` (zero `pkg/ui` GPU dependency).
- Both share `pkg/ui/tokens`.

### Manifest for a Desktop `pkg/ui` App
```blood
deps: [
    Dep { name: "ui", source: .Blood, allow_ffi: true, allow_callbacks: ["blood_ui_live_relayout_cb"] }
    Dep { name: "ui.app", source: .Blood, allow_ffi: true }
]
```
Add `Dep { name: "motion", source: .Blood }` only if naming `motion.*` directly. `.Dark` / `.Light` theme tokens work without explicitly adding `ui.tokens`.

---

## 2. Native GPU UI (`pkg/ui` & `pkg/ui/app`)

### Complete Minimal App
```blood
namespace app

@derive(Copy, Eq) pub enum Msg { Flip }
@derive(Copy) pub struct Prefs { pub checked: bool = false }

fn draw(s: Prefs, mut v: ui.View<Msg>) {
    v.col("root", ui.Box { gap: 8.0 }) { mut v =>
        ui.kit.switch(mut v, "s", "Enabled", s.checked, .Flip, .Dark)
    }
}

fn on(mut s: Prefs, move msg: Msg, mut _cmds: ui.Cmds<Msg>) {
    match move msg { .Flip => s.checked = !s.checked }
}

pub fn main() -> u8 {
    provide { ui.WindowHost } { ui.app.run("Prefs", 320.0, 200.0, Prefs {}, draw, on) }
}
```
- **Callback signature note:**
  - `ui.app.run(title, w, h, move state, draw, on) -> u8` (`0` = clean, `2` = open failed) passes `mut cmds: ui.Cmds<Msg>` to `on`.
  - Low-level `ui.run` passes `move cmds: ui.Cmds<Msg> -> ui.Cmds<Msg>`.
  - Use an **inline closure** for `draw` or `on` when calling a function with `needs { ... }` (callback types cannot declare `needs`).
- **Multi-window:** `ui.app.Runner.open<WinId, Msg>()`, `defer r.close()`, `r.next(mut state, shell, draw, update) -> bool`.
- **Mobile / Web / manual loop:** `ui.App<Msg>` + `ui.dispatch(mut w, mut app, msg)`; outside `on`, call `w.invalidate()`.

### Containers, Leaves, `Box` vs `Style` & Colors
- **Containers (`defer`-scoped trailing blocks):**
  - `v.col`/`row`/`stack`/`scroll(key, ui.Box { .. }) { mut v => ... }`
  - Indexed `row_ix`/`col_ix`, auto-keyed `vstack`/`hstack`/`zstack` (`_box`), borrowed-context `*_ctx`
  - `grid(key, box, cols)` (`.Fixed`/`.Fr`/`.Auto`), `list(key, box, at)` (`VList` uses 1/64-pt units via `ui.engine.units(pt)`)
  - Memoized `col_rev`/`row_rev` (skips capture around `v.canvas` or live text fields)
  - Primitive `open_*` groups require an immediate `defer v.end(move g)` and direct `body(mut v)`.
- **Leaves:** `v.text`, `button`, `label`, `toggle`, `field`/`text_field`, `editor`, `image`, `icon`, `canvas`, `rect` (`*_styled` variants exist for unstyled leaves except `field`/`text_field`); `v.on_click(move msg)`, `v.key(key, mods, msg)`, `ui.key("a").child("b")`.
- **`ui.Box` (layout-only):** defaults to **`w: .Fill, h: .Hug`** (contrast `tui.Box` below!), `gap`, `align`, `justify`, `pad = ui.Insets.unset()`, `style` (`Box.pad` overrides `Style.pad`; use `h: .Fill` to fill vertically).
- **`ui.Style` (`@derive(Eq, Hash, Copy)`):** owns `pad`, `bg`, `hover_bg`, `pressed_bg`, `border`, `color`, `font`, `radius`, `corners`, `opacity`, `clip_children`, `transition`, `overlay` (`overlay: true` defaults `blocks_input: true`).
  - `pressed_bg` wins on press or keyboard focus-visible (falling back to `hover_bg`). Setting explicit `bg: .Some(c)` disables auto-tinting; there is no `hover_color`/`hover_border`.
  - Inline `style: v.style(...)` for single use, hoist `let st = v.style(...)` outside loops when reused, and **never cache a `StyleId` across frames** (use `Scene.intern_style` outside `draw`).
- **`ui.Color`:** stores linear RGBA — always blend in encoded sRGB via `Color.over_srgb` / `Color.mix_srgb` (`with_alpha`/`scale_alpha`), never linear channel interpolation.
- **Measurement:** use `v.measure_text` / `v.measure_bytes`; never access `Window.core.fb` or `sh.a11y_*`.

---

## 3. Motion, Text Fields, Editors & Headless UI Testing

- **`ui.Cmds`:** `push`, `send`, `after`, `focus`, `animate`, `quit`, `fullscreen`.
- **Motion:** `Style.animate`, `transition`, `fade_enter`/`fade_exit`, `snap_children`, `v.spring_size()`, `v.spring(name, target, token)`, `slide_text`, `shared(tag)`; respect accessibility via `w.prefer(.Full | .Reduced | .Instant)`.
- **Text fields & multiline editors:**
  - Simple: `v.field(key, label, value, spec, send)` (`ui.FieldSpec`).
  - Full: `ui.TextField` + `v.text_field(key, label, f, spec, send)` + `f.apply_change(change)`.
  - Multiline: `v.editor(key, label, s: SharedDocument, owner)` / `v.editor_in`; `Scene.{edit_document, mark_document, reconcile_document}`.
- **Headless testing:** `ui.FakeShell {}`, `ui.Window.headless(.Dark)`, `ui.OutlineText {}`. For zero-alloc steady-state assertions, warm two frames + `invalidate()` before checking `std.perf.heap_allocs() == before`.

---

## 4. Terminal UI (`pkg/tui`) & Low-Level `pkg/terminal`

### `pkg/tui`
- **Builders (`defer`-scoped trailing blocks `{ v => ... }`):** `v.col`, `v.row`, `v.box`, `v.scroll`, `v.overlay`, `v.rich`, plus `v.keyed` / `v.indexed`.
- **`tui.Box` defaults:** **`width: .Hug, height: .Hug, align: .Stretch`** (omit empty `tui.Box {}`).
  - Layout containers need no key. However, if `focusable: true` or `hover_background` is set on a dynamic container, use `*_keyed` so identity doesn't shift by position.
  - `v.scope_hovered()` returns `false` directly under `keyed`/`indexed` (use `v.is_hovered(v.child_id(k))` or `is_hovered_exact`).
  - Stateful leaves (`v.scroll`, `v.overlay`, `v.button`, `v.canvas`) require `key: str`.
- **Leaves & safety:** `text`, `text_untrusted` (**always use for external/untrusted strings**), `span` (inside `v.rich`), `button`, `canvas`, `input_box`, `tui.text_input`. `v.on_click`, `v.on_hover`, `v.on_backdrop_click` (overlay-only).
- **Kit & Virtual Lists:** `tui.kit.{panel, card, status_bar, key_hints, tabs, modal, confirm_dialog, toast, table_*}`; `tui.VList.new(cap)` (`push`, `prepend`, `set_height`, `visible_range(viewport_h, overscan)` -> mount inside `v.scroll` with `vr.offset_y - vr.first_y`).
- **Runtime & Testing:** `tui.Runtime.new<Msg>(cols, rows, theme, caps, cfg)` + `tui.run(...)`; headless testing with `tui.TestApp<Msg>`.
- **Terminal text safety:** `terminal.has_term_hazard(s)`, `terminal.sanitize(s)`, `s.str_width()`, `ui.tokens.fit(s, w, .Middle)`, `ui.tokens.wrap_break(...)`.

### `pkg/terminal`
- `terminal.Screen.new(look, cols, rows)`.
- Call `u.keys_from_start()` before each read, drain `u.read_event(input)` until `terminal.Event.None`, sleep with `u.wait_deadline(app_deadline)`.
- Call `let n = u.present(rev)` (returns `0` if unchanged), then `h.show(mut u, n)` each frame.
