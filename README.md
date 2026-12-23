# Data Burner — ডাটা বার্নার

A small single-page web tool to intentionally burn expiring or free internet data.

It downloads 50 MB blobs from Cloudflare's public speed-test endpoint
(`https://speed.cloudflare.com/__down?bytes=50000000`) using 4 parallel streams,
counts the bytes, and discards them — nothing is stored on the device, and there
is no analytics or tracking.

Features:

- Target selector: 100 MB, 500 MB, 1 GB, 5 GB, 10 GB, or Unlimited
- Live speed (Mbps), peak speed, total burned, elapsed time
- Progress bar with ETA for finite targets
- Bilingual Bengali + English UI, phone-friendly

## ⚠️ Safety warning

Only use this on free or expiring data. If your operator charges for data,
your balance can be drained. If your Wi-Fi plan has a monthly FUP limit,
crossing it can reduce your speed for the rest of the month.

## Run locally

Open `index.html` in any browser — no build step, no dependencies.
