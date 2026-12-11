_Last updated 2026-11-23 by overnight automation (toolkit v1.0.0). Review before relying on it._

# VictoriaTracker — Owner's Guide

## What Is This?

VictoriaTracker is a personalized habit and household management app built for Victoria (managed by Drew). It's a Progressive Web App — meaning it installs on a phone like a native app — but it lives at a simple GitHub Pages URL and all its data is stored in the cloud.

The core idea: Victoria logs her habits each day by tapping bubbles. At the end of every week, the app automatically calculates a dollar payout based on how consistently she hit each habit and resets everything for the new week. The next time Victoria opens the app after a reset, an interactive report popup appears summarizing the just-completed week. Habits that are done consistently earn stars that can be spent in the Star Shop on custom rewards.

It's not a generic habit tracker. It has several interconnected systems:

- **Daily habit logging** with four performance tiers (Debt / Low / Goal / Bonus)
- **Weekly financial payouts** — real money, calculated automatically every Monday
- **Interactive weekly report popup** — auto-shows after each reset; browse past weeks; also accessible from History → ⚙ Settings → View Report
- **Water tracker** — daily ounce logging with an animated fill vessel (glass, bottle, tumbler, wine, pool); auto-fills the "Drink Water" habit when the daily goal is hit
- **Star Shop** — earn stars for strong weeks, spend them on treats or special tokens
- **Lucky draw** — each bubble tap has a tier-scaled chance of winning a bonus star (Debt 2%, Low 5%, Goal 7%, Bonus 10%), max once per habit per day, with a clover popup and confetti fanfare
- **Three token types** — Rest Week 🌿 (skip a habit's penalties for the week), Fresh Start ☀️ (clear a bad-streak counter), Day Pass 🎫 (synthetically count one extra completion)
- **Overflow** — a habit can bank completions past its weekly ceiling, each one worth more than the last; configured per habit with adjustable base, step, and cap; gold bubbles visually distinguish extras from normal completions
- **Milestone locks** — specific overflow extras (e.g. the 3rd, 5th, 10th) can each be gated behind a secondary task; the gate expires automatically at each Monday reset so it re-arms each week
- **Task locks** — a habit can be gated behind a required secondary task; all bubbles show 🔒 until Victoria confirms she's done it; re-locks automatically on a configurable cadence (default every other week)
- **Streak bonuses and penalties** — good streaks earn a flat bonus per week; bad streaks deduct a flat penalty per week; Rest Week and period-protected weeks are neutral and don't break either streak
- **Bounties** — one-time bonus payouts/stars set on a habit; they fire when she hits Goal or Bonus that week and then clear automatically
- **Category-wide payouts** — when every active habit in a category hits the same tier, the whole category pays an extra bonus
- **Achievements** — permanent badges unlocked for milestones like streak lengths, earnings totals, water goals, and shop usage; viewable in Manage → Achievements
- **Per-habit star badge** — tappable ⭐ badge on each habit card showing the star breakdown for that habit
- **Period protection** — sensitive habits automatically skip penalties during Victoria's period; the 🩸 pill in the header is always visible; when no period is active, tap to show/hide the predicted next start date; hold (500 ms) to start or end a period
- **Room checks** — household room tidiness tracked with streak bonuses
- **Seasonal events** — special date-range tasks like Spring Cleaning
- **Cyclic habits** — habits that only appear on schedule (monthly deep cleans, annual tasks, etc.)
- **Plan view** — a weekly grid for pre-planning which days to tackle each habit, with a calendar agenda alongside; accessed via Weekly → Plan
- **History Settings** — History → ⚙ tab: View Report shortcut, Customize Vibe (accent color sliders), Daily Reminder (browser notification)

---

## How the Pieces Fit Together

```
User taps bubble  (or taps the water tracker card)
       │
       ▼
index.html (entry point)
   loads all JS modules
       │
       ▼
Core/ modules (pure logic, no UI)
   • config.js        — all keys, constants, Firestore paths, LUCKY_DRAW_ODDS per-tier %,
                         WATER_CONFIG (dailyGoalOz / incrementOz / linkedHabitId)
   • state.js         — in-memory app state (habits, stars, history, plans, calendar events,
                         waterData, achievements, resetState, categoryConfig, etc.)
   • habits-data.js   — reads/writes Firestore, triggers re-render on change;
                         addHabit() trims name and cat so a stray trailing space can't fork
                         a category. updateHabitField() was deleted (had zero callers) —
                         type-safe field writes now live in manage-ui.js and habits-ui.js,
                         each carrying ⚠️ TWIN comments naming the other.
                         habit.history[] stores PER-DAY counts;
                         weekTotal()/toCumulative() in habits.js convert for display
   • locks.js         — pure task-lock functions (no Firebase, no DOM). isLocked(),
                         lockTaskLabel(), confirmLockFields(), advanceLockOnReset().
                         All lock state lives on the habit doc.
   • weeklyReset.js   — the reset logic: propose + execute phases (shared
                         between GitHub Action and in-app approval flow);
                         calls advanceLockOnReset() from locks.js each week
   • resetState.js    — reads/watches system/reset_state; effectiveDate() pins the
                         UI to last week while a reset is pending; snooze logic (2×15min)
   • stars.js         — star balance, all three token types, shop items
   • water.js         — daily ounce logging; field-level increments prevent tap loss on
                         concurrent devices; syncWaterHabit() reconciles every elapsed day
                         of the effective week (past days heal upward-only; today is
                         authoritative in both directions); day index and ounce reads key
                         off effectiveDate() so the reset window always targets last week
   • streaks.js       — streak computation from weekly_history (memo-cached by array ref);
                         Rest Week (excused) and period-protected weeks are neutral — they
                         skip straight past without breaking or extending either streak
   • achievements.js  — permanent badge store; unlockAchievement() is idempotent
   • planning.js      — weekly plan-ahead data (intent only, never touches history)
   • calendar.js      — calendar events synced from Google Calendar → Firestore
   • section-order.js — today-view section order, synced live
   • category-payouts.js  — category-wide payout math (pure, no Firebase import)
   • category-config.js   — Firestore load/watch/save for category_config doc
       │
       ▼
web/ui/ modules (DOM rendering)
   • render.js        — rebuilds the screen after every data change; tab nav;
                        switchWeeklySub() toggles Overview vs. Plan within Weekly tab;
                        locked habits render all bubbles as 🔒 and hide the 🎫 button;
                        renders tappable ⭐ star badge per habit card
   • habits-ui.js     — bubble toggle, lucky draw (tier-scaled odds), token flows;
                        task lock confirmation sheet (tapping a 🔒 bubble asks for confirm);
                        write guards: toggleBubble and useMarkOffBubble refuse locked habits
   • water-ui.js      — water tracker card (above sections on Today tab): animated
                        SVG vessel fill, tap to add/undo 10oz, streak display
   • vessel-geometry.js — SVG path data for the five vessel shapes (pure data, no DOM)
   • achievements-ui.js — achievement unlock checks + Manage → Achievements badge grid
   • achievement-catalog.js — static catalog of badge definitions (IDs match native app);
                        streak_7/30/100 fire at 1/4/14 WEEKS (numeric suffix ≈ day count)
   • history-ui.js    — History tab charts (5 sub-tabs: Balance, Heatmap, Top Earners,
                        By Category, ⚙ Settings); Past Weeks collapses to the 2 most recent
                        by default, with a "+N more" expand control; Settings sub-tab has
                        View Report, Customize Vibe, and Daily Reminder
   • planning-ui.js   — Plan sub-tab: habit grid + calendar agenda
   • shop-ui.js       — Star Shop: redeem items, grant tokens; guards against failed
                        balance deductions before granting any token
   • period-ui.js     — period pill (tap = show/hide predicted next start date via
                        predictNextPeriod(); hold = open start/end modal); modal supports
                        backdating for both start and end
   • manage-ui.js     — settings split-panel + weekly report popup + forecast;
                        sections: Habits · Add Habit · Events · Stars · Period ·
                        Layout · Streak $ · Achievements · Category;
                        Habits panel includes lock configuration (lockEnabled, lockTask,
                        lockEveryWeeks) with type-safe field branches
   • animations.js    — time-of-day accent color; Customize Vibe override;
                        perfect-week + streak milestone achievement unlocks + confetti
   • lucky-draw.js    — clover popup + confetti animation for lucky draw wins
   • google-calendar.js — Google Calendar OAuth sync (silent auto-refresh only;
                          no connect button currently shown in the UI)
       │
       ▼
Firebase Firestore (cloud database)
   • 13 documents in the "system" collection
   • real-time sync: any change on one device appears on all others instantly
       │
Every Monday, GitHub Actions runs scripts/reset.js TWICE:
       │
       ├─ ~4:00 AM–2:00 PM Central (09:00 UTC Mon, actual fire varies) — PROPOSE mode
       │      Flips reset_state.pendingReset = true.
       │      Makes NO other changes — Victoria has until 7pm to fix last week's
       │      data before anything is scored or wiped.
       │      NOTE: the in-app approval prompt opens at Monday 4am local time
       │      WITHOUT waiting for this cron. The app uses resetPromptDueAt() with
       │      PROMPT_HOUR=4 so she can approve early. The cron is belt-and-suspenders.
       │
       └─ 7:00 PM Central (00:00 UTC Tue) — FORCE mode
              If Victoria never approved in the app, forces the actual reset
              through so payouts and history can't stall indefinitely.
              Both paths call Core/weeklyReset.js executeWeeklyReset():
              • computes final tiers and payouts (via Core/habits.js)
              • applies category-wide bonus payouts (via Core/category-payouts.js)
              • awards stars, bounties, and tokens
              • applies streak bonuses/penalties; advances cycleNextDue for cyclic habits
              • advances lock cadence via advanceLockOnReset() (Core/locks.js)
              • saves a weekly snapshot to history (includes category results)
              • resets all habit counters to zero; clears bounty fields that fired
              • advances room check streaks; resets room marks
              • advances seasonal event payout watermark
              • the app detects the new reset on next open and shows the report popup
```

The app has no backend server. It's purely static files (HTML + JavaScript) hosted for free on GitHub Pages, with Firebase handling data storage and sync.

---

## How Do I...

### Run it locally for development

You need any static file server. The simplest:

```bash
# from the repo root
python3 -m http.server 8000
```

Then open `http://localhost:8000/VictoriaTracker/` in your browser.

The app will connect to the live Firebase database (same data as production), so be careful — any changes you make locally affect real data.

### Deploy a change

```powershell
# 1. Make your change on a feature branch
git checkout -b feature/my-change
# ... edit files ...
git add .
git commit -m "describe the change"
git push origin feature/my-change

# 2. Merge to main when ready
git checkout main
git merge feature/my-change
git push
```

GitHub Pages picks up the new `main` branch automatically within about 30 seconds. There is no build step — what you push is what gets served.

**If you added a new JS/CSS file:** also add it to the `SHELL` array in `sw.js` and bump the `CACHE` string (currently `victoria-v52`), or installed devices will keep serving the old version.

### Trigger the weekly reset manually

Go to the repo on GitHub → **Actions** tab → **Weekly Habit Reset** → **Run workflow**. You'll be prompted to choose `propose` (flag the week as pending) or `force` (run the actual reset). Use `force` if you need to execute the reset immediately.

To run locally (requires the env vars from GitHub Secrets):

```bash
cd scripts
npm install
# set FIREBASE_API_KEY, FIREBASE_PROJECT_ID, FIREBASE_APP_ID
RESET_MODE=force node reset.js
```

Add `FORCE_RESET=1` to the environment if you need to re-run a reset that already ran today.

### View the weekly report

The report popup appears automatically the first time Victoria opens the app after each Monday reset. She can navigate between past weeks using the arrow buttons. To see it again later (or any time), open the app → tap **History** → tap the **⚙** tab → tap **View Report**.

### Add or edit a habit

Open the app → tap **History** → tap **MANAGE 🔒** → enter the passcode **1234** → select a habit from the left panel, or click **+ Add Habit**. From there you can edit thresholds, payouts, streak bonuses, cycle type, period sensitivity, and more.

### Enable overflow on a habit (banking past the ceiling)

Open **Manage** → select the habit → scroll to the **Overflow** section → toggle **Overflow on**. Once enabled, every completion past the habit's weekly ceiling earns its own dollar amount. You can tune:

- **First extra $** — how much the very first overflow completion pays (default $0.50)
- **Each adds $** — how much each subsequent extra adds on top (default $0.25, so 2nd = $0.75, 3rd = $1.00, etc.)
- **Most one pays $** — a per-extra cap (leave blank for no cap)
- **Milestones at** — comma-separated list of extras that pay a flat bonus too (default `3,5,10`)
- **Milestone pays $** — the flat bonus per milestone (default $0.50)

To add a task gate to a specific milestone, type wording in the **🔒 Extra N** field below the milestone list. The gate expires every Monday so it re-arms each week automatically. Leave the field blank to open that rung again.

### Configure a task lock on a habit

Open **Manage** → select the habit → enable the **Task Lock** toggle → type the required task description → optionally change **Re-lock every N weeks** (default 2). The habit's bubbles will show 🔒 immediately. Victoria must confirm she did the task before she can tap any bubble that week. The lock re-arms automatically on the weekly reset cadence.

### Use the Plan view

Tap the **Weekly** tab → tap the **Plan** button (sub-tab toggle). Each row is a habit; each column is a day (Mon–Sun). Tap a bubble to mark that you're planning to do the habit on that day. Bubbles are colored by which performance tier the running planned count would reach on each day. Use **Copy Last Week** to carry over last week's plan.

If Google Calendar events have been synced, the week's events appear below the grid as a scrollable agenda, and days with events show density bars under their column headers.

### Use the water tracker

The water card sits at the top of the Today tab. Each tap adds 10 oz; long-press or tap again while full to undo. The vessel fills as ounces increase. To change the vessel shape, tap the vessel icon and pick from glass, bottle, tumbler, wine, or pool float — saved per device. When the daily goal is reached (default 120 oz), the linked "Drink Water" habit bubble is automatically filled for today; falling back under goal removes it.

### Track your period and see the next predicted date

The 🩸 pill in the header is the period tracker shortcut:

- **Tap (when a period is active)** — shows a brief toast hint: "Hold the 🩸 pill to end your period". The date-toggle is suppressed while a period is active.
- **Tap (when no period is active)** — if a predicted next start date is available, toggles showing or hiding it as a brief toast (e.g. "Next period ~Nov 3 · hold to start"). The show/hide preference is saved per device. If no prediction is available yet (fewer than two periods logged), shows a hint to hold instead.
- **Hold (500 ms)** — opens the Start or End Period modal. From there you can backdate the start or end using the date strip, and the modal title updates to reflect the selected date. The prediction uses the average cycle length from the last four logged periods.

To log a period from scratch or view past period history, open **Manage** (History → MANAGE 🔒 → passcode `1234`) → click **Period** in the left nav.

### View achievements

Open **Manage** (History tab → MANAGE 🔒 → passcode `1234`) → click **Achievements** in the left nav. Unlocked badges appear with their icon, label, and unlock date. Locked badges are shown dimmed.

### Reorder today-view sections

Open the Manage panel (History tab → MANAGE 🔒 → passcode `1234`) → click **Layout** in the left nav → use the up/down arrows to rearrange categories, Seasonal Events, and Room Checks. The order syncs live across all devices. The water tracker card is always first — it is not part of the section-order system.

### Configure category-wide payouts

Open **Manage** → **Category** in the left nav. Add a dollar/star/token reward for each category tier. When every active habit in a category hits that tier for the week, the category pays the configured reward on top of the individual habit payouts.

### Customize the accent color (Vibe)

Tap **History** → tap the **⚙** tab → drag the **Hue** and **Intensity** sliders under "Customize the Vibe". The choice is saved to `localStorage` and persists across sessions on that device. Tap **Reset to auto** to return to the time-of-day color animation.

### Enable a daily reminder

Tap **History** → tap the **⚙** tab → check **Enable daily reminder** and set a time. The app will fire a browser notification at that time on any day it's open. Permission must be granted in the browser the first time. The setting is per-device.

### Change Firebase credentials

Edit `Core/config.js` — all keys are centralized there. Also update the corresponding secrets in **GitHub repo Settings → Secrets and Variables → Actions** (`FIREBASE_API_KEY`, `FIREBASE_PROJECT_ID`, `FIREBASE_APP_ID`).

---

## What's Most Likely to Break

### 1. The weekly reset didn't run (no balance update on Monday)

**Check:** GitHub → Actions tab → see if the Monday runs are there and what their status was. There are two runs: the "propose" at ~4am and the "force" at ~7pm (both Central time).

**Common causes:**
- GitHub Actions was paused (repos with no activity for 60 days get their scheduled workflows disabled — re-enable in the Actions tab)
- A Firestore API key expired or was rotated and not updated in GitHub Secrets
- The `scripts/package.json` dependencies are outdated

**Fix:** Re-run the workflow manually from the Actions tab using `force` mode. If it fails, look at the logs for the specific error. If you need to re-run a reset that technically already ran today, add `FORCE_RESET=1` as an environment variable in the workflow dispatch.

### 2. The app loads but shows no data / blank screen

**Check:** Open DevTools → Console tab for errors.

**Common causes:**
- Firebase project billing issue or quota exceeded (check Firebase console)
- `Core/config.js` has the wrong Firebase project ID or API key
- Service worker is serving a stale cached version — force-refresh with Ctrl+Shift+R
- A new JS module was added to the app shell but not listed in `sw.js`'s `SHELL` array and the cache version wasn't bumped — offline/cached installs can't resolve the module graph and render blank

**Fix:** Try a hard refresh first (Ctrl+Shift+R). If the Firebase config has changed, update `Core/config.js` and redeploy. If a module is missing from `SHELL`, add it and bump the `CACHE` version in `sw.js`, then redeploy.

### 3. Payout shown in the app doesn't match the reset's calculated balance

The app's "This Week's Balance" display and the reset script both call `computeWeeklyPayout()` from `Core/habits.js`. Divergence only happens if logic was moved out of `habits.js` without updating callers.

**Fix:** Check `Core/habits.js` `computeWeeklyPayout()` and verify `render.js`, `manage-ui.js`, and `Core/weeklyReset.js` all call the same function. Also verify `Core/category-payouts.js` `computeCategoryResult()` is used consistently in all four places that show a dollar total.

### 4. Water tracker shows wrong amount or habit doesn't auto-fill

**Common causes:**
- Concurrent tap writes that got clamped: the stored value can briefly go negative from a race, but `normalizeWaterData()` floors it at 0 on the next load.
- `WATER_CONFIG.linkedHabitId` in `Core/config.js` doesn't match the actual "Drink Water" habit's `id` field in Firestore.
- The reset is pending (Monday before 7pm): `effectiveDate()` returns last Sunday, so day index 6. Water sync correctly targets that index and reads that date's ounce total — this is intentional.

**Fix:** Check the browser console for `syncWaterHabit` errors. Verify the `linkedHabitId` matches by opening Manage → Habits and checking the habit's `id`.

### 5. Google Calendar events not showing in the Plan view

**Common causes:**
- `GOOGLE_CALENDAR_CONFIG.clientId` is empty in `Core/config.js` — integration is disabled
- The device has not previously connected (no `localStorage.gcalConnected` flag) — there is currently no connect button in the UI; to force a sync call `window.connectGoogleCalendar()` from the browser console
- The OAuth client in Google Cloud Console doesn't have `https://theironpika.github.io` as an authorized JavaScript origin

**Fix:** Check the browser console for OAuth errors. Verify the client ID and authorized origins in Google Cloud Console.

### 6. Reset propose/force flow confusion

**The in-app approval prompt opens at 4am Monday local time** — it does not wait for the GitHub propose cron. `resetState.js` `resetPromptDueAt()` computes this from the week start + `PROMPT_HOUR (4)`. The propose cron (scheduled 09:00 UTC) has been landing 10am–2pm+ Central, so before 2026-11-16 Victoria saw a pinned-to-Sunday app all morning with no way to approve until the late cron finally flipped the flag.

Now the flow is:
1. **Monday 4am local** — in-app prompt opens automatically. She can review last week and approve.
2. **~10am–2pm+ Central** — propose cron sets `pendingReset = true`. If she already approved in-app, `resetAlreadyHandledThisWeek()` guards and the cron no-ops.
3. **7pm Central (Tue 00:00 UTC)** — force cron executes the reset if she never approved in-app.

While a reset is pending (or overdue), `effectiveDate()` pins the app to show last week's data — this is intentional so she can review and correct before the final tally. Approving in-app before the propose cron is safe: execute clears `pendingReset` and sets `lastWeeklyReset`, so both subsequent cron runs skip gracefully.

### 7. Task lock never unlocks / locks at the wrong cadence

**Common causes:**
- `lockEveryWeeks` was saved as a string or invalid number — `advanceLockOnReset` falls back to 2 if the stored value isn't a finite integer ≥ 1.
- The Manage panel's lock fields were previously hitting the `parseInt || 1` fallback (fixed in the 2026-09-03 deploy), which could store `1` for a text lockTask or `true` for lockEnabled.

**Fix:** Open Manage → Habits → check the lock fields look correct. Verify `lockEveryWeeks` is a number (1, 2, 3…) and `lockTask` is a string. If the live Firestore data was corrupted by the old bug, update the fields from the Manage panel (the fix is deployed) to re-write clean values.

---

## Glossary

| Term | Meaning |
|---|---|
| **Tier** | Victoria's performance level for a habit in a given week: Debt (below minimum), Low, Goal, or Bonus |
| **Payout** | The dollar amount earned (or deducted) for a habit's tier at the weekly reset |
| **Streak** | Consecutive weeks at Goal or above; breaks on any Low/Debt week (Rest Week and period-protected weeks are neutral — they don't count for or against) |
| **Bad streak** | Consecutive weeks at Low or Debt; triggers a flat weekly penalty |
| **Streak bonus/penalty** | Flat per-week dollar amount added (good streak) or deducted (bad streak); capped by `streakCap` |
| **Bounty** | A one-time bonus (dollars, stars, and/or tokens) set on a habit that fires when she hits Goal/Bonus that week, then clears automatically |
| **Stars** | In-app currency earned for hitting Goal/Bonus tiers; spent in the Star Shop |
| **Lucky draw** | A random bonus star awarded when tapping a bubble; odds scale by tier (Debt 2%, Low 5%, Goal 7%, Bonus 10%); max once per habit per day |
| **Rest Week** 🌿 | Token (formerly "Excuse") — freezes one habit for one week (no payout either direction, streak held); internal field: `excuseTokens` |
| **Fresh Start** ☀️ | Token (formerly "Streak Reset") — zeroes a habit's bad-streak counter without requiring a goal week; internal field: `streakResetTokens` |
| **Day Pass** 🎫 | Token (formerly "Mark Off") — synthetically adds +1 completion to a habit for the current day (appears as a grey bubble); cannot bypass a task lock; internal field: `markOffTokens` |
| **Overflow** | Completions banked past a habit's weekly ceiling (`max`), each worth more than the last. NOT a tier — the tier and all star/category/streak math stay the same; overflow is just an extra dollar line. Displayed as gold bubbles. |
| **Overflow milestone** | A specific overflow-extra count (e.g. the 3rd, 5th, 10th extra) that pays an additional flat bonus dollar amount on top of that extra's own escalating value. |
| **Milestone lock** | A secondary-task gate on a single overflow milestone. Auto-expires each Monday so it re-arms every week. Stored as wording in `overflowMilestoneTasks` and a weekKey stamp in `overflowMilestoneOk`. |
| **Task lock** | A gate on a habit's bubbles that requires Victoria to confirm she did a secondary task before she can tap. Shows all bubbles as 🔒. Configured in Manage → Habits; re-locks on a cadence (default every 2 weeks). |
| **Category payout** | A bonus that fires when every active habit in a category hits the same tier; configured per-tier in Manage → Category |
| **Achievement** | A permanent badge unlocked for a milestone (streak length, earnings total, water goal, etc.); displayed in Manage → Achievements |
| **Water tracker** | Daily ounce-logging card on the Today tab; auto-fills the linked "Drink Water" habit bubble when the daily goal is reached |
| **Period protection** | When Victoria's period is active, period-sensitive habits skip negative payouts and streak penalties |
| **Cyclic habit** | A habit on a schedule (e.g., monthly) that only appears on the Today tab when it's due |
| **Late completion** | When a cyclic habit is completed after its due date; the positive payout is reduced by `weeksLate × streakPenaltyPer` |
| **Neutral week** | A week where a habit was excused (Rest Week) or period-protected; streaks skip straight past it without breaking or extending |
| **Room check** | A daily tidiness check for each room; checking in streaks earns bonus payouts at reset |
| **Propose phase** | The 4am Monday GitHub Actions run that flags the week as ready for reset without changing any habit data |
| **Force phase** | The 7pm Monday GitHub Actions run that executes the actual reset if Victoria never approved in-app |
| **effectiveDate** | The date the UI treats as "today" — normally the real date, but pinned to Sunday of the pending week while a reset is overdue |
| **Weekly reset** | The automated Monday scoring process that tallies the week, awards stars, saves history, and resets counters; implemented in `Core/weeklyReset.js` |
| **Report popup** | The interactive summary card that auto-shows after each reset; navigable across past weeks |
| **Manage panel** | The admin/settings section of the app, behind passcode `1234`; accessed from the History tab via the "MANAGE 🔒" button; contains sub-sections: Habits, Add Habit, Events, Stars, Period, Layout, Streak $, Achievements, Category |
| **History Settings (⚙)** | The Settings sub-tab within the History tab's chart selector; contains View Report, Customize Vibe, and Daily Reminder; no passcode required |
| **Customize Vibe** | Hue/saturation sliders in History → ⚙ that override the automatic time-of-day accent color; stored per device in localStorage |
| **Daily Reminder** | Browser notification feature in History → ⚙; fires once per day while the tab is open; stored per device in localStorage |
| **Section order** | The drag-reorderable order of categories, Seasonal Events, and Room Checks on the Today tab |
| **Plan view** | A weekly intent grid (Weekly tab → Plan) where Victoria marks which days she plans to do each habit; purely visual, never affects payouts or streaks |
| **Calendar events** | Events fetched from Google Calendar and shown in the Planning agenda; synced to Firestore so they're visible across devices |
| **GIS** | Google Identity Services — the OAuth library used for browser-based Google Calendar sign-in |
| **PWA** | Progressive Web App — can be installed on a phone home screen and works offline |
