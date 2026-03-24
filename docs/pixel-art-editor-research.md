# Open Source Web-Based Pixel Art Editors Research

Research conducted 2026-03-23 for selecting a pixel art editor suitable for creating 16x16 sprite sheets and character sheets for a 2D RPG.

---

## 1. Piskel

- **URL:** https://github.com/piskelapp/piskel
- **Website:** https://www.piskelapp.com/
- **License:** Apache-2.0
- **GitHub Stars:** ~12k
- **Language:** JavaScript, HTML, CSS (pure browser tech)
- **Actively Maintained:** Partially. Dependabot updates run, issues are filed, but core development appears slow. Last meaningful code contributions are infrequent.

### Key Features
- Pencil, eraser, fill, line, rectangle, ellipse, and shape tools
- Animation support with frame timeline and real-time preview
- Onion skinning
- Export to GIF, PNG frames, or sprite sheets (PNG/ZIP)
- Layers support
- Palette management with custom palettes
- Configurable canvas size (works well at 16x16)

### Embeddability
- **Yes.** Dedicated embed repo: https://github.com/piskelapp/piskel-embed
- Can be embedded via iframe in another web app
- Communication via postMessage API
- Can load/save sprites programmatically

### Suitability for 16x16 RPG Sprites
**Excellent.** Piskel was specifically designed for sprite creation and pixel art. The grid-based editor, animation timeline, sprite sheet export, and small-canvas workflow make it ideal for 16x16 work. The Apache-2.0 license is very permissive. The embed capability is a significant advantage for integration into a custom tool.

---

## 2. Pixelorama

- **URL:** https://github.com/Orama-Interactive/Pixelorama
- **Website:** https://pixelorama.org/
- **License:** MIT
- **GitHub Stars:** ~8.5k
- **Language:** GDScript (Godot Engine 4.x); web version compiled via Godot HTML5 export
- **Actively Maintained:** **Yes.** Very active. v1.1.8 released late 2025, portable release Jan 2026. Regular updates, approaching 7-year anniversary.

### Key Features
- Full animation timeline with layers and frames
- Onion skinning and frame tags
- Sprite sheet export (PNG + JSON) with configurable rows/columns
- Sprite sheet import with preset system
- Tileset support with search and rename
- Palette management with multiple palettes
- Tiling mode for seamless patterns
- Extensive drawing tools
- Import/export: PNG, animated PNG, sprite sheets, GIF, video

### Embeddability
- **Limited.** The web version runs as a standalone Godot HTML5 export. It could be embedded via iframe but is not designed as a component library. No JavaScript API for programmatic control. The Godot WASM bundle is relatively large.

### Suitability for 16x16 RPG Sprites
**Very Good.** Feature-rich with proper animation timeline, sprite sheet export, and tileset support. The MIT license is ideal. Main drawbacks: it's built on Godot (not native JS), making deep integration harder, and the web build is heavy. Best used as a standalone editor or iframe embed rather than a tightly integrated component.

---

## 3. Lospec Pixel Editor

- **URL:** https://github.com/lospec/pixel-editor
- **Website:** https://lospec.com/pixel-editor/
- **License:** GPL-3.0
- **Language:** JavaScript (HTML5 Canvas)
- **Actively Maintained:** **No.** The project is no longer in development and is no longer accepting contributions. The editor remains available in its current state but may contain bugs.

### Key Features
- Pencil, eraser, fill, pan, eyedropper, zoom tools
- Adjustable color palettes
- Integration with Lospec Palette List (huge collection of curated palettes)
- Lightweight browser-based canvas editor

### Embeddability
- **Possible.** Pure JavaScript/Canvas app, could be forked and embedded. Uses npm/webpack build. However, GPL-3.0 license is restrictive (copyleft).

### Suitability for 16x16 RPG Sprites
**Fair.** The palette integration with Lospec's database is excellent for pixel art. However, it lacks layers, animation, and sprite sheet export. No longer maintained. The GPL-3.0 license is restrictive. Would require significant development to add missing features.

---

## 4. Dotting (React Component)

- **URL:** https://github.com/hunkim98/dotting
- **NPM:** `dotting`
- **License:** MIT (per GitHub repo)
- **GitHub Stars:** ~56
- **Language:** TypeScript/React
- **Actively Maintained:** Yes, last updated March 2025.

### Key Features
- React component library specifically for pixel art editing
- Pan and zoom support (mouse and touch)
- Extensible canvas grid (adjustable size)
- Brush tool support via props
- Hooks API: useBrush, useData, useDotting, useGrids, useHandlers
- Works on both PC and mobile

### Embeddability
- **Excellent.** This IS an embeddable React component. Install via npm, import, and use directly in any React application. Full programmatic control via hooks and refs.

### Suitability for 16x16 RPG Sprites
**Moderate.** Excellent for embedding a basic pixel canvas into a React app. However, it lacks animation support, layers, sprite sheet export, and palette management out of the box. These would need to be built on top. Best suited as a foundation to build a custom editor rather than a ready-to-use sprite tool.

---

## 5. @curtishughes/pixel-editor (Embeddable JS Library)

- **URL:** https://github.com/CurtisHughes/pixel-editor
- **NPM:** `@curtishughes/pixel-editor`
- **License:** MIT (per npm)
- **Language:** TypeScript
- **Actively Maintained:** Low activity; appears to be a small utility library.

### Key Features
- Minimal HTML Canvas-based pixel editor
- Framework-agnostic (works with React, Vue, vanilla JS, etc.)
- Consumer creates their own tools and UI
- Undo/redo support
- Custom tool implementation API

### Embeddability
- **Excellent.** Designed specifically to be embedded. Provides a minimal canvas API that consumers extend with their own tools and UI.

### Suitability for 16x16 RPG Sprites
**Low-Moderate.** Very minimal out of the box -- no layers, animation, sprite sheet export, or palette tools built in. Purely a canvas abstraction. Useful as a building block but requires substantial development to become a sprite editor.

---

## 6. pixel-art-react

- **URL:** https://github.com/jvalen/pixel-art-react
- **License:** MIT
- **GitHub Stars:** ~400+
- **Language:** JavaScript (React + Redux + ImmutableJS)
- **Actively Maintained:** Low recent activity.

### Key Features
- Multiple frame animation with individual frame duration control
- Export to static image, animated GIF, or sprite sheet
- Custom color palettes (editable per project)
- Undo/redo
- Project save/load (import/export)
- Built with React + Redux

### Embeddability
- **Moderate.** It's a standalone React app, not a component library. Could be forked and integrated into another React app, but it's not packaged as an npm component. Would require extraction and refactoring.

### Suitability for 16x16 RPG Sprites
**Good.** Has animation, sprite sheet export, and palette management. The React+Redux architecture makes it relatively understandable for JS developers. However, it lacks layers and is not actively maintained. Could serve as a good starting point for a fork.

---

## 7. Pixa.Pics

- **URL:** https://github.com/pixa-pics/pixa-pics.github.io
- **Website:** https://www.pixa.pics
- **License:** MIT
- **Language:** JavaScript (web app)
- **Actively Maintained:** Moderate activity.

### Key Features
- Full-featured web-based pixel art editor
- Indexed palette of up to 256 colors
- SVG export for lossless scaling
- Optimized PNG file format (~75% lighter than standard PNG)
- Color palette tools
- NFT/blockchain integration features

### Embeddability
- **Limited.** Standalone web app. Could be self-hosted but not designed as an embeddable component.

### Suitability for 16x16 RPG Sprites
**Moderate.** Good pixel art editor with palette focus and efficient file formats. The 256-color indexed palette is appropriate for retro-style RPG art. However, animation and sprite sheet features are less documented, and the NFT focus suggests different priorities. MIT license is favorable.

---

## 8. Pix2D

- **URL:** https://github.com/gritsenko/Pix2d
- **Web Version:** https://github.com/gritsenko/pix2d_online (WASM)
- **Website:** https://pix2d.com/
- **License:** MIT
- **Language:** C# (.NET MAUI) with WASM web version; web wrapper is JS/CSS/HTML
- **Actively Maintained:** Yes, recent releases.

### Key Features
- Animation support with timeline
- Sprite sheet creation
- Modern UI across desktop and mobile
- Web version runs entirely in browser (WASM)
- Work saved locally in browser
- Designed by a game developer for game developers

### Embeddability
- **Limited.** The web version is a WASM application. Can be iframe-embedded but not used as a JS component. The WASM bundle may be large.

### Suitability for 16x16 RPG Sprites
**Good.** Made by a game developer specifically for game art, sprites, and pixel art. Animation and sprite sheet support built in. MIT license. The web version works but is a WASM app rather than native JS, making deep integration harder.

---

## 9. LibreSprite / Dotto

- **URL (LibreSprite):** https://github.com/LibreSprite/LibreSprite
- **URL (Dotto):** https://github.com/LibreSprite/Dotto
- **Website:** https://libresprite.github.io/
- **License:** GPL-2.0
- **Language:** C++ (LibreSprite), C++ (Dotto); Emscripten web support
- **Actively Maintained:** LibreSprite has organizational activity in 2026; Dotto last updated Aug 2024.

### Key Features
- Fork of last GPL-2.0 commit of Aseprite (professional-grade feature set)
- Real-time animation previews, onion skinning
- Multiple sprites editing simultaneously
- Layers and frames
- Ready-to-use and customizable palettes
- Tiled drawing mode for patterns/textures
- Pen pressure support
- Pixel-precise tools (filled contour, polygon, shading mode)

### Embeddability
- **Limited.** Desktop-native C++ application. Emscripten web build is possible but results in a large WASM bundle. Not designed for embedding as a component.

### Suitability for 16x16 RPG Sprites
**Good features, poor web integration.** LibreSprite has essentially Aseprite-level features (the gold standard for pixel art), but the GPL-2.0 license is restrictive (copyleft), the web build via Emscripten is heavy, and it's not designed for web embedding. Best as a standalone desktop tool.

---

## 10. Ayanami

- **URL:** https://github.com/KamiC6238/ayanami
- **License:** Not clearly documented (check repo)
- **Language:** JavaScript/TypeScript (web-based)
- **Actively Maintained:** New project, sprite animation added June 2025.

### Key Features
- Sprite animation support
- Pixel art drawing tools
- Pixel-style UI (uses Pixel-Corners)
- Free online tool
- Inspired by Aseprite

### Embeddability
- **Unknown.** Appears to be a standalone web app. Likely could be self-hosted.

### Suitability for 16x16 RPG Sprites
**Uncertain.** Very new project with limited documentation. Has animation support which is valuable. Worth monitoring but too immature for production use.

---

## 11. Klecks (Kleki)

- **URL:** https://github.com/bitbof/klecks
- **Website:** https://kleki.com/
- **License:** MIT
- **Language:** TypeScript (migrated from JavaScript in 2021)
- **Actively Maintained:** Yes, community-funded, actively developed.

### Key Features
- Full painting tool (more general-purpose than pixel-art-specific)
- Layers support
- PSD import/export
- Filters (via glfx.js)
- Brush and drawing tools
- Bundled with Parcel

### Embeddability
- **Yes.** Designed to run standalone or embed for drawing communities. MIT license.

### Suitability for 16x16 RPG Sprites
**Low.** Klecks is a general-purpose painting tool, not optimized for pixel art. It lacks pixel-specific features like snap-to-grid, indexed palettes, animation timelines, and sprite sheet export. Not recommended for this use case.

---

## Summary Comparison

| Editor | License | JS/TS Native | Embeddable | Layers | Animation | Sprite Sheet Export | Palette Mgmt | Active | 16x16 Suitability |
|---|---|---|---|---|---|---|---|---|---|
| **Piskel** | Apache-2.0 | Yes | Yes (iframe+API) | Yes | Yes | Yes | Yes | Partial | Excellent |
| **Pixelorama** | MIT | No (Godot/WASM) | iframe only | Yes | Yes | Yes | Yes | Yes | Very Good |
| **Lospec Editor** | GPL-3.0 | Yes | Fork possible | No | No | No | Yes | No | Fair |
| **Dotting** | MIT | Yes (React) | Yes (component) | No | No | No | No | Yes | Moderate |
| **@curtishughes/pixel-editor** | MIT | Yes (TS) | Yes (component) | No | No | No | No | Low | Low |
| **pixel-art-react** | MIT | Yes (React) | Fork/extract | No | Yes | Yes | Yes | Low | Good |
| **Pixa.Pics** | MIT | Yes | Self-host | Partial | Partial | Partial | Yes | Moderate | Moderate |
| **Pix2D** | MIT | No (WASM) | iframe only | Yes | Yes | Yes | Yes | Yes | Good |
| **LibreSprite** | GPL-2.0 | No (C++/WASM) | iframe only | Yes | Yes | Yes | Yes | Moderate | Good (features) |
| **Ayanami** | Unknown | Yes | Unknown | Unknown | Yes | Unknown | Unknown | New | Uncertain |
| **Klecks** | MIT | Yes (TS) | Yes | Yes | No | No | No | Yes | Low |

---

## Recommendations

### Best Overall: Piskel
Piskel is the strongest candidate for a 16x16 RPG sprite editor. It offers:
- Full sprite sheet and animation workflow
- Apache-2.0 license (very permissive)
- Pure JavaScript (no WASM overhead)
- Dedicated embed support with iframe + postMessage API
- Designed specifically for the sprite/pixel art use case
- Reasonable codebase size for forking/customization

The main concern is reduced maintenance activity, but the codebase is mature and stable.

### Best If Standalone Is Acceptable: Pixelorama
If the editor can run as a standalone page (embedded via iframe without deep JS integration), Pixelorama offers the richest feature set with MIT license and very active development. The Godot web export is heavier but fully functional.

### Best For Deep React Integration: Dotting + Custom Development
If the goal is a tightly integrated React component, Dotting provides the canvas foundation, but animation, layers, sprite sheet export, and palette management would need to be built on top. pixel-art-react could also serve as a reference or starting point.

### Best For Forking: Piskel or pixel-art-react
Both have permissive licenses (Apache-2.0 and MIT respectively), are written in JavaScript/React, and have the core features needed. Piskel is more mature; pixel-art-react is more modern in architecture.
