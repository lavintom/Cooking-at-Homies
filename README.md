# Chef at Homies (iPhone PWA v14)

## What's New in v14
- **Predictive Cut-Based Checkpoint Cadence (Minimum > 3 min):**
  - Enforces a strict **4-minute floor** (never prompts at 2–3 minutes).
  - Scales baseline check intervals automatically by cut class, weight, thickness, and appliance (e.g., **15–20 min** for Prime Rib / Pork Shoulder / Leg of Lamb / Whole Turkey; **10–12 min** for thick oven steaks/roasts; **4–6 min** for gas grill steaks, burgers, and fish).
  - Once 2+ checkpoints are logged, dynamically computes the next check at **~30% of projected remaining cook time** (clamped 4–25 min) from live thermal velocity, tightening to 4–5 min as internal temp approaches pull.
  - AI Dynamics (`nextCheckMinutes`) also enforces the 4-minute minimum floor.

## Update Steps
1. Upload all 7 files (`index.html`, `manifest.json`, `sw.js`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`, `README.md`) to your GitHub repository root, replacing previous files.
2. Wait ~60 seconds for GitHub Pages to redeploy.
3. Open your GitHub Pages URL in Safari and pull down to refresh once so the `v14` Service Worker activates.
