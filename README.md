# GuitarPal

**A real-time guitar practice and accompaniment application.**

GuitarPal is an interactive application designed to listen to a user playing guitar and generate responsive musical accompaniment. Its long-term goal is to act as a virtual practice partner, recognizing what the player is performing and adapting its backing music accordingly.

## Initial Goal

The first milestone is a basic chord-recognition and root-note accompaniment system.

The intended workflow is:

1. Capture guitar audio through the device microphone.
2. Analyze the incoming audio signal.
3. Identify the chord being played.
4. Generate the corresponding root note.
5. Play the accompaniment through the device speakers.

For example, when a user plays a G major chord, GuitarPal should recognize the chord and play a low G note. When the user changes to D major, the accompaniment should respond with a low D.

## Planned Technology

| Component | Technology |
|---|---|
| Frontend | React, TypeScript |
| Build Tool | Vite |
| Audio Capture and Playback | Web Audio API |
| Signal Processing | TypeScript, with Python experiments |
| Testing | Vitest / pytest |
| Version Control | Git and GitHub |

The initial audio-processing pipeline will run locally in the browser to minimize latency and avoid unnecessary transmission of microphone audio.

## Development Roadmap

### Phase 1 — Audio Foundation
- Access the device microphone.
- Capture and inspect live audio.
- Analyze frequencies and estimate musical pitch.
- Generate and play synthesized notes.

### Phase 2 — Chord Recognition
- Identify multiple simultaneous notes.
- Recognize common guitar chords.
- Handle noisy measurements and uncertain detections.
- Detect stable chord changes.

### Phase 3 — Basic Accompaniment
- Generate root notes corresponding to recognized chords.
- Synchronize accompaniment with chord changes.
- Improve responsiveness and playback quality.

### Future Possibilities
- Tempo and rhythm recognition.
- Bass lines, chord progressions, and full backing arrangements.
- Camera-based fretboard and playing-technique analysis.
- Adaptive practice exercises and feedback.
- A configurable virtual backing band.

## Architecture

See [System Architecture](docs/ARCHITECTURE.md) for the planned application structure and technical design.

## Project Status

Early development. The initial focus is establishing reliable real-time audio capture, pitch analysis, and chord recognition.

## License

See the [LICENSE](LICENSE) file.
