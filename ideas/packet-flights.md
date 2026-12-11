---
status: found
found: 2026-12-11
title: packet flights
pitch: A flight radar for your own internet traffic, where every connection your laptop opens takes off live on a globe and flies its real route through routers, exchange points and submarine cables, so you can click any one and see exactly how your request crossed the world.
demo: Open a few sites and watch dozens of connections take off from London on a dark globe, then click a YouTube flight and follow it hop by hop down a cable into a data centre, with each stage's latency on the timeline, and finish by sharing the trace as a link.
sources:
  - https://x.com/cneuralnetwork/status/2129541361690988886  # posted 2026-12-06
---

## Why

Someone wrote that they want a flight radar for internet traffic, so they can visually follow a request from their laptop through submarine cables, exchange points and data centres. The post got a few hundred likes. Existing tools show either where servers are or a single pasted traceroute, but not your live traffic along its physical path.

## Rough scope

1. **Local agent (Node, TypeScript).** A small `npx` agent watches the machine's outgoing connections (netstat or lsof on macOS, Get-NetTCPConnection on Windows), groups them by process and hostname, and runs a paced, rate-limited traceroute or mtr to each new destination. It streams events to the UI over a WebSocket on localhost.
2. **Enrichment.** It geolocates hops with the free DB-IP Lite or IPinfo Lite database files, which don't need a key or account. It gets ASNs and exchange points from PeeringDB's free public API and cable geometry from TeleGeography's public submarine cable GeoJSON. Speed-of-light checks pick the likely cable between landing points, with confidence shown honestly.
3. **Radar UI (React plus three.js or deck.gl globe).** It shows live "flights" with trails, a sidebar of apps and flights like Flightradar's list, and filters by app, country or cable. A click opens a hop-by-hop timeline with the latency at each stage.
4. **Replay and share.** It records a session and replays it sped up. A single trace can be exported to a static share page on Vercel, with the local IP and first private hops stripped.
5. **Polish.** It gets "busiest cable today" and "furthest flight" stats, a cinematic follow-cam mode for recordings, and a README GIF.

## Fit

It's real-time UI plus browser rendering performance (thousands of animated arcs at 60fps), built in TypeScript end to end with React and Node. It's very screen-recordable and the kind of thing people share.

## How it runs free

Everything runs on Jack's own machine. Traceroute is built into the OS. The IP geolocation databases (DB-IP Lite or IPinfo Lite) are free downloads without a key. PeeringDB's API and TeleGeography's cable GeoJSON are free and public. Share pages are static files on free Vercel hosting. There's no paid API and no AI is needed.

## Already-built check (2026-12-11)

I searched the web, GitHub and npm. Little Snitch's network monitor map is popular, but it's Mac-only and paid. It only draws straight arcs from your Mac to server locations, with no hop path, cables or exchange points. jematrace (small, open source) and VisTracer draw a traceroute that you paste onto a cable globe, but they don't watch your live traffic. Calypso is a research tool for mapping traceroutes to cables between cities. Small hobby repos (packet-voyage, traceroute-globe) visualise one trace. None is a live, per-connection radar. The npm names `packet-flights` and `packetradar` are free.
