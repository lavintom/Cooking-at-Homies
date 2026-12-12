# Chef at Homies (iPhone PWA v12)

## What's New in v12
- **Automated Temp Checkpoint Prompting (Internal + Ambient):**
  - Schedules adaptive checkpoint countdowns as soon as a Tab 3 cook timer starts or your first checkpoint is logged (3 min on Gas Grill, 5–12 min on Oven/Breville by thickness, tightening to 2–3 min within 15°F of pull).
  - Fires an audible chime, iOS Home Screen notification, Live tab indicator, and highlighted Stage 04 prompt banner when a reading is due.
  - AI Dynamics (`Get Directives`) also returns `nextCheckMinutes` to dynamically schedule the next temperature check based on live thermal velocity.
- **Auto-AI Projection on Log:** Toggleable `Auto-AI: ON` mode in Stage 04 automatically runs AI Dynamics after every logged checkpoint (once 2+ readings exist) to project remaining time, sync Tab 3's method timer, and surface heat/flip/photo adjustments immediately.

## Update Steps
1. Upload all 7 files (`index.html`, `manifest.json`, `sw.js`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`, `README.md`) to your GitHub repository root, replacing previous files.
2. Wait ~60 seconds for GitHub Pages to redeploy.
3. Open your GitHub Pages URL in Safari and pull down to refresh once so the `v12` Service Worker activates.
