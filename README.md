# 🎹 WebLaunch — Online Launchpad

An interactive browser-based launchpad with a real-time audio visualizer. Drop any track and watch every key on the pad light up and pulse to the beat, bass hits, and frequency shifts — all in real time, right in your browser. Play along using your keyboard or mouse.

🖼️ Preview

<!-- Add screenshot here -->

---

## ✨ Features

* **Real-time FFT visualizer** — pad keys glow and pulse in sync with the music using Web Audio API frequency analysis
* **Drag & drop player** — drop any audio file onto the page and it starts playing instantly
* **Full player controls** — play, pause, stop
* **Seekbar** — click or drag anywhere on the progress bar to jump to any moment in the track
* **Volume control** — smooth slider with instant response
* **Keyboard playable** — every key on your keyboard triggers a unique synthesized sound
* **Auto Play sequencer** — built-in Animals (Martin Garrix) beat pattern with step indicator and BPM control
* **Watch & Learn mode** — sequencer highlights the next keys to press so you can follow along
* **Color-coded pad** — Bass (purple), Melody (cyan), Drums (pink), FX (green), Vocal (yellow)
* **Frequency spectrum** — live canvas FFT display above the pad

---

## 🚀 How to use

1. Open `index.html` in your browser (Chrome recommended)
2. Drag & drop an audio file onto the drop zone, or click to select (MP3, WAV, OGG)
3. The pad immediately starts reacting to the music — each key lights up based on its frequency band
4. Play keys yourself using your keyboard or by clicking them
5. Hit **▶ PLAY BEAT** to run the built-in Animals sequencer and learn the pattern

---

## 🔬 How it works

The app uses the **Web Audio API** to run real-time FFT analysis on the loaded audio stream. The frequency spectrum (128 bins) is mapped across all 46 pad keys logarithmically:

* **Sub-bass / Bass (0–20 Hz range)** — drives the purple bass keys (row 1 + J–;)
* **Mids (200–2000 Hz)** — lights up the cyan melody keys (Q–])
* **Upper mids (2k–8k Hz)** — reacts on the pink drum keys (A–H)
* **Highs (8k+ Hz)** — pulses the yellow vocal keys (Z–M)

The synthesizer sounds (keyboard presses) are routed through a **separate audio bus** that bypasses the analyser — so manually pressing a key only lights up that one key, without affecting the visualizer.

---

## 🛠️ Built with

* **[Web Audio API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API)** — real-time FFT analysis, synthesizer engine, reverb convolver
* **Canvas 2D API** — live frequency spectrum rendering
* **Vanilla JavaScript** — synthesizer, sequencer, player logic, UI
* **HTML5 / CSS3** — layout and styling

100% client-side. No backend, no dependencies to install. Works fully offline.

---

## 🎵 Sounds

All sounds are synthesized entirely in the browser using Web Audio API — no external audio files needed:

| Category | Keys | Sound type |
|----------|------|------------|
| Bass / Wobble | `1`–`8`, `J`–`;` | Sawtooth + LFO filter (wobble bass) |
| Sub Bass | `9`, `0` | Sine wave (sub boom) |
| Melody | `Q`–`]` | Detuned sawtooth + lowpass filter |
| Kick | `A` | Sine with pitch drop |
| Snare | `S` | Noise + bandpass + triangle body |
| Hi-hat | `D` / `F` | Filtered noise (closed / open) |
| Clap | `G` | Triple-layered bandpass noise |
| Crash | `H` | High-pass noise with long decay |
| Vocal Chop | `Z`–`M` | Formant-style sine stack |
| FX | `-` / `=` | Downlifter / Riser |
| Double Kick | `Space` | Two kicks 130ms apart |

---

## 📁 Files

```
weblaunch/
├── index.html    ← entire app, self-contained single file
└── README.md
```

---

## 🎓 Context

Built as a semester project for the **B-MSAP** course at **FEI STU Bratislava** (Multimedia Signal and Audio Processing).
