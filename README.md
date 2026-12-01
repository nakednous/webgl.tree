# `webgl.tree`

[![npm](https://img.shields.io/badge/dynamic/json?url=https://registry.npmjs.org/webgl.tree&query=$.dist-tags.latest&label=npm&color=0077a7)](https://www.npmjs.com/package/webgl.tree)

[`@nakednous/tree`](https://github.com/nakednous/tree) and
[`@nakednous/host`](https://github.com/nakednous/host) on raw WebGL2 through
[twgl](https://twgljs.org/), with the composites on
[`@nakednous/idiom`](https://www.npmjs.com/package/@nakednous/idiom). The same bridge surface as its
WebGPU twin, [`webgpu.tree`](https://jpcharalambosh.co/webgpu.tree/): a camera install that uploads
only the transforms a program declares, render targets in every shape, fullscreen filter passes and
the ping-pong pipe, a line pipe and HUD, asynchronous colour-ID picking, and textures under one
orientation. No engine, no scene graph — the GL calls are yours.

Repo · [nakednous/webgl.tree](https://github.com/nakednous/webgl.tree) — the source and the issues.
API site · [jpcharalambosh.co/webgl.tree](https://jpcharalambosh.co/webgl.tree/).

---

## Installation

Two script tags, twgl.js first; webgl.tree reads the global `twgl` and exposes the global
`webglTree`:

```html
<script src="https://cdn.jsdelivr.net/npm/twgl.js@7/dist/7.x/twgl-full.js"></script>
<script src="https://cdn.jsdelivr.net/npm/webgl.tree/dist/webgl.tree.js"></script>
```

```js
const { createCanvas, setCamera, bind, draw, axes, tree } = webglTree

const gl = createCanvas(400, 300)                              // buffer at the display's pixel density
const prog = twgl.createProgramInfo(gl, [vert, frag])          // twgl's own call, not re-wrapped
const mesh = twgl.createBufferInfoFromArrays(gl, arrays)
const cam = tree.createCamera({ eye: [0, 0, 800] })

function frame() {
  gl.clear(gl.COLOR_BUFFER_BIT | gl.DEPTH_BUFFER_BIT)
  setCamera(gl, cam)                                          // V and P installed once
  bind(gl, prog, { uColor: [1, 0.3, 0.8] })
  draw(gl, mesh, M)                                           // the declared transforms uploaded
  axes(gl, { size: 100 })
}
```

`tree` holds the math — matrices, quaternions, camera states, visibility; `host` holds the canvas
host — handles, tracks, orbit, devices, media. The composites — targets, passes, the `pipe`
chain, `state`, the draw policy — are the bridges' shared layer,
[`@nakednous/idiom`](https://www.npmjs.com/package/@nakednous/idiom), which the bridge re-exports
under the names below. For ES modules, `npm install webgl.tree twgl.js`
and `import { setCamera, axes, tree } from 'webgl.tree'`; the ES build keeps twgl.js,
[`@nakednous/tree`](https://github.com/nakednous/tree),
[`@nakednous/host`](https://github.com/nakednous/host) and
[`@nakednous/idiom`](https://www.npmjs.com/package/@nakednous/idiom) external, so a bundler or an
import map resolves them.

---

## Architecture

[`webgl.tree`][webgl.tree] is the bridge layer of an engine-free stack — the one place that touches
the GPU API. Its WebGPU twin, [`webgpu.tree`](https://jpcharalambosh.co/webgpu.tree/), realizes the same
surface ([source](https://github.com/nakednous/webgpu.tree)).

<a href="assets/architecture-stack.svg"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/architecture-stack.dark.svg">
  <img src="assets/architecture-stack.svg" data-theme-light="assets/architecture-stack.svg" data-theme-dark="assets/architecture-stack.dark.svg" alt="The stack: the application, this bridge, and the four packages it stands on — the composites layer, the ceremony, the math and camera state, and the DOM host.">
</picture></a>

*The stack, and where the bridge sits in it. `host` comes along for the pointer, handles, players,
streams, media, labels and orbit; `tree` for the math, spaces, animation, visibility and the gizmo
generators. The runtime map — every verb, the composites, the backend, the GPU, the asynchronous
reads — is on the [API site](https://jpcharalambosh.co/webgl.tree/), interactive.*

[`@nakednous/ui`](https://github.com/nakednous/ui) is an optional peer of the application, not a
dependency of the bridge: a panel writes its `u*` names through a target sink, and [`bind`][bind]
reads them. Dependency direction is strict: `{ tree, host, idiom } ← webgl.tree`; nothing flows
back. The layer supplies the composites and calls a backend; this package supplies that backend —
`src/backend.js`, twgl's ceremony behind the layer's twenty-five members and four conventions — and
the raw calls a hero writes itself.

**What it takes from twgl.** The ceremony, and nothing else:
[`twgl.createProgramInfo`][twgl.createProgramInfo] ·
[`twgl.createBufferInfoFromArrays`][twgl.createBufferInfoFromArrays] ·
[`twgl.setAttribInfoBufferFromArray`][twgl.setAttribInfoBufferFromArray] ·
[`twgl.setBuffersAndAttributes`][twgl.setBuffersAndAttributes] ·
[`twgl.setUniforms`][twgl.setUniforms] · [`twgl.drawBufferInfo`][twgl.drawBufferInfo] ·
[`twgl.createFramebufferInfo`][twgl.createFramebufferInfo] ·
[`twgl.resizeFramebufferInfo`][twgl.resizeFramebufferInfo] ·
[`twgl.bindFramebufferInfo`][twgl.bindFramebufferInfo] · [`twgl.createTexture`][twgl.createTexture] ·
[`twgl.setTextureFromElement`][twgl.setTextureFromElement]. The math is
[`@nakednous/tree`](https://github.com/nakednous/tree)'s, so [`twgl.m4`][twgl.m4], [`twgl.v3`][twgl.v3]
and [`twgl.primitives`][twgl.primitives] are never called — and twgl ships exactly that ceremony as
its **core** build ([`twgl.js`][twgl.js]), the full build (`twgl-full.js`) adding the math and the
generators. A consumer that needs no more than the bridge does can resolve [`twgl.js`][twgl.js] to
the core build (it is a UMD script: an import map wants a CDN's ESM transform of it, a bundler takes
it as it is), and a bundler that resolves the full ESM build instead shakes the unused math and
generators away on its own.

---

## The surface

Every export is a free function taking `gl` first; per-context state lives in a registry keyed
by `gl`, created on first use and released by [`dispose(gl)`][dispose] — the record is the layer's,
extended with what only the bridge needs. Options object last. The
[API site](https://jpcharalambosh.co/webgl.tree/) documents every name below, one page per
module — the links go there; a composite's page documents the call, its implementation lives in
`@nakednous/idiom`.

| call | what it does |
|---|---|
| [`init(gl, { host, raf })`][init] · [`dispose(gl)`][dispose] · [`viewOf(gl)`][viewOf] | attach a host (its view bag receives the camera, its labels the gizmo anchors), release every GPU resource the bridge made, read the view bag a host-less application maps through |
| [`setCamera(gl, V, P)`][setCamera] · [`setCamera(gl, cam)`][setCamera] | install the view and projection every draw reads; the state form is the seam a track, a helm or the orbit fills |
| [`bind(gl, prog, uniforms)`][bind] | [`twgl.setUniforms`][twgl.setUniforms] over `gl.useProgram` |
| [`buffer(gl, arrays)`][buffer] | a twgl bufferInfo from the arrays shape — `host.loadMesh`'s mesh, a `loadModel` part's, `tree.platonic`'s, twgl's primitives — under the bridge's attribute names: `position` → `aPosition`, `normal` → `aNormal`, `tangent` → `aTangent`, `texcoord` → `aTexCoord`, `color` → `aColor`, `joints` → `aJoints` (unnormalised), `weights` → `aWeights`; any other key holding numbers keeps its own name — a **custom attribute** (`mesh.aHeat = { numComponents: 1, data }` → `in float aHeat`), or a renamed one for a shader written otherwise (`{ ...mesh, aUV: mesh.texcoord, texcoord: undefined }`) — the rest (a mesh's `bounds`, a generator's `count` and `labels`) are skipped — so a mesh from `host.loadMesh`, `tree.platonic` or a twgl primitive goes in whole |
| [`draw(gl, obj, M)`][draw] · [`drawInstanced(gl, obj, n, M)`][drawInstanced] | attributes, then the declared transforms — `uModelMatrix` · `uViewMatrix` · `uModelViewMatrix` · `uProjectionMatrix` · `uModelViewProjectionMatrix` · `uNormalMatrix`, each only if the program declares it — then [`twgl.drawBufferInfo`][twgl.drawBufferInfo]; an attribute the program declares and `obj` lacks reads GL's constant value, (0, 0, 0, 1) unless `gl.vertexAttrib*` set another — never an earlier draw's array — so meshes carrying different attributes share a program |
| [`renderTarget(gl, opts)`][renderTarget] · [`SCREEN`][SCREEN] | canvas-sized or `{ width, height }`; `{ depth: true }` a depth texture only; `{ depthTexture: true }` colour plus a sampleable depth; `{ color: ['a', 'b'] }` named multiple targets; `{ depth: false }` colour only; `{ float: true }` RGBA16F; `.color`, `.depth`, `.a`, `resize`, [`dispose`][dispose]; route passes with twgl's [`twgl.bindFramebufferInfo(gl, fbo)`][twgl.bindFramebufferInfo] |
| [`program(gl, frag)`][program] · [`fullscreen(gl)`][fullscreen] · [`filter(gl, prog, uniforms, input)`][filter] | a fullscreen pass from its fragment stage; the covering quad, `aTexCoord` bottom-up; bind + draw with the depth test off, `input` — a texture, or a target's `.color` — bound to **every sampler the program declares and the bag leaves unset** (a stage names its own input: `uSource`, `uScene`, its own word; the bag wins where it sets one, so a second texture travels there), `uResolution` and `uTexelSize` filled iff declared; returns the bound program, or `null` where nothing was drawn — a `program(gl, frag)` that failed to compile is `null`, and a pass handed one runs nothing rather than half of something |
| [`image(gl, tex, { x, y, width, height, tint, mask, blend })`][image] | a texture onto the current target, rect in target pixels from the bottom-left, default cover; [`RED`][RED] … masks, [`NORMAL`][NORMAL] · [`ADD`][ADD] · [`MULTIPLY`][MULTIPLY] blends |
| [`pipe(gl, source, passes, opts)`][pipe] · [`releasePipe(gl, key)`][releasePipe] | the ping-pong chain over cached colour-only targets; passes are programs or `{ program, uniforms }`, each run with the chain's texture as its input argument; `display`, `key`, `ping` / `pong`, `clear`, `clearFn`, [`draw`][draw] |
| [`state(gl, opts)`][state] | a target pair holding **one value across frames**: `read` — the side the last pass wrote — `write`, and `count`, all read-only because a pair and a counter that can be assigned apart are the drift `state()` prevents; `pass(prog, uniforms)` runs a fullscreen pass from `read` into `write` with the read side as its input, swaps, counts, and restores the caller's target and viewport; `swap()` for a pass that draws geometry in; `reset()` clears both sides to `clear` and zeroes the count; `resize(w, h)`; `dispose()`; `renderTarget`'s sampling and format options only — one colour texture per side, no depth, no multisampling; **`state()` and `resize()` clear both sides as they make them** (a driver's fresh storage is undefined), and after that **nothing is cleared but by `reset()`** |
| [`axes`][axes] · [`grid`][grid] · [`hermite`][hermite] · [`viewFrustum`][viewFrustum] · [`trackPath`][trackPath] · [`helmRig`][helmRig] · [`handleLocus`][handleLocus] · [`pane`][pane] | the scene gizmos over the core generators: `(gl, subject?, { M, color, bits, size, depth, width })`; [`viewFrustum`][viewFrustum] takes a camera state, a track or `{ mat4Eye, mat4Proj }` plus `nearTexture` / `farTexture`; [`trackPath`][trackPath] draws markers and `HANDLES`; [`helmRig`][helmRig] orients to the helm's frame and, with `{ x, y, size, tilt }`, composites a corner readout; [`handleLocus`][handleLocus] draws a host handle's dot, aim and locus |
| [`lines(gl, segments, opts)`][lines] | the caller's own batch, drawn in one call: ten numbers a segment — `x0 y0 z0 x1 y1 z1 r g b a` — into a cache a context, `{ count, M, width, depth }`; alpha blended, `width` in logical pixels |
| [`beginHUD(gl)`][beginHUD] · [`endHUD(gl)`][endHUD] · [`cross`][cross] · [`bullsEye`][bullsEye] | an orthographic camera over the viewport in y-down pixels with the depth test off; the two screen-space gizmos wrap themselves in it when called outside |
| [`readPixel(gl, fbo, x, y)`][readPixel] · [`pick(gl, x, y, drawFn, opts)`][pick] | one pixel back through a PBO and a fence, polled on the bridge's own frame loop; colour-id scene picking on a 1×1 target through `mat4Pick`, `paint(id)` handed to `drawFn`, ids `1 … 2²⁴ − 1`, `0` a miss |
| [`query(gl, opts)`][query] | a bound's occlusion verdict, asked this frame and read a frame or more later — `ask(draw, { conservative })` wraps the question around the bound's own draw, `value` reads the last verdict that landed (`true` until one does), `latency` and `pending` report the ring; the slot paints nothing, so the caller masks the writes |
| [`texture(gl, source, opts)`][texture] · [`upload(gl, tex, source)`][upload] · [`cubemap(gl, faces, opts)`][cubemap] | over twgl's [`twgl.createTexture`][twgl.createTexture] and [`twgl.setTextureFromElement`][twgl.setTextureFromElement], with a pixel source uploaded by `texSubImage2D` so `upload` takes the same sources `texture` does; images and elements flipped into GL's bottom-up space at upload, so nothing downstream flips — a `{ data, width, height }` pixel source is taken as given unless `{ flip: true }` asks for the same reversal, since GL cannot flip a typed array at upload; a `Float32Array` becomes a 32F format (radiance, unclamped), any other array a byte per channel, `format` picks the channels and `internalFormat` / `type` carry the pair twgl cannot infer; `depth` makes the same pixel source a volume (`TEXTURE_3D`), `layers` an array of 2D slices (`TEXTURE_2D_ARRAY`), with `flip` reversing rows inside each slice and the slice order left as given |
| [`decodeRGBE(bytes, opts)`][decodeRGBE] · `encodeRGBE(r, g, b, out)` · [`loadHDR(url, opts)`][loadHDR] | Radiance `.hdr` — the one high-dynamic-range format a few dozen lines decode — into the pixel source [`texture`][texture] uploads as RGBA32F: `decodeRGBE` and `encodeRGBE` are `@nakednous/host`'s, re-exported; the decoder keeps the file's own rows, `loadHDR` is it over `fetch` and hands back GL's row order, the one a pixel source uploads in, so its result goes straight into `texture` upright (`rowOrder: 'FILE'` asks for the other). Values above 1.0 survive, which is the whole point: a pass that tone-maps needs the radiance that a `loadImage` `ImageBitmap` has already clamped. Verified against three.js's `HDRLoader` and ImageMagick (`testing/compare-three-hdr.mjs`) |
| [`mapLocation(gl, out, x, y, z, from, to)`][mapLocation] · [`mapDirection(gl, out, dx, dy, dz, from, to)`][mapDirection] · [`unproject(gl, outO, outD, sx, sy)`][unproject] · [`fragCoord(gl, out, x, y)`][fragCoord] · [`pixelRatio(gl, eyeZ)`][pixelRatio] · [`mat4Viewport(gl, out)`][mat4Viewport] | points, directions and rays between spaces — named, or a frame matrix naming a custom frame — through the installed camera and the current viewport; a screen-space pixel as `gl_FragCoord`; world units per logical pixel at an eye-space depth; the viewport matrix W, NDC to logical pixels |

Not exported: the internal flat, line, wide-line and pass-through programs. A hero binds its
own shaders.

---

## The frame

```
setCamera(gl, cam)                 // 1  install V and P; the host's view bag follows
if (!h.update()) orbit.update()    // 2  the host's handles, then the orbit on what they left
bindFramebufferInfo(gl, target)    // 3  route a pass with twgl's call; gl.clear is yours
bind(gl, prog, uniforms)           // 4
draw(gl, mesh, M)                  // 5  the declared transforms uploaded
axes(gl) · trackPath(gl, track)    // 6  gizmos, each binding and restoring its own program
pipe(gl, target, passes)           // 7  post, displayed through image
beginHUD(gl) … endHUD(gl)          // 8  screen space
```

Depth is the application's to clear; [`filter`][filter], [`image`][image] and the HUD disable it and
restore it. The compare is the platform's, `LESS`, stated by [`createCanvas`][createCanvas] rather than
left to be inherited: a pass that writes the far plane's depth — a skybox pinned to `z/w = 1` — lands on
the value a cleared depth buffer already holds and raises the compare to `LEQUAL` for itself. Texture
orientation is GL's, settled at upload. The bridge tracks no current target:
twgl sets the viewport on bind and every bridge call reads it back.

---

## Seams

| seam | direction | contract |
|---|---|---|
| view bag | bridge → host | [`setCamera(gl, cam)`][setCamera] writes the attached host's `view`; without one, [`viewOf(gl)`][viewOf] |
| gizmo arrays | tree → bridge | the generators write the bridge's cached arrays; the returned count sizes the buffer, grown when exceeded |
| label anchors | tree → `idiom` → host | [`helmRig`][helmRig]'s `identify` anchors: the layer takes each to world space and states its id (`<cache name>:<index>`), and the bridge hands it to `host.labels` as a one-frame label |
| uniforms bag | [ui](https://github.com/nakednous/ui) → bridge | a panel's target writes `u*` names; [`bind(gl, prog, bag)`][bind] reads them |
| camera state | tree ↔ host ↔ bridge | plain data: a track, a helm, the orbit and the look write it; the bridge only reads it |
| the layer | bridge → `@nakednous/idiom` | the backend's twenty-five members and four conventions; every composite takes the context record, never `gl` |
| id program | application → bridge | [`pick`][pick]'s `opts.program` for a displaced surface; `paint` sets its `uColor` |

---

## Development

```bash
npm test                                          # node:test — the pure parts against a gl stub
npm run build                                     # rollup → dist/index.js, twgl.js external
npm run docs                                      # the API site; every doclet's example is mounted there
npm run density                                   # every example at densities 1 and 2 — the crossing's gate
```

`npm run density` is the browser gate for the crossing a review at density 1 cannot see: a rect given in
page pixels draws into a corner at 1/density once `createCanvas` scales the buffer, and a canvas that never
took the density at all is stretched by the compositor. It mounts each example over the current build in
`tools/density/`'s own headless Chromium — one pass at each density — and fails on any rect whose numbers
did not move, and on any canvas whose buffer is not its page size times the density. `DENSITY_ONLY=<text>`
and `DENSITY_LIMIT=<n>` narrow the run to the figure being fixed, and a run that judges nothing — a browser
without WebGL2 — fails rather than passing quietly. `npm run docs` comes first: the examples
are served from `site/`, models and all.

---

## The API site

[`jpcharalambosh.co/webgl.tree`](https://jpcharalambosh.co/webgl.tree/) — the reference, generated from
this source; one page per module, the same page set and anchors as its WebGPU twin, each figure the
twin's figure, and every example a classic sketch over the global `webglTree`.

| | |
|---|---|
| build | `npm run docs`, after `npm run build`, into `site/` |
| pages | one per documented module, the re-exported surface's included |
| gate | the docs build against the IIFE build — every name, signature, example and fence — and density at 1 and 2 |
| deploy | `pages.yml` on `main`: the release tag's code, or `main`'s when only documentation moved |

---

## Acknowledgements

- [twgl](https://twgljs.org/) (Gregg Tavares) — the layer underneath: programs, buffers, textures, framebuffers; the arrays shape [`buffer`][buffer] takes is its own.
- The numeric core's and the host's acknowledgements — glTF 2.0, OBJ, three.js — are in [`@nakednous/tree`](https://github.com/nakednous/tree) and [`@nakednous/host`](https://github.com/nakednous/host).

## License

AGPL-3.0-only  
© JP Charalambos

<!-- The API site's pages for the names above: `npm run docs` checks every one of them. -->
[ADD]: https://jpcharalambosh.co/webgl.tree/pass.html#webgl.tree/pass.ADD
[MULTIPLY]: https://jpcharalambosh.co/webgl.tree/pass.html#webgl.tree/pass.MULTIPLY
[NORMAL]: https://jpcharalambosh.co/webgl.tree/pass.html#webgl.tree/pass.NORMAL
[RED]: https://jpcharalambosh.co/webgl.tree/pass.html#webgl.tree/pass.RED
[SCREEN]: https://jpcharalambosh.co/webgl.tree/target.html#webgl.tree/target.SCREEN
[axes]: https://jpcharalambosh.co/webgl.tree/gizmo.html#webgl.tree/gizmo.axes
[beginHUD]: https://jpcharalambosh.co/webgl.tree/gizmo.html#webgl.tree/gizmo.beginHUD
[bind]: https://jpcharalambosh.co/webgl.tree/draw.html#webgl.tree/draw.bind
[buffer]: https://jpcharalambosh.co/webgl.tree/draw.html#webgl.tree/draw.buffer
[bullsEye]: https://jpcharalambosh.co/webgl.tree/gizmo.html#webgl.tree/gizmo.bullsEye
[cross]: https://jpcharalambosh.co/webgl.tree/gizmo.html#webgl.tree/gizmo.cross
[createCanvas]: https://jpcharalambosh.co/webgl.tree/context.html#webgl.tree/context.createCanvas
[cubemap]: https://jpcharalambosh.co/webgl.tree/texture.html#webgl.tree/texture.cubemap
[decodeRGBE]: https://jpcharalambosh.co/webgl.tree/hdr.html#webgl.tree/hdr.decodeRGBE
[dispose]: https://jpcharalambosh.co/webgl.tree/context.html#webgl.tree/context.dispose
[draw]: https://jpcharalambosh.co/webgl.tree/draw.html#webgl.tree/draw.draw
[drawInstanced]: https://jpcharalambosh.co/webgl.tree/draw.html#webgl.tree/draw.drawInstanced
[encodeRGBE]: https://jpcharalambosh.co/webgl.tree/hdr.html#webgl.tree/hdr.decodeRGBE
[endHUD]: https://jpcharalambosh.co/webgl.tree/gizmo.html#webgl.tree/gizmo.endHUD
[filter]: https://jpcharalambosh.co/webgl.tree/pass.html#webgl.tree/pass.filter
[fragCoord]: https://jpcharalambosh.co/webgl.tree/space.html#webgl.tree/space.fragCoord
[fullscreen]: https://jpcharalambosh.co/webgl.tree/pass.html#webgl.tree/pass.fullscreen
[grid]: https://jpcharalambosh.co/webgl.tree/gizmo.html#webgl.tree/gizmo.grid
[handleLocus]: https://jpcharalambosh.co/webgl.tree/gizmo.html#webgl.tree/gizmo.handleLocus
[helmRig]: https://jpcharalambosh.co/webgl.tree/gizmo.html#webgl.tree/gizmo.helmRig
[hermite]: https://jpcharalambosh.co/webgl.tree/gizmo.html#webgl.tree/gizmo.hermite
[image]: https://jpcharalambosh.co/webgl.tree/pass.html#webgl.tree/pass.image
[init]: https://jpcharalambosh.co/webgl.tree/context.html#webgl.tree/context.init
[lines]: https://jpcharalambosh.co/webgl.tree/gizmo.html#webgl.tree/gizmo.lines
[loadHDR]: https://jpcharalambosh.co/webgl.tree/hdr.html#webgl.tree/hdr.loadHDR
[mapDirection]: https://jpcharalambosh.co/webgl.tree/space.html#webgl.tree/space.mapDirection
[mapLocation]: https://jpcharalambosh.co/webgl.tree/space.html#webgl.tree/space.mapLocation
[mat4Viewport]: https://jpcharalambosh.co/webgl.tree/space.html#webgl.tree/space.mat4Viewport
[pane]: https://jpcharalambosh.co/webgl.tree/gizmo.html#webgl.tree/gizmo.pane
[pick]: https://jpcharalambosh.co/webgl.tree/pick.html#webgl.tree/pick.pick
[pipe]: https://jpcharalambosh.co/webgl.tree/pass.html#webgl.tree/pass.pipe
[pixelRatio]: https://jpcharalambosh.co/webgl.tree/space.html#webgl.tree/space.pixelRatio
[program]: https://jpcharalambosh.co/webgl.tree/pass.html#webgl.tree/pass.program
[state]: https://jpcharalambosh.co/webgl.tree/state.html#webgl.tree/state.state
[readPixel]: https://jpcharalambosh.co/webgl.tree/pick.html#webgl.tree/pick.readPixel
[query]: https://jpcharalambosh.co/webgl.tree/query.html#webgl.tree/query.query
[releasePipe]: https://jpcharalambosh.co/webgl.tree/pass.html#webgl.tree/pass.releasePipe
[renderTarget]: https://jpcharalambosh.co/webgl.tree/target.html#webgl.tree/target.renderTarget
[setCamera]: https://jpcharalambosh.co/webgl.tree/camera.html#webgl.tree/camera.setCamera
[texture]: https://jpcharalambosh.co/webgl.tree/texture.html#webgl.tree/texture.texture
[trackPath]: https://jpcharalambosh.co/webgl.tree/gizmo.html#webgl.tree/gizmo.trackPath
[twgl.bindFramebufferInfo]: https://twgljs.org/docs/module-twgl.html#.bindFramebufferInfo
[twgl.createBufferInfoFromArrays]: https://twgljs.org/docs/module-twgl.html#.createBufferInfoFromArrays
[twgl.createFramebufferInfo]: https://twgljs.org/docs/module-twgl.html#.createFramebufferInfo
[twgl.createProgramInfo]: https://twgljs.org/docs/module-twgl.html#.createProgramInfo
[twgl.createTexture]: https://twgljs.org/docs/module-twgl.html#.createTexture
[twgl.drawBufferInfo]: https://twgljs.org/docs/module-twgl.html#.drawBufferInfo
[twgl.js]: https://twgljs.org/
[twgl.m4]: https://twgljs.org/docs/module-twgl_m4.html
[twgl.primitives]: https://twgljs.org/docs/module-twgl_primitives.html
[twgl.resizeFramebufferInfo]: https://twgljs.org/docs/module-twgl.html#.resizeFramebufferInfo
[twgl.setAttribInfoBufferFromArray]: https://twgljs.org/docs/module-twgl.html#.setAttribInfoBufferFromArray
[twgl.setBuffersAndAttributes]: https://twgljs.org/docs/module-twgl.html#.setBuffersAndAttributes
[twgl.setTextureFromElement]: https://twgljs.org/docs/module-twgl_textures.html#.setTextureFromElement
[twgl.setUniforms]: https://twgljs.org/docs/module-twgl.html#.setUniforms
[twgl.v3]: https://twgljs.org/docs/module-twgl_v3.html
[unproject]: https://jpcharalambosh.co/webgl.tree/space.html#webgl.tree/space.unproject
[upload]: https://jpcharalambosh.co/webgl.tree/texture.html#webgl.tree/texture.upload
[viewFrustum]: https://jpcharalambosh.co/webgl.tree/gizmo.html#webgl.tree/gizmo.viewFrustum
[viewOf]: https://jpcharalambosh.co/webgl.tree/context.html#webgl.tree/context.viewOf
[webgl.tree]: https://github.com/nakednous/webgl.tree
