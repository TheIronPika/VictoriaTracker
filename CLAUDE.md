_Last updated 2026-11-23 by overnight automation (toolkit v1.0.0). Review before relying on it._

# VictoriaTracker — Claude Code Guidelines

**One-liner:** A personalized PWA habit tracker for Victoria that pays out real money weekly, runs entirely on GitHub Pages + Firebase, and resets itself every Monday via GitHub Actions.

---

## Git Workflow

All changes must use feature branches. Never commit directly to `main`.

### Start of every session
```powershell
git checkout main
git pull
git checkout -b feature/<short-description>
```

### During work
Commit after each small working change:
```powershell
git add .
git commit -m "description of what changed"
git push origin feature/<short-description>
```

### When the change is tested and working
```powershell
git checkout main
git merge feature/<short-description>
git push
```

### Rolling back if something breaks
- Switch back to main instantly: `git checkout main`
- Undo last commit (keep history): `git revert HEAD`
- Nuke last commit entirely: `git reset --hard HEAD~1`

---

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

---

## Project Map

```
VictoriaTracker/
├── index.html            ← ENTRY POINT — loads all modules, starts Firestore listeners,
│                           registers window.maybeShowWeeklyReportAfterReset for the
│                           post-reset popup
├── manifest.json         ← PWA metadata (installable on iOS/Android)
├── sw.js                 ← Service worker — offline caching, app-shell strategy (currently v50)
├── background.jpg        ← App background image
│
├── Core/                 ← Pure logic modules (NO DOM access)
│   ├── config.js         ← All keys/IDs/constants (Firebase, Weather, Google Calendar,
│   │                       passcode, Firestore paths, season metadata, tier colors,
│   │                       LUCKY_DRAW_ODDS — per-tier lucky draw chance: Debt 2% / Low 5% /
│   │                       Goal 7% / Bonus 10%,
│   │                       TIER_LABELS — uppercase display strings {punish:'DEBT', …},
│   │                       TIER_DOTS — single-char tier codes {punish:'D', …} (defined but
│   │                       unused since email feature was removed in 2026-09-04),
│   │                       WATER_CONFIG — dailyGoalOz / incrementOz / linkedHabitId,
│   │                       OVERFLOW_COLORS — gold palette for overflow bubbles (rim, fill,
│   │                       ink, glow); NOT tier colors — overflow is not a tier,
│   │                       OVERFLOW_DEEP_FROM = 5 — extras at this count and beyond use
│   │                       the deeper gold shade,
│   │                       PERIOD_WARNING_DAYS_AHEAD = 3 — native app sync constant,
│   │                       SPECIAL_DAYS — anniversary is Feb 24)
│   ├── state.js          ← In-memory app state (habits, stars, history, plans, calendar events,
│   │                       section order, waterData, achievements, resetState, categoryConfig, etc.)
│   │                       — single source of truth for the UI render loop
│   ├── utils.js          ← Pure helpers (date math, money formatting, HTML escaping)
│   ├── firebase.js       ← readDoc / writeDoc / watchDoc / mergeDoc / increment wrappers
│   │                       around Firestore SDK v10.7.1
│   ├── habits.js         ← Tier classification and payout calculation logic (including streak bonuses);
│   │                       weekTotal(history) — sums per-day array to a week total;
│   │                       toCumulative(history) — converts per-day array to cumulative running
│   │                       total for bubble-UI display; getCurrentCount() = weekTotal();
│   │                       habitMax(h) — the weekly bubble ceiling (moved here from
│   │                       category-payouts.js; re-exported from there for compat);
│   │                       streakCapOf(h) — absent/blank → Infinity (uncapped), 0 → real cap of $0;
│   │                       getStarsEarned(h, opts) — takes opts.weeklyHistory to derive the
│   │                       streak count from history rather than the stored counter;
│   │                       OVERFLOW: overflowOn(h), overflowValueAt(h,n), overflowCapOf(h),
│   │                       overflowMilestonesOf(h), overflowMilestoneDollars(h),
│   │                       computeOverflow(h) — full overflow standing (open, count, dollars,
│   │                       nextValue, nextIsMilestone, nextLocked, nextTask);
│   │                       MILESTONE LOCKS: overflowMilestoneTask(h,n), overflowMilestoneIsGated(h,n),
│   │                       overflowMilestoneConfirmed(h,n), overflowMilestoneLocked(h,n),
│   │                       confirmOverflowMilestoneFields(h,n) — returns the map to write on confirm
│   ├── habits-data.js    ← Firestore CRUD + onSnapshot listener for habits; addHabit() trims
│   │                       name and cat to prevent a stray trailing space from silently forking
│   │                       a category into two. updateHabitField() was deleted (had zero callers);
│   │                       type-safe field editing now lives entirely in manage-ui.js updateField()
│   │                       and habits-ui.js — both carry ⚠️ TWIN comments naming the other;
│   │                       confirmOverflowMilestone(id, n) — stamps overflowMilestoneOk[n] with
│   │                       the current weekKey, gating the milestone's extra for this week only
│   ├── locks.js          ← Task lock pure functions — no state, no io.
│   │                       LOCK_DEFAULT_EVERY_WEEKS = 2; lockEveryWeeks(h);
│   │                       isLockGated(h) — gate switched on; isLocked(h) — locked right now;
│   │                       lockTaskLabel(h), confirmLockFields(), advanceLockOnReset(h).
│   │                       All lock state lives on the habit doc (lockEnabled, lockTask,
│   │                       lockEveryWeeks, locked, lockWeeks, lockConfirmedAt).
│   │                       Imported by weeklyReset.js (advance cadence) and habits-ui.js
│   │                       (confirmation flow + bubble rendering).
│   ├── weeklyReset.js    ← THE RESET LOGIC — proposeWeeklyReset() + executeWeeklyReset() +
│   │                       resetAlreadyHandledThisWeek() (idempotency check, compares startOfWeek()
│   │                       to avoid local/UTC skew; exported so callers can guard without
│   │                       re-reading Firestore). Shared between
│   │                       scripts/reset.js (GitHub Action) and the in-app approval flow.
│   │                       Takes an injected io={readDoc,writeDoc} so it works under
│   │                       plain Node (REST) and in the browser (Firebase SDK).
│   │                       Calls advanceLockOnReset() from locks.js each week.
│   ├── resetState.js     ← Watches/reads system/reset_state; provides effectiveDate() (pins
│   │                       the UI to the un-reset week while a reset is pending),
│   │                       isResetOverdue(), isResetPromptDue(), snoozeWeeklyReset()
│   │                       (MAX_SNOOZES=2, SNOOZE_MS=15 min);
│   │                       resetPromptDueAt() — returns epoch ms when the approval modal
│   │                       becomes visible (Monday PROMPT_HOUR=4 local, or when
│   │                       pendingReset is set, pushed later by snoozes);
│   │                       PROMPT_HOUR = 4 — the app opens the prompt itself at Monday
│   │                       4am local without waiting for the GitHub propose cron, which
│   │                       runs 10am–2pm+ and was blocking the whole approval window.
│   ├── streaks.js        ← Streak computation from weekly_history snapshots (memo-cached by
│   │                       array reference for O(1) repeated calls). Neutral weeks — excused
│   │                       (🌿 Rest Week token) and period-protected — are SKIPPED rather than
│   │                       treated as streak breaks. computeStreaksFromHistory() and
│   │                       computeBestStreak() both honor isNeutralWeek().
│   │                       Fresh Start (☀️) bad-streak exemption: weeks snapshotted BEFORE
│   │                       badStreakResetTs don't count toward badStreak, AND NEITHER does
│   │                       the week the token was spent in (first snapshot after the stamp).
│   │                       The stamp is PERMANENT — weeklyReset.js no longer deletes it
│   │                       after one cycle (pre-2026-11-16 deletion caused the 🌧️ badge to
│   │                       reappear a week after a Fresh Start was spent).
│   ├── cycles.js         ← Cyclic habit scheduling (weekly/monthly/quarterly/yearly)
│   ├── stars.js          ← Star balance, shop item logic, star log; excuse/streak-reset/mark-off tokens
│   ├── events.js         ← Seasonal events (date-range based)
│   ├── period.js         ← Period tracking + protection logic (skips penalties);
│   │                       wasPeriodThisWeek() — true if period active OR ended this week;
│   │                       feeds computeWeeklyPayout() and the streak-freeze check in weeklyReset.js;
│   │                       predictNextPeriod() — estimates next period start from the last 4 logged
│   │                       cycle gaps (returns { confidence, predictedTs, avgCycle, avgDuration });
│   │                       confidence: 'none' (<2 entries), 'low' (1 gap), 'estimate' (2+ gaps)
│   ├── rooms.js          ← Household room check streaks
│   ├── history.js        ← Weekly snapshot loading and saving
│   ├── section-order.js  ← Today-view section ordering (persisted to system/ui_config)
│   ├── planning.js       ← Weekly plan-ahead data layer (Firestore CRUD + onSnapshot for PLANS doc)
│   ├── calendar.js       ← Calendar events data layer (Firestore CRUD + onSnapshot for CALENDAR doc)
│   ├── water.js          ← Water tracker: daily ounce logging (system/water_data); addWater() /
│   │                       undoWater() use field-level increments to avoid concurrent-write loss;
│   │                       syncWaterHabit() reconciles EVERY elapsed day of the effective week
│   │                       against water_data (past days heal upward-only; today is authoritative
│   │                       in both directions) — auto-fills the linked "Drink Water" habit
│   │                       (WATER_CONFIG.linkedHabitId) for each day the goal was hit; day index
│   │                       AND ounce reads key off effectiveDate() so the Monday reset window
│   │                       always targets the correct (un-reset) week;
│   │                       computeWaterStreak() returns consecutive goal-hit days
│   ├── achievements.js   ← Permanent achievement badges (system/achievements_data);
│   │                       watchAchievements() subscribes; unlockAchievement(entry) is idempotent
│   │                       (re-reads doc before writing to avoid a stale-state race wiping badges)
│   ├── category-payouts.js ← Category-wide payout MATH — pure functions, no Firebase import.
│   │                         computeCategoryResult() returns tier/dollars/stars for a category.
│   │                         Also exports TIER_LABEL (title-case: 'Debt'/'Low'/'Goal'/'Bonus'),
│   │                         formatReward() (compact "+$10 ✨5 🌿1" string), readReward(),
│   │                         blockersForRank(), effectiveCategoryTier(), STRICT_WHEN_PERIOD_PROTECTED.
│   │                         Imported by weeklyReset.js, category-config.js, and render.js.
│   │                         Keep Firebase out of this file (weeklyReset.js runs in plain Node).
│   └── category-config.js  ← Firestore load/watch/save for system/category_config; imports firebase.
│
├── web/ui/               ← DOM/browser modules (import Core, never the reverse)
│   ├── render.js         ← Main render loop, tab navigation, switchTab(), switchWeeklySub(),
│   │                       handleManageClick() (passcode gate → reveals Manage panel in History tab);
│   │                       renders tappable ⭐ star badge per habit card (toggles per-habit star
│   │                       breakdown panel); locked habits render all bubbles as 🔒 and suppress
│   │                       the 🎫 Day Pass button (the lock applies at the render layer too);
│   │                       renders overflow bubbles (gold, class bubble-overflow) when a habit is
│   │                       in overflow, plus an overflow-pill showing next value and milestone status;
│   │                       milestone-locked next extra renders as bubble-overflow-locked with a
│   │                       🔒 pill showing the required task
│   ├── ui-state.js       ← UI-only state (collapsed sections, sort lock, filter modes, showPeriodDate
│   │                       for the period pill predicted-date toggle) — backed by localStorage
│   ├── habits-ui.js      ← Habit cards, bubble toggle, CRUD; excuse/streak-reset/mark-off token flows;
│   │                       lucky draw (tier-scaled odds from LUCKY_DRAW_ODDS, max once per habit per day);
│   │                       task lock confirmation flow — tapping a 🔒 bubble shows the confirm
│   │                       sheet; both toggleBubble and useMarkOffBubble refuse to write on a
│   │                       locked habit so a Day Pass cannot bypass the gate;
│   │                       overflow bubble taps handled here — toggleBubble allows writes past max
│   │                       when overflowEnabled; tapping a milestone-locked overflow bubble shows
│   │                       the milestone-confirm sheet; write guard blocks the tap if the milestone
│   │                       is still locked
│   ├── events-ui.js      ← Seasonal events display & management
│   ├── shop-ui.js        ← Star shop overlay, redemptions, purchase log; doRedeem() guards against
│   │                       failed spendStars() — tokens are never granted on insufficient balance
│   ├── period-ui.js      ← Period UI: header pill interaction (tap = show/hide predicted next start date
│   │                       as a toast, persisted to localStorage 'periodPillDate'; hold 500ms = open
│   │                       start/end modal); start/end modal supports backdating via date strip for
│   │                       both start and end (modal title reflects selected date; endPeriod() sets
│   │                       23:59:59 on backdate); period history table, clear-week-flag button
│   ├── rooms-ui.js       ← Room check display
│   ├── history-ui.js     ← History charts & weekly breakdowns (5 chart sub-tabs: Balance, Heatmap,
│   │                       Top Earners, By Category, ⚙ Settings); also hosts the "MANAGE 🔒" button.
│   │                       Past Weeks section collapses to the 2 most recent by default; a
│   │                       "+N more" button expands the rest in place (no re-render cost).
│   │                       The Settings sub-tab contains View Report, Customize Vibe (hue/saturation
│   │                       sliders, persisted to localStorage), and Daily Reminder (browser
│   │                       notification + time picker, persisted to localStorage).
│   ├── manage-ui.js      ← Settings split-panel (behind passcode 1234): left nav sections are
│   │                       Habits, Add Habit, Events, Stars, Period, Layout, Streak $,
│   │                       Achievements, Category; also hosts the weekly report popup + forecast.
│   │                       The Habits panel includes lock fields (lockEnabled, lockTask,
│   │                       lockEveryWeeks) and overflow fields (overflowEnabled, overflowBase,
│   │                       overflowStep, overflowCap, overflowMilestones, overflowMilestoneDollars,
│   │                       and per-milestone task wording overflowMilestoneTask:<n>).
│   ├── animations.js     ← Time-of-day colors, weather, greeting, particles;
│   │                       applyVibeOverride() and resetVibeOverride() for user-chosen accent color;
│   │                       perfect-week and streak-milestone achievement unlocks + confetti
│   ├── lucky-draw.js     ← Clover popup + lucky draw animation effects (tier-scaled odds from
│   │                       Core/config.js LUCKY_DRAW_ODDS; triggered from habits-ui.js toggleBubble)
│   ├── planning-ui.js    ← Plan sub-tab (within Weekly): habit grid × 7-day bubbles, calendar agenda,
│   │                       copy-previous-week; no top-level tab — toggled via switchWeeklySub('plan')
│   ├── water-ui.js       ← Water tracker card rendered above sectionsRoot on the Today tab.
│   │                       SVG vessel fill animation; taps call addWater()/undoWater() in Core/water.js.
│   │                       Vessel picker (glass/bottle/tumbler/wine/pool) persisted to
│   │                       localStorage key 'waterVessel'.
│   ├── vessel-geometry.js ← SVG path data for water vessel silhouettes (glass, bottle, tumbler,
│   │                        wine, pool-float). Pure data + shapesToSvg() serializer, no DOM.
│   │                        Kept in sync with the native app's vesselGeometry.ts.
│   ├── achievements-ui.js ← Achievement unlock checks not tied to an existing celebration
│   │                        (checkPerfectMonth, checkCumulativeEarnings, etc.) + badge grid
│   │                        rendered in Manage → Achievements panel.
│   ├── achievement-catalog.js ← Static catalog of all achievement definitions (id, label, emoji,
│   │                             description, type, threshold). Synced with native app's
│   │                             achievementCatalog.ts so badge IDs match across platforms.
│   │                             Streak milestone IDs (streak_7/30/100) fire at 1/4/14 WEEKS
│   │                             respectively — the numeric suffix is a day-count approximation,
│   │                             not the trigger threshold. MILESTONE_TO_ACHIEVEMENT maps the
│   │                             exact week counts: { 1: 'streak_7', 4: 'streak_30', 14: 'streak_100' }.
│   │                             Do NOT rename the IDs — they are already stored in Firestore.
│   └── google-calendar.js ← Google Calendar read-only sync (GIS token flow → writes events to Firestore).
│                            No connect button exposed in the UI — auto-syncs silently on load if
│                            device has connected before (localStorage 'gcalConnected' flag).
│
├── scripts/
│   ├── reset.js          ← Node.js weekly reset job (runs in GitHub Actions). Thin adapter:
│   │                       provides a Firestore REST io adapter, then calls proposeWeeklyReset()
│   │                       or executeWeeklyReset() from Core/weeklyReset.js depending on RESET_MODE.
│   └── package.json      ← node-fetch dep for reset script (REST API, no firebase-admin)
│
├── .github/workflows/
│   └── weekly-reset.yml  ← Two cron runs every Monday:
│                           • Mon 09:00 UTC (4 AM Central) — RESET_MODE=propose
│                           • Tue 00:00 UTC (7 PM Central Mon) — RESET_MODE=force
│
├── FIXES.md              ← Running log of overnight-review findings and their resolutions;
│                           the nightly reviewer reads this and won't re-flag resolved items
├── docs/
│   ├── OVERVIEW.md
│   ├── ARCHITECTURE.md
│   └── ARCHITECTURE.png  ← Rendered PNG of the Mermaid diagram (auto-generated)
│
└── icons/                ← PWA icons (192px, 512px)
```

**Most important entry point:** `index.html` — it wires everything together: imports all Core and UI modules, starts the Firestore `watchHabits()` listener, kicks off animations/weather, and subscribes to live updates for plans, calendar events, water data, and achievements. Also loads `section-order.js` for the draggable Today-view layout.

**Most important reset file:** `Core/weeklyReset.js` — contains the single implementation of the Monday reset logic (payouts, star awards, streak updates, history snapshot, room/event reset, cycle advancement, category payouts, lock cadence advance). This is the file to edit if reset behavior needs to change.

**Tab structure (as of 2026-08-06):**
- Tab 0 — **Today**: water tracker card (above sections), habit cards, bubble toggle, room checks, seasonal events
- Tab 1 — **Priorities**: priority-filtered habits
- Tab 2 — **Weekly**: overview matrix with sub-tabs **Overview | Plan** (Plan is the planning grid)
- Tab 3 — **History**: charts + collapsible week entries; five chart sub-tabs (Balance, Heatmap, Top Earners, By Category, ⚙ Settings); the "MANAGE 🔒" button unlocks the Manage panel below it

---

## Data Model & State

All data lives in **Firebase Firestore**, project `victoria-tracker-1d2ab`, collection `system`:

| Document | Key shape |
|---|---|
| `habits_list` | `{ data: Habit[] }` |
| `weekly_history` | `{ weeks: WeeklySnapshot[] }` (max 52) |
| `star_data` | `{ balance, spent, excuseTokens, streakResetTokens, markOffTokens, items: ShopItem[], log: StarLog[] }` |
| `seasonal_events` | `{ events: Event[] }` |
| `period_data` | `{ active, startTs, startDayIdx, history: PeriodHistory[], periodWasThisWeek }` |
| `rooms_data` | `{ rooms: Room[] }` |
| `reset_state` | `{ lastWeeklyReset, pendingReset, pendingSince, snoozeCount, snoozedUntil }` |
| `ui_config` | `{ sectionOrder: string[] }` |
| `weekly_plans` | `{ plans: { "YYYY-MM-DD": { [habitId]: [bool x7] } } }` (max 16 weeks retained) |
| `calendar_events` | `{ events: CalendarEvent[] }` where each event is `{ id, title, startISO, endISO, allDay? }` |
| `category_config` | `{ categories: { [catName]: { punish\|low\|goal\|bonus: { dollars, stars?, restWeek?, dayPass?, freshStart? } } } }` — see item 26 |
| `achievements_data` | `{ unlocked: Achievement[] }` where each is `{ id, achId, label, ts }` — permanent, never cleared by reset |
| `water_data` | `{ goal: number, history: { "YYYY-MM-DD": ounces } }` — field-level increment writes; goal default 120 oz |

**Habit object (critical fields):**
```js
{
  id, name, icon, cat, note,
  punish: 1, low: 3, goal: 5, bonus: 7, max: 7, dailyMax: 1,
  valPunish: -1.50, valLow: 1.00, valGoal: 2.00, valBonus: 3.00,
  starGoal: 0, starBonus: 0, starStreak: 0,
  streakBonusPer: 0, streakPenaltyPer: 0, streakCap: 0,
  cycleType: 'none'|'weeks'|'monthly'|'quarterly'|'yearly',
  cycleEvery: 1, cycleNextDue: timestamp,
  periodSensitive: false, excused: false,
  history: [0,0,0,0,0,0,0],  // PER-DAY counts Mon–Sun (index 6 = Sun).
                              // Each cell = completions logged ON that day alone (not cumulative).
                              // Use weekTotal(h.history) for the week total; toCumulative(h.history)
                              // for the running-total view the bubble UI renders.
  streak: 0, badStreak: 0, bestStreak: 0,
  // Set by streak-reset token; tells weeklyReset.js the bad streak was manually cleared:
  badStreakResetTs: timestamp,
  // Tracks synthetic (mark-off token) completions by day index { "0": 1, "3": 2, ... }
  markOffDays: { [dayIdx]: count },
  // Lucky draw: last date a star was won for this habit (YYYY-MM-DD); caps once per day:
  lastLuckyDrawDate: string,
  // Optional bounty fields (cleared on reset after triggered):
  bountyActive: bool, bountyDollars: number, bountyStars: number,
  bountyExcuseTokens: number, bountyStreakResetTokens: number, bountyNote: string,
  // Task lock fields (all optional; gate is off for habits that never set lockEnabled):
  lockEnabled: bool,           // gate is switched on for this habit
  lockTask: string,            // description of the required secondary task
  lockEveryWeeks: number,      // re-lock cadence in weekly resets (default 2)
  locked: bool,                // currently locked — bubbles show 🔒 and are untappable
  lockWeeks: number,           // resets counted since the last re-lock
  lockConfirmedAt: timestamp,  // ts of last confirmation (display / audit only)
  // Overflow: banking completions past the weekly ceiling (all optional; feature off unless overflowEnabled):
  overflowEnabled: bool,       // opt-in per habit; off unless explicitly true
  overflowBase: number,        // $ for the 1st extra (default 0.50)
  overflowStep: number,        // $ added to each subsequent extra (default 0.25)
  overflowCap: number,         // ceiling on one extra's value; absent/blank = uncapped
  overflowMilestones: string,  // comma-separated extras that pay a bonus, e.g. "3,5,10"
  overflowMilestoneDollars: number, // flat bonus $ each milestone pays (default 0.50)
  // Milestone locks — per-milestone secondary-task gate (auto-expires weekly via weekKey):
  overflowMilestoneTasks: { [milestoneN]: string }, // wording; absent/blank = open rung
  overflowMilestoneOk:    { [milestoneN]: weekKey } // weekKey she confirmed in; stale keys pruned on next confirm
}
```

**Shop item shape:**
```js
{
  id, icon, name, cost,
  isExcuseToken?: true,       // redeeming grants one Rest Week 🌿
  isStreakResetToken?: true,  // redeeming grants one Fresh Start ☀️
  isMarkOffToken?: true       // redeeming grants one Day Pass 🎫
}
```

**UI naming vs. internal identifiers (2026-08-03 rename).** "Excuse" → "Rest Week" 🌿, "Mark Off" → "Day Pass" 🎫, "Streak Reset" → "Fresh Start" ☀️. Only visible copy changed — field/function names (`excuseTokens`, `markOffTokens`, `streakResetTokens`, `useExcuseToken`, etc.) and Firestore doc shape are untouched.

**In-memory state** lives in `Core/state.js`. It is populated from Firestore on every `onSnapshot` callback and is the single source of truth for the UI render loop. Also holds `sectionOrder[]`, `weeklyPlans{}`, `calendarEvents[]`, `waterData`, `achievements[]`, `resetState`, and `categoryConfig{}`.

**UI-only state** (collapsed sections, sort lock, priority mode, filter mode, etc.) lives in `web/ui/ui-state.js` and is backed by `localStorage`. It is lost on cache clear but has no effect on data integrity.

**Additional localStorage keys (not in ui-state.js):**
- `vt_vibeHue`, `vt_vibeSat` — user-chosen accent color override (History > Settings > Customize Vibe); absent = time-based auto color
- `vt_reminderEnabled`, `vt_reminderTime` — daily browser notification toggle and time (History > Settings > Daily Reminder)
- `gcalConnected` — set to `'1'` when Google Calendar has been authorized; triggers silent re-fetch on page load
- `vt_lastSeenWeeklyReportId` / `vt_muteWeeklyReportPopup` — weekly report popup gating; `lastSeenWeeklyReportId` tracks the last history-snapshot ID shown (popup won't re-show for the same ID); `muteWeeklyReportPopup` is a permanent per-device mute
- `waterVessel` — selected vessel type for the water tracker card (`glass` | `bottle` | `tumbler` | `wine` | `pool`); defaults to `glass` if absent
- `periodPillDate` — `'1'` (default) to show predicted next period start date in the pill, `'0'` to hide it; Victoria toggles this by tapping the 🩸 pill when no period is active

---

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

---

## Conventions & Gotchas

1. **Day index is Monday-first (0 = Mon, 6 = Sun).** `getDayIdx()` in `utils.js` normalizes JS's Sunday-first `Date.getDay()`. `history[6]` is always today (Sunday). This is the index into the 7-element `habit.history` array.

   **`habit.history` stores per-day counts, not a cumulative running total.** `history[i]` is the number of completions logged *on day i alone*. Two helper functions in `Core/habits.js` bridge old and new callers:
   - `weekTotal(history)` — sums the 7 cells to the week's total (replaces reading the last element).
   - `toCumulative(history)` — converts per-day to a cumulative array (Mon through Sun) for bubble display. The UI feeds this into the same rendering logic that previously read the raw array, so visually nothing changed.
   - `getCurrentCount(habit)` now delegates to `weekTotal`.
   - Weekly history snapshots written to `weekly_history` are still stored in cumulative form so the History tab and reset calculations are unchanged.

2. **Streaks are computed from `weekly_history`, not stored counters.** `streaks.js` scans backward through snapshots to derive current and bad streaks. `computeStreaksFromHistory()` is memo-cached by array reference so repeated calls in the same render are O(1). This prevents drift when resets are missed or run manually.

   **Rest Week and period-protected weeks are neutral — they neither extend nor break either streak.** The `isNeutralWeek()` predicate (`h.excused || h.periodProtected`) is applied inside both the streak-count loop and the bad-streak loop so spending a 🌿 Rest Week token does not zero the displayed streak. The history snapshot still records the tier actually landed on (usually `'punish'` since a rested week has no completions) — the weekly report and the "✦ Resting" pill still read the honest tier, but streak calculations skip straight past it. `weeklyReset.js` has always frozen the *stored* `h.streak` counter on rested/protected weeks; `streaks.js` now matches that behavior for the history-derived count the UI actually renders.

   **Fresh Start (☀️) bad-streak exemption.** `computeStreaksFromHistory()` accepts `opts.badStreakResetTs`. Weeks snapshotted before that timestamp don't count toward `badStreak`. The week the token was *spent in* (first snapshot at or after the stamp) is also exempt — matching `weeklyReset.js`, which holds the stored `badStreak` at 0 for that week too. The stamp (`h.badStreakResetTs`) is **permanent** — `weeklyReset.js` no longer deletes it after one reset cycle. Before 2026-11-16, deleting the stamp after the first post-token reset caused all prior bad weeks to come back (the 🌧️ badge reappeared on the next payout).

3. **Firestore paths use a two-element tuple `[collection, docId]`.** Always use `FIRESTORE_DOCS.*` constants from `config.js` — never hard-code path strings.

4. **`Core/habits.js` `computeWeeklyPayout()` is the single source of truth for per-habit money math.** The live header (`web/ui/render.js`), the Streak $ panel (`web/ui/manage-ui.js`), and the Monday reset (`Core/weeklyReset.js`) all import and call it. If you change tier / cycle / late / period / bounty / streak / overflow math, change it in `habits.js` and all three callers follow automatically. The returned object now includes an `overflow` field (dollars banked past the ceiling via `computeOverflow()`). `weeklyReset.js` also imports `getTier`, `isCyclic`, `isCycleDue`, and `cycleIntervalMs` from `Core/` for the same reason.

5. **The weekly reset is a two-phase propose → execute flow.** `Core/weeklyReset.js` exports two functions:
   - `proposeWeeklyReset(io, now)` — called by GitHub Actions Monday morning (actual fire time 10am–2pm+ Central despite the 4am schedule). Flips `reset_state.pendingReset = true` only; makes NO data changes. Preserves any snooze state she already used (the in-app prompt may have opened hours before the cron lands). Idempotent — if `pendingReset` is already true, returns false without overwriting. **The in-app approval prompt does NOT wait for this cron** — `resetState.js` `resetPromptDueAt()` opens it at Monday 4am local time (`PROMPT_HOUR = 4`) regardless; the cron is a belt-and-suspenders ensure-flag run.
   - `executeWeeklyReset(io, now)` — the actual reset (payouts, snapshots, wipe, etc.). Called either when Victoria approves in-app or by GitHub Actions force mode at 7pm Central Monday.
   - Both functions take an injected `io = { readDoc, writeDoc, writeAll? }` so they work under Node (REST) and browser (Firebase SDK) without modification. `executeWeeklyReset` stages all writes to a `writes[]` array and then commits them as one atomic batch via `io.writeAll(writes)` if provided, falling back to sequential `io.writeDoc` calls if not. Providing `writeAll` is the correct way to prevent partial-reset state (stars written but habits not wiped) — adapters that lack it still work but lose the atomicity guarantee.
   - Idempotency guard: `resetAlreadyHandledThisWeek()` compares `startOfWeek()` of `lastWeeklyReset` against `now` — immune to the local/UTC skew that broke the old day-string comparison (force cron fires at Tuesday 00:00 UTC = Monday 19:00 Central, different `toDateString()`). Bails early unless `FORCE_RESET=1` is set.

6. **`Core/resetState.js` owns the UI-side reset approval flow.** It is a separate module from `Core/weeklyReset.js` (which is shared with the GitHub Action and must not grow browser-only deps):
   - `effectiveDate()` — while `isResetOverdue()` is true, returns the Sunday of the un-reset week instead of today, pinning the date strip / bubbles / water sync to the data that's actually in `habit.history`.
   - `resetPromptDueAt()` — returns the epoch ms when the approval modal should first become visible. With no pending reset, that is Monday `PROMPT_HOUR * 3600000` ms after `startOfWeek()`; with `pendingReset = true`, it is 0 (immediately). Snoozes push the value forward. Returns `null` if no reset is due for this week.
   - `isResetPromptDue()` — true when `now >= resetPromptDueAt()`. Built on top of `resetPromptDueAt()`. As of 2026-11-16 the app shows the prompt at 4am Monday local regardless of the cron's late arrival.
   - `snoozeWeeklyReset()` — hides the modal for 15 minutes (MAX_SNOOZES = 2 total).
   - Uses `effectiveDate()` in `Core/water.js syncWaterHabit()` so the water-habit link always writes to the correct day index during the reset window.
   - **The web UI is pinned too, as of 2026-08-06.** Until then only `water.js` actually called `effectiveDate()` — the docs claimed the whole UI was pinned, but `render.js` and `habits-ui.js` still derived "today" from `new Date()`. That meant a Monday tap in the browser wrote `history[0]` of the *new* week onto last week's un-scored Monday, and the 7pm force-run then paid out and permanently snapshotted the tampered week. Now pinned in four places: `render()` snaps `uiState.viewingDate` into the effective week (week-level only, so a same-week date-strip pick is untouched), `buildDateStrip()` builds from the effective week, and `render.js`'s bubble `todayIdx` plus `habits-ui.js`'s `todayIdx` / future-day guards all read `getDayIdx(effectiveDate())`. **Never reintroduce a bare `getDayIdx(new Date())` in the habit UI** — that is the whole bug.

7. **Period protection covers the whole week — active OR recently-ended.** `computeWeeklyPayout()` tests `periodActive || periodWasThisWeek` (via `wasPeriodThisWeek()` from `Core/period.js`), matching the streak-freeze and category-math tests in `weeklyReset.js`. Before 2026-09-04, the payout test only checked `periodActive`, so a period that started and ended mid-week froze the stored streak and protected the category math but still charged full `valPunish` — and snapshotted `periodProtected: false`, which `isNeutralWeek()` then treated as a real Debt week and broke the history-derived streak. Both starting and ending a period support backdating. Bubbles turn pink for period-protected days.

8. **Cyclic habits are hidden until their `cycleNextDue` date passes.** The reset advances `cycleNextDue` automatically. Cyclic habits **never take weekly negative payouts** — punish/low weeks pay $0 instead of a penalty. Late completions reduce the positive payout: `weeksLate × streakPenaltyPer` is deducted, floored at $0.

9. **Bounty system.** A habit can have a one-time bounty (`bountyActive`, `bountyDollars`, `bountyStars`, `bountyExcuseTokens`, `bountyStreakResetTokens`). On reset, if the habit lands at goal/bonus that week, the bounty fires and all bounty fields are cleared. The `bounty-glow` card style appears when `bountyActive` is true.

10. **Section order is persisted to `system/ui_config`.** The Today tab's section order (categories + Seasonal + Rooms cards) is reorderable from Manage → Layout. Order is synced live across tabs/devices via `watchSectionOrder()`. New categories not in the stored order are appended at the end automatically. The water tracker card sits *above* the sectionsRoot div and is never part of the section-order system.

11. **`Core/` modules must never import from `web/ui/`.** The dependency arrow is one-way: UI imports Core, never the reverse. This keeps Core testable outside a browser (and specifically makes `Core/weeklyReset.js` and `Core/category-payouts.js` runnable from the GitHub Action).

12. **Manage panel passcode is `1234`** (see `MANAGE_PASSCODE` in `config.js`). It's intentionally public since this is a single-user personal app. Access: History tab → "MANAGE 🔒" button → enter passcode. Sections: Habits, Add Habit, Events, Stars, Period, Layout, Streak $, Achievements, Category.

13. **Service worker caches the app shell only.** Firestore, CDN libraries, and API calls always go network-first. The app shows stale UI when offline but won't lose data. **When adding a new file to the app shell, add it to the `SHELL` array in `sw.js` and bump the `CACHE` version string.** Current version: `victoria-v52`. Failing to bump CACHE leaves installed devices serving the old module graph indefinitely — `activate` only purges keys `!== CACHE`, and `sw.js` itself must byte-differ to trigger a new install. Bump on every deploy that touches any shell file.

14. **History chart rendering is deferred.** Chart.js canvases are only built when the History tab is visible, to avoid expensive re-renders on every Firestore update.

15. **`HISTORY_MAX_WEEKS = 52` and `STAR_LOG_MAX = 200`** are enforced on write. Oldest entries are pruned automatically.

16. **The interactive weekly report popup auto-shows once per device after each reset.** It is gated by a `localStorage` key derived from the reset date, so it fires exactly once per device per week. Victoria (or Drew) can dismiss it or click "Don't show on this device" to permanently mute it per device. The report is also accessible any time from **History → ⚙ Settings → View Report**.

17. **Streak bonus/penalty are flat per-week (not escalating).** `streakBonusPer` is added once per good week; `streakPenaltyPer` is deducted once per bad week. `streakCapOf(h)` in `habits.js` reads the cap: absent/blank → Infinity (uncapped), explicit `0` → a real cap of $0, non-finite → Infinity (never NaN). The Manage editor deletes the field on blank input rather than writing `0`, so absent and zero are distinguishable. The streak counter itself still grows/resets each week.

18. **The Planning view stores intent, not history.** `Core/planning.js` and `web/ui/planning-ui.js` let Victoria pre-fill which days she plans to do each habit. This data lives in `system/weekly_plans` and **never touches `habit.history`**. It is purely visual — the Plan view has no effect on payouts or streaks. Only the last 16 weeks of plans are retained in Firestore to prevent unbounded growth. The Plan view is a sub-tab within the Weekly tab (`switchWeeklySub('plan')`), not a separate top-level tab.

19. **Calendar events are cached in Firestore.** `web/ui/google-calendar.js` fetches events from Google Calendar (4-week window, starting last week) using the GIS token flow and writes them to `system/calendar_events`. Because that doc is live-watched, events appear on the Planning agenda cross-device without a refresh. There is currently no user-visible connect button in the UI — if `GOOGLE_CALENDAR_CONFIG.clientId` is set and `localStorage.gcalConnected === '1'`, the module silently re-fetches on page load.

20. **Planning bubble colors reflect the tier that planned-day-count-so-far would reach.** Each planning bubble is colored by the performance tier the running planned count would land on for that day of the week, giving a visual preview of the week's expected outcome.

21. **Three token types live in `star_data`.** All three are purchased from the Star Shop and consumed from habit cards. Field/function names are unchanged from before the 2026-08-03 UI rename; only the visible copy uses the new names:
    - **Rest Week** 🌿 (field `excuseTokens`, fns `useExcuseToken`/`addExcuseToken`) — freeze one habit for the week (no payout either direction, streak held). `h.excused = true`.
    - **Fresh Start** ☀️ (field `streakResetTokens`, fns `useStreakResetToken`/`addStreakResetToken`) — zero a habit's bad-streak counter without requiring a goal week. Sets `h.badStreak = 0` and `h.badStreakResetTs = Date.now()`. The stamp is **permanent** — `weeklyReset.js` never clears it, so both `computeStreaksFromHistory()` and the stored counter always agree. The week the token was spent in is also exempt from bad-streak counting (see item 2 above).
    - **Day Pass** 🎫 (field `markOffTokens`, fns `useMarkOffToken`/`addMarkOffToken`) — synthetically add +1 completion to a habit for the current viewing day (as if she actually did it). The synthetic increment is stored in `h.markOffDays[dayIdx]`. Removing a Day Pass bubble refunds the token proportionally.
    - All three token flows show a confirmation modal before consuming a token, and show a "no tokens left — pick more up in the star shop" modal if balance is 0. The Rest Week and Day Pass action buttons are hidden entirely when the respective token balance is 0.
    - Bounties can grant Rest Weeks and/or Fresh Starts (`bountyExcuseTokens`, `bountyStreakResetTokens`); see item 9.
    - `shop-ui.js` `doRedeem()` checks the return value of `spendStars()` before granting tokens — if the balance is insufficient for any reason, the UI is reset without granting anything.
    - **Token log attribution (as of 2026-08-06):** `use*Token()` functions in `Core/stars.js` accept an optional `source` argument. Habit-card spends pass `{ habitName, habitId }`, which are logged as structured fields (not baked into `reason`) so the log UI can display them on a separate line. Manage's revoke buttons pass `{ reason: '… revoked (Manage)' }` so admin adjustments are distinguishable from Victoria spending a token. Older log entries without a `habitName` still render fine — they just show no attribution line.

22. **Mark-off completions appear as grey bubbles.** The bubble rendered for a synthetic (mark-off) day is visually distinguished from a real completion to make it clear it was purchased, not earned.

23. **History > Settings sub-tab (⚙).** Contains three user-facing controls:
    - **View Report** — opens the weekly report (same popup as the post-reset auto-show) from the History tab without going into the Manage panel.
    - **Customize Vibe** — hue and saturation sliders override the automatic time-of-day accent color. Values are saved to `localStorage` (`vt_vibeHue`, `vt_vibeSat`). Reset-to-auto removes those keys and restores the time-shift animation.
    - **Daily Reminder** — toggle + time picker; fires a browser `Notification` once per calendar day while the app tab is open. State saved to `localStorage` (`vt_reminderEnabled`, `vt_reminderTime`). The check fires on *crossing* (previous tick < target ≤ now) rather than an exact HH:MM match — `setInterval(60s)` is not aligned to minute boundaries and browsers throttle background tabs, so the crossing approach guarantees the notification fires even if a tick skips over the target minute.

24. **Lucky draw odds scale by tier.** When a bubble tap increases the completion count, there is a per-tier chance of winning a bonus star (max once per habit per day). Odds are defined in `LUCKY_DRAW_ODDS` in `Core/config.js`: Debt 2%, Low 5%, Goal 7%, Bonus 10%. Winning triggers the clover popup and confetti effect via `web/ui/lucky-draw.js`. The last-win date (`h.lastLuckyDrawDate`) is stored on the habit to enforce the once-per-day cap.

25. **Type-safe habit field writes.** `Core/habits-data.js` `updateHabitField()` has been deleted — it had zero callers and was a decoy that looked authoritative while three separate fixes silently landed in it without effect. All field mutations now live in two places: `manage-ui.js` `updateField()` (for the Manage panel) and `habits-ui.js` (for inline card edits). Both carry ⚠️ TWIN comments pointing to each other so a rule changed in one is a reminder to change the other. `manage-ui.js` `updateField()` has type-safe branches for `icon`, `lockTask`, `lockEnabled`, `lockEveryWeeks`, all `overflow*` fields, and `overflowMilestoneTask:<n>` (free text — sits above the whole-number fallthrough to avoid the same trap that once stored `lockTask` as the number `1`). Treats any non-finite `parseFloat()` result as a no-op to prevent writing `$NaN`. **If you add a new editable field, update both editors.**

26. **Category-wide payouts (`system/category_config`).** The only cross-habit payout in the app: when every *counting* habit in a category reaches a tier, the category itself pays dollars, stars and all three tokens.
    - **The tier rule (revised 2026-08-06 — ONE FORGIVEN STRAGGLER):** a category reaches a tier when every counting habit got there, **except that a single habit sitting exactly one tier below is forgiven**. 6 at Bonus + 1 at Goal → **Bonus**; 5 at Bonus + 2 at Goal → **Goal**; 6 at Bonus + 1 at Low → **Goal** (two rungs down can't be forgiven at Bonus). The category takes the highest rung that qualifies. Two guards: only the *closest* habit below the tier is pardoned and only at exactly one rung down, and **at least one habit must actually be at or above the tier** (otherwise a lone habit at Goal would forgive itself into Bonus). Replaces the old strict-minimum rule, which produced Debt for all five categories in all 15 stored weeks.
    - **Period protection suspends forgiveness for categories in `STRICT_WHEN_PERIOD_PROTECTED` (currently `['Sexual']`).** Protected habits leave the counting set entirely, which can shrink a category enough that forgiveness becomes disproportionate: Sexual has 6 counting habits normally but only **2** during a period, so one forgiven straggler would let a single habit at tier carry the whole payout. Protection exists so she isn't *penalised* that week, not to make the reward markedly cheaper. Keyed on protection having actually removed a habit from **that** category (`protectedOut > 0`), not merely on a period being active. `computeCategoryResult` returns `protectedOut` and `forgive` so the UI can explain itself and `blockersForRank` can agree with the tier awarded. ⚠️ Matched on the `cat` string — renaming the category silently disables it.
    - **`blockersForRank(counting, rank, { forgive })` is the one source of "N to go"** — it already excludes the habit that rung would forgive, so `.length` is a truthful count of moves required. `laggards` is keyed to the *next* rung, not the achieved one. Never count "habits below rank" by hand; that was wrong for any rung past the next one.
    - **Counting habits exclude** ALL cyclic habits, resting habits (Rest Week), and period-protected habits. Resting and protected are *neutral* — they neither block the payout nor need to hit tier.
    - **Category payouts are for weekly habits only.** As of 2026-08-06 `computeCategoryResult` filters on `!isCyclic(h)`, not `isCycleDue(h)`. A monthly/quarterly/yearly habit is not a weekly commitment, and including it only on the weeks it fell due made the category quietly harder to clear on those weeks and easier on the rest. Live effect: Pleasers Practice (quarterly), Clean Pantry (monthly), Bad Dragon (quarterly) and Reorginize/Clean Freezer (quarterly) no longer count. **Seasonal events need no exclusion** — they live in `state.seasonalEvents` / `system/seasonal_events`, carry no `cat`, and are never members of `state.habits`, so they have never entered this math.
    - **A category with zero counting habits pays nothing.** Guarded explicitly in `computeCategoryResult` — do not remove.
    - **Debt/Low are dollars-only** (negative = penalty), mirroring habits.
    - **Two modules, deliberately split.** `Core/category-payouts.js` is pure math with NO `./firebase.js` import, because `Core/weeklyReset.js` imports it and must run under plain Node in the GitHub Action. `Core/category-config.js` holds the Firestore load/watch/save and imports firebase. **Keep Firebase out of category-payouts.js.**
    - **Tier math uses the WEEK TOTAL** (`weekTotal(h.history)`), not the as-of-viewed-day cumulative.
    - **Maxed-out habits count as Bonus for category math** (`effectiveCategoryTier`). A habit whose `bonus` threshold exceeds its `max` (weekly ceiling) can never return `'bonus'` from `getTier`, so before 2026-08-06 it pinned its category at Goal forever and the category's bonus reward was unpayable dead config. Hitting its own ceiling now counts as Bonus for the **category minimum only** — the habit's own dollars/stars/streak still come from `getTier`, so a goal-capped habit banks its Goal payout. Promotion is gated to habits already at Goal or better: a habit whose `max` sits below its own thresholds is misconfigured and stays a laggard rather than silently paying a bonus on a punish week.
    - **Results are snapshotted into the weekly history** (`entry.categories`), not re-derived at read time.

27. **Water tracker (`Core/water.js`).** A standalone daily ounce tracker, not a Habit:
    - Owns `system/water_data = { goal, history: { "YYYY-MM-DD": ounces } }`. Default goal: 120 oz/day; tap increment: 10 oz.
    - `addWater()` / `undoWater()` use **field-level increment writes** (not whole-doc rewrites) so taps from phone, a second device, and the home-screen widget all sum correctly under concurrent writes.
    - `syncWaterHabit()` reconciles **every elapsed day** of the effective week against `water_data` on each call — not just the day of the triggering tap. Past days heal upward-only (a past day can gain a bubble but not lose one, since only today's ounces are mutable via `addWater`/`undoWater`); today is authoritative in both directions so an undo still un-banks it. All day indices and ounce reads key off `effectiveDate()`, so during the Monday pending-reset window the correct (un-reset) week is always targeted.
    - The linked habit is locked against manual bubble taps when a water tracker card is present — the card owns that habit's count.
    - The Today-view card (`web/ui/water-ui.js`) renders an SVG vessel that fills as ounces increase; the vessel shape (glass/bottle/tumbler/wine/pool) is persisted in `localStorage.waterVessel`.

28. **Achievements (`Core/achievements.js`).** Permanent badges stored in `system/achievements_data`:
    - Badge definitions live in `web/ui/achievement-catalog.js` and are synced with the native app's catalog so IDs match across platforms.
    - Categories: streak milestones (per-habit composite IDs `streak_7_<habitId>`, `streak_30_<habitId>`, `streak_100_<habitId>`), perfect week, perfect month (4 consecutive), cumulative earnings ($1k, $5k), shop milestones (first / 10 redemptions), first bounty, water streak (7/30/100 days).
    - **Streak milestone thresholds.** The IDs `streak_7/30/100` are day-count approximations baked in when these were named, **not** the actual trigger thresholds. `MILESTONE_TO_ACHIEVEMENT` in `achievement-catalog.js` is the source of truth: `{ 1: 'streak_7', 4: 'streak_30', 14: 'streak_100' }` — so `streak_7` fires after **1 good week**, `streak_30` after **4 weeks**, and `streak_100` after **14 weeks** (~100 days). **Do not rename the IDs** — they are already stored in Firestore and renaming them would orphan every badge Victoria has already unlocked.
    - `unlockAchievement(entry)` re-reads the Firestore doc before writing to avoid a stale-state race that would wipe previously-unlocked badges on concurrent app launches.
    - Perfect-week and streak-milestone unlocks live in `animations.js` (alongside the confetti they accompany). The `bounty_first` unlock lives in `habits-ui.js` — it fires on a bubble tap the moment a bounty-active habit reaches goal/bonus tier (can't live in the reset, which runs in Node with no achievements access; `unlockAchievement` is idempotent so later taps are harmless). Other checks live in `achievements-ui.js`.
    - Badge grid is displayed in **Manage → Achievements**.

29. **Tappable star badge on habit cards.** `render.js` renders a `⭐` badge on each habit card when the habit has star thresholds configured. Tapping it (without propagation to the card) toggles a per-habit star breakdown panel showing starGoal, starBonus, and starStreak values.
    - **`liveStreak`** (as of 2026-09-04) = history-derived streak counter **+ 1** if the habit is currently at goal or bonus this week. This matches the native HabitCard's 🔥 badge and closes a one-week display lag where the web app showed a streak one lower than the phone for the entire duration of a good week. Both the 🔥 badge and the glow-intensity class (`glow-light/medium/bright/intense` at 1/2/4/14 weeks) read `liveStreak`.
    - **Goal and Bonus star rows are mutually exclusive.** `getStarsEarned` tests tier against one value — `'goal'` pays `starGoal`; `'bonus'` pays `starBonus` instead. A bonus week never stacks both. The breakdown panel marks the active row with a `.star-detail-on` highlight and annotates the inactive row with "passed — Bonus pays instead" (for Goal when at Bonus) or "earning now" (for the current tier). The streak row's active state and inline count are also keyed to `liveStreak`.
    - **Never document starGoal + starBonus as additive** — they are exclusive. If `starBonus < starGoal`, reaching Bonus is a pay cut for star earnings; that is intentional and matches `native/lib/habitStarInfo.ts`.

30. **Task locks (`Core/locks.js`).** A habit can be gated behind a required secondary task. All lock state lives on the habit doc (see Habit object above); `Core/locks.js` provides pure functions with no state and no io:
    - `isLockGated(h)` — whether the gate is enabled at all; `isLocked(h)` — whether it's locked *right now*.
    - `lockTaskLabel(h)` — the task description (falls back to generic wording if `lockTask` is empty).
    - `confirmLockFields(now)` — returns `{ locked: false, lockConfirmedAt: now }` to write when she confirms.
    - `advanceLockOnReset(h)` — called by `weeklyReset.js` each week. Increments `lockWeeks`; when the counter reaches `lockEveryWeeks` (default 2) it resets the counter and flips `locked: true` again. Re-locking an already-locked habit rolls the counter without changing `locked`, so skipping a confirmation can't drift the cadence out of phase.
    - **Rendering:** locked habits show all bubbles as 🔒 (the row renders with class `bubble-locked` instead of `day-bub` to avoid a CSS specificity conflict). The 🎫 Day Pass button is suppressed in `render.js`.
    - **Write guards:** both `toggleBubble` and `useMarkOffBubble` in `habits-ui.js` refuse to write if `isLocked(h)`, so a Day Pass cannot bypass the gate even from a stale DOM node.
    - **Payout:** a locked week that she never confirms scores like any other missed week. The gate's consequence IS the week's hit — but this is configurable by making an unconfirmed lock score neutral like a Rest Week if the need arises.
    - **Configured from Manage → Habits:** `lockEnabled` toggle, `lockTask` text field, `lockEveryWeeks` number. These use dedicated `manage-ui.js` branches so they never hit the `parseInt || 1` fallback that would corrupt the icon or the task string.

31. **Overflow: banking past the ceiling (`Core/habits.js`).** When `overflowEnabled` is true on a habit, completions past `max` (the bubble-row ceiling) each earn their own dollar amount — deliberately NOT a new tier. `getTier()` still stops at `'bonus'`; category math, star payouts, streaks, and the weekly snapshot are all unchanged. The overflow is a separate line item in `computeWeeklyPayout()`.
    - **Escalating value:** the nth extra pays `overflowBase + (n-1) × overflowStep`, capped per-extra by `overflowCap`. Defaults: base $0.50, step $0.25, no cap.
    - **Milestones:** certain extra-counts pay an additional flat bonus (`overflowMilestoneDollars`, default $0.50). The milestone list is stored as a comma-separated string `"3,5,10"` in `overflowMilestones`; defaults to `[3, 5, 10]` when absent.
    - **Overflow only opens on a bonus week.** `computeOverflow()` checks `total >= ceiling && getTier(habit, total) === 'bonus'`. A habit whose `bonus` threshold is unreachable (e.g., `bonus > max`) never opens overflow.
    - **Colors.** Overflow bubbles use gold from `OVERFLOW_COLORS` in `config.js` (not from `TIER_COLORS`). Bubbles at or beyond `OVERFLOW_DEEP_FROM` (default 5) extras use the deeper gold shade `rimDeep`/`fillDeep`.
    - **Rendered in `render.js`:** filled overflow bubbles get class `bubble-overflow`; milestone extras get `bubble-overflow-ms`; the blocked-next extra gets `bubble-overflow-locked`. An `overflow-pill` below the row shows status text.
    - **Configured from Manage → Habits** via the same `updateField()` twin-editor pattern as locks. `overflowEnabled` toggles the whole feature; the other fields are optional tuning.
    - **`habitMax(h)` moved here** from `category-payouts.js` (which re-exports it for backward compat). Since `habits.js` now needs the ceiling for overflow, keeping a second copy would create a circular import — the dependency only runs from `category-payouts.js` → `habits.js`, not the reverse.

32. **Milestone locks (`Core/habits.js`).** Overflow milestones can each be gated behind a secondary task the same way whole habits can be locked. The gate lives at the single-rung level and auto-expires weekly — no need for the weekly reset to know about it.
    - **Fields:** `overflowMilestoneTasks` is an object mapping milestone number to wording (`{ "3": "Send me a photo" }`). Absent or blank means the rung is open. `overflowMilestoneOk` maps milestone number to the `weekKey` she confirmed in (`{ "3": "2026-09-22" }`). A stale key from a prior week is dropped the next time she confirms any milestone on that habit.
    - **Gate logic:** `overflowMilestoneLocked(h, n)` — gated and not yet confirmed this week. `overflowMilestoneConfirmed(h, n)` — stamped with the current `weekKey()`. The gate blocks ONLY the next extra; everything already banked stays banked even if a task wording is added mid-week.
    - **Write path:** `habits-data.js` `confirmOverflowMilestone(id, n)` stamps `overflowMilestoneOk[n] = weekKey()`. Both `toggleBubble` paths in `habits-ui.js` check `overflowMilestoneLocked` and refuse the write when locked. Tapping the `bubble-overflow-locked` element shows the milestone-confirm sheet.
    - **Configured from Manage → Habits** via `ovRow()` rows for each milestone. Field key format: `overflowMilestoneTask:<n>` (e.g., `overflowMilestoneTask:3`). Free-text branch sits above the numeric fallthrough in both TWIN editors.

---

## UI Styling Reference

All new UI must match the existing visual language. Before writing any significant UI change, show a description or mockup and get approval first (see process note below).

| Token | Notes |
|---|---|
| **Background** | `background.jpg` watercolor image; cards/panels sit on top with semi-transparent fills so it shows through |
| **Tier colors** | Always sourced from `TIER_COLORS` in `Core/config.js` — never hardcode hex values for tiers |
| **Overflow colors** | Gold palette from `OVERFLOW_COLORS` in `Core/config.js` — never hardcode. Use `OVERFLOW_DEEP_FROM` to determine when to switch to the deeper shade |
| **Card/panel style** | Semi-transparent white backgrounds (`rgba(255,255,255,0.N)`); soft rounded corners consistent with surrounding elements |
| **Bubbles** | Gradient fill per tier color; circular; tap toggles with a brief visual response. Mark-off (synthetic) bubbles render grey. Locked bubbles render as 🔒 with class `bubble-locked` (NOT `day-bub` — see item 30). Overflow bubbles render gold with class `bubble-overflow`; milestones get `bubble-overflow-ms`; the locked-next extra gets `bubble-overflow-locked` (see items 31–32). |
| **Typography** | System fonts plus Google Fonts (Playfair Display, Montserrat, Great Vibes). Sizes and weights should match surrounding UI (inspect existing cards before adding new text) |
| **Layout** | Tab-based (`switchTab`); new tabs go in index.html tab strip + `<style id="...">` block; new panels use the same card structure as existing ones |
| **Spacing** | Match existing padding/margin patterns — no arbitrary magic numbers |
| **Service worker** | Any new file added to the app shell **must** be added to the `SHELL` array in `sw.js` and the `CACHE` version bumped |

### Process: show before you build

For any **significant UI change** (new tab, new panel, new modal, revised layout), write a short plain-English description of what it will look like — or a rough ASCII/text mockup — and get Drew's approval **before writing the code**. Small tweaks (copy change, color adjustment, adding a badge) can go straight to code.
