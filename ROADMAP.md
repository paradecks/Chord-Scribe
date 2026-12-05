# ChordScribe Product Roadmap

This roadmap is a working direction for product discovery and development. Items below are planned goals unless explicitly marked as available in the current prototype. Priorities should be adjusted using guitarist beta feedback.

## Stage 0 — Capture and first-pass analysis (current)

**Available now**
- Product landing page, quick demo and beta interest form.
- Dedicated ChordScribe Studio application at `/studio/`.
- Browser microphone capture, live waveform, recording timer, playback and audio download.
- Installable/offline-capable PWA shell.
- FFT-based whole-recording pitch-class energy analysis.
- Heuristic chord candidate ranking across eight basic chord families.

**Known limits**
- No time-ordered chord progression detection.
- No tempo or rhythm transcription.
- No generated tablature, staff notation or fretboard fingering.
- No MIDI export, cloud library or user accounts.
- Chord match scores are heuristic, not calibrated probabilities or verified results.

## Stage 1 — Reliable capture and project basics
- Improve recording controls, input-device selection and error handling.
- Support multiple takes and clear take naming.
- Add waveform playback navigation and trimming.
- Let users add timestamped notes and manually correct chord labels.
- Test across desktop and mobile browsers.

## Stage 2 — Chord progression intelligence
- Analyze audio in short overlapping windows.
- Detect likely chord changes and produce a time-ordered timeline.
- Improve note/chord scoring with confidence and explainable alternatives.
- Handle tuning, capo, noise, open strings and common guitar voicings more robustly.
- Build a repeatable evaluation set from consented recordings and manually verified labels.

## Stage 3 — Guitarist-focused workspace
- Interactive chord diagrams and fretboard visualization.
- Map detected notes to plausible strings and frets.
- Estimate tempo, meter and rhythmic patterns.
- Loop sections, slow playback and compare takes.
- Export/share a readable chord sheet.

## Stage 4 — Notation and interoperability
- Explore tablature and standard staff notation generation.
- Validate note durations and rhythmic notation against human-reviewed examples.
- Investigate MIDI and MusicXML export where technically reliable.
- Support project backups and version history.

## Stage 5 — Guided creative workflow
- Organize riffs, progressions, songs and alternate takes.
- Search and revisit saved musical ideas.
- Optional learning explanations for chord choices and harmonic relationships.
- Collaboration and sharing only after privacy, permissions and storage design are established.

## Beta feedback priorities
1. What instrument, tuning and playing style do testers use?
2. Is the most valuable first outcome chord names, a progression timeline, tablature, notation, or simply reliable capture?
3. How often do current chord suggestions match what the player hears or knows they played?
4. What recording environment and device are used?
5. What would make the tool useful enough to return to every week?

## Product principles
- Be honest about match scores; never present a guess as a confirmed chord.
- Keep the capture workflow fast and low-friction.
- Preserve original recordings and user corrections.
- Make privacy and audio handling clear.
- Build with guitarist feedback and measurable accuracy tests, not feature count alone.


## Commercial launch and Early Access (planned)

- Keep the current browser demo free while it remains an experimental prototype.
- Define paid beta entitlements separately from free demo access.
- Implement secure hosted checkout and server-side subscription/lifetime entitlement verification before collecting payment.
- Publish clear billing cadence, renewal, cancellation, refund, privacy and license terms before checkout.
- Define fair-use limits for any future cloud or AI processing; do not promise unlimited processing with a one-time lifetime payment.
- Validate each paid feature against the shipped product; never market roadmap goals as existing capabilities.
- Invite early testers to shape the chord-timeline, project-library and export priorities.
