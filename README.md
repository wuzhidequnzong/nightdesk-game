# NightDesk v2 — Midnight Security Booth

A 100% original, pure-frontend Warm-Noir anomaly browser game. No account, build step or backend required. Each shift has three balanced visitors; decide whether to LET IN a human or DENY an anomaly before the clock runs out.

## Run

Serve this directory with any static file server, for example:

```bash
python3 -m http.server 8080
```

Open `http://localhost:8080/`. First arrival waits on the START SHIFT briefing; subsequent shifts begin immediately. A URL with `?seed=ABCD1234` draws the same visitors in the same order. New shifts avoid all three visitors from the previous shift.

## Verify

```bash
node test_nightdesk.mjs
```

The dependency-free checks cover the nine SVG compositions, balanced and repeat-free deck, deterministic seeds, onboarding DOM structure, zoom, timers, score copy, event names, branding and JavaScript syntax. Responsive browser checks were also run at 375×844 and 1440×900.

Sound is synthesized with Web Audio after START SHIFT. Anonymous analytics use PVUV; gameplay remains functional if analytics are blocked. Standalone policies: `privacy.html` and `terms.html`.
