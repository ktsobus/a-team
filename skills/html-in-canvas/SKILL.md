---
name: html-in-canvas
description: Render live, interactive DOM elements into a 2D canvas, WebGL texture, or WebGPU texture using the WICG HTML-in-Canvas API (layoutsubtree attribute, drawElementImage, texElementImage2D, copyElementImageToTexture, the paint event). Use this whenever the user wants real HTML/CSS inside a canvas or 3D scene — styled text or rich layout in a canvas chart or game UI, DOM-backed UI on a mesh in Three.js/WebGPU/PlayCanvas, shaders applied to live HTML, forms or inputs that stay clickable and accessible while drawn to canvas — and also whenever they mention drawElementImage, drawElement, placeElement, layoutsubtree, the canvas paint event, or the chrome://flags/#canvas-draw-element origin trial. Trigger it even when the user frames the problem as "how do I get HTML into WebGL", "canvas text layout is painful", or "html2canvas/foreignObject is too slow" — this API is the modern answer and they may not know its name.
---

# HTML-in-Canvas

Draw a live DOM subtree into a canvas while the DOM keeps doing its job. The
browser paints the element; you get the pixels; hit testing, the accessibility
tree, text selection, find-in-page, IME, autofill, and DevTools all keep working.

This replaces the old workarounds — `foreignObject` in an SVG image (dead pixels,
font surprises) and html2canvas-style re-rasterization (slow and subtly wrong).

**Availability:** Chromium only. Origin trial Chrome 148–150; local testing via
`chrome://flags/#canvas-draw-element` (Canary 149+, Brave/Chromium 147+). The
shape of the API is still moving, so always feature-detect and always ship a
fallback path — see [Setup](#setup-and-fallback).

## The mental model

Three pieces, and they only work together:

1. **`layoutsubtree`** on the `<canvas>` — makes the canvas's children real: they
   lay out, they hit-test, they enter the accessibility tree. They just don't
   paint to screen on their own.
2. **`drawElementImage(el, ...)`** — paints one of those children into the canvas
   and returns a `DOMMatrix`.
3. **the `paint` event** — fires when a child's rendering changes (a keystroke,
   the caret blinking, hover, selection). This is where you redraw.

The returned matrix is the load-bearing part. The pixels move to wherever you drew
them, but the element's DOM box doesn't move on its own — so you assign the matrix
back to `el.style.transform`. That realigns the invisible interactive box with the
visible pixels. Skip it and everything still *renders* fine while clicks, focus
rings, and screen readers all land in the wrong place, which is a maddening bug to
find later.

Assigning `transform` deliberately does not fire `paint`, so this doesn't loop.

## Working 2D template

```html
<canvas id="canvas" style="width: 400px; height: 200px;" layoutsubtree>
  <form id="form_element">
    <label for="name">name:</label> <input id="name">
  </form>
</canvas>
```

```js
const canvas = document.getElementById('canvas');
const form_element = document.getElementById('form_element');
const ctx = canvas.getContext('2d');

canvas.onpaint = () => {
  ctx.reset();
  const transform = ctx.drawElementImage(form_element, 100, 0);
  form_element.style.transform = transform.toString();   // keeps input/a11y aligned
};

// Size the backing store in device pixels, or everything is blurry.
const supportsDPCB = typeof ResizeObserverEntry !== 'undefined'
  && 'devicePixelContentBoxSize' in ResizeObserverEntry.prototype;

new ResizeObserver(([entry]) => {
  const dpc = entry.devicePixelContentBoxSize;
  canvas.width  = dpc ? dpc[0].inlineSize : Math.round(entry.contentRect.width  * devicePixelRatio);
  canvas.height = dpc ? dpc[0].blockSize  : Math.round(entry.contentRect.height * devicePixelRatio);
}).observe(canvas, supportsDPCB ? { box: 'device-pixel-content-box' } : {});
```

`drawElementImage` takes the same argument families as `drawImage` — `(el, dx, dy)`,
`+ dw, dh`, `(el, sx, sy, sw, sh, dx, dy)`, and the 9-arg form. Omitted destination
size means "same on-screen size and proportion as outside the canvas".

## Four rules that decide whether it works at all

A call fails or throws unless all of these hold. When something silently doesn't
draw, walk this list first — it's nearly always one of them:

- **`layoutsubtree` was on the canvas as of the last rendering update.** Adding the
  attribute and drawing in the same tick is too late.
- **The element is a *direct child* of that canvas.** Grandchildren don't qualify.
  Wrap the subtree in one child element and draw the wrapper.
- **The element generates boxes** — `display: none` disqualifies it. `visibility:
  hidden` and `opacity: 0` are fine.
- **A snapshot exists.** The first `drawElementImage` before any snapshot has been
  recorded throws, which is why the render belongs in `paint` rather than in
  startup code or a bare `requestAnimationFrame`.

Also worth knowing: CSS transforms on the source element are *ignored when drawing*
but still apply to hit testing and accessibility. That asymmetry is what makes the
transform-writeback contract coherent — you own the visual placement, the browser
owns the interaction box, and the matrix is how you reconcile them. Overflow (layout
and ink) is clipped to the element's border box.

## Snapshot timing

A snapshot of the canvas's children is taken just before each `paint` event.

- Inside `paint`, you draw the **current** frame.
- Outside `paint` — in `requestAnimationFrame`, an event handler, anywhere — you get
  the **previous** frame's snapshot.

That's a tearing guarantee, not a bug. But it means a render loop driven from rAF is
permanently one frame stale. Drive from `paint`; if you need a frame when nothing
changed, `canvas.requestPaint()` is the `requestAnimationFrame` analogue — though it
isn't implemented in Chromium yet (WICG issue #152), so guard it and fall back to
touching a child's content or accepting the previous snapshot.

## What will not render

The API paints only "read-back-allowed" content, because canvas pixels are readable
by script and that would otherwise leak cross-origin and user-state data. Excluded:

cross-origin embedded content (iframes, images, tainted canvases, SVG refs) · system
colors and OS themes · spellcheck squiggles · `:visited` state · pending autofill
values · subpixel text anti-aliasing · caption preferences · IME popups · caret
blink rate.

Same-origin iframes do paint; cross-origin content *inside* them does not.

The practical consequence: **canvas output is not pixel-identical to the same markup
rendered normally.** Don't promise a user a faithful screenshot tool, and don't build
visual regression tests that assume parity.

## Setup and fallback

```js
const canDraw2D  = !!CanvasRenderingContext2D.prototype.drawElementImage;
const canTexGL   = !!WebGLRenderingContext.prototype.texElementImage2D;
const canCopyGPU = !!(globalThis.GPUQueue && GPUQueue.prototype.copyElementImageToTexture);
```

Feature-detect the method, never the Chrome version or user agent — the API is
mid-flight and the names have already changed twice (`placeElement` → `drawElement`
→ `drawElementImage`; the flag is still named `canvas-draw-element`). Any tutorial
using the older names is stale.

For real deployment: register for the origin trial at
`developer.chrome.com/origintrials` (trial id `3478467762190286849`) and add the token
via `<meta http-equiv="origin-trial" content="…">`. For local work, enable
`chrome://flags/#canvas-draw-element` in Canary 149+.

Because this ships in one engine behind a trial, the honest default is progressive
enhancement: build the DOM version first, then draw it into a canvas when the API is
present. That way Firefox and Safari users get working HTML instead of an empty
canvas, and it costs almost nothing since the DOM subtree has to exist either way.

## Where to go next

- **`references/api-reference.md`** — full WebIDL for every interface, all
  `drawElementImage` overloads, the `PaintEvent` shape, `ElementImage` and the
  OffscreenCanvas/worker flow, and the current list of known implementation gaps
  with WICG issue numbers. Read it when you need exact signatures or you're
  debugging something the happy path above doesn't explain.
- **`references/3d-contexts.md`** — WebGL `texElementImage2D`, WebGPU
  `copyElementImageToTexture`, and the MVP → screen-space matrix derivation needed
  for `canvas.getElementTransform()`. Read it for any 3D use, since 3D has no
  return-value shortcut and the transform must be computed by hand.

## Honest limitations to raise with the user

Worth stating up front rather than discovering at integration time:

- **No cross-origin iframe content.** If the plan is "put a third-party widget on a
  3D surface", this API cannot do it.
- **Main-thread bound.** Scroll and animation of drawn content round-trip through JS
  every frame; they can't ride the compositor. Heavy scrolling content inside canvas
  will feel worse than the same content in the DOM. (The explainer floats a future
  auto-replaying command buffer for this; it doesn't exist yet.)
- **Accessibility is opt-in, not automatic.** The API *makes* it possible to keep the
  a11y tree intact — but only if the transform writeback is correct and the DOM stays
  the source of truth. Building canvas-first and back-filling semantics recreates the
  Flash accessibility failure. Keep real elements, draw them; don't synthesize UI in
  pixels and bolt ARIA on afterward.
- **Still unresolved upstream:** responsive canvas sizing (#151), nested
  HTML-in-canvas scaling (#149), precise hit testing (#148), `texSubElementImage2D`
  (#147), RTL/corner-relative positioning (#146), supersampled capture (#138).

## Sources

- [Chrome for Developers — HTML-in-Canvas origin trial](https://developer.chrome.com/blog/html-in-canvas-origin-trial)
- [WICG/html-in-canvas explainer](https://github.com/WICG/html-in-canvas)
- [Draft spec](https://wicg.github.io/html-in-canvas/)
