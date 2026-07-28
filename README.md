# SurfaBeam

A phone-friendly projection mapping web app. Draw colliders over real-world objects, project images/video/procedural materials onto them, and play physics-based games (falling balls) that treat the mapped shapes as colliders — all from a single HTML file, no install, no build step.

Inspired by apps like SurfaBeam Pro and HeavyM.

## Quick start

This is a single static file (`index.html`) — no build, no dependencies to install.

```bash
# from this folder
python -m http.server 8000
```

Then open `http://localhost:8000` on the device running the projector.

**On iPhone / mobile:** the microphone, camera, and fullscreen APIs require **HTTPS** (browsers block them on plain `http://` except on `localhost`). To test on your phone over the same network, tunnel the local server through HTTPS, e.g.:

```bash
cloudflared tunnel --url http://127.0.0.1:8000
```

This prints a public `https://…trycloudflare.com` URL you can open on any device, on any network. See [Deploying](#deploying) below for a permanent link.

## Core concepts

- **Shapes** — rectangles, circles, or freeform polygons drawn on the canvas, normalized to the viewport (0–1 coordinates) so they stay correctly placed across screen sizes and rotations.
- **Media** — each shape can show a picture, a video, a generative effect, or a faux-3D material, clipped to the shape's outline.
- **Modes** — `Map` (edit), `Play` (physics sandbox), `Project` (fullscreen output for the actual projector).

## Modes

### 🗺 Map

Draw and edit the shapes that correspond to real objects the projector will light up.

| Tool | Action |
|---|---|
| Select (arrow) | Tap a shape to select it. Drag to move. Handles let you resize/reshape/rotate. |
| Rectangle | Drag to draw a rectangle. |
| Circle | Drag to draw a circle. |
| Polygon | Tap to add points; tap near the start point (or double-tap) to close the shape. |
| Properties (sliders) | Opens the shape's properties panel (media, colors, physics, fit). |
| Delete | Deletes the selected shape. |
| Clear all | Deletes all shapes. |

**Double-tap any shape** to jump straight to its properties panel.

#### Shape properties

- **Media** — pick an image or video from the device, or clear it (✕). Media is clipped to the shape and cover-fit by default.
- **Fit media** — Zoom slider (0.3×–5×) and Offset X/Y sliders to pan/scale the image or video inside the shape when it doesn't line up with the object.
- **Effect** — procedural animated fills: `Stripes`, `Plasma`, `Checker`, `Sweep`, `Strobe`.
- **Material** — faux-3D lit materials: `Metal`, `Chrome`, `Gold`, `Glass`, `Wood`, each with an animated specular highlight for a sense of depth.
- **Fill / Stroke** — base color and outline color.
- **Bounciness** — restitution used when the shape acts as a physics collider.
- **Outline in Play/Project** — whether the shape's outline stays visible outside of Map mode (shapes with no media are otherwise invisible in Play/Project, acting as pure invisible colliders).
- **Collider** — whether the shape participates in physics at all.

### 🎮 Play

A physics sandbox (via [Matter.js](https://brm.io/matter-js/)) for testing how balls interact with your mapped shapes before projecting.

**Scene presets:**

| Preset | Behavior |
|---|---|
| Pit | Gravity on, floor on — classic ball pit. Tap to drop balls. |
| Rain | Gravity on, floor off — endless falling balls, no accumulation. |
| Float | Zero gravity — balls drift where flicked. |
| Still | Physics frozen, no balls — pure projection-mapping preview. |

Individual toggles (Gravity / Floor / Rain / Shake / Clear) are also available and switch the preset indicator to "custom" when used directly.

### 📽 Project

Fullscreen output mode with no UI, pure black background — what actually goes to the projector. Runs the same physics/scene as Play. **Triple-tap anywhere to exit.**

- Real fullscreen is requested where supported (desktop/Android Chrome); iOS Safari falls back to a pseudo-fullscreen mode that fills the visible viewport (iOS only exposes a true no-chrome fullscreen via **Add to Home Screen**).

## Top bar

| Button | Action |
|---|---|
| Mic | Toggle microphone audio-reactivity — effects/materials speed up with loudness, flash on detected beats, and beats spawn ball bursts in Play/Project. |
| Calibrate | Open **Calibrate** — camera-assisted projector alignment (see below). |
| Sequencer | Open **Sequencer** — organize saved presets into a cued show. |
| Blackout | Instant **Blackout** toggle. |
| Fullscreen | Toggle fullscreen. |
| Presets | Open **Presets** — save/load/delete named scenes. |

Both toolbars (top pill, side pill) have a drag handle — drag them anywhere on screen; position is remembered.

## Presets & Sequencer

- **Presets** — save the current set of shapes (geometry, colors, effects/materials, physics) under a name. Load, overwrite, or delete any saved preset. The current working state also auto-saves every 2 seconds so a refresh doesn't lose work.
- **Sequencer** — arrange saved presets into an ordered show:
  - Tap a tile to load that preset with a smooth crossfade transition.
  - ▶ **Autopilot** auto-advances through the sequence on a timer (configurable interval).
  - ⏮ / ⏭ step manually.
  - Long-press a tile to reorder it.
  - ◼ **Blackout** is available here too for a live "panic button".

> **Note:** image/video files themselves are stored in the browser's IndexedDB (not just referenced by path — browsers don't expose real file paths for security reasons), so they persist across reloads and are restored automatically when a preset loads. This storage is local to the browser/device it was created on.

## Calibrate — camera-assisted projector alignment

Helps line up the projected canvas with real objects using nothing but your phone's camera — no external libraries, runs entirely in-browser.

1. **Capture fiducials** — the canvas displays four colored corner markers (red/green/blue/yellow, each with a center dot). Photograph them (or upload a photo) with your phone; the app detects each marker's center by color and computes a homography between canvas space and photo space. Detected markers can be dragged to correct any misdetection before confirming.
2. **Pre-warp** — once calibrated, toggle a perspective pre-warp (CSS `matrix3d`) so content displays rectangular even when the projector is off-axis.
3. **🔍 Auto-detect objects** — take/upload a photo of the real scene; a pure-JS edge-detection pass (Sobel + dilation + connected components) finds rectangular objects (like picture frames) and proposes shapes. Review each detection (tap to include/exclude) before creating them.
4. **✏ Trace objects** — manually tap around an object's outline on the photo to create a polygon shape by hand, for objects auto-detect can't isolate.
5. **↔ Align shapes** — drag markers for your existing shapes onto their real position in a new photo to nudge them into place (translation only).
6. **🗑 Clear calibration** — resets the homography and turns off pre-warp.

Calibration (homography + fiducial points + pre-warp state) persists in `localStorage` across reloads.

**Desktop tip:** camera capture only makes sense on the device actually pointed at the room. On desktop, use **👁 Show pattern on canvas** to display the fiducial pattern, photograph it with your phone, then transfer the photo to the desktop (AirDrop / cloud / email) and use the **Upload** variant of each action instead of **Camera**.

## Deploying

Since it's one static file, any static host works:

- **GitHub Pages** — Settings → Pages → Deploy from branch (`main`, root). Free HTTPS URL, solves the mic/camera-needs-HTTPS requirement on iOS without a tunnel.
- **Cloudflare Pages** / **Netlify Drop** — drag-and-drop or `wrangler pages deploy .`.

## Browser support notes

- **iOS Safari**: no true chromeless fullscreen for non-video elements — use "Add to Home Screen" for a fullscreen-like launch, or accept the pseudo-fullscreen fallback (hides UI, fills the visible viewport).
- **Video autoplay**: videos are explicitly resumed on every mode switch and canvas tap, since iOS requires a fresh user-gesture-triggered `.play()` call.
- **Microphone**: requires HTTPS (or `localhost`) and user permission.
- **Storage caps**: IndexedDB media storage is subject to per-origin browser quotas (Safari ~500 MB–1 GB, Chrome typically more generous).

## Tech

Plain HTML/CSS/JS, [Matter.js](https://brm.io/matter-js/) (via CDN) for 2D physics. No build step, no framework, no bundler.
