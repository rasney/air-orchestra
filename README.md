# Musical Telephone

A browser-based prototype for exploring how movement can be translated into music and interpreted by another person. One player chooses a secret prompt, expresses it through movement, and a second player listens to the generated music and guesses the prompt.

The interface is in English. This prototype is intended for small, in-person play and early class-project testing.

## Quick start

### Requirements

- A computer with a camera
- Chrome or Edge recommended
- Internet access to load MediaPipe, its pose model, and the MP3 encoder
- Python 3 for the local web server

No package installation or build step is required.

### Run locally

From the project directory, start a local server:

```bash
python3 -m http.server 8000
```

Open [http://localhost:8000](http://localhost:8000) in Chrome or Edge and allow camera access. If port 8000 is already in use, start the server on another port, for example `python3 -m http.server 8001`, then open `http://localhost:8001`.

Camera access requires a secure browser context. `localhost` is supported for local testing. If you want to open the prototype from another device, host it on a site using HTTPS.

## How to play

1. Choose one of the six prompt categories.
2. The sender selects one card and keeps it secret.
3. The sender lets the guesser look away, then selects **Continue** and allows camera access.
4. Check that the shoulders and arms are visible. Select **Record 15 seconds**. After the three-second countdown and cue, express the card through movement.
5. The guesser listens to the generated music without looking at the camera view, then selects one of the six cards from the same category.
6. Select **Submit guess** to reveal the answer. The audio can be replayed at a different speed or downloaded.

The sender sees the selected card and a short category-specific suggestion during the movement phase. The suggestion is guidance, not a required choreography.

## Prompt categories

Each category contains six cards to keep the answer choices distinct.

| Category | Cards |
| --- | --- |
| Movement quality | Small & contained, Wide & expansive, Slow & sustained, Fast & urgent, Smooth & flowing, Sharp & staccato |
| Emotion | Joyful, Sad, Angry, Calm, Anxious, Hopeful |
| Weather | Gentle breeze, Sudden downpour, Thunderstorm, Blazing sunshine, Heavy snowfall, Dense fog |
| Color | Red, Yellow, Blue, Green, White, Black |
| Moving objects | Bouncing ball, Swinging pendulum, Spinning top, Falling leaf, Floating balloon, Rolling wheel |
| Poetic images & mini-stories | A seed breaks through soil, A ship leaves the shore, A candle goes out, A paper boat drifts away, Night turns into dawn, A bird takes flight |

## How movement controls the music

The sound is generated from the tracked movement. The chosen card is not assigned a preset soundtrack, so the sender's interpretation is what the listener hears.

- **Hand height** selects a scale position. Raising a hand moves the melody upward and lowering it moves the melody downward.
- **Hand position from side to side** selects a chord tone.
- **Movement speed** changes the beat interval.
- **Movement range** is measured from wrist movement over roughly the most recent 0.9 seconds. Small movement favors a single melodic line. Larger movement adds chord voices, a second harmony note, and high-register accents.
- **Movement smoothness** affects note length and articulation.

The prototype uses a C-major pitch set and forms chord voicings from that scale. It does not use a fixed chord progression. The displayed range and speed meters help the sender check that movement is being tracked.

## Playback and downloads

The recording is made in the browser as WebM audio. It plays as soon as recording finishes. The page then tries to encode an MP3 locally in the browser. When conversion succeeds, **Download MP3** becomes available. If the encoder or browser audio decoder cannot process the recording, a WebM backup download is offered instead.

The playback-speed menu changes playback only. It does not alter the downloaded recording.

## Privacy and network use

The page has no account system, backend, or upload feature. Camera frames are processed in the browser by MediaPipe Pose Landmarker. The recorded audio is generated and processed in the browser. The page does download MediaPipe code, its pose model, and the MP3 encoder from their configured external hosts, so an internet connection is needed.

## Troubleshooting

- **The camera does not start.** Open the page through `localhost` or HTTPS, allow camera access in the browser, and close other apps that may be using the camera.
- **No body pose is detected.** Improve the lighting and keep the shoulders, elbows, and wrists inside the camera frame.
- **The page does not load its pose model.** Check the internet connection and reload the page. The model and MediaPipe files are loaded from external hosts.
- **The MP3 download does not appear.** Wait for conversion to finish. If conversion fails, use the WebM backup link.
- **The local address cannot be reached.** Make sure the Python server is still running in the terminal and use the same port shown in its command.

## Known limitations

- This is a prototype, not a trained gesture-recognition system. It tracks body landmarks and maps selected movement features to sound.
- Abstract prompts such as colors and poetic images can be interpreted differently by different players.
- The current round supports one sender, one listener, and one guess. Scores and recordings are not stored by the page.
- The generated sound uses a deliberately limited instrument palette and scale. Different movements can still sound related even when their tracked parameters differ.

## Project files

- `index.html` contains the interface, pose tracking, sound generation, recording, and download flow.
- `README.md` contains setup and play instructions.
