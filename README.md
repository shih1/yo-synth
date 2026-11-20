# yo-synth — Wormhole Piano & Phyllotaxis Spiral

Six zero-dependency, self-contained HTML audiovisual instruments exploring two spatial music paradigms across a **Low → Medium → High Entropy** spectrum:

1. **Wormhole Piano** (inspired by [jeonghopark.de/wormhole](https://jeonghopark.de/wormhole/)) — Dual-sheet 3D WebGL2 vector-field & particle advection synthesizer where pressing notes opens gravitational wormhole portals between two parallel planes.
2. **Phyllotaxis Spiral** (remake of [shih1/spiral](https://github.com/shih1/spiral)) — Microtonal N-TET synthesizer built on Vogel's golden-angle phyllotaxis ($r = c\sqrt{n},\ \theta = n\alpha$) to completely fill the 2D space between notes.

---

## Files

| File | Instrument | Entropy | Core Direction |
| :--- | :--- | :--- | :--- |
| [`index.html`](./index.html) | **Studio Launcher** | All | Compare all 6 iterations in full-screen or split-view |
| [`wormhole-1-crystalline.html`](./wormhole-1-crystalline.html) | Wormhole Piano | **Low** |Deterministic 1-to-1 piano/circle-of-fifths geometry, wireframe hyperboloid throat rings, laminar particle flow, glassy FM/bell keys |
| [`wormhole-2-harmonic.html`](./wormhole-2-harmonic.html) | Wormhole Piano | **Medium** | Harmonic interval attraction (5ths/3rds/octaves drift & braid streams), vortex curl, breathing field, flux-modulated warm pad |
| [`wormhole-3-quantum.html`](./wormhole-3-quantum.html) | Wormhole Piano | **High** | Stochastic portal coordinates, sympathetic overtone micro-rifts ($2f, 3f, 5f$), curl-noise turbulence, release shockwaves, plasma FM |
| [`phyllotaxis-1-lattice.html`](./phyllotaxis-1-lattice.html) | Phyllotaxis | **Low** | Gapless Voronoi cell tessellation around Vogel seeds, Fibonacci parastichy guides, N-TET chord convex hull & clean poly-synth |
| [`phyllotaxis-2-flora.html`](./phyllotaxis-2-flora.html) | Phyllotaxis | **Medium** | Hundreds of interstitial micro-florets filling note gaps with spring wave propagation, harmonic consonance bloom, unison shimmer |
| [`phyllotaxis-3-drift.html`](./phyllotaxis-3-drift.html) | Phyllotaxis | **High** | Dynamic divergence-angle ($\alpha$) moiré drift, 2,500-particle interstitial pollen swarm, continuous microtonal glissando & FM drift |

---

## Keyboard Layouts (Toggleable in Settings Menu in All 6 Builds)

Every instrument includes a live toggle in its Settings panel between both Mac QWERTY layouts:

### 1. Piano Chromatic QWERTY
- **Keys**: `A W S E D F T G Y H U J K O L P ; '` (C4 through F5 chromatic)
- **Octave Shift**: `Z` (down) / `X` (up)
- **Sustain Pedal**: `Space`

### 2. Spiral 2-Tier QWERTY (`shih1/spiral` layout)
- **Lower Tier (`0..20`)**: `Z X C V B N M , . / A S D F G H J K L ; '`
- **Upper Tier (`divisions + 0..24`)**: `Q W E R T Y U I O P [ ] \ 1 2 3 4 5 6 7 8 9 0 - =`
- **Sustain Pedal**: `Space`

All 6 files also support **mouse click/drag** and **Web MIDI API** controllers automatically.
