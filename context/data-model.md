# Data model and state

Part of the VictoriaTracker context. Routing lives in `AGENTS.md`. Paths are relative to the project root.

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
