# yo-synth — Wormhole Piano & Phyllotaxis Spiral Studio

Six zero-dependency, self-contained HTML audiovisual instruments exploring two spatial music paradigms across a **Low → Medium → High Entropy** spectrum:

1. **Wormhole Piano** (ported from [jeonghopark.de/wormhole](https://jeonghopark.de/wormhole/) & `jeonghopark/Wormhole`) — Dual-sheet 3D WebGL2 GPU ping-pong FBO particle advection (`65,536` to `81,920` particles × `15–16` ring-buffer history trail slices), dense 3D vector-field needles (`fieldviz.js`), punctured dual-sheet lattice + odd-quintic hyperboloid funnel wireframes (`profile.js` / `grid.js`), additive Gaussian bloom, 3-axis `worldSpin`, and the 3-band vector-field filter/resonator audio engine.
2. **Phyllotaxis Spiral Studio** (fusing the work-laptop [`shih1/spiral` Microtonal Spiral Piano](https://shih1.github.io/spiral/) with the front-page Hacker News post [**"Phyllotaxis: An audio-reactive LED display"**](https://jagi.studio/posts/phyllotaxis/) by Jagi Natarajan, `jagnat/esp32_phyllotaxis`) — Full work-laptop studio (`SpiralKeyboard`, `PitchClassVisualizer` 33-chord N-TET convex hull, `SpiralTowerVisualizer` 3D helix tower with translucent chord triangles, `StereoMasterMonitor` L/R dB meters & goniometer vectorscope, `AudioVisualizer` + `WaveView` 3D waterfall spectroscope, `KeyboardVisualizer`, and 2048-harmonic `PeriodicWave` wavetable morpher + 16-voice Unison + resonant Filter/Drive/FilterEnvelope/ADSR rack) merged with Jagi's Voronoi phyllotaxis cellular LED geometry, CadQuery offset cell walls, mulberry-paper diffuser, 6-band FFT AGC envelope followers (`audio.rs`), and `OrganicVibe` 7-arm Fibonacci spiral shell shader (`sketches.rs`).

---

## Files

| File | Instrument | Entropy | Core Architecture |
| :--- | :--- | :--- | :--- |
| [`index.html`](./index.html) | **Studio Switcher** | All | Full-screen 6-instrument live switcher with A/B split-view & automatic Mac QWERTY key forwarding |
| [`wormhole-1-crystalline.html`](./wormhole-1-crystalline.html) | Wormhole Piano | **Low** | `65,536` GPU FBO particles × `15` history slices, punctured dual-sheet lattice + odd-quintic hyperboloid funnels (`34` rings, `44` meridians), vector-field needles, Circle-of-Fifths / Piano-Arc portals & 3-band vector resonator |
| [`wormhole-2-harmonic.html`](./wormhole-2-harmonic.html) | Wormhole Piano | **Medium** | `65,536` GPU FBO particles × `15` history slices, `fieldviz.js` median-normalized needles + tip dots, `fieldAuto.js` smoothstep drift, consonant interval attraction & tangential vortex braiding |
| [`wormhole-3-quantum.html`](./wormhole-3-quantum.html) | Wormhole Piano | **High** | `81,920` GPU FBO particles × `16` history slices, 16-wormhole shader with stochastic rifts, sympathetic overtone micro-rifts ($2f, 3f$), 3D curl-noise turbulence, release shockwaves & granular/FM vector resonator |
| [`phyllotaxis-1-lattice.html`](./phyllotaxis-1-lattice.html) | Phyllotaxis Studio | **Low** | Complete work-laptop `microtonal-spiral` studio (`SpiralKeyboard` + gapless Voronoi Phyllotaxis cells, `PitchClassVisualizer` 2D circle, `SpiralTowerVisualizer` 3D tower, Jagi 90-LED board, `StereoMasterMonitor` goniometer, `WaveView` 3D waterfall, `ADSREnvelope` + `WaveformSelector` + `FilterBank` + `FilterEnvelope` + `UnisonControl`) |
| [`phyllotaxis-2-flora.html`](./phyllotaxis-2-flora.html) | Phyllotaxis LED | **Medium** | Exact port of Jagi's HN front-page *Phyllotaxis: An audio-reactive LED display* (`90-LED LUT` + `130/190-Cell Voronoi`, CadQuery `offset2D` walls, mulberry-paper diffuser, 512-FFT 6-band AGC `AudioProcessor`, `OrganicVibe` 7-arm Fibonacci shell wave & golden-ratio glints) + playable N-TET unison wavetable synth |
| [`phyllotaxis-3-drift.html`](./phyllotaxis-3-drift.html) | Phyllotaxis Tower | **High** | Continuous 3D morph between Jagi's `OrganicVibe` Voronoi Dome and the work-laptop 3D `SpiralTowerVisualizer` helix tower with translucent 3D chord triangles, live divergence-angle ($\alpha$) moiré drift, 2,000 pollen particles, dockable 3D `WaveView` waterfall & stereo vectorscope |

---

## Keyboard Layouts (Toggleable in Settings Menu in All 6 Builds)

Every instrument includes a live toggle between both Mac QWERTY layouts:

### 1. Piano Chromatic QWERTY
- **Keys**: `A W S E D F T G Y H U J K O L P ; '` (C4 through F5 chromatic)
- **Octave Shift**: `Z` (down) / `X` (up)
- **Sustain Pedal**: `Space`

### 2. Spiral 2-Tier QWERTY (`shih1/spiral` layout)
- **Lower Tier (`0..20`)**: `Z X C V B N M , . / A S D F G H J K L ; '`
- **Upper Tier (`divisions + 0..24`)**: `Q W E R T Y U I O P [ ] \ 1 2 3 4 5 6 7 8 9 0 - =`
- **Sustain Pedal**: `Space`

All 6 files also support **mouse click/drag** and **Web MIDI API** controllers automatically.
