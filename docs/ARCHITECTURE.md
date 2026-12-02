# Architecture, verification and risks

How the native engine and desktop app fit together, how to check them, what has
been measured, and which risks are still open. Behaviour is specified per feature
in [MEASURE_MAPPING.md](MEASURE_MAPPING.md), [LIBRARY.md](LIBRARY.md),
[NOTES.md](NOTES.md), [STEM_SEPARATION.md](STEM_SEPARATION.md) and
[UI_DESIGN.md](UI_DESIGN.md). Decisions and their reasons are in [adr/](adr/).

## Audio path

```text
Symphonia decode → source PCM ─┐
stem PCM cache (optional) ─────┴→ mix → Rubber Band R3 worker → clicks → bounded queue → CPAL callback
                                              ↑
                         transport commands (desktop controller or terminal REPL)
```

- The device callback only reads a preallocated queue, converts samples, applies
  short fades, clamps and updates scalar atomics. It does not allocate, block,
  touch files or talk to the UI. Decode, mixing, DSP and command handling run on
  workers. No unsafe `Send`/`Sync` overrides are needed: the desktop controller
  owns the CPAL stream on one thread.
- The worker prebuffers about 50 ms. Seeks bump a generation that invalidates
  queued audio, then re-prime Rubber Band with its padding and delay
  compensation. Loop wraps keep DSP history; paired fades smooth the seam
  without shortening the period.
- Markers, sections, loops and measure maps are stored in source frames of the
  decoded reference recording, independent of speed, pitch and device rate
  ([ADR 0001](adr/0001-source-recording-coordinates.md)). Rendered and audible
  positions are tracked separately; the playhead is an estimate because of
  adaptive stretching and device latency.
- Output prefers the source rate; otherwise a delay-compensated band-limited
  Rubato resampler converts. Whole-song decode is capped at about 512 MiB of
  stereo PCM; mono is duplicated and multichannel input is rejected.
- `metronome.rs` and `count_in.rs` mix fixed-pitch clicks after DSP on the render
  worker, scheduled in output frames from the accepted map.
- Stems: `stems::BlockSource` supplies bounded stereo blocks at the device rate,
  `SourceFactory` reopens them when transport needs fresh DSP, and `MixState`
  holds the six role gains. The reference and stems are summed *before* one
  Rubber Band instance ([ADR 0009](adr/0009-mix-stems-before-shared-practice-dsp.md)).
  One non-amplifying headroom factor bounds the music input to 0.70, leaving room
  for clicks and DSP overshoot; the final clamp stays. Live gain changes ramp
  over 5 ms without resetting Rubber Band. Prepared PCM lives in immutable
  `playback-cache` generations inside the stem set, so readers keep an old
  generation until they release it.

## Module boundaries

| Area | Owns |
| --- | --- |
| `src/audio.rs`, `dsp.rs`, `engine.rs`, `playback.rs` | Decode, Rubber Band wrapper, render worker and the callback-side consumer |
| `src/desktop.rs`, `src/desktop/` | Controller actor: transport, stems session, managed-library operations for the app |
| `src/project.rs`, `src/project/` | UUID song envelopes, reference timelines, identity, legacy reset |
| `src/library.rs`, `src/managed.rs`, `src/managed/` | Catalogue, managed library storage, imports, stem-set association |
| `src/timing/` | Measure-map model, validation, edits, fitting, projections, pulses, shift and re-snap |
| `src/analysis/`, `analysis_pcm.rs` | Optional beat-model install and cancellable subprocess inference |
| `src/stems/` | Stem validation, preparation, playback cache and block sources |
| `src/separation/` | Separation runtime setup, model package, supervised worker jobs and protocol |
| `src/heavy_work.rs` | The single slot shared by beat analysis and separation |
| `src/storage.rs`, `src/keymap.rs` | Durable JSON writes; bounded read-only keymap loading |
| `src-tauri/` | Commands, menus, windows, app lifecycle |
| `ui/` | Svelte screens and sessions; `actions.ts`, `keymap.ts` and `action-dispatcher.ts` hold every action's identity, bindings and help |

Analysis and separation never run on the playback worker. Their results are
evidence, kept apart from the accepted map and the song's audio
([ADR 0004](adr/0004-analysis-evidence-and-authored-maps.md),
[ADR 0008](adr/0008-isolated-separation-and-validated-artifacts.md)).

## Persistence and identity

- A song has a UUID; its audio asset and reference timeline have their own typed
  UUIDs, and a SHA-256 digest checks asset integrity
  ([ADR 0005](adr/0005-stable-song-identity-and-audio-assets.md)). Importing the
  same audio again as a separate song gives it a new UUID.
- `songs/<song-uuid>/song.json` in the managed library is the authoritative song
  envelope: song-level notes and speed/pitch settings, one audio asset, one
  reference timeline (sections, loop, last position, measure map) and the stem
  set association. The catalogue and last-song pointer are rebuildable
  projections ([ADR 0006](adr/0006-user-selected-managed-library.md)).
- The UI works on a flattened practice document. Its opaque reference token binds
  song, asset, timeline revision and a fresh session, so native commands and async
  replies from an older recording or session are rejected.
- Writes go through temporary files and atomic replace. Malformed or
  future-version files are reported and left untouched. Multi-file operations are
  not transactional; there is no journal or crash recovery.
- Before UUIDs existed, metadata was keyed by content. A one-time launch reset,
  authorized by the maintainer, deleted only those recognized records and their
  derived analysis files, never audio or preferences, instead of migrating them
  (`src/project/reset.rs`).

## Checks

Routine checks, run sequentially (concurrent Cargo/Tauri builds can invalidate
each other's artifacts):

```sh
export CARGO_HOME="$PWD/.cargo-home"
cargo fmt --all --check
cargo clippy --locked --workspace --all-targets -- -D warnings
cargo test --locked --workspace --all-targets
cargo test --locked --release -p ohmyloop --features beat-analysis
npm run check
npm test
npm run build
python3 scripts/check_vendor.py
git diff --check
```

Tests use generated audio only. Hardware and model-dependent checks are opt-in:

| Tool | What it does |
| --- | --- |
| `cargo run --release -- probe artifacts/probe` | Measures R3 duration, steady pitch and compute time on generated tones; writes JSON and listening WAVs. No device needed. |
| `cargo run --release -- smoke --demo` | Plays five seconds through the real callback with live controls, seek and loop. |
| `cargo test --release --test count_in native_count_in_smoke -- --ignored --nocapture` | Count-in and repeat playback on a device. |
| `cargo test --lib desktop_stems_hardware_smoke -- --ignored --nocapture` | Desktop controller switching Original ↔ stems on a device. |
| `examples/map_review_probe.rs` | Clicks, speed/pitch, seek, loop and a live draft change on a device. |
| `examples/analysis_probe.rs` (`--features beat-analysis`) | Real beat model on generated annotated audio; `--device` plays during inference, `--install` tests the installer. |
| `examples/stem_benchmark.rs` | Memory and control-change latency of stem playback on generated sets (`-- 15`, `-- 300`, `-- 15 --hardware`). |
| `examples/stem_attach_benchmark.rs` | Attachment time and decode/hash pass counts on generated stems (`-- 15`, `-- 300`). |
| `examples/separation_probe.rs` (`--features stem-separation`) | Full-song separation through the production APIs; see [STEM_SEPARATION.md](STEM_SEPARATION.md#maintainer-verification). |
| `scripts/check_codecs.py` | Decodes and renders FFmpeg-generated PCM, FLAC, MP3, AAC-LC, ALAC and Vorbis files. |

On Windows, use `.exe` paths for built examples. Keep automated results, device
runs and subjective listening separate when reporting.

## Recorded evidence

All on macOS arm64 unless stated; dated results are not rerun automatically.

- **R3 tempo and pitch (2026-10-08):** generated 440 Hz tones rendered at
  0.25×–2× and −12…+12 semitones hit the expected duration and pitch well inside
  the 50 ms / 10 cent tolerances, in 0.06–0.14 s of compute for 4 s of source.
  R2 showed about 11 cent deviations at slow speeds and is kept only for
  comparison in `probe`.
- **Device smoke (2026-10-08, USB interface at 48 kHz):** 938 callbacks, zero
  underruns or device errors, 1.59 ms maximum block render, 1.33 ms seek setup.
  The maintainer judged the sound quality excellent on the material tried.
- **Beat analysis (October 2026):** on generated audio, steady 4/4 matched 64/64
  beats and 16/16 downbeats within 70 ms; tempo and meter changes matched 60/64
  beats but only 13/18 downbeats. Inference took about 2 s per half-minute
  clip, used about 505 MiB peak RSS, and caused no underruns during device
  playback. Cancellation took 57 ms.
- **Map review (2026-10-11):** 1,692 callbacks with clicks, seek, loop and a live
  draft change, zero underruns, 1.37 ms maximum render.
- **Stem playback (2026-10-13):** six-role generated sets for 15 s and 300 s
  peaked below 24 MiB of extra RSS. Control changes took at most about 62 ms to
  be audible in the software consumer. Worst pre-clamp peak was 0.77 across
  0.25–2× and ±12 semitones at maximum click volume. The maintainer approved
  shared DSP after listening and chose Roformer-SW.
- **Stem attachment (2026-10-13):** validating copied stems once and reusing that
  PCM for playback halved attachment time (300 s release fixture: 19.1 s →
  10.1 s) and cut decode passes from 21 to 8.
- **Separation (2026-10-14/16):** see [STEM_SEPARATION.md](STEM_SEPARATION.md#recorded-evidence).

## Open risks

| Risk | Current state | Still to check |
| --- | --- | --- |
| Tempo/pitch quality | Synthetic checks pass; positive listening on tried material | Broader listening corpus, especially at extremes |
| Processing headroom | Well below real time on Apple Silicon | Longer stress runs, low-end and old x86 CPUs |
| Loop seams | Paired fades; DSP history kept across wraps | Musical feel of short and pitch-shifted loops |
| Seek and click alignment | Generations flush queued audio; clicks share the nominal position | Physical latency; transient alignment through adaptive stretching |
| Beat analysis accuracy | Good on steady generated material, weak on meter changes | Real guitar recordings, Python parity, small vs main model |
| File decoding | Six generated codec fixtures | Broader codecs and metadata, unusual AAC, very long files |
| Memory | Whole reference decoded in RAM; stems streamed from disk | Very long songs |
| Portability | CI builds and tests macOS only; Linux and Windows jobs are paused | Linux and Windows builds, tests and device runs |
| Distribution | Locked Cargo deps; Rubber Band and model notices bundled; local macOS bundles | Installers, signing, complete release license inventory, packaged separation runtime on all targets (#7) |
| Device recovery | Errors reported; Retry audio reopens the default device | Device removal and reconnection, output selection (#18) |
