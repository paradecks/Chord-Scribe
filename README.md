# ChordScribe

ChordScribe is an independent Creative Entire project: a guitar idea-capture and musical exploration workspace.

## Live project structure

- Product landing page: root `index.html`
- Full recording application: `studio/index.html`
- Studio PWA metadata: `studio/manifest.webmanifest`
- Studio offline service worker: `studio/sw.js`
- Studio icon: `studio/icons/chordscribe-icon.svg`
- Intended domain: https://chordscribe.creativeentire.store/
- Static HTML/CSS/JavaScript; no build command, backend, paid API or external AI service required.

## Current capabilities

### Product site
- Product introduction and feature overview
- Quick browser recording/analysis preview
- Product roadmap
- Beta interest form

### ChordScribe Studio
- Browser microphone capture using MediaRecorder
- Live waveform visualization and recording timer
- In-browser playback and local audio download
- Audio decoding and FFT-based pitch-class energy analysis
- Heuristic ranking of major, minor, dominant 7, major 7, minor 7, sus2, sus4 and diminished chord candidates
- Installable/offline-capable PWA shell

Audio recording and analysis are processed locally in the browser. The Studio does not upload recordings to a server.

## Important technical limits

ChordScribe Studio is an early analysis prototype, not a finished transcription engine. Chord candidates summarize the recording as a whole; they are not a time-ordered progression. Match scores are heuristic rankings, not calibrated probabilities. Strong harmonics, open-string resonance, tuning differences, room noise and overlapping notes can mislead pitch estimates.

It does not yet generate reliable string-by-string tablature, note durations, standard staff notation, fretboard fingerings, MIDI or faithful guitar-performance resynthesis. Tempo is not currently calculated. These remain roadmap goals and require validation against real recordings.

Microphone access requires HTTPS (or localhost), user permission and browser support for MediaRecorder and Web Audio decoding.

## Beta signup delivery

The beta interest form posts to FormSubmit using the project inbox `paradecks@outlook.com`. FormSubmit is a third-party delivery provider. The first submission may trigger an activation email to the inbox; confirm that activation before expecting subsequent submissions to arrive. Do not collect sensitive information in the form.

## Deploy

Deploy the repository root as the static site document root through the existing Hostinger domain/subdomain setup. The full Studio is available at `/studio/`. No build step is needed.

After deployment, verify:
1. Landing page and Studio route load over HTTPS.
2. Browser microphone permission, recording, waveform, playback and download work.
3. Analysis completes for a short clean guitar recording.
4. PWA manifest and service worker load without errors.
5. Beta form delivery is activated and tested.

## Roadmap

See [ROADMAP.md](ROADMAP.md). Roadmap items are planned goals, not claims of existing functionality.


## Pricing and launch status

The product site includes a transparent pricing preview for the proposed launch model:

- Free Demo: $0; current prototype access.
- Planned Early Access: $3.99/month.
- Planned Early Supporter Lifetime: $39 one-time, proposed limit of the first 100 supporters.
- Planned Creator: $5.99/month or $49/year.
- Planned Lifetime: $99 one-time for a defined core software version.

**Important:** These are proposed prices, not active paid offers. The current beta form is an interest form only; it does not charge a card, create a subscription, reserve a license or grant paid entitlements. Do not advertise paid checkout as available until a payment provider, webhook/entitlement handling, cancellation/refund terms, and feature/usage limits have been implemented and tested. Lifetime licenses must exclude unlimited future cloud/AI processing unless those costs are separately funded.

See [PRICING.md](PRICING.md) for the complete proposed tiers, license boundaries and launch checklist.
