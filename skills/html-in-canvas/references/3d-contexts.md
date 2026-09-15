# HTML-in-Canvas — WebGL and WebGPU

The 2D path hands you the alignment matrix as a return value. 3D does not: the
element lands on a mesh somewhere in your scene, and only your MVP matrix knows
where that is on screen. So you compute the screen-space transform yourself and ask
`canvas.getElementTransform()` to convert it into a CSS transform for the element.

Getting this right is what keeps the drawn UI clickable. Getting it wrong means the
UI renders beautifully on the mesh while the clickable box sits somewhere else
entirely.

## WebGL

```js
canvas.onpaint = () => {
  if (!gl.texElementImage2D) return;             // feature-detect, the API is in trial
  gl.bindTexture(gl.TEXTURE_2D, htmlTexture);
  gl.texElementImage2D(gl.TEXTURE_2D, 0, gl.RGBA, gl.RGBA, gl.UNSIGNED_BYTE, form_element);
  render();
};
```

The spec's signature is `texElementImage2D(target, internalformat, element, config)`
with a `WebGLCopyElementImageConfig` for source-rect and size. Chromium's flag build
currently accepts the `texImage2D`-shaped form above. Detect and match the running
build rather than assuming either.

## WebGPU

```js
canvas.onpaint = () => {
  device.queue.copyElementImageToTexture(
    valueElement,
    { texture: targetTexture }
  );
  render();
};
```

Spec form takes `GPUCopyElementImageSource` / `GPUCopyElementImageDestination`
dictionaries (see `api-reference.md`); the flag build accepts the shorthand above.

## The transform round trip

Chain: element CSS space → unit space → clip space (via your MVP) → canvas viewport
pixels. Then `getElementTransform` turns that into the CSS transform to write back.

```js
if (!canvas.getElementTransform) return;

const mvpDOM = new DOMMatrix(Array.from(htmlElementMVP));   // your model-view-projection
const width  = targetHTMLElement.offsetWidth;
const height = targetHTMLElement.offsetHeight;

// CSS pixels, origin top-left, y-down  →  centered unit quad, y-up
const cssToUnitSpace = new DOMMatrix()
  .scale(1 / width, -1 / height, 1)
  .translate(-width / 2, -height / 2);

// clip space (-1..1, y-up)  →  canvas backing-store pixels (y-down)
const clipToCanvasViewport = new DOMMatrix()
  .translate(canvas.width / 2, canvas.height / 2)
  .scale(canvas.width / 2, -canvas.height / 2, 1);

const screenSpaceTransform = clipToCanvasViewport
  .multiply(mvpDOM)
  .multiply(cssToUnitSpace);

const computedTransform = canvas.getElementTransform(targetHTMLElement, screenSpaceTransform);
if (computedTransform) {
  targetHTMLElement.style.transform = computedTransform.toString();
}
```

Two y-flips appear because CSS is y-down and clip space is y-up; they are not
redundant — one converts the element into the unit quad your geometry uses, the other
converts clip space back into canvas pixels.

Recompute this whenever the camera or the mesh moves, not only on `paint` — `paint`
fires on *content* change, and a rotating billboard changes position without changing
content. A camera-driven scene therefore needs the writeback in its render loop while
the texture upload stays in `paint`.

Perspective is preserved: the returned matrix is a full 3D CSS matrix, so an element
on an angled quad gets a correspondingly skewed hit box. Extreme angles make the
element a hard click target — that's geometry, not a bug, and it's worth designing
around.

## Framework integration

**Three.js** (experimental, PR mrdoob/three.js#31233) — `HTMLTexture` handles the
upload and the matrix bookkeeping:

```js
const material = new THREE.MeshBasicMaterial();
material.map = new THREE.HTMLTexture(uiElement);
```

**PlayCanvas** — feed the element into a texture source on paint:

```js
canvas.addEventListener('paint', () => {
  htmlTexture.setSource(htmlElement);
}, { once: true });
```

`{ once: true }` in that sample suits a static overlay. Drop it for anything that
changes — otherwise the texture freezes on its first frame, which is an easy thing to
copy from a demo without noticing.

## Practical notes

- Texture size follows the element's device-pixel box. Size the element to a
  power-of-two footprint if your pipeline wants it, rather than scaling after upload
  and eating a resample.
- One upload per changed element per frame is the budget to aim for; `paint` gives
  you `changedElements` so you can skip untouched ones in a scene with many
  DOM-backed surfaces.
- Cross-origin content is stripped from the paint (see `api-reference.md`), so a
  third-party embed on a mesh is not achievable with this API at all.
- Scroll and animation inside drawn content are main-thread bound. A scrolling list
  on a mesh will feel worse than the same list in the DOM; prefer paging or
  virtualized content that changes infrequently.
