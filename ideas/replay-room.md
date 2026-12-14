---
status: found
found: 2026-12-14
title: replay room
pitch: A browser VAR studio for football fans where you drop in two clips of similar incidents, line them up frame by frame with player skeletons, contact points and offside lines drawn on, walk through the Laws of the Game checklist with an on-device AI, and share a verdict card that shows exactly why one call does or doesn't match the other.
demo: Drop in two tackle clips, watch them snap into sync at the moment of contact with pose skeletons tracking both players, scrub to show studs-up angle and contact point side by side, flip to an offside frame where clicking four pitch markings draws perspective-correct lines, then export a "same incident, different call" card.
sources:
  - https://x.com/oviosu/status/2132218811990282386  # posted 2026-12-13
  - https://x.com/i/trending/2132293939931803722  # trending story on Qwen4-35B-A3B, updated 2026-12-14
---

## Why

After the same kind of foul was waved away in one Premier League game and given the next day, a fan asked for a Claude, Grok or Gemini for VAR. Arguing about refereeing consistency is a weekly ritual, but fans argue from memory and grainy stills. Nobody has a quick way to put two incidents next to each other, in sync, with the evidence drawn on.

## Rough scope

1. **Clip import and frame-accurate scrubbing.** Users bring their own clips or screen recordings, which stay on the device. WebCodecs decodes frames for exact stepping, with a filmstrip and keyboard scrubbing.
2. **Side-by-side sync.** Mark the moment of contact (or the pass for offside) in each clip, and both play locked together at any speed, with an onion-skin overlay mode.
3. **Pose and contact overlays.** MediaPipe Pose tracks the players in a box you draw. It shows the skeleton, the contact point, how fast the foot was moving, an estimate of the studs-up angle from the knee and ankle points, and whether the ball was played first.
4. **Offside mode.** Click four known pitch markings to build a homography. It draws perspective-correct lines through the furthest playable body part on each player, with a confidence band so it is honest about camera angle.
5. **Laws checklist.** A structured checklist follows the IFAB Laws (careless, reckless or excessive force; DOGSO; handball criteria). The on-device model drafts answers from the overlays and key frames, and the user confirms or overrides each one.
6. **Precedent board and sharing.** A local library tags incidents by type, finds the closest past incidents and shows a consistency view. Verdict cards (annotated stills and the checklist, never full broadcast clips) export as images or a static share page whose state sits in the URL.

## Fit

Real-time canvas and WebGL overlays on decoded video, WebCodecs, heavy work in workers and on-device AI, all in a React app. Football is one of Jack's interests, and the demo is very shareable on match weekends.

## How it runs free

Everything runs in the browser. Video decoding uses WebCodecs, pose tracking uses MediaPipe Tasks (free, WASM and WebGPU), and checklist drafting uses Chrome's built-in Prompt API with image input where it is available. An optional "deep look" mode sends key frames to a local vision model through Ollama on Jack's RTX 3070 PC (a small Qwen VL model, or the new Qwen4-35B-A3B if it fits with CPU offload). There is no backend, and share pages are static on free Vercel hosting. The demo should use amateur or own footage rather than broadcast clips.

## Already-built check (2026-12-14)

I searched the web, GitHub and npm. Referee.Observer, Offside Detector, SeeKick and a few itch.io tools draw offside lines on a single frame. Ref House, VARleaks, Arbitrater and Ref Court let fans vote on or track decisions. All are small, and none syncs two incidents side by side with pose tracking or walks through the Laws with an on-device model. The npm name `replay-room` is free.
