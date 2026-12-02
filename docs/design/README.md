# Design briefs and screen inventory

The November 2026 design pass redesigned every screen from these briefs instead
of from the layout that had grown feature by feature. Each brief records the
screen's purpose, user stories tagged by frequency (with the `ui/actions.ts`
action IDs they cover), states, constraints and the review decisions. Code
comments cite their story IDs, such as E3. The resulting layouts are described
in [UI_DESIGN.md](../UI_DESIGN.md).

For a new screen or a large change, follow the same steps: write a brief with no
layout, review its stories (frequency decides what stays visible), compare two or
three designs, then implement in one PR, using the brief's action lists as the
acceptance checklist, and update UI_DESIGN.md.

## Screen inventory

| Screen | Job | Entered from | Briefed |
| --- | --- | --- | --- |
| Practice | Hear a song at a workable speed and pitch, loop passages, return to them | Library, start-up, every other screen | [practice.md](practice.md) |
| Measure map | Build and correct the song's measure map against its reference recording | Practice | [measure-map.md](measure-map.md) |
| Library | Find, import, open and describe songs in the managed library | Header, empty start | [library.md](library.md) |
| Notes | Keep plain-text notes for one song | Practice | [notes.md](notes.md) |
| Stems | Separate or attach a stem set and follow its processing | Practice, processing notice | [stems.md](stems.md) |
| Settings | App-wide library, stem tools, analysis model, appearance, shortcuts and audio output | Library header, ⌘, from any screen, macOS app menu, links from other screens | [settings.md](settings.md) |

Dialogs and overlays:

| Dialog | Owner | Job |
| --- | --- | --- |
| Section editor | Practice | Name a section and set its exact bounds |
| Keyboard shortcuts | Global | List bindings; reload the shortcut configuration file |
| Library setup / duplicate / delete | Library | Create or open a library on the first import; resolve duplicate imports; confirm deletion |
| Recording replacement | Library | Replace the reference recording, keeping or clearing timing |
| Quit confirmation | Global | Quit while processing runs |
| Stem replacement confirmation | Stems | Replace an existing stem set |

## Shared building blocks

These recur on several screens. Their design is settled during the Practice
pass and reused afterwards.

- **App shell:** brand, current song title and duration, navigation between
  screens, global notices, and a status bar showing save state, audio device
  and shortcut help. Appearance moved to app-wide Settings (Library review).
- **Notices:** errors and running work, often with one recovery action (Retry,
  Reload, View). Several can be active at once.
- **Waveform workspace:** a whole-song minimap with a viewport, a detailed
  waveform with playhead and an overlay ruler (measure numbers in mapped audio,
  timecode in free time), and zoom/pan. Practice adds a section lane and an
  A–B loop. Measure map adds boundaries, beats and detected suggestions.
- **Transport:** play/pause, position, speed. Practice has the full set;
  Measure map has a compact version.
- **Musical position:** current measure and beat; previous/next measure; go to
  a measure number. Shown on Practice and Measure map whenever a map exists.
- **Metronome:** on/off and click level on Practice; always on at full level on
  the Measure map (measure-map decision 7).
- **Screen header:** song views reached through the view switcher (Measure
  map, Stems) have no close X; the switcher returns to Practice. Dialogs keep
  their leading X.

## Foundations that carry over

These are recorded decisions. Designs may restyle them, but should not drop
them without flagging the change. Details are in [UI_DESIGN.md](../UI_DESIGN.md)
and `ui/theme.css`.

- Desktop app for Linux, macOS and Windows. Default window 1180 × 810; content
  fills larger windows. Minimum window 1180 × 680, with every element
  visible; narrow layouts are out of scope for now.
- Light and dark themes (auto / dark / light). Palette: canvas, panel, ink,
  action blue, loop amber, sage and plum for sections. Avenir Next / Segoe UI /
  Noto Sans; no remote fonts; tabular figures for times and values; type scale
  12/14/16/20/28.
- The waveform gets the emphasis. No decorative cards, gradients, dashboard
  statistics or motion unrelated to playback.
- Every command comes from the shared action/keymap model, so buttons,
  tooltips and the shortcut list stay consistent. Shortcuts never fire while
  typing.
- Dialogs close with an X in the top leading corner; song views reached
  through the view switcher have none, since the switcher returns to
  Practice. Determinate circular
  progress starts at 12 o'clock and fills clockwise.
- Visible keyboard focus during keyboard navigation; none on pointer use.
