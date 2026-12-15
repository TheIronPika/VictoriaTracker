# Stack and runtime

Part of the VictoriaTracker context. Routing lives in `AGENTS.md`. Paths are relative to the project root.

## Stack & Runtime

| Layer | Technology |
|---|---|
| Frontend | Pure ES modules (no framework), HTML5, CSS3 |
| Database | Firebase Firestore (Realtime SDK v10.7.1) |
| Hosting | GitHub Pages (static, no build step) |
| Automation | GitHub Actions + Node.js 22 |
| Charts | Chart.js 4.4.1 (CDN) |
| Drag-reorder | SortableJS 1.15.2 (CDN) |
| Animations | canvas-confetti 1.9.3 (CDN) |
| Fonts | Google Fonts — Playfair Display, Montserrat, Great Vibes |
| Calendar OAuth | Google Identity Services (GIS, loaded at runtime) |

**No build step.** Modules are loaded directly by the browser via `<script type="module">`. Deployment is `git push` to `main`.

### Run locally
```bash
# Any static server works; GitHub Pages serves from /VictoriaTracker/
python3 -m http.server 8000
# open http://localhost:8000/VictoriaTracker/
```

### Deploy
```powershell
git checkout main
git push   # GitHub Pages auto-publishes in ~30 seconds
```

### Run weekly reset manually
```bash
cd scripts
npm install
# Set env vars first (see GitHub Actions secrets below)
RESET_MODE=propose node reset.js   # just flags the week as pending
RESET_MODE=force   node reset.js   # actually executes the reset
```

Add `FORCE_RESET=1` to skip the idempotency guard if re-running after fixing data by hand.
