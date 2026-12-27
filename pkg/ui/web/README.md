# ui.web

Reusable browser host adapter for `ui.App` (`namespace ui.web`; `caps: []`, depends on `ui`, `ui.authority`, `ui.doc`, and `abi`). Provides a zero-import, growable 12-plane frame snapshot, accessibility projection, portal placement, and input/edit bridge alongside browser JavaScript modules.

## Key files

- `package.blood` — package manifest
- `surface.blood` — Blood-side `Surface` over headless `ui.Scene` and `ui.Window`, exposing `FrameHeader` and plane reads
- `surface_tests.blood` — Blood unit tests
- `js/abi.js`, `js/abi_check.js` — JS wire contract and drift check against `pkg/ui` and `surface.blood`
- `js/window.js`, `js/host.js` — WebAssembly window loader (`openWindow`), scheduling, overlay canvas, and host entry (`start`)
- `js/render.js`, `js/editor.js`, `js/trap.js` — quad/label renderer, UTF-16/UTF-8 DOM editor bridge, and wasm32 trap decoder
- `js/window_render_test.js` — standalone JS regression suite (`bun pkg/ui/web/js/window_render_test.js` or `node`)

## Custom fonts

The renderer uses `system-ui` by default. To use custom font families (e.g. Inter, Barlow SemiCondensed), register them for user face slots (`ui.FACE_USER` and above, i.e. 16–255).

**Host page (HTML/JS):**

```html
<style>
  @font-face {
    font-family: 'Inter Variable';
    src: url('./inter.woff2') format('woff2');
    font-weight: 100 900;
  }
</style>
<script type="module">
  import { start } from './host.js'
  import { FACE } from './abi.js'
  start({
    fonts: [
      { face: FACE.user, family: '"Inter Variable", sans-serif', weight: 400 },
    ],
  })
</script>
```

**Blood app:**

```blood
v.text("title", "Hello", v.style(ui.Style {
    font: ui.Font.sized(20.0, ui.FACE_USER)  // uses the registered Inter font
}))
```

The `Surface.font(face, spec, weight)` method on the Blood side stores the registration with replace semantics (re-registering the same face updates it). Use `Surface.clear_font(face)` to remove a registration. Query via `Surface.font_count()`, `Surface.font_at()`, and `Surface.font_name()`.

Weight is a CSS numeric weight in `0..=900`; `0` inherits the slot default. Family names are limited to 256 UTF-8 bytes (`MAX_FONT_FAMILY_BYTES`).

See `tools/ui-preview/fonts-example.html` for a complete working example.

## Check & test

```sh
blood check pkg/ui/web/
blood test pkg/ui/web/
```
