---
status: found
found: 2027-01-01
title: rep room
pitch: A browser training studio where you follow any bodyweight, gym or Tai Chi video with loop, slow-mo and mirror controls while your webcam counts reps, reads your pulse from your face and runs the rest timer, so every session is logged without touching a phone.
demo: A Tai Chi clip loops one movement at half speed and mirrored beside the live webcam, a pose skeleton scores how closely you match it, a pulse line climbs from camera-based heart rate (or a Bluetooth strap if paired), the rest ring counts down by itself between sets, and the recording ends on a session timeline showing sets, effort, heart rate and an imported glucose trace together.
sources:
  - https://x.com/halftroll/status/2138897717438845335  # posted 2027-01-01
---

Someone asked for an app that lets them control videos of bodyweight, gym and Tai Chi movements while recording time, effort and rest, pulling in their heart rate monitor and CGM as well. Today that's a video player, a timer app, a logging app and a wearable app, none of which talk to each other.

## Rough scope

1. Video player built for training: load a YouTube link or local file, mark movements as sections, loop any section, slow down, mirror and step frame by frame, with big keyboard and voice controls so you don't touch anything mid-set.
2. Webcam coach: MediaPipe Pose in the browser counts reps, measures time under tension, spots rests, and compares your pose to the reference video's pose for slow flows like Tai Chi, with a live match score.
3. Heart rate with no extra kit: camera-based pulse (rPPG) from the face on WebGPU or WebGL as the default, and standard Bluetooth heart-rate straps through Web Bluetooth when someone has one.
4. Session log: sets, reps, effort (RPE by voice or tap), rest and heart rate on one timeline, stored locally in IndexedDB, with progress charts per movement and an export to CSV or FIT.
5. Glucose overlay: import a CGM export (Dexcom Clarity or LibreView CSV) or read your own free self-hosted Nightscout, and line it up with the session timeline.

## Fit

Real-time browser UI, media and on-device ML, with performance work in keeping video, pose tracking and charts smooth together. It shows off well in a screen recording.

## How it runs free

Everything runs in the browser: MediaPipe Pose and the rPPG model on-device, Web Bluetooth for straps, IndexedDB for storage. It's a static app on Vercel's free tier. No accounts, no paid APIs, and no special hardware needed (the webcam is enough, and straps and CGMs are optional imports). CGM data comes only from the user's own export files or their own Nightscout, never unofficial vendor APIs.

## Already-built check

Checked web, npm and GitHub on 2027-01-01. FitCam and overlay.fit overlay heart rate on workout footage for social media. YouTread syncs treadmills to YouTube videos (paid). Logging apps track sets but don't drive the video or use the camera. GitHub shows only small single-purpose trackers. Nothing widely used combines video control, camera rep counting, pulse and glucose in one place. The npm name `rep-room` is free.
