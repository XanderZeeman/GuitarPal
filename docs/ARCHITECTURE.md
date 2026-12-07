
# GuitarPal — System Architecture

## 1. Overview

GuitarPal is a browser-based guitar practice and accompaniment application. It listens to a user playing guitar, identifies musical information from the incoming audio, and generates responsive accompaniment.

The initial milestone focuses on recognizing common guitar chords and playing the corresponding root note.

The application will use a modular architecture that separates audio capture, signal processing, chord recognition, and accompaniment generation.

## 2. Technology Stack

| Component | Technology | Responsibility |
|---|---|---|
| Frontend | React, TypeScript | User interface and application state |
| Build Tool | Vite | Development server and production builds |
| Audio Input | Web Audio API | Microphone access and audio capture |
| Signal Processing | TypeScript | Frequency and pitch analysis |
| Chord Recognition | TypeScript | Note combination and chord identification |
| Audio Output | Web Audio API | Synthesized accompaniment |
| Experiments | Python | Signal-processing prototypes |
| Testing | Vitest, pytest | Automated testing |
| Version Control | Git, GitHub | Source control |

## 3. High-Level Architecture

The initial application follows a client-side audio-processing architecture.

```mermaid
flowchart TD
    U[User Playing Guitar] --> M[Microphone]
    M --> I[Audio Input]
    I --> S[Signal Processing]
    S --> P[Pitch and Note Detection]
    P --> C[Chord Recognition]
    C --> A[Accompaniment Generator]
    A --> O[Audio Output]
    O --> SP[Speakers]

    UI[React Interface] <--> I
    UI <--> C
    UI <--> A
```

Microphone audio is processed locally in the browser rather than transmitted to a remote backend. This reduces network dependency and helps minimize latency.

## 4. Core Components

### 4.1 User Interface

The React and TypeScript frontend manages the application interface and user interaction.

Initial responsibilities:

- Request microphone permission.
- Start and stop audio processing.
- Display detected notes and chords.
- Display chord-recognition confidence.
- Control accompaniment playback.
- Provide basic audio settings.

### 4.2 Audio Input

The audio input module captures guitar audio using the browser's microphone interface.

Responsibilities:

- Request microphone access through `getUserMedia`.
- Initialize an audio processing context.
- Receive microphone audio through the Web Audio API.
- Provide audio data to the signal-processing module.
- Handle permission errors and unavailable input devices.

Microphone access requires user permission and a secure browser context, such as HTTPS or localhost.

### 4.3 Signal Processing

The signal-processing module analyzes captured audio to identify meaningful frequency information.

Initial responsibilities:

- Process incoming audio samples.
- Analyze frequency content.
- Estimate fundamental frequencies.
- Convert frequencies into musical pitches.
- Filter unreliable measurements.

Potential techniques include:

- Fast Fourier Transform (FFT).
- Autocorrelation.
- Harmonic analysis.
- Frequency-to-MIDI conversion.
- Temporal smoothing.

The strongest frequency component is not necessarily the fundamental frequency. Guitar notes contain harmonics, and multiple strings contribute overlapping frequency components.

The implementation must account for these characteristics rather than simply selecting the loudest frequency.

### 4.4 Chord Recognition

The chord-recognition module identifies likely chords from detected musical notes.

Responsibilities:

- Identify simultaneous pitch classes.
- Compare detected notes against known chord definitions.
- Recognize common guitar chords.
- Calculate confidence for candidate chords.
- Avoid reacting to uncertain or transient measurements.
- Detect meaningful chord changes.

The initial implementation will prioritize common major and minor chords.

### 4.5 Accompaniment Generation

The accompaniment module determines what musical output should be generated based on recognized chords.

Initial responsibilities:

- Receive recognized chord information.
- Select the corresponding root note.
- Determine when a chord change should trigger playback.
- Generate a low-frequency accompaniment note.
- Avoid repeated or unnecessary playback.

The initial implementation will generate individual root notes. More complex accompaniment patterns can be added independently.

### 4.6 Audio Output

The audio-output module generates synthesized sound using the Web Audio API.

Responsibilities:

- Generate musical frequencies.
- Control playback duration and volume.
- Start and stop notes.
- Avoid clicks and abrupt transitions.
- Manage audio scheduling.

## 5. Data Flow

The initial workflow is:

1. The user grants microphone access.
2. GuitarPal captures incoming audio.
3. The signal-processing module analyzes the audio.
4. Relevant pitches are estimated.
5. The chord-recognition module identifies a likely chord.
6. A confidence threshold determines whether the detection is reliable.
7. The accompaniment generator selects the chord's root note.
8. The audio-output module plays the corresponding note.
9. The process continues as the user changes chords.

## 6. Project Structure

The planned source structure is:

```text
GuitarPal/
├── frontend/
│   ├── src/
│   │   ├── audio/
│   │   ├── analysis/
│   │   ├── accompaniment/
│   │   └── components/
│   ├── package.json
│   └── ...
├── experiments/
│   └── python/
├── docs/
│   └── ARCHITECTURE.md
├── .venv/
├── README.md
├── .gitignore
└── LICENSE
```

The browser application owns the real-time audio pipeline. Python is reserved for standalone algorithm experiments and testing rather than serving microphone audio.

## 7. Performance and Reliability

Real-time accompaniment requires responsive audio processing.

Important considerations include:

- Keeping audio processing local.
- Avoiding unnecessary work in the audio-processing path.
- Handling microphone permission failures.
- Filtering background noise and unreliable detections.
- Using confidence thresholds and temporal smoothing.
- Preventing abrupt changes in generated audio.
- Managing audio resources when processing stops.

The system should prioritize stable chord recognition over reacting to every individual audio measurement.

## 8. Future Improvements

Potential extensions include:

- Tempo and rhythm detection.
- Bass-line generation.
- Chord progression recognition.
- Multiple accompaniment styles.
- Full virtual backing arrangements.
- Camera-based fretboard analysis.
- Hand-position and playing-technique feedback.
- Adaptive practice exercises.

These features will be considered after the initial chord-recognition and root-note accompaniment system is working reliably.
