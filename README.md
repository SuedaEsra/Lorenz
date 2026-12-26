# Lorenz Chaos Sonification

🇬🇧 **English** | [🇹🇷 Türkçe](README.tr.md)

A desktop application that simulates the **Lorenz Attractor** differential equations in real time using 4th-order Runge-Kutta (RK4) integration and converts the chaotic trajectory into polyphonic additive-synthesis audio.

![Lorenz Chaos Sonification Demo](assets/demo.gif)

## What It Does
- **Real-Time Chaos Physics:** Integrates $\dot{x} = \sigma(y - x)$, $\dot{y} = x(\rho - z) - y$, $\dot{z} = xy - \beta z$ via RK4 inside a dedicated Web Worker (`lorenz-worker.js`) with live parameter sliders ($\sigma$, $\rho$, $\beta$, $dt$).
- **Pen-Plotter Visualization:** Renders double-buffered 3D-projected trails on an `OffscreenCanvas` worker (`canvas-worker.js`) styled after vintage engineering notebooks (`#F1EEE3` cream paper, `#1B2A44` ink, `#C0763B` active tip).
- **Additive Audio Sonification:** Maps trajectory coordinates and velocity to musical scales, harmonics, stereo panning, and ADSR envelopes using Tone.js, with an oscilloscope view, CPU throttling safeguard, and **WAV session export**.

## Tech Stack
- **Desktop Shell:** Electron (IPC, native menus, sandboxed preload, `electron-builder`)
- **Simulation & Graphics:** Vanilla JavaScript, Web Workers, `OffscreenCanvas` (HTML5 Canvas)
- **Audio Engine:** Tone.js (Web Audio API, additive synthesis, WAV rendering)

## How to Run

```bash
git clone https://github.com/SuedaEsra/Lorenz.git
cd Lorenz
npm install
npm start
```

Optional desktop builds:
```bash
npm run build:win    # Windows installer (NSIS)
npm run build:mac    # macOS DMG
npm run build:linux  # Linux AppImage / deb
```

## Project Structure
- `main.js` / `preload.js` — Electron main process, native menu, WAV export IPC, settings persistence
- `renderer/lorenz-worker.js` — RK4 Lorenz ODE solver running off the UI thread
- `renderer/canvas-worker.js` — OffscreenCanvas trail renderer
- `renderer/audio-engine.js` — Tone.js polyphonic synthesizer & CPU performance guard
- `renderer/app.js` — UI coordinator, telemetry HUD, and parameter bindings
