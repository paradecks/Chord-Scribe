# ChordScribe v1.0 — Guitar Capture Studio

## Included
- `index.html`: self-contained recording studio and first-pass pitch/chord candidate analyzer
- `manifest.webmanifest`: installable PWA metadata
- `sw.js`: basic offline cache

## Deploy to Hostinger
1. In Hostinger File Manager, open `public_html`.
2. Create a folder named `chordscribe`.
3. Upload the three app files into that folder.
4. Visit `https://YOUR-DOMAIN/chordscribe/`.
5. Grant microphone permission. Microphone access requires HTTPS.
6. On Android Chrome, use the browser menu → Add to Home screen / Install app.

## Important prototype limits
The analyzer uses a simple FFT-based pitch-class energy scan and ranks basic chord candidates across the entire recording. It does NOT yet generate a time-ordered chord progression, string/fret tablature, standard staff notation, tempo, or faithful guitar resynthesis. The displayed chord scores are heuristic ranking scores, not calibrated probabilities. Those are planned next milestones.

Recordings are processed locally in the browser and are not uploaded to a server by this prototype.
