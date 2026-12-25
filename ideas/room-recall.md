---
status: found
found: 2026-12-25
title: room recall
pitch: A local-first 3D spatial memory and flat-viewing studio powered by Meta's new Memor 6B that turns a 20-second phone walkthrough video into a navigable 3D room you can measure, query in plain English, and diff across move-in and move-out.
demo: Drop a casual phone walkthrough of a flat into room recall, watch the 3D scene materialize in the browser, snap a 3D tape measure across the alcove to check if a 160cm desk fits, ask where the plug sockets are to light up 3D pins linked to the exact video frames, and toggle a before/after diff against a second walkthrough.
sources:
  - https://facebookresearch.github.io/memor/  # posted 2026-12-23
  - https://github.com/facebookresearch/memor  # posted 2026-12-23
  - https://huggingface.co/papers/2612.38632  # posted 2026-12-24
---

Meta and CMU just released Memor, a 6B feed-forward spatial intelligence model that encodes plain RGB image sequences into a shared scene memory for 3D reconstruction, 4D tracking and 3D grounding—matching Structure-from-Motion across hundreds of views without bundle adjustment. Almost everyone films shaky walkthrough videos when viewing rental flats, organizing a garage or documenting move-in condition, then never finds the frame they need when measuring furniture or checking what changed.

## Rough scope

1. **Walkthrough ingest and local 3D reconstruction.** Drop in an MP4/MOV phone walkthrough; a local Python/Node worker on the RTX 3070 samples keyframes, runs Memor to produce camera poses and 3D geometry, and streams the scene into a Three.js/WebGPU browser viewport.
2. **Interactive 3D tape measure and furniture ghost.** Click any two reconstructed surfaces to measure clearances, calibrate scale once against a known door or A4 sheet, and drop simple parametric furniture boxes (desk, sofa, shelving) into the room to test fit.
3. **Natural-language 3D grounding and frame jump.** Ask plain-English questions ("where is the fuse box?", "show every wall socket") to drop 3D pins in the scene and jump straight to the sharpest original video frame showing that spot.
4. **Two-visit 4D condition diff.** Load a second walkthrough of the same room (move-in vs. move-out, or before/after a tidy-up) aligned into the shared scene memory so missing items, new marks or moved furniture light up in a side-by-side comparison.
5. **Shareable static room pack.** Export a lightweight self-contained HTML/GLB room snapshot with pinned measurements and frame thumbnails to share with a partner, landlord or flatmate.

## Fit

Combines Jack's React/TypeScript real-time 3D/WebGPU UI skills with a practical consumer problem everyone recognizes instantly—flat viewings and home organization—powered by a headline Meta research release.

## How it runs free

Browser frontend hosted free on Vercel (or local Vite); Memor 6B runs locally on Jack's RTX 3070 PC (quantized/FP8) using the open weights from `facebookresearch/memor` (FAIR Noncommercial Research License, free for personal/non-commercial use). Zero cloud storage, LiDAR hardware or paid APIs required.

## Already-built check

Searched the web, GitHub and npm. Polycam and Matterport are commercial LiDAR/cloud-subscription scanning platforms without free local-first RGB spatial Q&A or two-visit condition diffing; `facebookresearch/memor` provides research inference code and static demo pages only. npm name `room-recall` is free.
