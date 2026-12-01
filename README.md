# ChordScribe

Standalone, static HTML guitar-recording prototype.

## Deploy
The site entry point is the root `index.html`. No build command or backend is required for this prototype. Connect this repository to a Hostinger static/PHP website deployment and deploy the repository root.

## Current features
- Microphone recording using MediaRecorder
- In-browser playback and download
- Experimental whole-recording pitch-class energy analysis
- Heuristic chord-shape candidates

## Limitations
This is an early prototype, not a finished transcription engine. It does not yet identify a time-ordered chord progression, reliably detect tempo/rhythm, generate guitar tablature or staff notation, map notes to strings/frets, or export MIDI. Candidate chords are heuristics, not probabilities. Audio is processed locally in the browser and is not uploaded.

Microphone access requires HTTPS and user permission. Browser support depends on MediaRecorder and audio decoding support.
