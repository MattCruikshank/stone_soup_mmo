# Web-Based Asset Editors for 2D RPG

Open source, browser-based editors for every asset type in the game. Prioritized by embeddability (can it live inside our app?) and license permissiveness.

---

## Pixel Art / Sprite Sheets

For drawing 16x16 character sheets, tilesets, and item sprites.

| Editor | License | Embeddable | Maintained | Notes |
|--------|---------|------------|------------|-------|
| **[Piskel](https://github.com/piskelapp/piskel)** | Apache-2.0 | Yes (iframe + postMessage via [piskel-embed](https://github.com/piskelapp/piskel-embed)) | Stable/mature | Pure JS/HTML/CSS. Animation timeline, layers, onion skinning, sprite sheet export, palette management. Purpose-built for small sprites like 16x16. ~12k stars. |
| **[Pixelorama](https://github.com/Orama-Interactive/Pixelorama)** | MIT | Iframe only (Godot WASM) | Very active | Richest feature set: animation, onion skinning, tilemap layers, sprite sheet import/export. ~9k stars. Heavier than Piskel due to WASM. |
| **[Dotting](https://github.com/hunkim98/dotting)** | MIT | Yes (React component, npm) | Active | Lightweight React pixel canvas with hooks. No animation/layers built-in — you'd build those on top. Good if you want deep integration. |
| **[pixel-art-react](https://github.com/jvalen/pixel-art-react)** | MIT | Forkable (React+Redux) | Low | Animation and sprite export. Good fork candidate for customization. |
| **[Pix2D](https://github.com/gritsenko/Pix2d)** | MIT | Iframe (WASM) | Active | Game-developer-oriented. Web version via [pix2d_online](https://github.com/gritsenko/pix2d_online). |
| **[LibreSprite/Dotto](https://github.com/LibreSprite/Dotto)** | GPL-2.0 | Iframe (WASM) | Active | Aseprite-level features but GPL and heavy C++ WASM build. |
| **[Lospec Pixel Editor](https://github.com/lospec/pixel-editor)** | GPL-3.0 | Yes (JS) | Abandoned | Great palette integration via Lospec. No layers or animation. |

**Recommendation:** Piskel for a ready-to-embed solution. Dotting if building a custom React-based editor.

---

## Tile Map Editor

For building game worlds by placing tiles on a grid.

| Editor | License | Embeddable | Maintained | Notes |
|--------|---------|------------|------------|-------|
| **[tilemap-editor](https://github.com/blurymind/tilemap-editor)** | MIT | **Yes** (30kb, zero deps, npm package, `onApply` callback) | Active | Purpose-built for embedding. Multiple tilesets, layers, paint/fill/eraser tools. PWA. Custom exporters supported. |
| **[Mapvania](https://github.com/hlorenzi/mapvania)** | Check repo | Standalone | Active | Auto tile brushes, object entities, collision attributes, File System Access API. Best standalone option. |
| **[Textyle](https://github.com/stefandevai/textyle)** | Check repo | Standalone (React) | Early dev | React + WebGL + Rust/WASM. JSON export. |
| **[Macavity/mapeditor](https://github.com/Macavity/mapeditor)** | Check repo | No (PHP backend) | Legacy | Only web editor with Tiled TMX/JSON import. |

**Reference (desktop):**
- [Tiled](https://github.com/mapeditor/tiled) (GPL-2.0) — industry standard, defines TMX/JSON formats. Many JS parsers exist.
- [LDtk](https://github.com/deepnight/ldtk) (MIT) — modern level editor, JSON export.

**Recommendation:** tilemap-editor for embedding. Mapvania as a standalone editing tool.

---

## Dialog / Narrative

For writing NPC dialog trees with branching, variables, and conditions.

### Ready-to-Use Dialog Tree Editors

| Editor | License | Embeddable | Maintained | Notes |
|--------|---------|------------|------------|-------|
| **[DialogBench](https://github.com/ctresb/dialogbench)** | MIT | Yes (vanilla JS, no deps) | Active | Visual drag-and-drop. Blocks, responses, variables, boards system. JSON export for Unity/Godot/web. |
| **[Dialogger](https://github.com/Descrout/dialogger)** | MIT | Yes (web) | Stable | Characters, dialogs, setters, conditions, timed dialogs. JSON export. [Live demo](https://dialogger.netlify.app/). |
| **[Talkit](https://github.com/ajboni/Talkit)** | MIT | Yes (web, jointJS) | Stable | Text/Choice/Set/Branch nodes. JSON export. |
| **[Arrow](https://github.com/mhgolkar/Arrow)** | MIT | PWA | Active | Scenes, macros, variables, characters, logic nodes. JSON/HTML/CSV export. Includes runtime SDK ("Bow"). |

### Scripting Languages + Editors

| System | License | Web Editor | Runtime | Notes |
|--------|---------|------------|---------|-------|
| **[Yarn Spinner](https://github.com/YarnSpinnerTool/YarnSpinner)** + **[YarnClassic](https://github.com/blurymind/YarnClassic)** | MIT | [try.yarnspinner.dev](https://try.yarnspinner.dev/), [YarnClassic](https://blurymind.github.io/YarnClassic/) | [yarn-bound](https://github.com/mnbroatch/yarn-bound) (MIT, npm) | Screenplay-like syntax. YarnClassic was embedded into GDevelop — proven embeddable. Exports Yarn/JSON/Ink/Twee/XML. |
| **[Ink](https://github.com/inkle/ink)** + **[inkjs](https://github.com/y-lohse/inkjs)** | MIT | [Inky](https://github.com/inkle/inky) (Electron desktop) | inkjs (MIT, zero deps, npm) | Powerful narrative language. Used in 80 Days, Heaven's Vault. inkjs compiles and runs Ink in browser. |
| **[Crochet](https://github.com/FaultyFunctions/Crochet)** | Open source | [Web](https://faultyfunctions.github.io/Crochet/) | Yarn 2.0 compatible | Node-based Yarn 2.0 editor. Spellcheck, labels, visual styling. |

### Interactive Fiction Editors

| Editor | License | Notes |
|--------|---------|-------|
| **[Twine 2](https://github.com/klembot/twinejs)** | GPL-3.0 | Visual passage editor. Multiple story formats (Harlowe, SugarCube). Publishes self-contained HTML. [twinery.org](https://twinery.org/). |
| **[Borogove IDE](https://github.com/vorple/borogove-ide)** | MIT | Online IDE for Ink, Inform 7/6, Hugo, Dialog, Dendry. [borogove.app](https://borogove.app/). |

### Build-Your-Own Dialog Editor

| Framework | License | Notes |
|-----------|---------|-------|
| **[React Flow (xyflow)](https://github.com/xyflow/xyflow)** | MIT | Node-based UI framework for React/Svelte. Custom nodes and edges. 20k+ stars. |
| **[Rete.js](https://github.com/retejs/rete)** | MIT | Visual programming framework. React/Vue/Angular/Svelte. Plugin architecture. |

**Recommendation:** DialogBench or Dialogger for a quick embed. Yarn + yarn-bound or Ink + inkjs for a mature scripting system with browser runtime.

---

## Music

For composing game music — chiptune, tracker, or general.

| Editor | License | Embeddable | Maintained | Notes |
|--------|---------|------------|------------|-------|
| **[BeepBox](https://github.com/johnnesky/beepbox)** | MIT | Yes (synth engine) | Active | Chiptune music editor. Perfect for retro RPG music. [beepbox.co](https://www.beepbox.co/). |
| **[JummBox](https://github.com/jummbus/jummbox)** | MIT | Yes (synth engine) | Active | BeepBox fork with more features — more instruments, effects, and fine control. |
| **[BassoonTracker](https://github.com/steffest/BassoonTracker)** | MIT | Yes | Active | Amiga-style MOD tracker in the browser. Sample-based music. |
| **[SoundBox](https://github.com/mbitsnbites/soundbox)** | GPL-3.0 (editor) / zlib (player) | Player only (zlib) | Moderate | Tracker with tiny player footprint. |
| **[ZzFXM](https://github.com/keithclark/ZzFXM)** | MIT | Yes (442 bytes!) | Moderate | Tiny music renderer. Pairs with ZzFX for sounds. |
| **[openDAW](https://github.com/andremichelle/openDAW)** | AGPL-3.0 | No (standalone) | Very active | Full DAW in browser. [opendaw.studio](https://opendaw.studio/). |
| **[GridSound](https://github.com/gridsound/daw)** | AGPL-3.0 | No (standalone) | Active | DAW with timeline, piano roll, effects. |

**Library:**
- **[Tone.js](https://github.com/Tonejs/Tone.js)** (MIT) — Web Audio framework for building custom music tools or game audio systems. Widely adopted.

**Recommendation:** BeepBox/JummBox for retro RPG music with embeddable synth. BassoonTracker for MOD tracker style.

---

## Sound Effects

For creating game sound effects (hits, pickups, spells, UI sounds).

| Editor | License | Embeddable | Maintained | Notes |
|--------|---------|------------|------------|-------|
| **[jsfxr](https://github.com/chr15m/jsfxr)** | MIT | Yes (npm library) | Active | Full sfxr port. Procedural retro SFX. [sfxr.me](https://sfxr.me/). |
| **[ZzFX](https://github.com/KilledByAPixel/ZzFX)** | MIT | Yes (< 1 KB!) | Active | Tiny sound generator. Great for inline game sounds. |
| **[jfxr](https://github.com/ttencate/jfxr)** | BSD-3-Clause | Yes (UMD module) | Moderate | sfxr-inspired with more waveforms and filters. |
| **[wafxr](https://github.com/fenomas/wafxr)** | ISC | Yes (npm) | Moderate | Web Audio sound effects from parameter objects. |
| **[rFXGen](https://github.com/raysan5/rfxgen)** | zlib | Yes (WASM) | Active | raylib's sound generator ported to web. |

**Recommendation:** jsfxr for a full-featured SFX editor. ZzFX for ultra-lightweight inline sound generation.

---

## Audio Editing / Waveform

For trimming, adjusting, and editing audio clips.

| Editor | License | Embeddable | Maintained | Notes |
|--------|---------|------------|------------|-------|
| **[AudioMass](https://github.com/pkalogiros/AudioMass)** | AGPL-3.0 | Yes (65 KB, no deps) | Moderate | Full audio editor in browser. Cut, copy, paste, effects. |
| **[wavesurfer.js](https://github.com/katspaugh/wavesurfer.js)** | BSD-3-Clause | Yes (designed for embedding) | Very active | Waveform visualization and playback. 10k+ stars. Plugin system. |
| **[waveform-playlist](https://github.com/naomiaro/waveform-playlist)** | MIT | Yes (React-compatible) | Active | Multi-track audio editor with waveform display. |

**Recommendation:** AudioMass for a full editor. wavesurfer.js for waveform display and basic editing.

---

## Particle Effects

For creating visual effects like fire, smoke, magic spells, explosions.

| Editor | License | Embeddable | Maintained | Notes |
|--------|---------|------------|------------|-------|
| **[tsParticles](https://github.com/tsparticles/tsparticles)** + [Editor](https://github.com/tsparticles/editor) | MIT | Yes (React/Vue/Angular/Svelte components) | Active | Built-in presets (fire, fireworks, snow, etc.). Framework components. |
| **[pixi-particle-system](https://github.com/danielpokladek/pixi-particle-system)** | MIT | Yes (PixiJS library + web editor) | Early dev | TypeScript-first, behavior-oriented. [Live editor](https://danielpokladek.github.io/pixi-particle-system/editor/). |
| **[PixiJS Particle Emitter](https://github.com/pixijs-userland/particle-emitter)** + [Editor](https://github.com/pixijs-userland/particle-emitter-editor) | MIT | Yes | Moderate | Official PixiJS ecosystem. JSON config export. |
| **[Proton](https://github.com/drawcall/Proton)** | MIT | Yes (library) | Stable | Lightweight particle library. Compatible with PixiJS, Phaser, React, Vue. ~2.5k stars. No dedicated visual editor. |

**Recommendation:** tsParticles for framework-agnostic use with a visual editor. PixiJS particle tools if using PixiJS as the game engine.

---

## Bitmap Fonts

For creating pixel/retro game fonts.

| Editor | License | Embeddable | Maintained | Notes |
|--------|---------|------------|------------|-------|
| **[SnowB BMF](https://github.com/SilenceLeo/snowb-bmf)** | MIT | Partial (React app, client-side) | Active | Online bitmap font generator. Gradients, shadows, strokes. BMFont export for Unity/Godot/Phaser/PixiJS. [snowb.org](https://snowb.org/). |
| **[Calligro](https://github.com/Voycawojka/calligro)** | Copyleft (check repo) | Iframe | Moderate | Generate fonts from TTF or hand-drawn images. Works with Aseprite files. BMFont output. |
| **[Online Pixel Font Creator](https://github.com/adri326/online-pixel-font-creator)** | Check repo | Iframe | Small project | Pixel font editor with glyph management. [Live](https://adri326.github.io/online-pixel-font-creator/). |

**Recommendation:** SnowB BMF for full-featured bitmap font generation with game engine export.

---

## Color Palettes

For managing game-wide color palettes.

| Tool | License | Embeddable | Notes |
|------|---------|------------|-------|
| **[iro.js](https://github.com/jaames/iro.js)** | MPL-2.0 | Yes (widget, no deps) | Color picker widget. Hex/RGB/HSV/HSL. Multi-color. React/Vue support. |
| **[Palx](https://github.com/jxnblk/palx)** | MIT | Yes (npm) | Auto-generates UI palette from single base color. [palx.jxnblk.com](https://palx.jxnblk.com/). |
| **[Lospec Palette List](https://lospec.com/palette-list)** | Free API | Via API | Hundreds of curated pixel art palettes. JSON/CSV API. Great data source for preset palettes. |

---

## Sprite Sheet Packing

For combining individual assets into optimized sprite sheets.

| Tool | License | Embeddable | Notes |
|------|---------|------------|-------|
| **[Free Texture Packer](https://github.com/odrick/free-tex-packer)** | MIT | Yes (npm core library) | Smart packing algorithms. Export for Phaser/PixiJS/Godot/Cocos2d. Web app + CLI + webpack plugin. |
| **[spritesheet-tool](https://github.com/Keristero/spritesheet-tool)** | Check repo | Browser-based | Generate spritesheets with metadata, animation state management, anchor points. |

---

## UI / HUD Layout

For designing game interface elements (health bars, menus, inventory).

| Editor | License | Embeddable | Maintained | Notes |
|--------|---------|------------|------------|-------|
| **[GrapesJS](https://github.com/GrapesJS/grapesjs)** | BSD-3-Clause | Yes (designed for embedding) | Very active | Drag-and-drop HTML/CSS builder. Plugin architecture. Proven for game UI (used by Coherent Labs Gameface). 20k+ stars. |
| **[Phaser Editor 2D](https://github.com/PhaserEditor2D/PhaserEditor2D-v3)** | MIT (frontend) | Standalone (Go backend) | Active | Visual scene editor for Phaser games. Generates TS/JS code. Commercial product with open-source frontend. |

**Recommendation:** GrapesJS for building a custom embeddable UI editor.

---

## Quick Reference: Top Picks by Category

| Asset Type | Editor | License | GitHub | Stars | Last Push | Integration | Fork? | Notes |
|------------|--------|---------|--------|------:|-----------|-------------|-------|-------|
| Pixel Art | **[Piskel](https://github.com/piskelapp/piskel)** | Apache-2.0 | Yes | 12.4k | Nov 2025 | **Fork** | **Yes** | Standalone app (`main` points to `index.html`). The [piskel-embed](https://github.com/piskelapp/piskel-embed) repo hasn't been touched since **2015**. No npm library. You'd fork to rip out the editor canvas and build a proper component API. 409 open issues — maintained but slow. |
| Tile Maps | **[tilemap-editor](https://github.com/blurymind/tilemap-editor)** | MIT | Yes | 134 | Dec 2022 | **Submodule or npm** | Maybe | Designed as an embeddable module (`main: src/tilemap-editor.js`), on npm, zero deps, 30kb. Works as a submodule today. But last pushed 3+ years ago — may eventually need a fork for bug fixes or features. |
| Dialog Trees | **[DialogBench](https://github.com/ctresb/dialogbench)** | MIT | Yes | 11 | Nov 2025 | **Fork** | **Yes** | Vanilla JS standalone app (single `script.js`, no module exports). Tiny project, 11 stars. You'd fork to make it embeddable as a component. Easy fork — no build system, no deps. |
| Dialog Runtime | **[inkjs](https://github.com/y-lohse/inkjs)** | MIT | Yes | 621 | Mar 2026 | **npm dep** | No | Proper npm library with ESM/CJS exports. Actively maintained. Use as a dependency for running Ink scripts. No editor included — you'd build an editor UI (e.g. with React Flow) or use [Inky](https://github.com/inkle/inky) (Electron, desktop only). |
| Music | **[BeepBox](https://github.com/johnnesky/beepbox)** | MIT | Yes | 1.1k | Mar 2026 | **Fork** | **Yes** | ES modules internally (`type: module`) but no `main`/`exports` — it's a standalone app, not a library. You'd fork to extract the synth engine and build an embeddable editor. 99 open issues. Actively maintained. |
| Music (alt) | **[JummBox](https://github.com/jummbus/jummbox)** | MIT | Yes | 170 | Sep 2025 | **Fork** | **Yes** | BeepBox fork with more instruments/effects. Same situation — standalone app, needs forking. Consider forking JummBox instead of BeepBox for the richer feature set. |
| Sound Effects | **[jsfxr](https://github.com/chr15m/jsfxr)** | Unlicense | Yes | 394 | Jan 2026 | **npm dep** (library) / **Fork** (editor UI) | **Partial** | The *library* (`sfxr.js`) is a proper npm package with ESM/CJS exports — use as a dependency. The *editor UI* (sfxr.me web app) is a separate standalone app and would need a fork to embed. |
| Audio Editing | **[AudioMass](https://github.com/pkalogiros/AudioMass)** | **AGPL-3.0** | Yes | 2.3k | Apr 2025 | **Fork** | **Yes** | Monolithic standalone app (just `src/` folder, no package.json). 65 KB, no deps, which makes forking manageable. **AGPL requires open-sourcing your entire app** if you link it — fine if project is open source, blocker otherwise. 67 open issues. |
| Particles | **[tsParticles](https://github.com/tsparticles/tsparticles)** | MIT | Yes | 8.8k | Mar 2026 | **npm dep** | No | Proper npm library with React/Vue/Angular/Svelte components. Very actively maintained. Use as a dependency. Editor is a separate package (`@tsparticles/editor`). |
| Bitmap Fonts | **[SnowB BMF](https://github.com/SilenceLeo/snowb-bmf)** | MIT | Yes | 534 | Mar 2026 | **Fork** | **Yes** | Full React 19 app with heavy deps (MUI, Emotion, Sentry, Dexie, fontkit, etc.). Not a library. Active, but forking and stripping deps will be significant work. |
| Color Palettes | **[iro.js](https://github.com/jaames/iro.js)** | MPL-2.0 | Yes | 1.5k | Apr 2025 | **npm dep** | No | Purpose-built embeddable widget. No deps. npm package. Just works. |
| Sprite Packing | **[Free Texture Packer](https://github.com/odrick/free-tex-packer)** | MIT | Yes | 1.2k | Jul 2024 | **npm dep** (core) / **Fork** (UI) | **Partial** | Core packing library (`free-tex-packer-core`) is an npm package — use as a dependency. The web UI app would need a fork to embed. Last pushed 2 years ago. |
| UI Layout | **[GrapesJS](https://github.com/GrapesJS/grapesjs)** | BSD-3-Clause | Yes | 25.6k | Mar 2026 | **npm dep** | No | Explicitly designed for embedding. Massive community, very active. Plugin architecture. Just install and configure. |

### Summary

**Use as npm dependency / submodule (no fork needed):**
- inkjs, tsParticles, iro.js, GrapesJS, tilemap-editor, jsfxr (library only), free-tex-packer-core

**Will need to fork:**
- Piskel (standalone app, dead embed repo)
- BeepBox or JummBox (standalone app, no library exports)
- DialogBench (standalone app, no module system)
- AudioMass (monolithic app, AGPL)
- SnowB BMF (heavy React app, not a library)
- jsfxr editor UI (standalone web app)
- Free Texture Packer UI (standalone web app)

**Biggest fork efforts** (most work to integrate):
1. BeepBox/JummBox — large codebase, complex synth engine to extract
2. SnowB BMF — many dependencies to untangle (MUI, Emotion, Sentry, fontkit, etc.)
3. Piskel — mature but monolithic, 409 open issues to inherit

**Easiest forks** (small codebases, few/no deps):
1. DialogBench — single vanilla JS file, trivial to adapt
2. AudioMass — 65 KB, no deps (but watch the AGPL)
3. tilemap-editor — already modular, may just need minor patches
