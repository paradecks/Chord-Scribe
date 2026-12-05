# ChordScribe

ChordScribe is an independent Creative Entire project: a guitar idea-capture and musical exploration workspace.

## Current deployment

- Repository: `paradecks/Chord-Scribe`
- Entry point: root `index.html`
- Intended domain: https://chordscribe.creativeentire.store/
- Static HTML/CSS/JavaScript; no build command or backend required for the current prototype.

## Included in the current version

- Product landing page and project overview
- Browser microphone recording using MediaRecorder
- In-browser playback and local audio download
- Experimental whole-recording pitch-class energy analysis
- Heuristic chord-shape candidates
- Public beta interest form

## Important prototype limitations

This is an early prototype, not a finished transcription engine. It does not yet identify a time-ordered chord progression, reliably detect tempo/rhythm, generate guitar tablature or staff notation, map notes to strings/frets, or export MIDI. Candidate chords are heuristics, not probabilities or confirmed results.

Audio for the demo is processed locally in the browser and is not uploaded by the recording/analysis feature. Microphone access requires HTTPS and user permission. Browser support depends on MediaRecorder and audio decoding support.

## Beta signup delivery

The beta interest form currently posts to FormSubmit using the project inbox `paradecks@outlook.com`. FormSubmit is a third-party delivery provider. The first form submission may trigger an activation email to the inbox; confirm that activation before expecting subsequent submissions to arrive. Do not collect sensitive information in the form. If the form delivery provider is changed later, update the form action in `index.html` and this documentation.

## Deploy

Deploy the repository root as a static site through the existing Hostinger domain/subdomain deployment. No build step is needed. After deployment, verify the live page, HTTPS certificate, form delivery activation, microphone permission, recording, playback, analysis and download.

## Roadmap

See [ROADMAP.md](ROADMAP.md) for the proposed staged development plan. Roadmap items are goals, not claims of existing functionality.
