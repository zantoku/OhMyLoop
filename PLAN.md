# OhMyLoop product plan

## Product direction

OhMyLoop is a free, open-source desktop practice app for Linux, macOS and
Windows, primarily for guitar. Short phrases and whole song sections are equally
important: a guitarist navigates a song by its sections, then isolates a few
difficult notes without restructuring anything.

The core is a player with independent speed and pitch, named sections, free
loops and precise seeking. Rust, CPAL, Symphonia and Rubber Band R3 are the audio
foundation; Tauri with Svelte/TypeScript is the UI. Project code is
GPL-3.0-or-later.

## Shipped

| Area | Where it's described |
| --- | --- |
| Practice: waveform, sections, loops, speed and pitch, keyboard control | [UI_DESIGN.md](docs/UI_DESIGN.md), [KEYMAP.md](docs/KEYMAP.md) |
| Measure maps: optional beat analysis, drafting, correction, metronome, measure navigation | [MEASURE_MAPPING.md](docs/MEASURE_MAPPING.md) |
| Count-in before Play and before each loop repeat | [MEASURE_MAPPING.md](docs/MEASURE_MAPPING.md#listening-to-the-displayed-map) |
| Managed music library with UUID song identity | [LIBRARY.md](docs/LIBRARY.md) |
| Plain-text song notes | [NOTES.md](docs/NOTES.md) |
| Stem separation (Roformer-SW) and the Practice mixer | [STEM_SEPARATION.md](docs/STEM_SEPARATION.md) |
| Screen redesign and native desktop behaviour | [design/](docs/design/README.md), [UI_DESIGN.md](docs/UI_DESIGN.md) |

## Open work

Tracked in [GitHub issues](https://github.com/zantoku/OhMyLoop/issues):

- Packaged separation runtime verified on macOS, Windows and Linux (#7).
- Review stems on the Stems screen: listen alone, rename, hide, delete (#15).
- Time-pinned notes on the Practice waveform (#17).
- Choosing the audio output device (#18).
- Evaluate beat analysis on real guitar recordings, and get Linux and Windows
  CI passing again ([open risks](docs/ARCHITECTURE.md#open-risks)).

## Roadmap

Later milestones, not yet scheduled. Each lists what is still undecided.

**Pause between repetitions.** An optional rest of one measure between loop
passes, distinct from pausing the transport. Undecided: whether the rest clicks,
and how it resolves at tempo or meter changes and free-time boundaries. It
follows effective tempo like the count-in: 120 BPM at 0.5× rests for four
seconds in 4/4.

**Speed ladder.** Run a loop a set number of times, raising speed between
repetitions, with pitch unchanged and count-in and rest on the same schedule.
Undecided: start and maximum speed, how steps are expressed (percentage points,
relative percent or BPM), and what happens at the limit. Don't quietly turn this
into several repetitions per speed; that would be a separate option.

**Per-section playback settings.** Speed, volume and pitch per section, keyed by
the section's stable identity so renaming or moving it keeps them. Needs explicit
precedence between global defaults and section overrides.

**Playback sequences.** An ordered list of sections, referenced by identity.
Undecided: repetitions within a sequence, per-step overrides, transitions, and
how sequences combine with rests and ladders.

**Audio export.** Render time-stretched and pitch-shifted audio with the same
playback definition and DSP as live playback. Undecided: scope (song, loop or
sequence), formats, and whether count-ins and rests are included.

**Stretch goals.** Record a play-along with latency compensation; transcription
and a tab editor synchronized with the waveform. No commitment to an approach.

## Architectural direction

- **Song definitions vs. session state.** Keep identity, sections, maps,
  analysis and saved settings apart from transport state such as position,
  active loop, repetition number or current ladder speed. Use stable IDs,
  versioned records and source-recording coordinates.
- **The engine owns practice timing.** Count-in, rests, repetition boundaries,
  ladder steps and sequence steps are engine events on the audio clock, with
  enough lookahead to prepare the next segment. Frontend timers never decide
  audible timing. The callback rules in [AGENTS.md](AGENTS.md) still hold.
- **One playback definition for live and offline.** Ladders, section settings
  and sequences should be described once and consumed by both live playback and
  export, not implemented twice.
- **Room for synchronized material.** Recordings, stems and future tabs share the
  reference timeline; tabs will need an explicit mapping between source time,
  beats and notation. Expensive jobs run outside the playback worker and report
  progress.
