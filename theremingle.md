---
title: Theremingle
description: A multiplayer air theremin. Join a room and play together over peer-to-peer WebRTC, with webcam hand tracking.
tags:
  - music
  - audio
  - webcam
  - hand-tracking
  - mediapipe
  - web-audio
  - webrtc
  - multiplayer
  - experiment
---

# Theremingle

The [Air Theremin](theremin.html), for several people at once (theremin + mingle). Everyone in the same room hears everyone else, each player in their own colour, with their notes drawn on the grid.

## How to play

1. Open the page, pick a room name (or keep the random one) and click **Join room**.
2. Click **Copy invite link** and send it to the other players. The link carries the room name (`theremingle.html#room=…`).
3. Click **Start camera & sound** and play as on the Air Theremin. **Right hand:** index fingertip height sets the pitch (C3–C6). **Left hand:** height sets the volume.
4. You can join without a camera to only listen.

## How it works

- **Connecting:** [Trystero](https://github.com/dmotz/trystero) 0.27.0 (Nostr strategy) finds the other players in the room through public Nostr relays, then opens direct WebRTC connections between browsers.
- **What is sent:** only pitch, volume and waveform, about 30 small messages a second while you play, over a WebRTC data channel. Every browser synthesises all the players itself with Web Audio, so there is no audio streaming and no echo. A compressor keeps several voices from clipping.
- **Safety:** messages from other players are checked before use: pitch must be in range, volume between 0 and 1, and the waveform one of the four known ones.
- **Hand tracking:** same as the Air Theremin (MediaPipe Tasks Vision 1.5.0).

Trystero is stored in the repo as a single bundled file, `vendor/trystero-nostr-0.27.0.min.mjs`. The command that rebuilt it is in that file's header.

## Limits

- Expect roughly 20–150 ms of delay between players: fine for gliding theremin lines, too much for tight rhythm.
- Connecting depends on public Nostr relays and a public STUN server. Some strict networks (corporate, some mobile carriers) need a TURN relay, which is not set up, so those players may not connect.
- MediaPipe and the hand model still load from jsDelivr and Google's storage, as in the Air Theremin.
- Rooms are public to anyone who knows the room name; there is no password.
