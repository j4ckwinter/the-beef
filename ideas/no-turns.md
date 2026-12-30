---
status: found
found: 2026-12-30
title: no turns
pitch: Kung-fu chess on a real board, where a phone or laptop camera watches an ordinary chess set, lets both players move whenever they like, and runs each piece's cooldown, captures and the game result live on screen.
demo: Two people slam pieces around a normal board at the same time while the screen shows the camera view with glowing cooldown rings over each moved piece, a buzzer when someone moves a piece that is still cooling down, captures flagged as they happen, and a replay of the whole frantic game at the end.
sources:
  - https://x.com/EB40988/status/2138055871150309710  # posted 2026-12-29
---

Someone wished they could play kung-fu chess (no turns, every piece on a cooldown after it moves) on a real board instead of only online. Today the only ways are a website or a one-off custom robotic board. This turns any chess set plus a camera into the referee.

## Rough scope

1. Board lock-on: point a phone or webcam down at the board, find the four corners, warp it to a top-down 8x8 grid, and calibrate from the starting position.
2. Move tracking without piece recognition: since the start position is known, track occupancy changes per square (frame diffing plus a small on-device occupancy classifier) and infer moves, captures, castling and promotions. Handle hands over the board by waiting for the board to settle per square rather than globally.
3. Real-time rules engine: simultaneous moves, per-piece cooldowns (standard and lightning presets), illegal or too-early moves flagged with a sound and a red square, king capture ends the game.
4. Big-screen UI: a React overlay on the live camera feed with cooldown rings, a mirrored 2D board, a move log with timestamps, and sound effects. Phone-as-camera and laptop-as-display pairing over WebRTC on the same network.
5. Replay and share: timeline scrubber of the game, export as PGN-like timestamped log and a short clip of the 2D replay.

## Fit

Real-time UI, browser performance (video processing at frame rate in the browser), WebRTC and on-device vision, all in TypeScript and React. Very shareable: it's a party game with an obvious "wait, what?" hook.

## How it runs free

Everything runs in the browser: getUserMedia for the camera, OpenCV.js or a WebGPU shader for the board warp, a tiny ONNX Runtime Web or MediaPipe model for square occupancy, peer-to-peer WebRTC for phone-to-laptop. Static hosting on Vercel's free tier. No accounts, no servers, no paid APIs. Needs only a normal chess set and a phone or laptop camera.

## Already-built check

Checked web, npm and GitHub on 2026-12-30. kfchess.com and the open-source realtimechess and kfchess-cc projects are online-only. misprit7's Real Time Chess (on Hacker News in 2025) is a custom hardware board you have to build. Camera move trackers like ChessGaze, ChessCam and the ChessLive YOLO project only follow normal turn-based games. None referee a turn-free game on an ordinary board. The npm name `no-turns` is free.
