# Integrated stem separation

Open a managed-library song, choose **Stems**, and explicitly **Set up separation**
(step 1 of the screen's guided steps).
Setup installs private tools and downloads the model, shared across songs and libraries,
while playback remains available. Tools and model readiness are shown separately. Once
both are ready, step 2 offers **Separate song**. Setup never starts separation automatically. Replacing an existing set requires confirmation.

Separation pauses at the current source position. Playback, seeking, speed, pitch,
loop/count-in and mixer edits stay disabled until processing ends. Return to
Practice through the view switcher; on the other views a persistent toast
shows the progress and **Open Stems** reopens it. When the work finishes or
fails away from Stems, the toast stays (Stems ready / Separation stopped) until
Stems is opened or the toast is dismissed.
Notes and manual measure-map editing remain available. Switching songs/libraries,
recording replacement, deletion and manual stem mutation wait until processing ends.
Timing analysis and separation share one heavy-work slot, with no queue.

The large separation progress bar uses fixed stage weights calibrated from two
full-song development runs. Measured bytes, frames and inference chunks drive
progress within their stages. Unknown work holds the overall bar while its step
remains indeterminate. Manual attachment and playback-cache preparation retain
task-unit progress. The checklist follows active work; scrolling away pauses
following, and returning to the active step resumes it. While work runs the
checklist sits behind **Show steps**; when it fails or is cancelled the list is
open, with the error and **Copy details**. Elapsed time is shown
without an ETA. **Cancel** becomes **Stopping** until child and native
cleanup finish; **Finishing save** cannot be cancelled. Normal quit asks **Keep app
open** or **Quit and cancel**, which waits for cleanup or a save already in progress.

Completion attaches the validated tracks automatically. Tracks whose whole-file
peak is strictly below −60 dBFS are omitted; the checklist retains their Skipped
state. If every track is omitted, the previous set stays unchanged. Stems then shows
step 3, **Review the stems**: the instruments (near-silent ones struck through),
"Separated here with Roformer-SW", and a dismissible **Separation finished** banner;
it doesn't navigate on its own. Practice is still paused at the original position. Matching saved
gains and mutes survive replacement; transient solo clears. Neutral track controls
play Original; any gain/mute/solo adjustment uses stems with common fixed headroom.
The reference remains the source for waveforms and measure maps.

Failures preserve the previous association and provide explicit Retry, a short
reason and **Copy details**; with an earlier set, **Back to current stems** returns
to it. A checksum mismatch requires explicit **Settings → Stem separation → Reinstall**
for the model; when the tools no longer verify, Stems links there (**Repair in Settings**). Removing the model leaves
completed stems playable; removing stems leaves the reference, notes and map intact.

## Setup and testing

### Quick manual test

1. Launch an installed app, or prepare the development build resources as described below
   and launch with `CARGO_HOME="$PWD/.cargo-home" npm run desktop`.
2. Open a song (M4A is supported), open **Stems**, and choose **Set up separation**.
   Check the tools/model checklist and that playback remains available. Setup completion
   should move to step 2 without starting separation.
3. Pause at a recognizable position, then choose **Separate song**. Playback and
   mixer controls should stay disabled while the checklist progresses. Close Stems,
   edit a note, and reopen through **Open Stems** on the progress toast.
4. On completion, Stems shows the instruments with a **Separation finished** banner.
   Choose **Practice**; position should be preserved and playback still paused. Play, mute/solo tracks and drag gains; check smooth sound. Reset
   controls to neutral to hear Original. Check that notes and the measure map remain.
5. Start a replacement (**Separate again…**), confirm it, then cancel during processing. Wait for
   **Stopping** to finish; the previous stem set should remain usable.
6. Optionally remove the model in **Settings → Stem separation**. Existing stems should
   still play, including after restarting the app. Separating again needs a download.

Allow several minutes for a full song and several GiB of RAM. In local debug QA,
Bones took about seven minutes end to end; this is a reference, not a time limit.

### Runtime setup

The desktop app bundles pinned uv, FFmpeg, worker code and exact per-target setup
recipes. Explicit setup acquires its managed Python 3.12.13 and hash-locked binary
packages from upstream providers. No system Python, FFmpeg, compiler, administrator
setup or OhMyLoop repository access is required on the user's machine. Fresh setup
and later repair need upstream downloads; inference after setup is offline.

Tools live in `<Tauri app-data>/separation-tools`, independently of the managed
music library and model storage. Runtime identities include the exact recipe hash;
a required replacement is verified in its final versioned path before older tools
are retired. Failed/cancelled setup needs explicit retry, which recreates the
incomplete environment and reuses verified downloads. Download caches are cleared
after success; the managed interpreter remains. There is no background installation,
journal, dependency-install resume or automatic repair.

**Settings → Stem separation** provides **Reinstall** and **Remove…** for the tools,
and separate model controls. Removing/repairing tools preserves model weights
and every song. Removing either tools or model leaves completed stems playable.
Native checks run after setup and before separation; ordinary status checks are quick.
A failed check requires explicit repair. Supported inference targets are macOS arm64
(macOS 14+), Windows x64 (Windows 10+), and Linux x64 (glibc 2.28+; packaged desktop
verification targets Ubuntu 22.04). See actual evidence and limits before interpreting
these artifact requirements as tested platform coverage.

Maintainer/development builds must first prepare the installer resources on each
native target. This build step may use a compiler; it builds only the narrowly missing
wheels and bundles tools, not an end-user environment:

```sh
# Select an existing Python 3.12 as the maintainer build interpreter:
python3 scripts/separation_runtime/prepare.py --build-python /absolute/path/to/python3.12
npm ci
CARGO_HOME="$PWD/.cargo-home" npm run desktop
```

`separation_probe` instead uses a workspace runtime in `.tools/stems`, created by
`scripts/separation_runtime/dev-setup.sh` (needs `uv`) from the same pinned
`requirements.lock` that the packaged recipes are generated from. The desktop never
falls back to it. Detailed build recipes, source inventories and
notices are in [the packaging guide](../scripts/separation_runtime/README.md).
The CPU profile remains two intra-op threads, one inter-op thread, float32, seed 0,
autocast off and no per-stem normalization. There is no accelerator/quality chooser.
Existing reference-decoder safety limits remain; no extra inference duration cap,
RAM gate or overall inference timeout is introduced.

Model storage is `<Tauri app-data>/models/separation/roformer-sw-v1`. The usual
macOS default is `~/Library/Application Support/org.ohmyloop.desktop/models/separation/roformer-sw-v1`.
**Settings → Stem separation → Storage location** displays the resolved authoritative path. The package is
699,416,805 bytes: `BS-Roformer-SW.ckpt`, `BS-Roformer-SW.yaml` and a small
`package.json` marker. Install verifies exact sizes/hashes before publication;
every separation verifies hashes again. Typical model/file edits are also detected
through metadata rechecks around reading. There is no file monitor or model import.

New stems are generated privately at
`<managed-library>/songs/<song UUID>/stems/<fresh set UUID>`. Their exact WAVs are
validated in place, without another six-WAV import copy. Playback PCM is prepared
on that filesystem and adopted into immutable `playback-cache` generations. Source
input, request, result and manifest scratch files are removed before publication;
verified provenance remains in the song record. Publication atomically changes
`song.json` and then removes the old set. Ordinary failure/cancellation cleans only
this attempt. There is no journal, resume, startup orphan scan or crash recovery.

The Stems card shows the current recording’s approximate processing-storage need.
A one-time disk check admits installation and separation. The conservative processing
estimate is `8*I + 8*O + R + 64 MiB` (stereo float32 prepared/current-output/source PCM),
about 1.95 GB for 300 seconds at 48 kHz. All six roles count before silence filtering.
This is neither a reservation nor a promise that storage remains available.

## Worker protocol v1

Rust directly launches the selected executable with `-I worker.py request.json`.
The bounded request declares version/job/package/profile IDs, local package/input/
output paths, full source/prepared geometry and digest, fixed settings and exactly
six canonical filenames. No shell is launched. The child is offline;
upstream download fallbacks fail. It consumes full 44.1 kHz stereo float PCM only.

Stdout is structured JSONL: version, job ID, known semantic stage, optional
completed/total/unit. Loading is unknown; inference reports the unchanged pinned
MDXC loop's actual completed chunks. Total is `ceil(max(N,409600)/352800)`. Human
library output is redirected to stderr. The scoped iterator wrapper yields identical
indices/order and reports after overlap-add work, restoring the upstream iterator
in `finally`; it does not modify DSP arithmetic.

A clean child exit and bounded matching result are required before native validation.
Result contains the exact job/input/package/profile, actual runtime/CPU, six safe
role filenames/digests/full geometry and corrections. Rust rejects duplicate fields,
unknown roles, unsafe paths, bad identities/hashes/geometry/non-finite samples and
unsupported corrections. Validated corrections are retained in owned provenance
and validated again on load; compatible older records without that field remain
readable. Only the pinned short-input right-zero-pad-to-409600/crop
0..N declaration is allowed for 0<N<409600; normal inputs declare none.

Bounds: request/result 1 MiB, progress line 64 KiB, retained stderr/current-attempt
details 16 KiB. Malformed, oversized or stale progress terminates and reaps the
owned process tree. Native hash/decode/resample/cache-transfer loops check cooperative
cancellation at bounded work boundaries. Cancel versus committing shares one mutex.
No incomplete set becomes selectable. Notes/maps are reloaded at association save,
so accepted concurrent edits survive publication.

## Maintainer verification

Default tests use generated audio and fake process streams; they do not download
weights or require an inference toolkit. Focused setup/run commands:

```sh
CARGO_HOME="$PWD/.cargo-home" cargo test --locked --offline --workspace --all-targets
CARGO_HOME="$PWD/.cargo-home" cargo clippy --locked --offline --workspace --all-targets -- -D warnings
npm run check
npm test
npm run build
```

For actual package/full-song QA in isolated storage, the diagnostic example uses the
production manager/controller APIs. It explicitly downloads its own package:

```sh
CARGO_HOME="$PWD/.cargo-home" cargo run --locked --offline --features stem-separation --example separation_probe -- install /path/song.m4a /tmp/ohmyloop-separation-qa
CARGO_HOME="$PWD/.cargo-home" cargo run --locked --offline --features stem-separation --example separation_probe -- run /path/song.m4a /tmp/ohmyloop-separation-qa
CARGO_HOME="$PWD/.cargo-home" cargo run --locked --offline --features stem-separation --example separation_probe -- run /path/song.m4a /tmp/ohmyloop-separation-qa worker.infer
```

This maintainer example uses the workspace runtime from `dev-setup.sh`;
installed-app verification uses the packaged smoke in the runtime guide instead.
The probe checks frozen seeking, saves a note during inference, reads persisted
notes/maps without rewriting them, and verifies cancellation retains the previous
set. It logs stage transitions rather than every UI tick. Local recordings/runtime/
weights remain local and are not portable test fixtures.

The probe also supports read-only reuse of an installed package through
`OHMYLOOP_PROBE_MODELS` (the parent of `roformer-sw-v1`), only in `run` mode.
Use a fresh scratch root for every calibration attempt. It emits exact finalized
per-stage monotonic timings on success, error or cancellation; it writes no timing
history to user app data. See [recorded evidence](#recorded-evidence) for how the
progress weights were calibrated.

Managed-runtime packaging and installed-app evidence: [STEM_RUNTIME_VERIFICATION.md](STEM_RUNTIME_VERIFICATION.md).

## Attaching stems from another tool

**Attach stems…** on the Stems screen accepts a completed output folder with
`manifest.json`, `prepared.wav` and the declared stem WAVs, in the same version-1
format the app writes for its own sets. Its provenance must match the exact
reference recording. The app validates hashes, finite samples and full geometry,
copies the stems into the song's library folder and prepares playback from those
copies once; the source folder can be deleted afterwards. Tracks below −60 dBFS are
skipped as for separation, and if none remain the previous set stays. Attaching,
replacing and removing pause playback, and replacing or removing asks first.

Code: `src/stems/prepare/library.rs` (validation and playback cache),
`src/managed/stems.rs` (association), `src/desktop/stems.rs` (controller session),
`ui/stems-session.ts` (live mix updates: one command in flight plus the latest
value, saved after a debounce).

## Recorded evidence

macOS arm64, development builds; not rerun automatically.

- **Equivalence (2026-10-14):** the protocol worker produced bit-identical
  float32 output to the earlier direct adapter for generated 1 s and 12 s inputs,
  and to the earlier prototype output for a 296 s song (all six tracks, every
  frame).
- **Full song (2026-10-14, 296 s, debug build):** fresh model install of
  699,416,805 bytes in 152 s; separation 420 s end to end, with 38 inference
  chunks. The worker peaked at about 5.0 GiB RSS, and the new stem folder at
  about 1.6 GB during the run (1.4 GB final). Cancelling during inference
  stopped in about 0.1 s and kept the previous set. After removing the model, the
  song's stems still played.
- **Progress weights (2026-10-16):** two consecutive full-song runs (Apple M5
  Pro, warm OS caches, installed model reused, debug build) were timed per native
  stage. Each stage's mean time is its fixed weight in
  `src/stems/prepare/separation_weights.rs`; inference takes 80.3%. The runs
  were repeated with `OHMYLOOP_PROBE_MODELS` set to the installed models' parent
  folder and a fresh scratch root for each:
  `separation_probe run <recording> <scratch-root>`, which prints the stage
  timings as JSON. The weights are not calibrated for release builds, other
  hardware or very different song lengths.
