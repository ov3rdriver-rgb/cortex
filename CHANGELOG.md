# Changelog

## 1.4.0 (2026-12-24)

- **A new look: the tape box and its track sheet.** The window is the session's tape box: Dark is the blue-grey box with chalk text, Light is the cream sheet with navy ink. Every value is typed (Courier New) into a cream cell; captions are printed small caps; each brain column is a numbered, ruled track sheet; buttons and tabs are stuck-on labels, lit in their source's ink when on. Anything happening right now (the slice playing, the triangle dots, the gate light, levels above -3 dB, the result curve) is marked in grease-pencil red. The three source inks are leader-tape green (Input), grease-pencil orange (Brain 1) and carbon-copy purple (Brain 2). Each triangle corner's share is typed large, with the leading source inked brightest; maps and plots sit in darker wells; the knob under the hand lifts to full ink.

## 1.3.0 (2026-11-16)

- **A "?" next to the title** opens an explainer over the window: what Cortex does, what the cepstral morph is doing (envelope and detail, the cutoff lines, the two triangles), how a brain chooses its slices, and a first sound. Click outside it, Close, or press Escape to put it away.
- **Each brain chooses what it listens to.** A Listen menu at the top of each brain column: Input (the default, whatever the Input panel says), Track or Sidechain regardless of the Input setting, the other brain, or Cortex's own output. One brain can follow a sidechained drum bus while the other follows the track; Brain 2 can re-interpret what Brain 1 plays (its latency stacks on top, and the alignment accounts for it); a brain fed its own output loops. Listen links like the other brain controls. The instrument offers Input, the other brain and Output.

## 1.2.0 (2026-11-01)

- **Each brain is fully independent.** Block Size and Block Overlap sit in its column under its other settings, and the search controls (Chaos, Memory, Cepstral Glide, Match Timbre, Match Pitch, Transplant, Search Mode, Novelty, Boredom, Stickyness) are on a Search tab per brain, in that brain's colour. One brain can chop drums fine and wander while the other plays long, faithful slices of a pad. Changing a brain's slicing rebuilds only that brain. Sessions saved before this apply their shared settings to both brains.
- **Link controls across the brains** when you do want them to move together: the small rings in a control's corner link that one control (turn it on either brain and the other follows), and **Link all** at the right of the tabs links everything. Links are saved with the session.
- **Rebuild is per brain,** a button in each column, instead of one for both in the header.
- **Capture:** Cortex always keeps the last two minutes of its output. The Capture button in the header saves the most recent Capture Length seconds (Output tab, 5-120 s, default 60) as a 24-bit WAV in Music / Cortex Captures, and the chip that appears can be dragged straight into the DAW or clicked to show the file.

## 1.1.0 (2026-10-29)

- **Two themes:** Dark (near-black, Inter) and Light (paper and ink, Barlow, with blue / red / violet for Input / Brain 1 / Brain 2 and a black result curve). Choose under Output → Theme. It is a per-user setting: every instance uses it, and projects and presets never change it.
- **Tooltips:** hover any knob, switch, menu, triangle, plot, map or button for a few sentences on what it does, what the range means and what to use it for.
- **Embedded fonts:** Inter and Barlow (SIL Open Font License) are built into the plugin, so both themes look the same on macOS and Windows. Values use the system monospace face (Cascadia Mono on Windows, Menlo on macOS).
- **New look:** flat regions with hairline edges instead of rounded panels, each source's colour as a rule along the top of its region; small tracked uppercase captions; a monospace face for values; instrument-style tick marks on the knobs; square buttons, menus, tabs and tick boxes drawn to match.
- "Envelope Transplant" is now "Transplant".
- **Meters:** input and output peak meters with a gate light in the header, so you can see whether signal is getting in and coming out.
- **Layout:** the triangles are capped at 250 px, so the spectral envelope and cepstrum plots get real height instead of 90 px each.
- **Colours:** knobs take their panel's colour (orange in Brain 1, violet in Brain 2, turquoise in the Input, neutral in the tabs); pink now means the output only. Each brain map colours its sounds in shades of that brain's colour instead of borrowing the other sources' colours.
- **Brain map:** a bigger marker for the block playing now, with a line through the last blocks the search chose.
- **Switches** (Freeze Env, Freeze Det, Gate, Limiter, Low Latency...) are buttons that say what they do and light up when on.
- Values show one decimal for dB, semitones and ms.

## 1.0.1

- **Fixed:** formant shift used far too much CPU. With formant shift on all three sources, the audio processing needed 167% of a CPU core, so the DAW overloaded and audio dropped out. It now needs about 42%. Each shifted source adds about 7% instead of about 43%. The formant estimate uses 4 passes instead of 8, and its gain curve is reused for 2 frames (recomputed at once when the shift or cutoff moves). Formants land where they did before.
- A manual CPU benchmark of the audio processing, with features switched on (`CORTEX_TEST_CATEGORY=CortexDiag`).

## 1.0.0

First release.

- Cleanup after the three-source redesign: theme colours named after their sources, stale A/B wording removed.
- README rewritten around the three-source model, with a plain-English explanation.

## 0.10.0: equal brains

- **Three-source morph:** the live Input, Brain 1 and Brain 2 feed one cepstral morph. Two triangles (Envelope, Detail) set each source's share, with Link to make the detail follow the envelope. Phase follows the detail, or is pinned to one source.
- **Per-source settings:** cutoff, formant shift and envelope/detail freeze for each of Input, Brain 1 and Brain 2. The LFO can target any one, or all.
- **Input** is the track or the sidechain (effect), or the oscillator (instrument).
- **New layout:** Brain 1 and Brain 2 columns, the triangles with live envelopes and a three-source cepstrum in the middle, the Input panel and tabs below.
- Removed: Morph X/Y, A/B Source, Cutoff/Formant/Freeze A/B, corner gains. Older sessions load with the morph at its defaults.

## 0.9.0: Phase 5 (v1.x features)

- Cepstral freeze.
- Cutoff modulation: LFO and envelope follower.
- Formant shift, using a true envelope.
- Chaos and Memory macros.
- Synaptic drift with cepstral glide.
- A second brain (4-corner brain).

## 0.8.0

- Low Latency mode: about 11 ms from note to sound instead of about 85 ms.

## 0.7.0: Phase 4

- The first real UI: XY pad with live envelopes, cepstrum view with draggable cutoffs, brain map (PCA of MFCCs), sound list, parameter tabs.

## 0.6.0: Phase 3b

- Cortex Instrument: a mono, MIDI-played oscillator drives the brain (legato glide, attack/release, pitch bend).

## 0.5.0: Phase 3

- Envelope transplant.
- Realtime audit: no memory allocation on the audio thread.

## 0.4.0

- Split-cepstrum matching: Match Timbre and Match Pitch. Silent blocks are left out of brains, and brain slices play at the input's level.

## 0.3.0

- The brain lines up with the input; the host is told the full latency.

## 0.2.x: Phase 2

- The Samplebrain brain engine, ported: background builds, the `.cortexbrain` cache, and search off the audio thread for large brains.
- The version shown in the editor.

## 0.1.x: Phases 0–1

- Scaffold, CI and pluginval.
- The cepstral morph engine.
- Crossfading between FFT sizes.
