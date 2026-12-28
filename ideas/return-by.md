---
status: found
found: 2026-12-28
title: return by
pitch: Snap a receipt or screenshot an order email and a local-first app reads it on-device, works out the last day you can return each item from the shop's real policy, and keeps one countdown board with calendar reminders and the money at stake.
demo: Photograph three crumpled Christmas receipts and drop in one order-email screenshot; four cards appear with the item, shop and days left, the board totals the money at stake and sorts by urgency, one tap adds every deadline to the calendar, and a shop with an extended holiday window shows its later date.
sources:
  - https://x.com/jeffbruchado/status/2137281954630283635  # posted 2026-12-27
  - https://x.com/surjithkumark/status/2135720550144299029  # posted 2026-12-23
---

Right after Christmas, two people independently asked for the same thing: one wants a receipt photo in and the last day to return it on the calendar, and another said a tracker that reminds them before return deadlines is the app they would happily pay a monthly fee for. Return windows differ by shop and stretch over the holidays, so people either keep a spreadsheet or lose the money.

## Rough scope

1. **Capture.** An installable PWA that takes a camera photo, an uploaded image, a pasted email or a share-target hand-off from a mail app.
2. **On-device extraction.** Read shop, items, prices, order number and purchase date with Chrome's built-in multimodal Prompt API, falling back to Tesseract.js plus a small WebGPU model, with a quick confirm-and-fix screen.
3. **Return-policy registry.** An open, versioned JSON file of shop return policies (standard window, holiday extensions, receipt rules) that the app uses to compute each deadline, and that people can improve with pull requests.
4. **Countdown board.** Cards sorted by days left, total money at stake, filters for returned, kept and expired, and warranty end dates alongside return dates.
5. **Reminders.** Calendar export (.ics download and per-item add) and local notifications a few days before each deadline.
6. **Polish and demo.** Year-end "money saved by returning on time" summary, offline support and a recorded demo.

## Fit

A consumer-facing React PWA that leans on browser AI and browser performance (on-device vision, offline storage, notifications), and it is timely and shareable in the post-Christmas returns rush.

## How it runs free

Static app on Vercel's free tier. Receipt reading runs in the browser with Chrome built-in AI or Tesseract.js and a WebGPU model; receipts stay in IndexedDB on the device and never reach a server. The policy registry is a static JSON file in the repo. Reminders use the browser's own notifications and calendar files. No paid APIs and no accounts.

## Already-built check

Searched the web, app stores, GitHub and npm. Small return trackers exist: Return To, Return Window, ReturnPocket, RefundTrail and ReturnHero. None is widely adopted, and they lean on manual entry or a single platform without an open policy registry. Gmail's purchase tracking and Google Wallet's order tracking follow deliveries and receipts, not return deadlines. npm name `return-by` is free.
