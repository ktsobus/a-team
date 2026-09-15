# HTML-in-Canvas — API reference

Exact interface shapes, eligibility rules, worker flow, and known gaps.
Source: WICG explainer + draft spec, as of Chrome origin trial 148–150.

## Contents

- [WebIDL](#webidl)
- [drawElementImage overloads](#drawelementimage-overloads)
- [Eligibility and normative behavior](#eligibility-and-normative-behavior)
- [The paint event](#the-paint-event)
- [Workers and OffscreenCanvas](#workers-and-offscreencanvas)
- [Read-back-allowed rendering](#read-back-allowed-rendering)
- [Known implementation gaps](#known-implementation-gaps)

## WebIDL

```webidl
partial interface HTMLCanvasElement {
  [CEReactions, Reflect] attribute boolean layoutSubtree;
  attribute EventHandler onpaint;
  void requestPaint();
  ElementImage captureElementImage(Element element);
  DOMMatrix getElementTransform((Element or ElementImage) element, DOMMatrix drawTransform);
};

partial interface OffscreenCanvas {
  DOMMatrix getElementTransform((Element or ElementImage) element, DOMMatrix drawTransform);
};

interface mixin CanvasDrawElementImage { /* see overloads below */ };
// implemented by CanvasRenderingContext2D and OffscreenCanvasRenderingContext2D

[Exposed=Window]
interface PaintEvent : Event {
  constructor(DOMString type, optional PaintEventInit eventInitDict);
  readonly attribute FrozenArray<Element> changedElements;
};
dictionary PaintEventInit : EventInit {
  sequence<Element> changedElements = [];
};

[Exposed=(Window,Worker), Transferable]
interface ElementImage {
  readonly attribute double width;
  readonly attribute double height;
  undefined close();
};
```

WebGL:

```webidl
dictionary WebGLCopyElementImageConfig {
  GLfloat sx; GLfloat sy; GLfloat swidth; GLfloat sheight;
  GLsizei width; GLsizei height;
};

partial interface WebGLRenderingContext {
  void texElementImage2D(GLenum target, GLenum internalformat,
                         (Element or ElementImage) element,
                         optional WebGLCopyElementImageConfig config = {});
};
```

WebGPU:

```webidl
dictionary GPUCopyElementImageSource {
  required (Element or ElementImage) source;
  float sx; float sy; float swidth; float sheight;
};
dictionary GPUCopyElementImageDestination {
  required GPUImageCopyTextureTagged destination;
  GPUIntegerCoordinate width; GPUIntegerCoordinate height;
};

partial interface GPUQueue {
  void copyElementImageToTexture(GPUCopyElementImageSource source,
                                 GPUCopyElementImageDestination destination);
};
```

Note the shipped Chromium 2D signature in current demos is
`texElementImage2D(target, level, internalFormat, format, type, element)` —
the flag build predates the spec's config-dictionary form. Feature-detect and
match whatever the running build accepts rather than trusting either shape.

## drawElementImage overloads

All return a `DOMMatrix` — the CSS transform to write back to `element.style.transform`.

```webidl
DOMMatrix drawElementImage(elem, dx, dy);
DOMMatrix drawElementImage(elem, dx, dy, dwidth, dheight);
DOMMatrix drawElementImage(elem, sx, sy, swidth, sheight, dx, dy);
DOMMatrix drawElementImage(elem, sx, sy, swidth, sheight, dx, dy, dwidth, dheight);
```

`elem` is `(Element or ElementImage)`. Coordinates are `unrestricted double`, but
infinity/NaN throw (WICG #137 questions the type choice).

`s*` arguments select a source rectangle within the element; `d*` place and scale it
in canvas coordinates. Omitting `dwidth`/`dheight` sizes the draw so the element has
the same on-screen size and proportion inside the canvas as it would outside.

## Eligibility and normative behavior

A draw requires all of:

1. `layoutsubtree` specified on the `<canvas>` **in the most recent rendering update**
2. `element` is a **direct child** of that canvas in the most recent rendering update
3. `element` **has generated boxes** (not `display: none`)

Behavior:

- Calling before an initial snapshot exists **throws**.
- Inside `paint`: draws the current frame. Outside `paint`: draws the previous
  frame's snapshot (deliberate anti-tearing behavior).
- CSS transforms on the source element are **ignored for drawing**, but continue to
  affect hit testing and accessibility.
- Overflowing content — layout *and* ink overflow — is clipped to the element's
  border box.

`layoutsubtree` effects on direct children: they participate in layout and hit
testing, establish a stacking context, act as a containing block for their
descendants, and get paint containment. They render only when explicitly drawn.

### Transform derivation

`drawElementImage` returns this already; 3D contexts must build it via
`getElementTransform`. The explainer's formula:

```
T⁻¹_origin · S⁻¹_css→grid · T_draw · S_css→grid · T_origin

T_draw       = CTM · T(dx, dy) · S(destScale)
T_origin     = transform-origin translation
S_css→grid   = CSS pixel → canvas backing-store pixel scale
```

## The paint event

- Fires when any canvas child's rendering changes — keystrokes, caret, hover,
  selection, content mutation.
- Timing: just after the intersection-observer steps in update-the-rendering, just
  after Paint. It does not loop back within the frame.
- `event.changedElements` lists what changed — useful to redraw selectively in a
  canvas holding many children.
- CSS `transform` changes do **not** fire it. This is what keeps the writeback
  contract from becoming an infinite loop.
- Canvas drawing performed in the handler lands **this** frame; DOM mutations made in
  the handler land **next** frame.
- Nested canvases fire in reverse tree order — descendants before ancestors.
- `canvas.requestPaint()` forces one paint event even with no changes. Not yet
  implemented in Chromium (#152).

## Workers and OffscreenCanvas

`captureElementImage()` produces a transferable `ElementImage` snapshot, so rendering
can move off the main thread. The transform still has to be applied on the main
thread, so it round-trips back.

```js
// main thread
const worker = new Worker('worker.js');
const offscreen = canvas.transferControlToOffscreen();
worker.postMessage({ canvas: offscreen }, [offscreen]);

canvas.onpaint = () => {
  const elementImage = canvas.captureElementImage(form_element);
  worker.postMessage({ elementImage }, [elementImage]);
};

worker.onmessage = ({ data }) => {
  form_element.style.transform = data.transform.toString();
};

new ResizeObserver(([entry]) => {
  worker.postMessage({
    width: entry.devicePixelContentBoxSize[0].inlineSize,
    height: entry.devicePixelContentBoxSize[0].blockSize,
  });
  canvas.requestPaint();
}).observe(canvas, { box: 'device-pixel-content-box' });
```

```js
// worker.js
let ctx;
self.onmessage = (e) => {
  if (e.data.canvas) ctx = e.data.canvas.getContext('2d');
  if (e.data.width && e.data.height) {
    ctx.canvas.width = e.data.width;
    ctx.canvas.height = e.data.height;
  }
  if (e.data.elementImage) {
    ctx.reset();
    const transform = ctx.drawElementImage(e.data.elementImage, 100, 0);
    self.postMessage({ transform });
  }
};
```

Call `elementImage.close()` when done with a snapshot you keep around, rather than
leaning on GC — these hold real GPU-side resources.

## Read-back-allowed rendering

Canvas pixels are script-readable, so the paint deliberately omits anything that
would leak cross-origin content or user state.

**Excluded:** cross-origin embedded content (iframes, images, cross-origin-tainted
canvas, SVG references) · system colors, themes, OS preferences · spelling and
grammar markers · `:visited` link state · pending form autofill data · subpixel text
anti-aliasing · user caption/subtitle preferences · IME popups and composition
formatting · caret blink rate.

Same-origin iframes paint; cross-origin content inside them does not.

**Permitted:** search/fragment markers · scrollbar and form-control appearance ·
forced-colors media query information.

## Known implementation gaps

Current WICG issues worth knowing before designing around the API:

| Issue | Gap |
|---|---|
| #152 | `canvas.requestPaint` not implemented in Chromium |
| #151 | Responsive canvas sizing unresolved |
| #149 | Scaling behavior of nested HTML-in-canvas |
| #148 | Precise hit testing |
| #147 | No `texSubElementImage2D` |
| #146 | Positioning by non-top-left corners (RTL) |
| #145 | Spec still explainer-grade |
| #141 | Font enumeration |
| #140 | Manual hit-test routing |
| #138 | Rasterize at explicit scale / DPR (supersampled capture) |
| #137 | `unrestricted double` vs throwing on infinity/NaN |

Naming history: `placeElement()` → `drawElement()` → `drawElementImage()`. The Chrome
flag is still `chrome://flags/#canvas-draw-element`. Any sample using the first two
names is out of date.
