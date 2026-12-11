# Moccky Studio — 3D Multi-Book Mockup Studio

**Moccky Studio** is a zero-build, single-file 3D web application for staging, lighting, and rendering photorealistic multi-book mockups directly in the browser. Built with **Three.js (v0.170.0)** and **Tailwind CSS**, it features real-time 3D Oriented Bounding Box (OBB) collision detection, procedural book geometry, physically based rendering (PBR) cover finishes, a full 360° studio lighting rig, and up to 3x transparent PNG exports.

---

## Key Features

### Multi-Book Staging & 3D Physics

- **Up to 10 Simultaneous Books:** Add, duplicate, select (via 3D viewport raycasting or the scene outliner), and arrange up to 10 independent books in a single scene.
- **3D Transform Gizmos:** Full interactive `Translate (W)`, `Rotate (E)`, and `Scale (R)` gizmos supporting `Local / World (Q)` coordinate spaces and grid/angle `Snapping (S)`.
- **Real-Time OBB Collision Solver:** Uses the Separating Axis Theorem (SAT) to prevent books from clipping into each other, complete with visual gold wireframe collision feedback and a one-click **Resolve Overlaps** button.
- **Floor Clamping & Quick Poses:** Toggle `Y >= 0` floor stops, drop tilted books cleanly onto the floor plane, or apply instant multi-book layouts (**Single Hero**, **Stack of 3**, **Leaning Duo**, **Fan Row**, and **Cascade**).

### Watertight Procedural Book Geometry & Covers

- **Hardcover & Paperback Bindings:** Dynamically generates custom C-spine curved shells with hinge grooves, cover overhangs, striped headbands, and procedural page-block edge textures.
- **Custom Dimensions & Format Presets:** Adjust width, height, and spine thickness in centimeters, or choose standard presets (_Trade Novel_, _Art Monograph_, _Square Lookbook_, _Pocket Paperback_).
- **Custom Cover Artwork:** Upload separate **Front**, **Spine**, and **Back** images with automatic edge-color sampling for matching board/cloth colors, or use 4 built-in procedural editorial cover sets (_Obsidian Noir_, _Terracotta Art_, _Emerald Botanical_, _Swiss Minimalist_).
- **PBR Surface Finishes:** Switch between **Matte Paper**, **Satin / Silk**, **High Gloss**, and **Linen Cloth** (with procedural weave bump maps), or fine-tune roughness, clearcoat lamination, and grain depth.

### 360° Studio Lighting, Camera & PNG Export

- **3-Point Spherical Lighting Rig:** Control **Key**, **Fill**, and **Rim** lights across full 360° azimuth and elevation (including underlit angles), plus PMREM studio reflections, ACES Filmic tone mapping, and PCF soft shadow controls (up to `4096px`).
- **Unrestricted Camera & Lens Presets:** Orbit freely above or below the floor plane, switch between focal lengths (`85mm Tele`, `50mm Prime`, `28mm Wide`), or jump to presets (_3/4 Hero_, _Straight Front_, _Top-Down Flatlay_, _Low Monumental_, _Worm's-Eye Up_, _Spine Detail_).
- **Clean High-Res PNG Export:** Automatically hides 3D gizmos, grids, and light helpers during capture, supporting **1x (1080p)**, **2x (QHD)**, and **3x (4K+)** resolution scaling with optional transparent alpha backgrounds.

---

## Getting Started

Moccky Studio requires **no build tools, bundlers, or npm dependencies**. Everything runs natively via ES Modules and CDNs.

1. **Clone the repository:**

```bash
git clone https://github.com/your-username/moccky-studio.git
cd moccky-studio
```

2. **Run locally:** Because the app uses `<script type="importmap">`, serve the directory using any lightweight static server:

```bash
# Using Python
python -m http.server 8080

# Or using Node / npx
npx serve .
```

3. Open `http://localhost:8080` in any modern WebGL-enabled browser.

---

## Keyboard Shortcuts

| Key                        | Action                                             |
| -------------------------- | -------------------------------------------------- |
| **`W`**                    | Switch gizmo to **Move / Translate** mode          |
| **`E`**                    | Switch gizmo to **Rotate** mode                    |
| **`R`**                    | Switch gizmo to **Scale** mode                     |
| **`Q`**                    | Toggle **Local / World** transform space           |
| **`S`**                    | Toggle **Grid & Angle Snap** (`0.1` units / `15°`) |
| **`Delete` / `Backspace`** | Remove currently selected book                     |
| **Left Drag**              | Orbit camera 360° around target                    |
| **Right Drag**             | Pan camera                                         |
| **Scroll Wheel**           | Zoom in / out                                      |

---

## Tech Stack

- **3D Engine:** [Three.js v0.170.0](https://threejs.org/) (`OrbitControls`, `TransformControls`, `RoomEnvironment`, `MeshPhysicalMaterial`)
- **Styling:** [Tailwind CSS](https://tailwindcss.com/) (CDN) + Custom Glassmorphism UI
- **Typography:** Google Fonts (_Comfortaa_, _Inter_, _JetBrains Mono_)

---

## License

Distributed under the MIT License. See `LICENSE` for more information.
