# OhMyLoop

A free, open-source music practice player for Linux, macOS and Windows, made
for guitarists. Slow a song down or transpose it independently, loop a phrase,
name sections, map its measures, count in, keep notes and split it into
instrument stems.

Built with Rust (CPAL, Symphonia, Rubber Band 4.0.0 R3), Tauri and Svelte.
A terminal player shares the same audio engine.

## Desktop app

Install Rust stable (1.89 or newer), Node.js 22 or newer and your platform's
native build tools:

- macOS: Xcode Command Line Tools (`xcode-select --install`).
- Linux: a C++ compiler, `pkg-config`, ALSA headers (Debian/Ubuntu:
  `sudo apt-get install build-essential pkg-config libasound2-dev`) and the
  WebKitGTK packages in [Tauri's prerequisites](https://v2.tauri.app/start/prerequisites/).
- Windows: Visual Studio Build Tools with "Desktop development with C++" and the
  Windows SDK; use Rust's MSVC target.

No system Rubber Band, Python or FFmpeg is needed. From the project directory:

```sh
export CARGO_HOME="$PWD/.cargo-home"   # dependencies are cached here
npm ci
npm run desktop
```

Stem separation needs its setup resources prepared once per machine before a
development build; see [the runtime build guide](scripts/separation_runtime/README.md).
End users run **Set up separation** in the app and need nothing else installed.

Build a native app:

```sh
npm run desktop:build                    # platform bundles
npm run desktop:build -- --bundles app   # macOS app only
```

The macOS bundle is written to `target/release/bundle/macos/OhMyLoop.app`.
`npm run dev` opens a browser-only preview with a synthetic song; audio,
analysis and map edits need `npm run desktop`. Restart `npm run desktop` after
native code changes.

For isolated development data, `OHMYLOOP_DATA_DIR` selects the practice-data
folder, `OHMYLOOP_MODEL_DIR` the beat-model folder and `OHMYLOOP_KEYMAP_FILE` the
shortcut file.

## Using it

- **Library:** import a song (⌘O / Ctrl+O, or drop a file on the window). It's
  copied into a library folder you choose; double-click or Enter opens it.
  [docs/LIBRARY.md](docs/LIBRARY.md)
- **Practice:** click the waveform to seek, drag to choose a loop, scroll to
  zoom. Speed (25–200%) and pitch (±12 semitones plus a tuning offset) are
  independent. Save loops as named sections, which may overlap.
- **Measure map:** draft a map from detected beats (optional one-time model
  download, about 83 MB) or by hand, then correct it with the floating toolbar.
  Practice then shows measure numbers, snaps loops to barlines and offers the
  metronome and count-in. [docs/MEASURE_MAPPING.md](docs/MEASURE_MAPPING.md)
- **Notes:** N opens a plain-text notes drawer that saves as you type.
  [docs/NOTES.md](docs/NOTES.md)
- **Stems:** split a song into bass, drums, guitar, piano, vocals and other
  (Roformer-SW, offline after setup), then mix them in Practice.
  [docs/STEM_SEPARATION.md](docs/STEM_SEPARATION.md)
- **Shortcuts:** the shortcuts button lists them all; a `keymap.json` file can
  rebind them. [docs/KEYMAP.md](docs/KEYMAP.md)

Each screen's layout is described in [docs/UI_DESIGN.md](docs/UI_DESIGN.md).

## Terminal player

The terminal player needs only Rust and the native build tools above:

```sh
export CARGO_HOME="$PWD/.cargo-home"
cargo run --locked --release -- play --demo
cargo run --locked --release -- play "/path/to/song.mp3"
```

It starts paused and reads WAV, FLAC, MP3, Vorbis, AAC-LC and ALAC. Commands:

```text
play | pause | status | quit
speed 0.5                 # 0.25–2.0
pitch -5                  # −12…+12 semitones, fractions allowed
seek 10
mark verse 12.5           # without a time: the current position
markers | jump verse
loop verse chorus         # markers or seconds; optional seam fade in ms (0–50, default 5)
loop 12.5 18.75 5 | loop off
save practice.ohmyloop.json | load practice.ohmyloop.json
```

Times are seconds in the original song, regardless of speed. While a loop is on,
seeking outside it returns to its start. Sessions store settings and markers,
not audio, and must be loaded for the same song.

To hear what the engine does, run `play --demo` and try in turn: `play`,
`speed 0.5` (twice as long, same pitch), `pitch -5`, `loop 1.17 2.03` (listen
for clicks or gaps at the seam), then `loop off`, `speed 1`, `pitch 0`. On a
real song, listen for softened drum attacks, warbling sustains and muddy bass.

Render to a file without a device (create the folder first):

```sh
cargo run --locked --release -- render --demo artifacts/slow.wav --speed 0.5
cargo run --locked --release -- render --demo artifacts/loop.wav --loop 1.17 2.03 --seconds 8
```

`render` writes 32-bit float WAV; `--seconds` limits output length and is
required with `--loop`; `--start` seeks in source seconds; `--fade` sets the
loop seam fade.

## Development

Checks, diagnostic tools, recorded measurements and open risks are in
[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md). CI currently builds and tests
macOS only. The roadmap is in [PLAN.md](PLAN.md), contributor rules in
[AGENTS.md](AGENTS.md) and terms in [GLOSSARY.md](GLOSSARY.md).

OhMyLoop is GPL-3.0-or-later ([LICENSE](LICENSE)). Third-party sources and
notices are listed in [THIRD_PARTY.md](THIRD_PARTY.md).
