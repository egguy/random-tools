---
title: Air Theremin
description: Play a theremin in the air with your webcam, using MediaPipe hand tracking and the Web Audio API.
tags:
  - music
  - audio
  - webcam
  - hand-tracking
  - mediapipe
  - web-audio
  - experiment
---

# Air Theremin

A single-page theremin you play with your bare hands in front of a webcam. MediaPipe tracks up to two hands in real time, and their positions drive a Web Audio oscillator.

## How to play

1. Serve the folder locally (the camera only works on `localhost` or HTTPS):
   ```bash
   python3 -m http.server 8123
   ```
2. Open <http://localhost:8123/theremin.html> and click **Start camera & sound**.
3. **Right hand – pitch:** raise your index fingertip to raise the note, across 3 octaves (C3–C6). A note grid with C markers is drawn over the video.
4. **Left hand – volume:** raise it to play louder and lower it to fade out. With only the right hand visible, it plays at medium volume; with no hands, it is silent.
5. Use the **Wave** menu to switch between sine, triangle, sawtooth and square.

Hand roles are assigned by screen side (right side = pitch), not by MediaPipe's left/right labels, which come out swapped on a mirrored webcam.

## How it works

- **Hand tracking:** [MediaPipe Tasks Vision](https://www.npmjs.com/package/@mediapipe/tasks-vision) 1.5.0 `HandLandmarker` (21 points per hand), running in the browser on WebAssembly/GPU.
- **Sound:** Web Audio API, with an oscillator and a gain node; `setTargetAtTime` smooths changes so they glide instead of clicking.
- **Camera:** `getUserMedia`; drawing on a canvas over the mirrored video.

No framework, build step or npm install: one HTML file.

## Limits

- Needs an internet connection: the library loads from jsDelivr and the hand model from Google's storage. It can be self-hosted by downloading those files next to the page.
- No scale snapping, vibrato or effects.
