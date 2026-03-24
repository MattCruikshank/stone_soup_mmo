# Web-Based Music & Sound Editors for 2D RPG Game Development

Research compiled for selecting tools to create music and sound effects for a 2D RPG game.
All tools listed below are free, open source, and run in the browser.

---

## 1. TRACKER-STYLE / CHIPTUNE MUSIC EDITORS

### BeepBox
- **URL:** https://www.beepbox.co/
- **GitHub:** https://github.com/johnnesky/beepbox
- **License:** MIT
- **Key Features:**
  - Browser-based chiptune/retro music composition tool
  - Song data encoded entirely in the URL (easy sharing, no account needed)
  - Multiple chip instrument types, FM synthesis, noise channels
  - Export to WAV, MP3, MIDI, and JSON
  - Built-in mini player for embedding on websites (player/ folder)
  - Synth engine (synth/ folder) can be used standalone in web games
- **Embeddable:** Yes -- the synth/ folder provides a standalone playback engine for use in web games, and the player/ folder provides a mini player widget
- **Actively Maintained:** Yes
- **Audio Formats:** WAV, MP3, MIDI export; JSON for song data
- **Notes:** Written in TypeScript. Large ecosystem of community mods (JummBox, ModBox, UltraBox, etc.)

### JummBox (BeepBox Fork)
- **URL:** https://jummbus.bitbucket.io/
- **GitHub:** https://github.com/jummbus/jummbox
- **License:** MIT
- **Key Features:**
  - Enhanced fork of BeepBox with more instruments and effects
  - Custom Chip instrument type: draw your own waveform (128 samples)
  - Modulation system for dynamic parameter changes (tempo, volume, effects)
  - All BeepBox features plus additional ease-of-use improvements
  - Song data in URL, same sharing model as BeepBox
- **Embeddable:** Yes -- same synth engine approach as BeepBox
- **Actively Maintained:** Yes
- **Audio Formats:** WAV, MP3, MIDI, JSON

### BassoonTracker
- **URL:** http://www.stef.be/bassoontracker/
- **GitHub:** https://github.com/steffest/BassoonTracker
- **License:** MIT
- **Key Features:**
  - Full Amiga-style MOD tracker running in the browser
  - Plays and edits Protracker .mod and FastTracker .xm files
  - 99% accurate Protracker audio effect support
  - Integrated sample editor with undo/redo
  - Access to thousands of modules via modarchive API integration
  - Export to .mod, .xm, .wav, .mp3
  - No build step or runtime dependencies -- just serve index.html
- **Embeddable:** Yes -- pure JavaScript, can be served from any web server
- **Actively Maintained:** Yes (releases on GitHub)
- **Audio Formats:** Import .mod, .xm; Export .mod, .xm, .wav, .mp3

### SoundBox
- **URL:** https://sb.bitsnbites.eu/
- **GitHub:** https://github.com/mbitsnbites/soundbox
- **License:** GPL v3 (editor); zlib/libpng (player-small.js)
- **Key Features:**
  - HTML5 synth music tracker for small JS demos (4K/8K size coding)
  - Pattern-based tracker interface
  - Real-time audio playback via Web Audio API
  - MIDI input device support for note entry
  - Import Sonant songs
  - WAV export
  - Tiny player routine (player-small.js) designed for extreme compression
- **Embeddable:** Yes -- player-small.js is specifically designed for embedding in games/demos under the permissive zlib license
- **Actively Maintained:** Moderate (stable, not frequently updated)
- **Audio Formats:** WAV export; binary song format import/export

### ZzFXM (Music Generator)
- **URL:** https://keithclark.github.io/ZzFXM/
- **GitHub:** https://github.com/keithclark/ZzFXM
- **License:** MIT
- **Key Features:**
  - Tiny music renderer (442 bytes gzipped!) for size-limited JS productions
  - MOD-style pattern format for song data
  - Online tracker/sequencer for composing
  - Instruments generated via ZzFX sound generator
  - Can convert MilkyTracker/BassoonTracker .mod files to ZzFXM format
  - Designed for js13k game jams
- **Embeddable:** Yes -- extremely small footprint, purpose-built for embedding in games
- **Actively Maintained:** Moderate
- **Audio Formats:** Generates audio via Web Audio API; converts from .mod format

### Marabu
- **URL:** https://hundredrabbits.github.io/Marabu/
- **GitHub:** https://github.com/hundredrabbits/Marabu
- **License:** MIT
- **Key Features:**
  - Minimalist music tracker forked from SoundBox
  - 3-column interface: sequencer, pattern editor, instrument
  - Up to 16 simultaneous instruments
  - Keyboard-driven workflow
- **Embeddable:** Yes (uses SoundBox player)
- **Actively Maintained:** No -- superseded by Orca; code is archived but functional
- **Audio Formats:** SoundBox binary format

---

## 2. GENERAL MUSIC COMPOSITION TOOLS (Web DAWs)

### openDAW
- **URL:** https://opendaw.studio/
- **GitHub:** https://github.com/andremichelle/openDAW
- **License:** AGPL v3 (commercial license available)
- **Key Features:**
  - Next-generation web-based DAW focused on education and privacy
  - Playfield: drum sampler with drag-and-drop sample cells
  - Nano: minimalist melodic sampler with MIDI support
  - Zeitgeist: groove/rhythm tool for creating rhythmic variations
  - All data stored locally in browser sandbox -- no account required
  - Google Drive / Dropbox sync via OAuth
  - Media export capability
- **Embeddable:** Not designed for embedding; standalone web app
- **Actively Maintained:** Yes -- very active development (2025-2026)
- **Audio Formats:** WAV import; media export; more formats planned

### GridSound
- **URL:** https://gridsound.com/daw/
- **GitHub:** https://github.com/gridsound/daw
- **License:** AGPL-3.0
- **Key Features:**
  - Browser-based DAW with piano roll, drum kit, and synthesizer
  - Drag-and-drop sample support
  - Multi-track mixing
  - Account system for saving compositions online
  - Built on Web Audio API
- **Embeddable:** Not designed for embedding; standalone web app
- **Actively Maintained:** Yes (work-in-progress, described as "half open-source")
- **Audio Formats:** Web Audio API based; details on export formats limited

### Tone.js (Framework / Library)
- **URL:** https://tonejs.github.io/
- **GitHub:** https://github.com/Tonejs/Tone.js
- **License:** MIT
- **Key Features:**
  - Web Audio framework (not a standalone editor, but a building block)
  - Global transport for synchronizing and scheduling events
  - Prebuilt synths: FMSynth, AMSynth, NoiseSynth, PolySynth, etc.
  - Effects chain: distortion, reverb, delay, filters, compression, etc.
  - MIDI support
  - High-performance building blocks for custom synths and effects
  - Installable via npm (`npm install tone`)
- **Embeddable:** Yes -- this IS an embeddable library, designed for integration
- **Actively Maintained:** Yes -- major project with wide adoption
- **Audio Formats:** Generates audio via Web Audio API; works with any browser-supported format
- **Notes:** Not an editor itself, but the foundation many web audio editors are built on. Ideal for building custom music playback into a game.

---

## 3. SOUND EFFECT GENERATORS

### jsfxr
- **URL:** https://sfxr.me/
- **GitHub:** https://github.com/chr15m/jsfxr
- **License:** MIT (npm package indicates MIT)
- **Key Features:**
  - Browser port of the classic sfxr by DrPetter
  - Presets: pickupCoin, laserShoot, explosion, powerUp, hitHurt, jump, blipSelect, synth, tone, click, random
  - Usable as a JavaScript library for playing/rendering sfxr sounds in games
  - Generate WAV data URIs programmatically via `toWave()` function
  - JSON serialization of sound parameters
  - Available on npm (`npm install jsfxr`)
  - Command-line WAV conversion via sfxr-to-wav script
- **Embeddable:** Yes -- designed as both a standalone editor and an embeddable JS library
- **Actively Maintained:** Yes
- **Audio Formats:** WAV export (data URI or file)

### jfxr
- **URL:** https://jfxr.frozenfractal.com/
- **GitHub:** https://github.com/ttencate/jfxr
- **License:** BSD 3-Clause
- **Key Features:**
  - Spiritual successor to bfxr, more powerful and intuitive
  - Real bit crunch (not just downsample)
  - All sfxr-style controls plus additional parameters
  - Library module (UMD format) for programmatic sound generation from JSON parameters
  - Works with AMD, CommonJS, or as browser global
  - Already integrated into GDevelop game engine
- **Embeddable:** Yes -- library core can be included via script tag or module import
- **Actively Maintained:** Moderate
- **Audio Formats:** WAV export

### ZzFX (Sound Effects)
- **URL:** https://killedbyapixel.github.io/ZzFX/
- **GitHub:** https://github.com/KilledByAPixel/ZzFX
- **License:** MIT
- **Key Features:**
  - Tiny sound FX system (< 1 KB compressed!)
  - 20 controllable parameters for diverse effects
  - No dependencies, standalone
  - Cross-browser compatible
  - Precache sounds for instant playback
  - Save sounds as .wav files
  - Add/change effects with one line of code
  - Ideal for js13k game jams
- **Embeddable:** Yes -- specifically designed for embedding in games with minimal overhead
- **Actively Maintained:** Yes
- **Audio Formats:** WAV export; real-time Web Audio API playback

### wafxr
- **URL:** https://fenomas.github.io/wafxr/
- **GitHub:** https://github.com/fenomas/wafxr
- **License:** ISC
- **Key Features:**
  - Sound effect generator in the sfxr tradition
  - Plays sounds dynamically via Web Audio (not just static file generation)
  - 5 additional waveforms beyond classic sfxr
  - 3 additional filters
  - Built-in mixer
  - FM synthesis, tremolo/vibrato support
  - Available on npm
- **Embeddable:** Yes -- npm module designed for integration
- **Actively Maintained:** Moderate
- **Audio Formats:** Real-time Web Audio playback

### rFXGen
- **URL:** https://raylibtech.itch.io/rfxgen (WebAssembly version available online)
- **GitHub:** https://github.com/raysan5/rfxgen
- **License:** zlib/libpng
- **Key Features:**
  - Simple sfxr-style sound generator built with raylib
  - WebAssembly version runs in browser
  - Predefined presets: Coin, Shoot, Explosion, PowerUp, etc.
  - Multiple wave types: Square, Sawtooth, Sine, Noise
  - Up to 10 sound slots for temporary storage
  - Save as .rfx (parameters) for later editing
  - Command-line batch conversion support (standalone version)
- **Embeddable:** The WASM version can be embedded; also available as standalone desktop tool
- **Actively Maintained:** Yes (part of raylib ecosystem)
- **Audio Formats:** Export to .wav, .raw, .h (byte array code file)

---

## 4. AUDIO WAVEFORM EDITORS

### AudioMass
- **URL:** https://audiomass.co/
- **GitHub:** https://github.com/pkalogiros/AudioMass
- **License:** AGPL-3.0
- **Key Features:**
  - Full-featured audio editor in the browser (~65 KB, no dependencies)
  - Record audio or load existing files
  - Cut, trim, paste, join operations
  - Effects: compression, parametric EQ, graphic EQ, reverb, delay, distortion, fade in/out, normalization, noise reduction, speed adjustment, reverse
  - 20+ hotkey combinations
  - Processes locally -- nothing uploaded to a server
  - Responsive interface
  - No framework dependencies (plain JavaScript)
- **Embeddable:** Yes -- lightweight, no dependencies, can be self-hosted
- **Actively Maintained:** Moderate (stable, functional)
- **Audio Formats:** Import: AAC, MP3, AIF, FLAC, M4A, OGG, OPUS, WAV, WMA, and more; Export: WAV, MP3

### wavesurfer.js
- **URL:** https://wavesurfer.xyz/
- **GitHub:** https://github.com/katspaugh/wavesurfer.js
- **License:** BSD 3-Clause
- **Key Features:**
  - Interactive waveform visualization and playback library (10k+ GitHub stars)
  - Plugin architecture: Regions, Hover, Envelope, Record, Minimap, Timeline, Spectrogram
  - Regions plugin for marking/selecting audio sections
  - Envelope plugin for fade-in/out and volume control
  - Record plugin for microphone recording
  - HTML5 Audio and Web Audio support
  - Fully responsive and customizable
  - TypeScript types included
- **Embeddable:** Yes -- this IS an embeddable library, designed for integration into web apps
- **Actively Maintained:** Yes -- very active, v7.12.4+ (2025), 10k+ stars
- **Audio Formats:** Plays any browser-supported audio format; not an editor (no cut/export)
- **Notes:** Visualization and playback only -- does not cut, process, or export audio. Best used as a UI component alongside other tools.

### Wavacity
- **URL:** https://wavacity.com/
- **GitHub:** https://github.com/ahilss/wavacity
- **License:** GPL v2
- **Key Features:**
  - Port of Audacity 3.0.0 to the browser via WebAssembly
  - Familiar Audacity interface and workflow
  - Multi-track editing
  - Works on mobile devices
  - No installation required
- **Embeddable:** Not designed for embedding; standalone web app
- **Actively Maintained:** No -- last update July 2023; many features non-functional
- **Audio Formats:** Standard Audacity format support (WAV, MP3, OGG, etc.) but limited in WASM version
- **Notes:** Not affiliated with or endorsed by Audacity. Many effects/generate features do not work.

### waveform-playlist
- **URL:** https://naomiaro.github.io/waveform-playlist/
- **GitHub:** https://github.com/naomiaro/waveform-playlist
- **License:** MIT
- **Key Features:**
  - Multi-track web audio editor and player inspired by Audacity
  - Canvas-based waveform visualization with zoom
  - Drag-to-move and trim clips across multiple tracks
  - 20+ audio effects via Tone.js (reverb, delay, filters, distortion)
  - AudioWorklet-based recording with live waveform preview
  - WAV export (individual tracks or full mix, with effects applied)
  - Time-synced text annotations with keyboard navigation
  - MIDI file parsing with piano roll visualization
  - SoundFont sample playback
  - Dark/light theme support
- **Embeddable:** Yes -- designed as an embeddable component (React-compatible)
- **Actively Maintained:** Yes
- **Audio Formats:** WAV export; plays any browser-supported format

---

## RECOMMENDATIONS FOR A 2D RPG GAME

### For Background Music Composition:
1. **BeepBox / JummBox** -- Best for creating retro/chiptune RPG music directly in the browser. The synth engine can be embedded directly in your game for playback. MIT licensed.
2. **BassoonTracker** -- If you want authentic Amiga MOD-style music with sample-based instruments. MIT licensed, zero dependencies.
3. **SoundBox + player-small.js** -- If you need extremely small music files for a web game. The player is under the permissive zlib license.

### For Sound Effects:
1. **ZzFX** -- Best for embedding: < 1 KB, MIT license, one-line sound generation. Pair with the online editor to design sounds, then use the tiny library in-game.
2. **jsfxr** -- Most full-featured sfxr port. Use the editor at sfxr.me to design, export as WAV or use the npm library for runtime generation.
3. **jfxr** -- More refined UI than jsfxr, BSD license, embeddable library.

### For Audio Editing/Processing:
1. **AudioMass** -- Best standalone browser audio editor for trimming/processing sound files. AGPL license.
2. **waveform-playlist** -- Best embeddable multi-track editor component. MIT license, integrates with Tone.js.

### For Audio Playback/Visualization in Your Game:
1. **Tone.js** -- Best framework for programmatic music/audio in a web game. MIT license.
2. **wavesurfer.js** -- Best for waveform display UI (e.g., in a level editor or debug tool).
