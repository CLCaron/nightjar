# Nightjar

Ideas don't wait. They show up in the middle of the night, in the shower, between conversations -- and they leave just as fast. **Nightjar** is a zero-friction idea capture app for Android, built for musicians, songwriters, and anyone whose best ideas arrive at the worst times.

Sing it. Say it. Write it down. Build it up. However the idea comes, Nightjar catches it -- and gives you a place to develop it before you ever open a DAW.

Named after a nocturnal songbird, this app is designed around late-night creativity but there for you any time of day. The warm indigo-tinted palette and hardware-inspired controls create a calm, inviting space -- like a pocket recorder you'd pull out in a dim room.

---

## How it works

A fresh Idea puts a larger Record button within reach. The first recording keeps Record, Play and Stop in place. After the first successful save, the transport settles lower once, and the take list scrolls when it fills. New Group opens with its default name selected so you can type immediately or keep the default. Record into shows the next recording destination, and Selected to play shows what will play.

Capture home layout: fresh capture, imported audio and an existing Idea share one workspace. Sound, Write and Import sit above one recording destination; selected playback has its own summary above permanent Play, Record and Stop. Options and group management use the content area so the transport stays reachable. The meter stays compact, take labels use plain language, and writing keeps the full content width on smaller layouts. This is a Capture Test UI checkpoint; phone layout and listening acceptance are pending.

Screenshot refinement: Library and Options use quiet text navigation, and tapping the recording destination opens its selector. Each destination has its own Rename action, which leaves the current destination unchanged. The empty take area has no placeholder or zero-count heading. A live-only readout sits beside the transport; saved waveforms appear only in their take cards. Playback selection uses a quiet readout, and Play and Stop have square faces with fixed captions beneath. Positive recordings shorter than a second display <1s. These changes preserve existing capture, playback and save behavior.

The refined arm64 app and device runner build, and all 39 focused capture/writing regressions pass. On November 30, the refinement was installed in Capture Test on Galaxy Z Fold4 after a fresh verified backup. All six layout checks and the installed-data check passed, including rename without navigation, square faces, the empty state and sub-second duration labels. Every existing application-table row and all 144 content-file hashes were preserved, including 49 Ideas and 97 takes at schema 18. AndroidX's generated profile-install marker changed as expected. Capture Test was opened for user review; visual and listening acceptance remain pending.

Layout verification: the arm64 Capture Test APK builds and 39 focused capture, Record ViewModel and writing tests pass. On October 27, all three layout checks, four isolated calibration-storage/migration checks and the explicit installed-database check passed on Galaxy Z Fold4. Capture Test was updated after a hash-verified backup; the v17-to-v18 migration retained all 40 Ideas, 83 takes and every existing application-table row, with all 122 existing content-file hashes unchanged. AndroidX's generated profile-install marker changed as expected after the test host update. The development variant now declares the isolated Compose test host; the normal app does not. Existing obsolete Library/Overview and TrackDao test sources are excluded by the local verification script, so this is not a full-suite pass. User layout/listening acceptance and measured audio correction remain pending.

Calibration history checkpoint: successful checks now save immutable diagnostic evidence for the actual microphone/output pair and stream configuration. Settings Details restores the last result with an explicit Not applied status. Database v18 adds only a measurement table and index; existing recording timing and audio remain unchanged. Both Capture Test APKs build and 66 focused audio tests pass. A disposable copy of the preserved phone database retains all 224 existing rows through the migration and matches Room's generated schema. New device storage tests compile but await the phone; this checkpoint is not installed. Clock verification and measured Record/Studio correction remain pending.

Development checkpoint: `feat/latency-calibration` includes the compressed-import branch and a Settings > Audio Sync acoustic validation check. Check and Stop use temporary input, bounded callback buffers, two warmups, seven scored sounds and two independent confirmations. The check cancels on screen departure, audio focus loss or route interruption and never creates a recording. The arm64 Capture Test build and 63 focused audio tests pass. Recording still uses existing estimated compensation. Saved profiles, non-destructive Record/Studio correction and recording disconnect continuity remain pending physical route and clock proof. The protected import checkpoint remains `00fce22`.

Galaxy Z Fold4 device smoke checks: all eight isolated capture/import tests and the native backing-loop capture test pass. The migration fixture excludes Android's automatically created locale table. The installed Capture Test data was backed up before updating. Real v16-to-v17 Library migration passed integrity checking, preserving every existing application-table row and all 83 recording hashes. Hands-on import and listening checks remain pending.

Acoustic validation build `36d1598` is now installed on Galaxy Z Fold4 Capture Test. Fresh pre/post-install snapshots preserve every application-table row and all 97 private file hashes, including 30 Ideas and 68 takes. The native recording/backing-loop regression and all four compressed import device tests pass, including the privately supplied extensionless M4A song. Two test-fixture corrections ensure a void JUnit method and the existing safe title fallback for file URIs. Phone-speaker, Bluetooth and physical timing acceptance remain pending; measured recording correction is still disabled.

Calibration availability fix: stopping playback publishes its idle state immediately, and Settings queries current native playback rather than a stale screen-polled flag. Check explains when recording, playback or saving keeps it disabled, with clearer microphone-placement guidance. The device regression reproduced the old bug and passes on the updated Capture Test installation, together with the native backing-loop capture test and 63 focused audio tests. Fresh snapshots preserve all existing rows and 99 private file hashes, including the latest user recording. Phone-speaker checks reported 21.9 to 22.6 ms; Bluetooth checks reported 270.0 and 275.8 ms. These remain diagnostic measurements pending clock and calibrated-placement validation.

Compressed import checkpoint: `feat/compressed-audio-import` adds offline Android decoding for supported M4A/AAC, MP3, FLAC and Ogg audio, including files without an extension. Original bytes remain preserved; the working copy is converted to the same mono PCM16/44.1 kHz WAV used by existing imports. PCM and floating-point WAV retain their existing conversion path. Temporary decoding uses bounded buffers and extra disk space, with cancellation and failure cleanup. The focused audio suite passes 60 tests. Generated M4A and private full-song device tests compile; decoder verification and installation await the phone. This is not a claim of universal format support or calibrated overdub timing.

Open the app. You're already on the capture screen. Three ways to start:

- **Record** -- tap Record to start, press it again for another take, and press Stop to save. Keep trying within one idea, then listen back to any saved take.
- **Record workspace in Capture Test** -- reopen an Idea from Overview, make and name recording groups, and tap waveform cards to latch one take per group without starting sound. The playback strip shows selected takes, while Record keeps a separate destination. Press Play to loop one latched take, then Record to capture continuously into the open group; pressing Record again marks a new take. Each saved take retains its backing source and estimated start phase. Select that recording and its exact backing take to hear them together: the backing repeats from its saved phase, and the pair restarts when the recording ends. This works with rough durations without a tempo grid. Recording over a pair and unrelated combinations remain gated. New groups stay out of Studio until Add to Studio is chosen. Related-pair playback and calibrated overdub alignment still need device validation.
- **Import a song in Capture Test** -- choose a PCM or floating-point WAV from Record to begin a new Idea. The imported Backing is selected, and a separate Vocals group is ready for recording. Press Play, then Record to explore over it; importing starts no sound. Full songs convert with bounded memory to mono 44.1 kHz playback, while the original file remains privately preserved. Import and migration still need phone validation. Automatic latency calibration is the next priority.
- **Write** -- got a lyric, a chord progression, a half-formed thought? Write in the capture screen, including while listening to saved takes. Words and recordings stay in the same idea, with shared notes in Overview. Saving happens quietly while typing; an error and Retry control remain visible when a save needs attention. Recording returns to Sound for now.
- **Studio** -- want to sketch something layered from scratch? Jump straight into the multi-track workspace.

Every capture becomes an **idea** -- a container you can come back to later, title, tag, annotate, and build on.

---

## Develop it

When you're ready to do more with an idea, Nightjar gives you two workspaces:

### Overview
The home screen for a single idea. Play it back, edit the title and notes (auto-saved as you type), add tags, mark favorites, share, or delete.

### Studio
A lightweight multi-track workspace. Not a replacement for professional tools, but the bridge between "I just thought of something" and "let me sit down and produce this." Layer recordings on top of each other, shift their timing, trim the edges, adjust volume and mute per track. Enough to know whether an idea is worth pursuing. Enough to jumpstart true production later.

- **Auto-create tracks** -- tap Record any time, even with existing tracks. No armed track? Nightjar creates a new one automatically. Arm a track when you want to add takes to a specific layer.
- **Overdub** -- record new layers while existing tracks play back, with hardware-compensated sync. Live coral waveform grows in real time on the timeline during recording.
- **Screen-off Studio capture in the Capture Test build** -- a foreground microphone service keeps a Studio recording active when the phone locks. Recording files receive unique names, and Stop remains available from the notification. This has passed the first phone lock and notification Stop check; broader overdub and timeout checks remain.
- **Audio clips and takes** -- audio tracks use a clip-based arrangement system (Track -> Clips -> Takes), matching how MIDI and drum tracks work. Each clip is positioned on the timeline and holds one or more takes. Tap a multi-take clip to expand the take list below it; tap a take to make it active, long-press to rename, or delete. Clips can be long-press dragged, edge-trimmed, and flipped for action buttons (delete). Take count badge shown on clips with multiple takes.
- **Loop recording** -- with a loop region active, record continuously. On stop, the recording is automatically split into individual takes at each loop boundary -- zero gaps, no manual slicing.
- **Loop playback** -- tap Loop to auto-create a full-timeline region, adjust with draggable handles on the ruler
- **Drag to reposition** -- long-press a track and slide it along the timeline
- **Non-destructive trim** -- drag handles on track edges
- **Measure/beat timeline** -- the ruler displays measure numbers with beat subdivisions instead of seconds. Supports time signatures (4/4, 3/4, 6/8, 2/4) and project-level BPM. Position readout shows current playhead as "measure.beat".
- **Timeline overview** -- pinch horizontally to change time scale and vertically to change track-lane height. A Fit control frames the project so long ideas are easier to survey and scrub. This interaction is currently in the separate Capture Test build and still needs device feedback.
- **Snap-to-grid** -- track drag, trim, loop region, take drag, and drum clip drag all snap to beat boundaries in real time when enabled. Toggle snap on/off from the project controls bar. Visual beat grid lines on track lanes.
- **Drum sequencer** -- step-based drum patterns powered by FluidSynth (SoundFont synthesis). Tap cells in the pattern editor grid to place hits across 10 GM drum instruments. Adjust bar count (1-8), set project BPM. Lossless resolution switching (1/8, 1/16, 1/32) -- lowering resolution hides fine columns without deleting hits, raising resolution scales the grid cleanly. Sweeping amber glow playhead on both inline and full-screen editors. Patterns play as one-shot clips on the timeline -- long-press to drag, duplicate, and delete clips to arrange. Mini-grid visualization on the timeline with per-instrument colored dots. Beat boundaries adapt to time signature.
- **MIDI instrument tracks** -- compose melodies, basslines, and chord progressions with 128 General MIDI instruments. Inline MiniPianoRoll in the track drawer renders the whole track at once with the selected clip bright and other clips dimmed, so you can see and edit notes across every clip without re-selecting from the timeline. Taps land in whichever clip contains them; gap regions between clips are visibly darkened as non-writeable zones. Long-press a note body to grab and drag, or its right edge to resize, with a tactile latch the moment the gesture engages; quick swipes still pan the timeline. Notes preview audibly at the track's selected instrument as you place or drag them, whether the transport is playing or paused. Full-screen hardware-style instrument browser with a category sidebar (KEYS, STR, BRASS, BASS, PAD, LEAD, DRUM, FX, OTHER), latched-bevel patch cards, and audible audition preview across all 128 GM programs. Compact note visualization on the Studio timeline. Powered by FluidSynth synthesis via a dedicated C++ MidiSequencer.
- **Full-screen piano roll** -- a redesigned hardware-style editor that reads as a Roland or Korg groovebox faceplate. A captioned top bar (BACK, RESTART, PLAY) sits above an LCD-style readout showing the current key, BPM, and patch. The chord reference strip (`I C / ii Dm / iii Em ...`) tucks just under the top bar when chord mode is on. An adaptive timeline ruler underneath shows bar / beat / sub-beat ticks that thicken as you pinch in; tap to set a teal selector marker, drag to define a loop region with amber endpoint handles. PLAY honors the selector so you can practice a passage by tapping a starting point and pressing play repeatedly. Loop state is shared with the Studio screen so you can jump back and forth without losing your loop. Pitch and beat grid lines stay readable across all themes, including under clip and loop shading. Below the grid, a velocity strip renders one bar per note in track color. The bottom panel uses a fixed envelope so the GRID strip and tab bar never shift between tabs. Tab bar pinned to the bottom edge: TOOLS (DRAW / SELECT / ERASE editor modes plus COPY / UNDO / REDO actions), SCALE (ROOT knob, SCALE knob with OFF as the first detent, CHORD stepper that cycles OFF / TRIAD / 7TH / 9TH), EDIT (QUANT, VELOC latch, SUSTAIN reserved), INSTR (patch stepper plus a BROWSE button that slides the full categorized picker up over the grid). A latching segmented `1/4 1/8 1/16 1/32` GRID strip and a SNAP toggle sit above the tab content, always visible. Notes can be resized from either edge; a long-press grace zone extends a few pixels past the visible edge so resize gestures that overshoot still grip the handle, while quick taps in the same strip stay free to place notes in DRAW. In SELECT mode a long-press on empty grid starts a marquee for batch selection.
- **Quantize, velocity editing, marquee selection** -- the EDIT tab's QUANT button snaps each selected note's start to the nearest grid line at the active resolution, all in a single undo entry. Latching VELOC turns the velocity strip below the grid into an editable surface for currently-selected notes; drag any selected bar up or down and the same delta applies to every selected note's velocity with independent clamping at 0 and 1. With the SELECT tool active, long-press on empty grid and drag to paint a dashed amber marquee; release commits a fresh selection. Quick drags fall through to the parent scroll so you can still pan the grid in any tool. DRAW and ERASE never marquee, so a stray hold near a note edge can't sweep up a phantom selection.
- **Scale and chord mode** -- select from 19 musical scales (Major, Minor, Pentatonic, Blues, Dorian, Phrygian, Lydian, Mixolydian, Locrian, Harmonic Minor, Melodic Minor, Flamenco, Hungarian, Romanian, Persian, Bebop, Whole Tone, Chromatic) with any root note. Piano keys and grid rows highlight in-scale pitches. Toggle chord mode to place full diatonic chords (triads, 7ths, 9ths) with a single tap. Passive chord reference strip shows roman numerals and chord names. Scale and key are project-level settings shared across all tracks.
- **Clip selection and actions** -- tap any clip (drum, MIDI, or audio) on the timeline to select it (amber border). Tap again to flip it over with a smooth X-axis rotation, revealing icon-only action buttons (duplicate, edit, rename, unlink, delete) on the back face. Tap a third time to unflip. Tapping the ruler, a track header, or a different clip deselects. Selecting an audio clip with multiple takes expands the take list below. Selecting a drum or MIDI clip updates the drawer's pattern editor or inline piano roll.
- **Linked clips and split** -- duplicate a clip as linked (same content, edits propagate) or unlinked (independent copy) via a two-half Duplicate pillrocker in the controls drawer. Every clip in a linked group shows a palette-colored strip across its top edge with a small chain glyph, so siblings are identifiable at a glance. Any propagating edit (trim, take switch, rename, split, overdub) flashes the strip on every sibling so propagation is visible, not silent. Split any clip non-destructively at a chosen point via a Split pillrocker (latch-to-arm + Confirm). Split propagates across linked groups so a whole group splits together into two linked groups. Unlink a clip from its group from the flip-panel action row. Rename the clip itself (not just its takes), with the new name propagating across the group.
- **Uniform clip length model** -- every clip carries an explicit authoritative length (ms for audio and MIDI, steps for drum) separate from its content. Split produces true sub-measure halves on all three clip types, drum patterns support sub-bar lengths natively (no more whole-bar lock), and notes or steps that fall outside a clip's window are preserved in the database but hidden and silent (re-expanding the clip restores them). Foundation for upcoming trim, extend, and glue actions.
- **Per-track controls** -- volume knob, arm (R), solo (S), mute (M), rename, delete via inline track drawer. Drum tracks get a specialized drawer with pattern editor and bar count controls. MIDI tracks get instrument selection, edit notes, and playback controls. Responsive layout adapts to narrow screens (e.g. Galaxy Fold cover display).
- **Inline add-track row** -- the last row in the timeline is a `+` button on a physical tray. Tap to slide open a drawer with Audio, MIDI, and Drums buttons. The tray extends off the left screen edge like a rail, with beveled edges and a surface background. Smooth spring animation with mechanical feel.
- **Collapsible track headers** -- master toggle in the ruler row collapses all headers down to thin color tabs, freeing horizontal space for the timeline. Staggered cascade animation with spring physics and haptic feedback. Per-track color tabs with armed-coral override act as expand handles.
- **Controls drawer** -- secondary project controls (time signature, BPM, snap, grid resolution, metronome with volume knob and count-in) live behind a toggle drawer below the transport. Chevron button latches open with an amber LED. Responsive layout: landscape merges all controls into a single row; portrait uses two rows; very narrow screens stack three. Hardware grooves frame the transport section.
- **Hardware-style controls** -- unified NjButton and NjCard components with beveled edges, LED glow, haptic feedback, and three-state mechanical latching feel (deep press, latched, raised). Rotary volume knob with haptic detents. Embossed text on buttons and titles. Consistent across all screens.

---

## Organize it

The **Library** is where ideas live long-term. Sort by newest, oldest, or favorites. Filter by tag. Preview audio directly from the list with a tap on the play button. Tap any card to open its Overview.

---

## Tech Stack

- Kotlin + C++17, Jetpack Compose (Material 3)
- Room (SQLite) with schema migrations
- Hilt dependency injection
- Coroutines + Flow
- Navigation Compose
- Oboe audio engine (C++ via NDK) -- lock-free, callback-based recording and multi-track playback with hardware timestamp latency compensation
- FluidSynth (C++ via NDK) -- SoundFont-based synthesis for drum sequencer and MIDI instrument tracks

---

## Status

Nightjar is in active development, working toward a v1.0 Play Store release.

**What's working:**
- Full capture → save → organize → multi-track workflow
- Three entry points for idea creation (record, write, studio)
- Live waveform during recording with post-recording preview (Record screen and Studio timeline)
- Native C++ audio engine (Oboe) — low-latency recording and multi-track playback
- Multi-track overdub with hardware timestamp latency compensation
- Clip-based audio arrangement (Track -> Clips -> Takes) aligned with MIDI and drum track models
- Per-clip take management with active take switching, take count badges, and clip-scoped expansion
- Linked clips (audio, MIDI, drum): opt-in "same content everywhere" duplicates with a unified `ClipLinkage` model (sourceClipId for audio/MIDI, shared patternId for drums). Propagating edits emit a sibling-pulse on every member of the group
- Non-destructive clip split at a chosen interior point, operating on the active take only; propagates across linked groups so a whole group splits into two linked groups. Source promotion on delete so takes and audio are preserved when the source of a linked group is removed
- Drag-to-reposition, non-destructive trim, per-track volume/mute/solo/delete
- Playhead auto-follow with fixed overlay line scoped to ruler and track lanes (does not bleed through drawers or other UI). Opening drawers or interacting with non-timeline controls preserves follow state.
- Loop playback with ruler scrub-to-seek and loop handle adjustment
- Timeline ruler as primary scrub surface (tap or drag to seek)
- Studio transport bar: Restart, Play/Pause, Rec (right cluster) with Loop/Clear rocker pill (left). Responsive layout inlines LCD in landscape. Sticky pinned overlay when scrolled past, with the timeline ruler stacking beneath it so bar numbers and beat markers stay visible while scrolling through long track lists.
- LCD status strip: contextual state display (Ready/Armed/Recording/Clip selected) with IBM Plex Mono text in NjRecessedPanel, always-visible Disarm button, contextual Delete button
- Controls drawer with toggle button, spring animation, and responsive breakpoints for portrait/landscape/narrow layouts
- Cursor position with return-to-cursor transport: teal dashed cursor line on timeline, play starts from cursor, pause returns to cursor. Auto-punch-out stops recording at next clip boundary.
- Inline track drawer with hardware-style controls (arm, solo, mute, takes, volume knob, rename, delete)
- Drum step sequencer with FluidSynth synthesis, pattern editor, clip-based timeline arrangement
- MIDI instrument tracks with full-screen piano roll editor, 128 GM instruments, and C++ MidiSequencer
- Scale and chord mode in piano roll: 19 scales, chord insertion (triad/7th/9th), diatonic chord reference strip
- Piano roll undo/redo, multi-select, group drag/resize (select notes and move or resize them all at once), double-tap-to-delete, pinch-to-zoom (independent horizontal/vertical axes with focal-point tracking)
- Sample-accurate MIDI and drum timing via sub-buffer scheduling (events fire at exact sample positions within render chunks)
- Measure/beat timeline with time signature support (4/4, 3/4, 6/8, 2/4) and snap-to-grid
- Controls drawer: BPM, time signature, snap, grid resolution, metronome with volume and count-in
- Metronome with configurable count-in (1/2/4 bars), tap tempo, volume control. Plays continuously through recording on both Record and Studio screens. Seamless negative-position count-in with zero gap at the recording boundary.
- Clip-based audio preview in Library and Overview (loads active takes from clips instead of stale track audio)
- Unified hardware-style UI components (NjButton, NjCard, NjRecessedPanel, NjLedDot) across all screens
- Switchable color themes (Indigo, Warm Plum, Lemon Cake) with distinct accent personalities via Settings screen. Lemon Cake is a light theme with warm pink backgrounds and terracotta/peach accents.
- Unified color palette with theme-varying accents (LEDs, waveforms, track colors, drum row colors, button tints)
- Record screen with knurled record button, LCD status readout, transforming waveform panel, embossed text, visual button hierarchy (feature buttons with LED glow, groove-bordered button well, expandable metronome panel), matte grain texture on all interactive surfaces
- Library with tag filtering, sort options, and audio preview playback
- Overview with playback, waveform visualization, auto-saving notes, tags, sharing, and delete. Studio entry button with perimeter-tracing teal outline animation.

**What's next:**
- Track reorder, track labels
- Library long-press menu
- Contextual gesture hints for discoverability
- Play Store release prep
