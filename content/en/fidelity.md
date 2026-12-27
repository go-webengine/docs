---
title: "Fidelity"
weight: 40
---

# Fidelity {#fidelity}

An honest account of what the renderer matches in a browser and what it does not.
The authoritative, per-page and per-phase assessment (five live pages, committed
golden PNGs, before/after deltas) lives in the engine's
[`FIDELITY.md`](https://github.com/go-webengine/engine/blob/main/FIDELITY.md), and
the measured-vs-Chrome numbers in
[`bench/REPORT.md`](https://github.com/go-webengine/engine/blob/main/bench/REPORT.md).

## Measured vs headless Chrome {#measured-vs-headless-chrome}

Windowed SSIM (`1.0` = identical) over the common top-left region at 1024px width;
`speed×` = `chrome_ms / webengine_ms` (>1 = webengine faster). Timings include the
live network fetch, so they vary run to run.

| URL | SSIM | pixdiff % | speed× | note |
|-----|-----:|----------:|-------:|:-----|
| example.com/ | **0.831** | 5.6 | 18.3 | near-parity; its JS cross-fade is not modelled |
| en.wikipedia.org/wiki/Go | 0.417 | 30.3 | 1.6 | live article; JS and rate-limited thumbnails |
| pkg.go.dev/net/http | 0.716 | 11.3 | 0.8 | large computed page |
| go.dev/blog/ | 0.700 | 16.6 | 0.45 | slower than Chrome |
| react.dev/ | 0.725 | 33.0 | 1.3 | SPA; hydration fails, so the static fallback renders |
| news.ycombinator.com/ | 0.615 | 13.7 | 1.75 | table layout; rotating front page |
| developer.mozilla.org/…/CSS | 0.606 | 18.1 | 3.3 | docs layout |
| github.com/golang/go | 0.637 | 14.2 | 2.0 | live repository counters |
| tailwindcss.com/ | 0.724 | 12.2 | 0.5 | sponsor carousel rotates; slower |
| caniuse.com/ | 0.660 | 18.0 | 0.8 | data grid |

Mean SSIM over the ten pages is **≈ 0.66**. Summed over the run, webengine took
26.1 s and headless Chrome 26.3 s, so overall time is at parity, but the per-page
spread is wide. The Wikipedia number is confounded by runtime JS chrome and by
rate-limited image thumbnails.

## Works today {#works-today}

- **Full box-model layout**: block/inline flow, floats + clear, flexbox, CSS
  grid, tables (with `vertical-align` on cells; a `display:block` table keeps
  its grid, CSS 2.1 §17.2.1, engine v0.45.10; `width: min-content | max-content |
  fit-content`), `position`
  (relative/absolute/fixed/sticky), margin collapsing, greedy word-wrap, multi-column
  layout.
- **Size of images and canvases** (engine v0.55.0): a `<canvas>` is laid out at the
  size its attributes give its bitmap, 300×150 by default. A `display:block`
  image or canvas with an auto width uses its natural width, so `margin:auto`
  centres it, and its padding, borders, `box-sizing`, `min-width` and `max-width`
  count. It gets that same size as a float, a flex or grid item, an absolute box
  or in a table cell.
- **Table rows** (engine v0.55.1): a cell whose `height` is smaller than its
  content makes the row grow, instead of running over the next one.
- **Block-level form controls** (engine v0.55.1): a control with a set width or
  height fits the content box of its element.
- **Effects on block-level pictures and form controls** (engine v0.55.15):
  `filter` on a picture, `position: relative` and `sticky` offsets on both, and
  the background and border of a control are applied once. Earlier versions
  applied them to the box and again to its content.
- **Effects and lists**: `translate`/`rotate`, `filter`, `backdrop-filter`,
  `mask-image` (a single `url()` mask). `ul`/`ol` list markers are generated in
  layout as a `::marker` box, so every backend gets them as text (the raster
  canvas, the vector PDF, go-pdfkit/html2pdf): `list-style-type` `disc`,
  `circle`, `square`, `decimal`, `decimal-leading-zero`, `lower-`/`upper-alpha`,
  `lower-`/`upper-roman`, a `<string>` and `none`; `list-style-position`
  `outside`/`inside`; `::marker` colour, font and `content`; HTML `start`,
  `reversed`, `value` and `type` (engine v0.18.0).
- **Generated content and counters**: `::before`/`::after` with strings,
  `counter()` and `counters()`; `counter-reset` (with `reversed()`),
  `counter-increment`, `counter-set`, scoped and inherited per CSS Lists 3, and
  the implicit `list-item` counter. CSS escapes (`"\2022\00a0"`, `.\31 0`) are
  decoded in every string, identifier and selector.
- **CSS**: cascade + specificity (inline > id > class > tag) + inheritance;
  `var()` custom properties; `@media` width queries; **dark-mode**
  (`prefers-color-scheme`); external `<link>` stylesheets; UA defaults.
- **Selectors**: tag/class/id/compound, descendant + child + **sibling (`~`/`+`)**
  combinators, **`:checked`**, **`:not()`** (the checkbox-hack that collapses
  MediaWiki dropdowns); unmodelled selectors reduce rather than drop the rule.
- **Colour & decoration**: named/`#rgb`/`#rrggbb`, modern `rgb()`/`hsl()`,
  `background-color`, **linear/radial gradients** (with `background-size`,
  `background-position` and `background-repeat`, engine v0.45.10), `background-image: url()`,
  border + **border-radius**, **box-shadow**, group **opacity**.
- **Text**: anti-aliased proportional text with **real bold and italic** faces
  (no faux-bold); serif / sans / mono; complex scripts (Cyrillic, Vietnamese, …);
  `white-space: pre`; the raster painter draws text at the exact size with a
  fractional pen and quarter-pixel glyph origins, so word positions agree with
  Chrome to within half a pixel (v0.45.12); the generic monospace has Go Mono
  bold, italic and bold italic (v0.45.12); **variable fonts** drawn at each `font-weight` through
  their `wght` axis (v0.45.10; the bundled Inter and Lora regulars too, so 300
  and 500 are their own weights); the `font` shorthand (v0.45.11). The `render`
  CLI with `-file` uses the file's directory as its base, so a relative
  `@font-face` font beside it loads.
- **OpenType features** (engine v0.53.0): `font-variant-numeric` and
  `font-feature-settings` apply to measurement, raster painting and PDF output,
  so a line is laid out at the width it is painted at. The font must define the
  feature.
- **Images**: `<img>` over http(s) + `data:` (PNG/JPEG) and **SVG** (oksvg/rasterx)
  via `<img *.svg>`, `data:image/svg+xml` and inline `<svg>`.
- **JavaScript**: page scripts run via [goja](https://github.com/dop251/goja)
  against a real DOM, with `fetch()`/XHR and read-back of real laid-out geometry
  (`getBoundingClientRect`, `offset*`, `getComputedStyle`). A settle-then-render
  loop re-cascades and re-lays-out after scripts mutate the DOM (including
  dynamically injected `<script>`/`<style>`/`<link>`), to a bounded fixpoint. The
  same JS-settled DOM drives the click hit-map.
- **Shadow trees built by scripts** (engine v0.55.5): the page is laid out again
  when a script changes a shadow tree. The `ShadowRoot` returned by
  `attachShadow()` can be read, queried and changed like an element: `innerHTML`,
  `append`, `insertBefore`, `querySelector` and event listeners, among others. An
  event leaves the shadow tree only if it is `composed`. Sibling selectors,
  `:first-child`, `:nth-child()` and CSS counters also work between the elements
  placed directly in a shadow root (engine v0.55.6).
- **Selectors in scripts**: `querySelector`, `querySelectorAll`, `matches` and
  `closest` throw a `SyntaxError` for an invalid selector (engine v0.55.11).
  `:scope` matches the element the query starts from, so
  `el.querySelectorAll(':scope > li')` finds the direct children of `el`
  (engine v0.55.12). In a stylesheet, `:scope` is the root element.
- **`innerHTML` in its element's context** (engine v0.55.13): the text is parsed
  for the element it is set on, so table rows set on a `<tbody>` and shapes set
  on an `<svg>` are kept. Reading `innerHTML` back gives the text of `<style>`
  and `<script>` as written, without turning `<` into `&lt;` or `&` into `&amp;`.
  A `<style>` or `<script>` inside an `<svg>` is still escaped, as the HTML
  standard asks.
- **`outerHTML` and `insertAdjacentHTML`** (engine v0.55.14): setting `outerHTML`
  replaces the element with the parsed text, and throws a
  `NoModificationAllowedError` on the root element. On an element without a
  parent it does nothing. `insertAdjacentHTML` throws
  the same error when asked to insert beside the root element or beside an
  element without a parent, and a `SyntaxError` for an unknown position. A
  `MutationObserver` receives a record for both.
- **Pages that reload themselves through a ServiceWorker** (engine v0.52.0): the
  `coi-serviceworker` pattern registers a ServiceWorker, waits for
  `controllerchange` and reloads to become `crossOriginIsolated`. The page's
  scripts then run once more, in the same document and global scope.
- **Cache Storage** (engine v0.52.0): `caches.open`/`has`/`keys`/`delete`/`match`
  and `Cache.put`/`match`/`delete`, shared by a page, its Workers and its
  ServiceWorker. It lives in memory for one render, up to 1000 caches, 1000
  entries and 256 MiB in all.
- **Canvas 2D**: paths, `fill`, `fillRect`, `clearRect` and `fillStyle`;
  `createImageData(width, height)` and `putImageData` (engine v0.52.0). Setting
  `width` or `height`, even to the same size, clears the canvas and returns its
  2D context to the default state (engine v0.52.4).

## Not supported yet (stated, not hidden) {#not-supported-yet-stated-not-hidden}

- `conic-gradient` is recognised but not painted. `filter` and `mask-image` are
  modelled narrowly: a mask is a single `url()` stretched over the box. `scale`
  and `skew` are not supported. SVG has no `<filter>`/`<mask>`/`<pattern>`/
  `<text>`/embedded `<image>`, and a per-page image budget caps very icon-heavy
  pages.
- The padding and borders of an *inline* image or canvas take no room in the
  line, and its percentage height is treated as `auto`. `min-height` and
  `max-height` do not change the size of an image or canvas, except where a flex
  row stretches it.
- `aspect-ratio` does not accept `auto <ratio>` or math functions such as
  `calc()`, and applies to the content box even with `box-sizing: border-box`.
- An *inline* form control resolves a percentage height against the width of its
  container.
- `::before`/`::after` take strings, `counter()` and `counters()`; `attr()`,
  `url()` and the quote keywords are not supported, nor is `@counter-style` or
  `list-style-image`. A form control's own `::before`/`::after` is not drawn.
- An OpenType feature is on or off: a `font-feature-settings` value above 1, which
  picks one of several alternates, only turns it on. The `font-variant` shorthand
  is not read, and the `ch` unit measures "0" without these features.
- In a shadow tree, `adoptedStyleSheets` is not supported, a
  `<link rel="stylesheet">` is not fetched, and slots are not part of an event's
  path. A `MutationObserver` set on a `ShadowRoot` with `subtree` sees only the
  nodes added to or removed from the root itself. `attachShadow({mode: "closed"})`
  gives an open root.
- A `MutationObserver` receives no record when a script sets the `innerHTML` or the
  `textContent` of an element, nor when it sets the `textContent`, `data` or
  `nodeValue` of a text node, even with `characterData`.
- `composedPath()` is empty for every event.
- Nested rules in stylesheets are not supported, nor are `:has()` arguments that
  combine several elements, such as `:has(ul > li)`. In a stylesheet inside a
  shadow tree, `:scope` does not match the host.
- A page reloaded through a ServiceWorker is replayed once at most. If one of its
  scripts declares a top-level `const`, `let` or `class`, the second pass fails
  with "already been declared". A ServiceWorker's scope is reported, not enforced.
- A ServiceWorker's `fetch` event fires only for that reload, and the scripts run
  again only if the response carries the COOP and COEP headers that isolate the
  page. Images, stylesheets, scripts and `fetch()` calls never go through the
  worker, so offline content served by one is not available.
- `Cache.add`, `addAll`, `keys` and `matchAll` are not implemented.
- Canvas 2D has no `stroke()`, gradients, `drawImage`, `getImageData`,
  `toDataURL`, `save`/`restore`, transforms or text. `getContext("webgl")` returns `null`.
- Rate-limited image hosts (Wikimedia) answer some requests with HTTP 429. The
  engine retries them and the renders are identical, but each retry adds about two
  seconds to that page.
- Large computed pages (pkg.go.dev, go.dev) render **slower** than Chrome — a perf
  gap, not a fidelity one.
- This is **not** a standards-complete browser and is **not** claimed to match
  Chromium pixel-for-pixel. It is an honest renderer whose gap to a browser is
  the [roadmap]({{< relref "roadmap.md" >}}), measured page by page rather than asserted.

## How to read a render {#how-to-read-a-render}

`example.com` renders at near-parity. A JS-driven SPA (react.dev) renders its
gradients, SVG atoms and script-built content and lands around 0.73 SSIM. A large
computed docs page (pkg.go.dev) renders correctly but slower than Chrome. A modern
CMS page (Wikipedia) collapses its Vector-2022 chrome via the checkbox-hack and
`mw.loader`, but the SSIM stays noisy where runtime chrome and icon fonts differ —
the residual is documented, not hidden. The gap between these is exactly the
remaining-levers section of the [roadmap]({{< relref "roadmap.md" >}}).
