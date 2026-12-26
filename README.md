# O₃ Family — App Development

The O₃ family is a set of Rust crates and apps that fit together: a DSP engine, a plugin layer, a
UI runtime, graphics crates, and the Studio apps built on top of them.

## Zero dependencies

Every crate builds on `std` alone. No crates.io packages are used anywhere in the stack.
`cargo tree` prints only the o3 crates themselves, linked locally by path.

Why we do this:

- Full control. We own every line that runs.
- No supply-chain surprises and no outside breaking changes.
- The same code works on every platform.
- Long-term maintenance stays cheap, because we never wait on a third party to fix something.

Writing it all ourselves would normally cost a lot of time. With AI writing most of the code, that
cost is small. Writing a piece from scratch instead of pulling a crate adds very little to the
overall effort, so the zero-dependency rule stays practical.

Rules the code follows:

- Stable Rust, edition 2021. No nightly features, no `std::simd`.
- No allocation after construction in the hot paths. Real-time safe where audio runs.
- Tests that can fail. Values are measured against real signals, not eyeballed.

## At a glance

| Crate / App | What it is | Lines of Rust | Tests | Status |
|---|---|---:|---:|---|
| o3dsp | DSP engine | 106,556 | 1,253 | Built and tested |
| o3crust | VST3 / CLAP plugin layer | 24,237 | 91 | Built and tested |
| o3gui | Window, input, and UI runtime | 36,183 | 159 | Built and tested |
| o3svg | SVG parser and CPU renderer | 11,611 | 47 | Built and tested |
| o3image | Image decoder | 1,492 | 14 | Built and tested |
| o3error | Shared error type and base types | 110 | 1 | Built |
| o3com | Shared Windows COM / Win32 types | 141 | 2 | Built |
| o3dsp Studio | Node-based plugin builder (DSP side) | — | — | Planned |
| o3gui Studio | Visual plugin UI designer | — | — | Planned |
| o33D | 3D graphics crate | — | — | Planned |

## The crates

### o3dsp — DSP engine

**What it is:** a dependency-free DSP library for Rust.

**Built so far:**
- Oscillators: PolyBLEP wavetable, multi-frame wavetable with octave mipmaps, FM, Karplus-Strong,
  supersaw, granular, phase distortion, vector, physical modelling, additive, noise generators.
- Filters: biquad, state variable, comb, allpass, FIR, shelf, parametric EQ, Moog and diode
  ladders, formant, Linkwitz-Riley crossovers, filter banks, dynamic EQ, plus filter bands and
  linear-phase and natural-phase chains.
- Effects: chorus, flanger, phaser, delay, ring mod, saturation, wavefolder, bitcrusher, reverbs
  (Schroeder, FDN), convolution (direct, partitioned, hybrid), pitch shifter, mid/side tools.
- Dynamics: several compressors, gate/expander, peak and lookahead limiters, auto gain staging.
- Envelopes, LFOs, modulators, step sequencer, chaos generators.
- Metering: peak, RMS, VU, LUFS (ITU-R BS.1770 with gating), channel metering.
- Spectral: FFT, f64 FFT, spectrogram-style analysis, spectral log view, morphing.
- Audio analysis: beat/downbeat tracking, chord/key estimation, melody extraction, timbre,
  onset classification, structural segmentation, audio similarity.
- Spatial: ambisonics, room simulation, early reflections, object panner, Doppler motion.
- "Fringe" experimental modules: Kalman and particle filters, sub-harmonic saturator, sympathetic
  string network, harmonic grain resonator, and more.
- Audio I/O: WAV and AIFF decoding (8/16/24/32-bit PCM, 32/64-bit float), offline editing
  (trim, cut, insert, fade, gain, normalise, reverse, crossfade, concatenate, silence detect,
  DC removal).
- Routing: processor chain, parallel processor, `AudioGraph` (zero-allocation after `compile`),
  iterator adapters.
- Polyphonic synth:
  - **Polyphonic voice allocator** — note stack, voice stealing (idle, then releasing, then
    oldest held), per-voice state, glide, unison, voice count.
  - **Voice engine** — osc → filter → amp per voice, summed to the mixer.
  - **Multi-segment envelope** — drawn point curves instead of fixed ADSR shapes, with sustain
    point, loop, and release.
  - **Warp modes** — FM, phase distortion, ring mod, and distortion applied to the wavetable
    read; two slots at once.
  - **Wavetable builder** — builds wavetable frames from a slice, `AudioBuffer`, or `.wav`
    bytes for `WavetableOscillator::from_frames`.
  - **Sample oscillator** — slice, loop start/end, loop crossfade, rate and semitone play,
    one-shot, loop, and reverse modes.
  - **Multisample / SFZ** — parser, key and velocity mapping, zones, zero-allocation lookup.
  - **Spectral oscillator** — harmonic resynthesis, timbre shift, scan rate, transient handling.
  - **FX routing** — two filter slots (serial, parallel, split) and low/high, low/mid/high, and
    mid/side splitters.
  - **Mod matrix expansion** — per-slot bypass, slot reorder, editable custom curves, and
    shared aux curves.
  - **LFO shape tables** — drawn shapes with BPM grid, phase, and direction.
  - **Arpeggiator and clip sequencer** — note-event patterns with swing, chance, and gate.
- 1,253 test functions, including counting-allocator tests that fail if a hot path touches the
  heap.

**Roadmap:**
- Keep growing the DSP set through the o3dsp Studio node review.
- Hold the no-allocation rule as new modules are added.

### o3crust — VST3 and CLAP plugin layer

**What it is:** the plugin adapter and wrapper crate. It turns an o3dsp plugin into a loadable
VST3 (COM) or CLAP (C ABI) plugin and supplies the host side too.

**Built so far:**
- Hand-written VST3 and CLAP bindings with no external crates.
- Plugin export macros (`export_vst3!`, `export_clap!`) and a reference gain plugin.
- Parameter store with smoothing, parameter bridge between audio and UI threads, lock-free
  queues, gesture and host callbacks.
- Presets, undo history, control map, instance registry.
- Standalone runners for Windows (WASAPI), macOS (CoreAudio), and Linux (ALSA).
- Editor shells for all seven o3gui editor modes.
- Host-side loading used by tools like PluginSurgeon, plus integration tests against VST3 and
  CLAP binaries.

**Roadmap:**
- Finish the clean-room rewrite of the plugin conversion helpers that were kept from the old
  upstream code.
- Grow the host side as the analyzer and Studio tools need it.

### o3gui — UI runtime

**What it is:** the windowing, input, and UI rendering layer for o3 plugins and apps. General
purpose, not plugin-only.

**Built so far:**
- Seven selectable editor backends: Headless, Svg2D, Scene3D (OpenGL 3D PBR), Shader2D (GPU
  fragment shader canvas), ImmediateGui, WebView (WebView2 / WKWebView / WebKitGTK), Filmstrip2D.
- Immediate-mode widget library: sliders, knobs, buttons, meters, graph widgets, data widgets,
  text edit, menus, splitters.
- Font support (bitmap and TTF), markdown renderer, clipboard, file dialogs.
- Win32, macOS, and Linux window and event loops.
- Keyboard-only accessibility: Tab / Shift+Tab focus traversal, visible focus rings, shortcuts.

**Roadmap:**
- Screen-reader support (Windows UI Automation and equivalents).
- Linux input method (IME) support.
- Keep adding widgets and editors for the Studio apps.

### o3svg — SVG renderer

**What it is:** a dependency-free SVG parser, path flattener, and CPU rasterizer.

**Built so far:**
- Hand-written SVG parsing (3,975 lines), node tree with inherited styles, path flattening.
- CPU rasterizer with selectable anti-aliasing (Off, Horizontal, Sub4).
- Dirty-rect re-rendering with a static cache.
- Node get/set by id, transforms, text updates, TTF font support, icon set, raster image support.

**Roadmap:**
- Keep expanding the SVG feature set as o3gui and the Studio editors need it.
- Close the remaining unsupported cases (for example some font formats).

### o3image — image decoder

**What it is:** a dependency-free image decoder that produces an ARGB pixel buffer.

**Built so far:**
- PNG (RFC 2083): all non-interlaced colour types, every valid bit depth, `PLTE`/`tRNS`, and all
  five scanline filters, with a hand-written inflate.
- BMP: `BI_RGB` at 1, 4, 8, 24 and 32 bits per pixel, top-down and bottom-up.
- Base64 decoding, image sampling, and filter modes.

**Roadmap:**
- Interlaced PNG decoding.
- More formats as o3gui and o33D need them.

### o33D — 3D crate (planned)

**What it is:** the 3D sibling of o3svg and o3image. Where o3svg covers 2D vector and o3image
covers 2D raster, o33D covers 3D: scene data, meshes, transforms, materials, and camera, feeding
o3gui's 3D renderer and the Studio apps.

**Built so far:** nothing yet. Planned.

**Roadmap:**
- Define the 3D scene and mesh types.
- Connect it to o3gui's `gl3d` renderer.
- Use it for 3D plugin UIs and the Studio tools.

## The apps

### o3dsp Studio — node-based plugin builder

**What it is:** build a VST3 or CLAP plugin by wiring DSP nodes into a graph. Hear it live, then
export the plugin. This is the brain (DSP) side.

**Built so far:** planning only. A full plan exists.

**Roadmap:**
1. MVP: reuse the node graph and graph runner, route output to audio buffers, live preview host
   (oscillators, noise, audio-file loop, MIDI loop), basic node library from o3dsp, export
   VST3/CLAP.
2. Richer node library.
3. Attach an o3gui Studio UI to the plugin's parameters.
4. LoopCraft pattern and loop workflow.

### o3gui Studio — visual plugin UI designer

**What it is:** design a plugin's UI (panels, knobs, meters) and generate real o3gui Rust code
you can read and edit by hand. This is the face (UI) side. Shared contract with o3dsp Studio:
the plugin parameter.

**Built so far:** planning only. A full plan exists.

**Roadmap:**
1. MVP: design canvas, a plugin-widget node type that binds to a parameter id, generate
   ImmediateGui-mode o3gui code.
2. VectorCraft `effects` (shadow, glow, blur).
3. VectorCraft `brush` (widget skins and strokes).
4. VectorCraft `trace` (bitmap to vector import).
5. 3D geometry and DXF through VectorCraft `three-d` and `cad`.
6. Animated states and transitions (FXCraft, AniCraft).

## Supporting crates

- **o3error** — the shared error type (`O3Error`) and lock-free primitives used by the other
  crates.
- **o3com** — the Windows COM and Win32 ABI types shared by o3gui and o3crust.

## Licence

Proprietary. All rights reserved. See [LICENSE](LICENSE).
