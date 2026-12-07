---
name: html-motion-studio
description: >-
  Studio-grade 1080p 60fps HTML, Three.js PBR, Canvas2D, and Web Audio motion
  graphics production skill. Enforces native 1080p craft, Apple Keynote smoked
  obsidian glass UI with optical Inter typography, single-axis #cameraRig
  discipline, 2-frame Sakuga impact frames, blocky pixel-mosaic + glowing +/1/0
  glitch reveals, 3D wireframe-to-PBR prop crossfades, true 1:1 card-to-window
  shape-morph match-cuts, extruded 3D PBR cards with 2-half edge-on flips, hard
  digital 808/rage audio with MP3 beat-offset scrubbing, interactive AE Segment
  Graph Editor drawer, and 1-click zero-token local 60fps video rendering. Use
  whenever creating or refining HTML/WebGL/Canvas motion graphics videos or
  interactive motion compositions.
---

# HTML Motion Studio (`html-motion-studio`)

Production standard for building studio-grade **1080p (`1920×1080`, native 60fps)** HTML + Three.js + Canvas2D + Web Audio motion graphics compositions with deterministic `window.__seek(t)` scrubbing, interactive **After Effects-style Segment Graph Editor**, beat-synced audio offset controls, and **1-click local 60fps video export (`0` AI tokens)**.

---

## 1. Core Visual & Motion Laws (Always Active Unless Overridden)

### 1.1 Native 1080p 60fps Craft & Cohesive Tactile Finish
- **Native `1920×1080` Stage**: Author the master stage `#comp` at `1920×1080` (`16:9`) or `1080×1920` (`9:16`), scaled cleanly to fit the viewport via CSS `transform: scale(stageWidth / 1920)`.
- **Upscale Sub-1080p Footage First**: If lead-in footage is `< 1080p`, upscale cleanly with FFmpeg Lanczos + mild unsharp before integrating:
  ```bash
  ffmpeg -y -i input.mp4 -vf "scale=1920:1080:flags=lanczos,unsharp=5:5:0.65:5:5:0.0" -c:v libx264 -crf 17 -pix_fmt yuv420p -c:a copy leadin.mp4
  ```
- **Banned Unprompted Effects**:
  - **NO `12fps` posterize-time stutter** — run native buttery `60fps`.
  - **NO heavy dirty grunge / flickering film scratches**.
  - **NO wiggly SVG `<feDisplacementMap>` lens warps** on impact frames (causes watery, cheap distortion).
- **Whole-Video Subtle Tactile Paper Overlay**: Render one static procedural paper-fiber / fine matte grain `<canvas>` (`1920×1080`, `mix-blend-mode: soft-light`, `opacity: 0.18–0.24`, `pointer-events: none`) above the entire stage so live video, 3D WebGL, and UI glass share one cohesive surface.

### 1.2 Single-Axis `#cameraRig` Discipline
- Wrap all visual layers (video, 3D WebGL canvas, reveal canvas, UI window, impact overlays) inside a single `#cameraRig` (`1920×1080`).
- **One Clean Camera Intent Per Beat**:
  - **Pre-Impact Focus Zoom**: Push `#cameraRig` (`1.00 → 1.15`) anchored on the focal object while a crisp **Camera Autofocus Reticle** (yellow square + 4 inward ticks) rises into place and locks focus.
  - **Overhead Table Beats**: Use pure vertical height zoom (`1.00 → 1.085 → 1.00`) — never combine simultaneous X/Y drift with WebGL camera panning.
  - **Focal UI Interaction**: Zoom (`1.00 → 1.24`) strictly onto a clicked folder/button during double-click, then settle cleanly back to `1.00`.
  - **Reading & Card-Inspection Beats**: Hold `#cameraRig` **100% steady at `scale(1.0)`** while cycling cards/slides so typography stays effortless to read.

### 1.3 Asymmetric After Effects Speed-Graph Curves
- Never use flat `linear` or symmetric `ease-in-out` on hero motion.
- Drive every transition through a Newton-Raphson `cubicBezier(t, x1, y1, x2, y2)` solver using **asymmetric speed-graph curves** (explosive launch → long silky settle, e.g. `[0.16, 1.0, 0.28, 1.0]` or `[0.18, 1.0, 0.32, 1.0]`).
- Add subtle **anticipation (`0.12–0.15s` press/dip `scale: 1.0 → 0.96`)** right before major shape morphs or launches.

```js
function cubicBezier(t, x1, y1, x2, y2) {
  t = Math.max(0, Math.min(1, t));
  if (t === 0 || t === 1) return t;
  const cx = 3 * x1, bx = 3 * (x2 - x1) - cx, ax = 1 - cx - bx;
  const cy = 3 * y1, by = 3 * (y2 - y1) - cy, ay = 1 - cy - by;
  const sx = u => ((ax * u + bx) * u + cx) * u;
  const sy = u => ((ay * u + by) * u + cy) * u;
  const dx = u => (3 * ax * u + 2 * bx) * u + cx;
  let u = t;
  for (let i = 0; i < 6; i++) {
    const err = sx(u) - t;
    if (Math.abs(err) < 1e-5) break;
    const d = dx(u);
    if (Math.abs(d) < 1e-6) break;
    u -= err / d;
  }
  return sy(Math.max(0, Math.min(1, u)));
}
```

---

## 2. Signature Visual & 3D Architecture Recipes

### 2.1 2-Frame Sakuga Impact + Blocky `40×40px` Mosaic Glitch Reveal
- **2-Frame Sakuga Impact (`~55ms`)**: On beat drop, flash `filter: invert(1) contrast(2.4) saturate(0)` on `#comp` for 2–3 frames with radial black/white manga speed lines + a fast exponential decay camera shake (`0.28s`, `Math.exp(-p * 10)`).
- **Seek-Safe Mosaic Reveal**: Keep `<video>` at `opacity: 1` underneath during partial reveal while blitting `40×40px` snapped grid tiles from the WebGL 3D canvas (`preserveDrawingBuffer: true`) onto `#glitchRevealCanvas`. Along the expanding circular perimeter, render flickering `+`, `1`, and `0` glyphs with additive Gold (`#F5B800`), Cyan (`#38BDF8`), and White blooms. Once radius covers the frame, swap cleanly to the live WebGL canvas.

### 2.2 Offline Three.js 3D PBR Workbench (`Wireframe → Solid PBR` + Color Bloom)
- Vendor `three.module.min.js` locally (`./vendor/three.module.min.js`) so the composition runs 100% offline with zero CDN failures.
- Build a procedural Studio Softbox HDRI via `THREE.PMREMGenerator` for realistic metallic/ceramic reflections.
- **Selective Wireframe Crossfade**: Pair 3D perimeter desk props (ceramic mug, brushed metal ruler, succulent pot, notepad/pens, card stack) with additive wireframe clones (`MeshBasicMaterial({ wireframe: true, blending: AdditiveBlending })`), crossfading smoothly from glowing wireframe → solid `MeshStandardMaterial` PBR while the base surface blooms from **`saturate(0)` B&W → `saturate(1)` full color** (`PCFSoftShadowMap` enabled, **never** put wireframe lines on flat background boards/mats).
- Layer an additive **Volumetric Diagonal Sun Godrays** shader plane + subtle floating dust motes.

### 2.3 True 1:1 Shape-Morph Match-Cut (`Card / Prop → App Window`)
Never fake a card-to-window transition with a simple crossfade. Morph **one continuous rounded-rectangle shell**:
- **Outer Shell (`#macosWindow`, `overflow: hidden`)**: Interpolate exact pixel `width`, `height`, `border-radius`, `translate3d`, `rotate`, and `background-color` from the hero card's exact on-table pose (`e.g. 237×156px @ -2°`) to the full centered window (`1580×880px @ 0°`).
- **Zero-Reflow Inner UI (`#macWindowInner`)**: Lock the inner window layout at fixed `width: 1580px; height: 880px; position: absolute; left: 50%; top: 50%; transform: translate(-50%, -50%) scale(0.64 → 1.0)` so sidebars and typography **never squish or wrap** while cropped cleanly by the expanding outer shell.
- **Visual Continuity Details**: Thin the card's outer border rim (`10px → 0px`) into the glass border, pin corner badges (`top/left`, `bottom/right`) so they ride the expanding corners directly into the window's top-left traffic lights, and motion-blur dissolve (`blur: 0 → 12px`) the card's center emblem into the incoming UI grid.

### 2.4 Extruded 3D Physical PBR Cards & Seamless 2-Half Spin-Flip
- Build real 3D rounded cardstock via `THREE.ExtrudeGeometry` (`bevelEnabled: true`, visible off-white paper edge thickness group + laminated `MeshPhysicalMaterial` front/back with procedural linen `bumpMap` and `clearcoat: 0.55`).
- Use a **feathered radial gradient canvas texture** on a shadow plane underneath the card (never use harsh rectangular shadow planes that show boxy gray edges over dark glass).
- **Match WebGL Aspect Ratio 1:1 to CSS** (`renderer.setSize(W, H, false)` + `setPixelRatio(Math.min(devicePixelRatio, 2))`), and re-bake `CanvasTexture`s after `document.fonts.load(...)` resolves.
- **2-Half Edge-On Flip (`0° → +90° / -90° → 0°`)**:
  - `0..42%` progress: Outgoing card accelerates `rotateY: 0 → +90°` (edge-on) — **never hide outgoing card on frame 0**.
  - `42..100%` progress: Swap at exact `90°` edge-on to incoming card and decelerate `-90° → 0°`.
- **Multi-Card 3D Outro Fan**: Pull `camera.position.z` back smoothly (`e.g. 7.6 → 10.25`) and step `z` depths strictly (`Card 1 < Card 2 < Card 3 < Card 4`, accounting for `dx * sin(ry)` edge rotation!) so Card 4 sits cleanly in front of Card 3 with generous margin on all 4 sides.

### 2.5 Apple Keynote Dark Smoked Obsidian Glass & Optical Typography
- **Backdrop Contrast**: Darken and blur the background 3D scene (`filter: blur(14px) brightness(0.44)`) when the glass window opens so foreground typography has effortless contrast.
- **Smoked Obsidian Glass**: `background: rgba(15, 19, 27, 0.56)`, `backdrop-filter: blur(38px) saturate(1.55)`, `border: 1.5px solid rgba(255, 255, 255, 0.18)`, top specular `inset 0 1px 0 rgba(255, 255, 255, 0.28)`.
- **Apple Optical Display Typography**: Stage variable `InterVariable.woff2` locally:
  - Eyebrow: Borderless `12.5px` uppercase (`letter-spacing: 0.10em`) + glowing `7px` color dot (no clunky pill border).
  - Headline: Semibold `600` (never bloated `900` Black!), `font-variation-settings: "opsz" 32`, `letter-spacing: -0.036em`, `line-height: 1.07`, subtle vertical metallic gradient (`#ffffff → rgba(196, 208, 224, 0.78)`).
  - Spec Table: Borderless hairline `1px` dividers (`rgba(255,255,255,0.08)`), concise 2-row metadata.
  - Text Entrance: **Apple Soft Blur-Fade** (`blur(8px → 0px)` + `translate3d(0, 14px → 0, 0)` staggered by `60ms`).
- **Apple Segmented Liquid-Glass Pill Dock**: Single capsule track (`border-radius: 999px`), **zero `transform: scale()` on text** (keeps subpixel rendering razor-sharp), glowing `7px` jewel dots, and a deterministically gliding + liquid-stretching active glass capsule (`#qlActivePill`).

---

## 3. Audio, Human-Touch Graph Editor & Zero-Token Local Render

### 3.1 Hard Digital / Rage Sound Design + MP3 Beat-Offset Scrubber
- **Ban Generic Windy Whooshes** on sharp digital/UI edits. Combine:
  1. Synthesized distorted **808 sub-thumps** (`sine` pitch-envelope `130Hz → 42Hz` over `90ms` through soft waveshaper).
  2. High-passed micro-glitch stutters (`hpFreq: 1200–1500Hz`, `dur: 0.18–0.28s`) and crisp shutter/UI clicks.
  3. **Slow-Mo Lowpass Drop**: Sweep `<video>` and BGM `BiquadFilterNode` (`lowpass`) from `18000 Hz → 380–440 Hz` on slow-mo impact.
- **Custom MP3 Loader + Live Offset Scrubber (`⏱`)**:
  - Provide a `🎵 Load MP3` button + `⏱` Start-Offset slider & numeric seconds input (`step="0.05"`, auto-sized to `audio.duration`, persisted in `localStorage`).
  - Sync every frame via `targetAudioTime = mp3Offset + t`.
  - **Paused Beat-Drop Audition**: When paused (e.g. parked on the impact frame) and the user drags the `⏱` offset slider, play a `0.45s` audition snippet at `mp3Offset + currentTime` so they can align any song's beat drop by ear.

### 3.2 Mandatory `🎛 AE Segment Graph Editor` Drawer
Include a collapsible drawer (`z-index: 999`) with:
- Clickable timestamped segments that auto-snap the playhead into the selected transition.
- Draggable Cubic-Bezier handles plotting both **Value Graph (white)** and **Speed Graph (cyan derivative)** + live playhead needle.
- **`🔁 Loop` Work-Area Toggle** (`seg.start - 0.12s` → `seg.end + 0.28s`), live intensity sliders, `localStorage` persistence, `↺ Reset`, and `📋 Copy JSON`.

### 3.3 Mandatory 1-Click Zero-Token Local `🎬 Render` Button
Include a `🎬 Render` button in the playback HUD that records the live `1920×1080` stage at `60fps` + full Web Audio master mix (`SFX + video lowpass + custom MP3 with offset`) locally in the browser using `0` AI tokens:
- Hide HUD/drawers (`body.render-mode`) so `#comp` fills the clean viewport.
- Capture tab video via `navigator.mediaDevices.getDisplayMedia({ preferCurrentTab: true, video: { frameRate: 60 } })` + Region Capture `CropTarget.fromElement(stageOuter)` when supported.
- Merge video track with `audioCtx.createMediaStreamDestination().stream` into `MediaRecorder` (`18 Mbps` video / `256 kbps` audio, preferring `video/mp4;codecs=avc1,mp4a.40.2` with `video/webm;codecs=vp9,opus` fallback) and auto-download on completion.

---

## 4. Pre-Delivery Visual & Technical QA Checklist
1. **Syntax & Asset Check**: Run `node --check` on all `.js` modules and inline `<script type="module">` blocks; verify HTTP `200` on all local vendor/font/media files with `0` console errors.
2. **Multi-Frame Transition Scrub**: Scrub `window.__seek(t)` across impact frame, mosaic reveal midpoint, card-to-window morph midpoint (`p ≈ 0.45`), card flip edge-on handoff (`p ≈ 0.42`), and multi-card outro fan (`p = 1.0`).
3. **Framing & Z-Order Audit**: Confirm `0%` frustum clipping on 3D card fans, strict `1 < 2 < 3 < 4` Z-stacking with zero plane intersection, crisp `1:1` canvas aspect ratios, and effortless Apple dark-glass text legibility.
