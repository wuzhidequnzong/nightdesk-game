# NightDesk — 5-Second Midnight Security Anomaly Game

**Live Playable Prototype:** [https://wuzhidequnzong.github.io/nightdesk-game/](https://wuzhidequnzong.github.io/nightdesk-game/)

NightDesk is an original 100% pure-frontend 2D suspense anomaly-spotting browser game. Zero login, zero forms, zero ads, instant first-second play.

## Features
- **Instant Zero-Scroll Midnight Booth Gameplay**: Spot subtle anomalies through the reinforced security glass before the timer expires (`LET IN` vs `DENY`).
- **9 Hand-Crafted Warm-Noir SVG Scenarios**: 6 anomalies (Rainy Reflection, Badge Smile, Clock Ticket `02:74 AM`, Six-Finger Hand, Wrong Shadow, Twin Pupils) + 3 genuine late-night visitors (Night-Shift Nurse, Midnight Pizza Courier, Late Tenant).
- **Immediate Evidence Highlight**: Crimson anomaly callout ring or emerald verification check directly over the clue after every decision.
- **Pure Web Audio API Synth SFX**: Heartbeat countdown pulse, brass booth chime, clearance ding, lockdown alarm, and breach feedback (muteable).
- **Same-Seed Challenge PK (`?seed=...&ref=...&gen=1&score=...`)**: Deterministic Mulberry32 shifts so friends play the exact same 3 visitors and unlock fair cosmetic rewards upon completing all 3 cases.

## Run Locally & Test
```bash
node test_nightdesk.mjs
python3 -m http.server 8080
```
