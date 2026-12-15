_Last updated 2026-12-15 by overnight automation (toolkit v1.2.0). Review before relying on it._

# Architecture — VictoriaTracker

The app has no backend. It is purely static files on GitHub Pages, with Firebase Firestore for storage and GitHub Actions running the Monday reset job. The diagrams below use a consistent color scheme: **blue** = project code, **green** = data stores, **pink** = external/CDN services, **purple** = scheduled automation.

---

## System Overview

High-level view of the major areas and how they connect.

```mermaid
flowchart TD
    USER["Victoria / Drew<br/>browser · installed PWA"]

    subgraph GHP["GitHub Pages — static host"]
        IDX["index.html<br/>entry point · wires all modules<br/>weekly report popup host"]
        SW["sw.js<br/>service worker<br/>offline cache · version v54"]
        CORE["Core/ modules<br/>pure logic · no DOM<br/>habits · reset · stars · water · streaks"]
        UI["web/ui/ modules<br/>DOM rendering<br/>render · habits-ui · manage-ui · water-ui"]
    end

    subgraph FIREBASE["Firebase"]
        FS["Firestore DB<br/>project: victoria-tracker-1d2ab<br/>system/ collection · 13 docs"]
    end

    subgraph GHA_BOX["GitHub Actions — weekly automation"]
        CRON_P["Mon 09:00 UTC<br/>propose reset"]
        CRON_F["Tue 00:00 UTC<br/>force reset"]
        ADAPT["scripts/reset.js<br/>Firestore REST adapter"]
    end

    CDN["CDN Libraries<br/>Firebase SDK · Chart.js<br/>SortableJS · confetti · GIS · Fonts"]
    EXTAPI["External APIs<br/>OpenWeatherMap · OpenUV<br/>Google Calendar"]
    LS["localStorage<br/>UI prefs · vibe · reminder<br/>gcalConnected · waterVessel"]

    USER -->|"opens app"| IDX
    IDX --> SW
    IDX -->|"ES module imports"| CORE
    IDX -->|"ES module imports"| UI
    UI -->|"imports logic"| CORE
    CORE <-->|"real-time onSnapshot"| FS
    IDX -->|"loads at runtime"| CDN
    UI -->|"reads / writes"| LS
    UI -->|"weather · UV · calendar"| EXTAPI
    CRON_P --> ADAPT
    CRON_F --> ADAPT
    ADAPT -->|"Firestore REST"| FS
    ADAPT -->|"calls weeklyReset.js"| CORE

    classDef app fill:#dbeafe,stroke:#2563eb,color:#0c1844;
    classDef store fill:#dcfce7,stroke:#16a34a,color:#052e16;
    classDef ext fill:#fce7f3,stroke:#db2777,color:#500724;
    classDef auto fill:#ede9fe,stroke:#7c3aed,color:#1e1b4b;

    class USER,IDX,SW,CORE,UI,ADAPT app;
    class FS,LS store;
    class CDN,EXTAPI ext;
    class CRON_P,CRON_F auto;
```

**Module reference — major areas**

| Area | Responsibility |
|---|---|
| `index.html` | Entry point. Imports all Core and UI modules, starts Firestore listeners, registers the post-reset report popup. |
| `sw.js` | Service worker. Caches the full app shell for offline use. Must be bumped (`victoria-vNN`) on every deploy that adds or removes a shell file. |
| `Core/` | Pure ES modules — no DOM access. All business logic, Firestore CRUD, and state live here. See focused diagrams below. |
| `web/ui/` | DOM-only modules. Import Core; never the reverse. Render loop driven by `render.js`. |
| `scripts/reset.js` | Node.js adapter for GitHub Actions. Provides a Firestore REST `io` object and calls `Core/weeklyReset.js`. No `firebase-admin`. |
| `Firestore` | Thirteen documents in the `system` collection (see Data Model in CLAUDE.md). Real-time `onSnapshot` keeps all open tabs in sync. |
| `localStorage` | Per-device UI state: collapsed sections, vibe color (`vt_vibeHue`/`vt_vibeSat`), reminder (`vt_reminderEnabled`/`vt_reminderTime`), `gcalConnected`, `waterVessel`, report mute flags. |

---

## Weekly Reset Flow

Two GitHub Actions cron runs every Monday: a "propose" that only flags the week as pending, and a "force" that executes the actual scoring at 7 PM Central. Victoria can also approve in-app between 4 AM and 7 PM.

```mermaid
flowchart TD
    subgraph GHA["GitHub Actions"]
        CRON_P["Mon 09:00 UTC · RESET_MODE=propose<br/>sets pendingReset=true (lands ~10am–2pm+)"]
        CRON_F["Tue 00:00 UTC · RESET_MODE=force<br/>executes reset if not yet approved"]
        ADAPT["scripts/reset.js<br/>Firestore REST io adapter"]
    end

    WRESET["Core/weeklyReset.js<br/>proposeWeeklyReset()<br/>executeWeeklyReset() — atomic batch"]

    subgraph MATH["Payout math (pure, no Firebase)"]
        HAB["Core/habits.js<br/>computeWeeklyPayout()<br/>computeOverflow()"]
        CATPAY["Core/category-payouts.js<br/>computeCategoryResult()"]
        LOCKS["Core/locks.js<br/>advanceLockOnReset()"]
    end

    subgraph BROWSER["Browser"]
        RSTATE["Core/resetState.js<br/>effectiveDate() · resetPromptDueAt()<br/>PROMPT_HOUR=4 · snoozeWeeklyReset()"]
        APPROVE["In-app approval modal<br/>opens Mon 4am local<br/>(no cron wait)"]
    end

    FS["Firebase Firestore<br/>habits · history · stars<br/>reset_state · category_config"]

    CRON_P --> ADAPT
    CRON_F --> ADAPT
    ADAPT -->|"calls"| WRESET
    WRESET -->|"payout math"| HAB
    WRESET -->|"category bonuses"| CATPAY
    WRESET -->|"re-arm habit gates"| LOCKS
    WRESET <-->|"reads + writes<br/>atomic batch"| FS
    RSTATE <-->|"watches reset_state"| FS
    RSTATE --> APPROVE
    APPROVE -->|"Victoria approves"| WRESET

    classDef app fill:#dbeafe,stroke:#2563eb,color:#0c1844;
    classDef store fill:#dcfce7,stroke:#16a34a,color:#052e16;
    classDef ext fill:#fce7f3,stroke:#db2777,color:#500724;
    classDef auto fill:#ede9fe,stroke:#7c3aed,color:#1e1b4b;

    class ADAPT,WRESET,HAB,CATPAY,LOCKS,RSTATE,APPROVE app;
    class FS store;
    class CRON_P,CRON_F auto;
```

**Module reference — reset**

| Module | Responsibility |
|---|---|
| `Core/weeklyReset.js` | The single implementation of reset logic. `proposeWeeklyReset()` only flips `pendingReset`; `executeWeeklyReset()` scores the week. Shared between GitHub Action (Node) and the browser via an injected `io` adapter. Stages all writes for an atomic batch via `io.writeAll`. |
| `Core/habits.js` | `computeWeeklyPayout()` — the one place where per-habit dollars, stars, streaks, overflow, bounties, and cycle adjustments are calculated. All callers import this function. |
| `Core/category-payouts.js` | Pure category-wide payout math. No Firebase import — required so the GitHub Action can call it from Node. `computeCategoryResult()` awards category bonuses when all counting habits hit the same tier (one straggler one rung below is forgiven). `readReward()` enforces the tier contract: Debt = dollars only; Low = dollars + stars (since 2026-12-11, floored at 0); tokens (Rest Week / Day Pass / Fresh Start) = Goal/Bonus only. |
| `Core/locks.js` | Pure task-lock functions. `advanceLockOnReset()` increments `lockWeeks` and re-flips `locked=true` when the cadence counter reaches `lockEveryWeeks`. |
| `Core/resetState.js` | UI-side reset state. `effectiveDate()` pins the whole app UI to last week while `isResetOverdue()` is true. `resetPromptDueAt()` computes when the approval modal should open — Monday `PROMPT_HOUR (4)` local, without waiting for the late propose cron. `snoozeWeeklyReset()` hides the modal for 15 min (max 2 snoozes). |

---

## Habit Interaction Flow

What happens from the moment Victoria taps a bubble to when the screen updates.

```mermaid
flowchart TD
    USER["Victoria<br/>taps bubble on habit card"]

    HABUI["web/ui/habits-ui.js<br/>toggleBubble()<br/>write guards for locks + overflow"]

    LOCKS["Core/locks.js<br/>isLocked() — task lock check<br/>overflowMilestoneLocked() — rung check"]

    OVERFLOW["Core/habits.js<br/>computeOverflow()<br/>value · milestone · locked state"]

    HABDATA["Core/habits-data.js<br/>writes habit.history[]<br/>confirmOverflowMilestone()"]

    STARS["Core/stars.js<br/>lucky draw check<br/>tier-scaled odds (2–10%)"]

    LUCKY["web/ui/lucky-draw.js<br/>clover popup + confetti"]

    FS["Firebase Firestore<br/>habits_list · star_data"]

    STATE["Core/state.js<br/>in-memory state snapshot"]

    RENDER["web/ui/render.js<br/>re-renders habit card<br/>🔒 locked · gold overflow bubbles"]

    USER -->|"tap"| HABUI
    HABUI -->|"gate check"| LOCKS
    HABUI -->|"overflow state"| OVERFLOW
    HABUI -->|"write completion"| HABDATA
    HABUI -->|"roll lucky draw"| STARS
    STARS -->|"star won"| LUCKY
    HABDATA -->|"writes"| FS
    FS -->|"onSnapshot"| STATE
    STATE -->|"triggers re-render"| RENDER

    classDef app fill:#dbeafe,stroke:#2563eb,color:#0c1844;
    classDef store fill:#dcfce7,stroke:#16a34a,color:#052e16;
    classDef ext fill:#fce7f3,stroke:#db2777,color:#500724;

    class USER,HABUI,LOCKS,OVERFLOW,HABDATA,STARS,LUCKY,RENDER,STATE app;
    class FS store;
```

**Module reference — habit interaction**

| Module | Responsibility |
|---|---|
| `web/ui/habits-ui.js` | Bubble toggle, token flows (Rest Week / Day Pass / Fresh Start), task lock confirm sheet, milestone lock confirm sheet. Write guards refuse locked habits and locked overflow rungs. Lucky draw uses `LUCKY_DRAW_ODDS` from `config.js`. |
| `web/ui/render.js` | Main render loop. Locked habits render all bubbles as 🔒 (class `bubble-locked`). Overflow extras render gold (class `bubble-overflow`; milestones: `bubble-overflow-ms`; locked next extra: `bubble-overflow-locked`). Renders tappable ⭐ star badge per card; streak glow uses `liveStreak` (history-derived streak +1 if currently at goal/bonus). |
| `Core/habits.js` | `weekTotal(history)` / `toCumulative(history)` — converts per-day history array for display. `computeOverflow()` computes gold-bubble state. `habitMax()` is the weekly bubble ceiling. `streakCapOf()` reads streak cap safely (blank → uncapped, `0` → real $0 cap). |
| `Core/habits-data.js` | Firestore CRUD + `onSnapshot` listener. `addHabit()` trims name and category. `confirmOverflowMilestone(id, n)` stamps the milestone's `weekKey`. `updateHabitField()` was deleted — type-safe field writes live in `manage-ui.js` and `habits-ui.js` (both carry ⚠️ TWIN comments). |
| `Core/locks.js` | `isLocked(h)` — task lock gate. `overflowMilestoneLocked(h, n)` — milestone gate (gated and not yet confirmed this week). |
| `Core/streaks.js` | `computeStreaksFromHistory()` accepts `opts.badStreakResetTs` (Fresh Start stamp). Weeks before the stamp and the week the token was spent in are both exempt from bad-streak counting. The stamp is permanent — `weeklyReset.js` never clears it. |
| `Core/state.js` | In-memory snapshot of all Firestore data. Single source of truth for the render loop. |

---

## Water Tracker Flow

The water card sits above all habit sections on the Today tab. Taps use field-level increments to survive concurrent writes across devices. The linked habit is auto-filled when the daily goal is hit.

```mermaid
flowchart TD
    USER["Victoria<br/>taps water card (+10 oz)"]

    WATERUI["web/ui/water-ui.js<br/>animated SVG vessel fill<br/>addWater() / undoWater()"]

    VESSEL["vessel-geometry.js<br/>SVG paths for 5 vessel shapes<br/>glass · bottle · tumbler · wine · pool"]

    WATERCORE["Core/water.js<br/>field-level increments<br/>syncWaterHabit() — reconciles whole week"]

    RSTATE["Core/resetState.js<br/>effectiveDate() — targets correct<br/>week during Monday reset window"]

    FS_W["Firestore<br/>system/water_data<br/>{ goal, history: {YYYY-MM-DD: oz} }"]

    HABDATA["Core/habits-data.js<br/>linked 'Drink Water' habit<br/>auto-fills bubble on goal hit"]

    LS["localStorage<br/>waterVessel (vessel shape)"]

    USER -->|"tap"| WATERUI
    WATERUI -->|"SVG path data"| VESSEL
    WATERUI -->|"reads/writes vessel pref"| LS
    WATERUI -->|"addWater / undoWater"| WATERCORE
    WATERCORE -->|"effectiveDate()"| RSTATE
    WATERCORE -->|"field increment write"| FS_W
    WATERCORE -->|"goal crossed → update linked habit"| HABDATA

    classDef app fill:#dbeafe,stroke:#2563eb,color:#0c1844;
    classDef store fill:#dcfce7,stroke:#16a34a,color:#052e16;

    class USER,WATERUI,VESSEL,WATERCORE,RSTATE,HABDATA app;
    class FS_W,LS store;
```

**Module reference — water tracker**

| Module | Responsibility |
|---|---|
| `Core/water.js` | `addWater()` / `undoWater()` use Firestore field-level increments (not whole-doc rewrites) to prevent tap-loss under concurrent device writes. `syncWaterHabit()` reconciles every elapsed day of the effective week: past days heal upward-only; today is bidirectional. Day indices and ounce reads key off `effectiveDate()`. |
| `web/ui/water-ui.js` | Renders the SVG vessel fill animation. Vessel shape persisted in `localStorage.waterVessel`. Default: `glass`. |
| `vessel-geometry.js` | Pure data module. SVG path data for five vessel shapes. No DOM access. Kept in sync with the native app's `vesselGeometry.ts`. |
| `WATER_CONFIG` (config.js) | `dailyGoalOz` (default 120), `incrementOz` (default 10), `linkedHabitId` — the Firestore ID of the "Drink Water" habit that gets auto-filled. |

---

## Google Calendar Sync

Calendar events are fetched via GIS (browser OAuth) and cached in Firestore so the Planning view shows them cross-device without a re-auth.

```mermaid
flowchart TD
    LS["localStorage<br/>gcalConnected flag"]

    GCALUI["web/ui/google-calendar.js<br/>silent auto-sync on page load<br/>no connect button shown in UI"]

    GIS["Google Identity Services<br/>accounts.google.com/gsi/client<br/>browser OAuth · no redirect"]

    GCAL_API["Google Calendar API<br/>read-only · 4-week window"]

    FS_CAL["Firestore<br/>system/calendar_events<br/>cross-device cache"]

    PLANUI["web/ui/planning-ui.js<br/>agenda below habit grid<br/>density bars per day column"]

    GCALUI -->|"reads flag; skips if absent"| LS
    GCALUI -->|"GIS token request"| GIS
    GIS -->|"OAuth access token"| GCAL_API
    GCAL_API -->|"events JSON"| GCALUI
    GCALUI -->|"writes cached events"| FS_CAL
    GCALUI -->|"sets flag on first connect"| LS
    FS_CAL -->|"live onSnapshot"| PLANUI

    classDef app fill:#dbeafe,stroke:#2563eb,color:#0c1844;
    classDef store fill:#dcfce7,stroke:#16a34a,color:#052e16;
    classDef ext fill:#fce7f3,stroke:#db2777,color:#500724;

    class GCALUI,PLANUI app;
    class LS,FS_CAL store;
    class GIS,GCAL_API ext;
```

**Module reference — calendar sync**

| Module | Responsibility |
|---|---|
| `web/ui/google-calendar.js` | GIS token flow → fetches a 4-week window from the Google Calendar API → writes events to `system/calendar_events` in Firestore. Auto-syncs silently on page load if `localStorage.gcalConnected === '1'`. There is no visible connect button in the UI; to force a first-time sync call `window.connectGoogleCalendar()` from the browser console. |
| `Core/calendar.js` | Firestore CRUD + `onSnapshot` listener for `system/calendar_events`. The data layer behind `google-calendar.js`. |
| `web/ui/planning-ui.js` | Reads `state.calendarEvents` and renders the weekly agenda below the habit planning grid. Days with events show density bars under their column headers. |
| `GOOGLE_CALENDAR_CONFIG` (config.js) | `clientId` — the GIS OAuth client ID. Set to empty string to disable calendar sync entirely. The authorized JavaScript origin must include `https://theironpika.github.io` in Google Cloud Console. |
