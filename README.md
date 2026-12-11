# Chef at Homies (iPhone PWA v4)

## What's New in v4
- **Renamed to Chef at Homies** across manifest, iOS Home Screen title, and header.
- **iOS Home Screen Notifications:** Tap **Alerts** in the header (when launched from your iPhone Home Screen) to enable native iOS notifications for:
  - Step timer completion + automatic preview of the next step.
  - Approaching pull temperature (within 5°F) and PULL NOW alerts in Stage 04.
- **Preserves Existing Data:** Uses the same `localStorage` keys so your Gemini API key, custom cuts, and saved recipes stay intact.

## Important iOS Notification Constraint
iOS requires the app to be **added to your Home Screen** before notification permissions are available. Because GitHub Pages is static (no backend push server), iOS suspends JavaScript timers if the phone locks or the app is backgrounded—use **Screen Awake: ON** in Stage 04 during active cooks, and rely on the CHEF iQ app for locked-screen temperature push alerts.
