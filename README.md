# 📺 Streaming Steroid

**Bitrate, bandwidth and subscriber maths for streamers.**

Built for streamers and video creators: twelve calculators with real, standard formulas and live results, favourites, copyable summaries and JSON import/export — plus a local **Streams & schedule** board to track the real thing. One file, entirely in your browser: the number you need now, without another account or subscription.

![Streaming Steroid](assets/hero.svg)

## Proof it calculates, not decorates

Every tool is a named formula over the fields you see — no hidden constants, no invented scores. With the starting values:

- Data per hour streamed: Bitrate (Mbps) = 6 → **2.70 GB/hour**
- Monthly upload data: Hours streamed = 40, Bitrate (Mbps) = 6 → **108.00 GB/month**
- Upload speed needed: Bitrate (Mbps) = 6, Headroom (%) = 40 → **8.40 Mbps**

The test suite re-runs all 12 formulas, checks each result is finite and moves when its inputs move, and verifies the app has no external requests:

```bash
node tests/test.js
```

## Try it in 30 seconds

Open `index.html`, or use the live page: https://m1000coder.github.io/streaming-steroid/

Pick a tool, type your numbers, read the result. Add entries to the Streams & schedule board; everything is remembered on this device only, and Export JSON backs it up.

## The 12 tools

- **Data per hour streamed** (GB/hour)
- **Monthly upload data** (GB/month)
- **Upload speed needed** (Mbps)
- **Recording storage** (GB)
- **Viewer bandwidth total** (Gbps)
- **Subscriber revenue** (€/month)
- **Subscriber lifetime value** (€)
- **Watch hours per stream** (hours)
- **Pixels per frame** (megapixels)
- **Buffer data for latency** (MB)
- **Cost per viewer-hour** (€)
- **Audience growth projection** (viewers)

## Honest limits

- Estimates from the bitrates and rates you enter. Platform revenue shares, discovery and churn vary; treat income figures as scenarios, and check your connection's real upload speed before going live.
- Local-first means no shared multi-user sync and no automatic reminders; export JSON to back up or move your board.
- Nothing is uploaded: no tracking, works offline after first load.
