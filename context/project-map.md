# Project map

Part of the VictoriaTracker context. Routing lives in `AGENTS.md`. Paths are relative to the project root.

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
