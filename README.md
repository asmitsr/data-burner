# Data Burner — ডাটা বার্নার

Burn expiring, free, or unlimited internet data intentionally. The tool downloads
bytes from Cloudflare's public speed-test endpoint and discards them immediately —
nothing is stored on your device, and there is no tracking.

## Features

- **Amount mode** — 100 MB / 500 MB / 1 GB / 5 GB / 10 GB / Unlimited, plus a
  custom amount (MB or GB)
- **Timer mode** — burn for 1 / 5 / 10 / 30 minutes, 1 hour, Unlimited, or a
  custom duration
- **Turbo streams** — 2 / 4 / 8 / 16 parallel connections with live activity dots
- **Live speed graph** — canvas chart with gradient fill and peak marker
- **Animated progress ring** around the burned total
- **Pause / Resume** in addition to Start / Stop
- **Stats** — current, peak, and average speed, elapsed time, ETA;
  Mbps ⇄ MB/s toggle
- **Connection info** — type and estimated downlink (where the browser exposes it)
- **History** — session list and all-time total, kept in your browser's
  localStorage only
- **Screen Wake Lock** while burning, vibration + completion message at target
- **Copy summary** — one-tap Bengali summary of the finished session
- Bilingual Bengali + English UI (Hind Siliguri + Inter), mobile-first

## How it works

Parallel `fetch` streams pull 50 MB blobs from
`https://speed.cloudflare.com/__down?bytes=50000000`. Chunks are counted and
thrown away. External calls go only to Google Fonts and that endpoint.

## ⚠️ Safety

Only use this on free, expiring, or unlimited data. On other connections your
operator may charge for the data and drain your balance, and a Wi-Fi plan with a
monthly FUP limit may slow down once the limit is crossed.

## Run

Open `index.html` in any modern browser, or serve the folder with any static host.
No build step, no dependencies.
