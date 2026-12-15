# External services and integration points

Part of the VictoriaTracker context. Routing lives in `AGENTS.md`. Paths are relative to the project root.

## External Services & Integration Points

| Service | What it does | How it's configured |
|---|---|---|
| **Firebase Firestore** | Primary database; real-time sync via `onSnapshot` | `FIREBASE_CONFIG` in `Core/config.js`; project `victoria-tracker-1d2ab`. Browser SDK uses public API key directly (no auth). |
| **GitHub Pages** | Static hosting; serves the app at `https://theironpika.github.io/VictoriaTracker/` | Enabled in repo Settings → Pages; publishes `main` branch |
| **GitHub Actions** | Runs the two-phase weekly reset via `scripts/reset.js` twice every Monday | `.github/workflows/weekly-reset.yml`; secrets set in repo Settings → Secrets |
| **OpenWeatherMap** | Current temperature and conditions shown in header | `WEATHER_CONFIG.openWeatherKey` in `Core/config.js` |
| **OpenUV** | UV index shown in header | `WEATHER_CONFIG.openUVKey` in `Core/config.js` |
| **Google Calendar API** | Fetches events for the Planning agenda and conflict dots | `GOOGLE_CALENDAR_CONFIG.clientId` in `Core/config.js`. No connect button is shown in the UI; `google-calendar.js` auto-syncs silently on load if `localStorage.gcalConnected` is set. To disable entirely, set `clientId` to empty string. |
| **Google Identity Services (GIS)** | Browser OAuth token flow for Google Calendar (no redirect, no secret) | Loaded from `accounts.google.com/gsi/client` at runtime by `web/ui/google-calendar.js` |
| **Firebase SDK CDN** | Loaded from `gstatic.com` at runtime | Version 10.7.1 via ES module imports in `Core/firebase.js` |
| **Google Fonts** | Playfair Display, Montserrat, Great Vibes | `<link>` tag in `index.html`; fetched from `fonts.googleapis.com` |
| **Chart.js, SortableJS, canvas-confetti** | Loaded from `cdn.jsdelivr.net` | `<script>` tags in `index.html` |

**GitHub Actions secrets required** (set in repo Settings → Secrets → Actions):
`FIREBASE_API_KEY`, `FIREBASE_PROJECT_ID`, `FIREBASE_APP_ID`

**`scripts/reset.js` uses the Firestore REST API, not firebase-admin.** It authenticates with `FIREBASE_API_KEY` via `node-fetch` — not a service account. There is no `firebase-admin` import or dependency.
