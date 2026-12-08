# BeatFlow

**Tap the rhythm in your head before it disappears.**

BeatFlow is a web app that lets people with no music training turn a rhythm idea into a finished beat signed with their own producer tag, in three steps:

1. **Capture**: build a beat in four guided layers (Drums, Hats & clicks, Extras, Bass) by tapping pads or keys 1–4. Every tap snaps to the beat automatically.
2. **Shape**: edit the beat on a step sequencer, and change the speed, sound style, swing and loop length.
3. **Tag**: record a short producer tag, style it with presets (pitch, reverb, echo, radio), and BeatFlow places it at the start of the beat.

Saved beats appear on the **Profile** page, where they can be played, reopened, and downloaded as WAV files. Every music term in the app has a "?" button with a plain-language explanation.

## Try it

- **Online:** https://YOUR-USERNAME.github.io/beatflow/
- **Offline:** download `index.html` and open it in Chrome. Nothing needs to be installed.

## How it's built

- One self-contained file: `index.html` (HTML, CSS and JavaScript, no frameworks).
- All drum and 808 sounds are generated in code with the **Web Audio API**, so the app uses no audio samples.
- Tag recording uses the browser's **MediaRecorder** API; WAV export uses an **OfflineAudioContext**.
- Beats and settings are saved in the browser's **localStorage**.

## Team

Group prototype by **Freya Jiao**, **Janice Chen** and **Rain Hou**.
