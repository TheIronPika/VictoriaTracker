# CHANGELOG — VictoriaTracker (PWA)

The PWA's version is the service-worker cache key (`CACHE` in `sw.js`).
Newest first.

## victoria-v59 — 2026-12-24 — Review Lows

**What changed**
- `web/ui/animations.js`, `web/ui/lucky-draw.js`: when the confetti library didn't load (offline launch), celebrations are skipped. Before, they threw and the badge or lucky draw after them was lost.
- `web/ui/animations.js`: weather and UV handle missing fields.
- `web/ui/manage-ui.js`: both weekly report builders share one set of helpers and rows; section arrows redraw before the save finishes.
- `web/ui/history-ui.js`, `Core/history.js`: rows and weeks without a payout or total no longer show `$NaN` or win "best week".
- `Core/period.js` uses `startOfWeek()`; unused `calendarLoaded` / `weeklyPlansLoaded` flags and two unused imports removed; day pass clamp simplified.
- `Core/` changed: synced to Native 1.3.6.
- `sw.js`: cache `victoria-v58` → `victoria-v59`.

**Rollback:** revert this commit, bump `CACHE` to the next number, push `main`, then sync Core to Native.

## victoria-v58 — 2026-12-24 — Less repeated work on each redraw

**What changed**
- `web/ui/render.js`: the bubble helpers moved out of the per-card loop; today's index, the period start index and the Manage collapse state are worked out once per redraw. The page renders the same.
- `sw.js`: cache `victoria-v57` → `victoria-v58`.

**Rollback:** revert this commit, bump `CACHE` to the next number, push `main`.

— 2026-12-24 — Perfect week judged on the whole week

**What changed**
- `web/ui/animations.js` `checkPerfectWeek()`: a tap on an earlier day now judges the week's total, not the total up to that day. Same change in Native 1.3.4.
- `sw.js`: cache `victoria-v56` → `victoria-v57`.

**Rollback:** revert this commit, bump `CACHE` to the next number, push `main`.

## victoria-v56 — 2026-12-24 — Double taps save once, lighter background

**What changed**
- `web/ui/shop-ui.js`: `once()` guard on Redeem, Add Item, Award, and the token
  Grant and Revoke buttons. A second tap while the first is still saving is
  ignored. Before, a double tap on Redeem charged the stars twice.
- `web/ui/water-ui.js` `addWaterTap()`: only the tap that crosses the goal
  celebrates.
- `web/ui/animations.js` `initParticles()`: 30 draws a second instead of every
  frame, theme colour read once a second. Same drift speed on 60 and 120 Hz screens.
- `sw.js`: cache `victoria-v55` → `victoria-v56`.
- Web only: no `Core/` change, nothing to sync to Native (it has its own fix in 1.3.3).

**Rollback:** revert this commit, bump `CACHE` to the next number, push `main`.

## victoria-v55 — 2026-12-24 — Seasonal events can't be paid twice

**What changed**
- `Core/weeklyReset.js`: the paid marker on a seasonal event (`lastPaidCompletions`)
  no longer goes down at the Monday reset. Before, undoing a completion that was
  already paid lowered the marker at the next reset, and completing it again paid
  it a second time.
- `sw.js`: cache `victoria-v54` → `victoria-v55`.
- Synced to the native app (VictoriaTracker-Native 1.3.2).

**Rollback:** revert this commit, bump `CACHE` to the next number, push `main`; same revert in Native.

## victoria-v54 — 2026-12-11 — Category Low tier can pay stars

**What changed**
- `Core/category-payouts.js` `readReward()`: the category **Low** tier now pays
  **dollars + stars** (stars floored at 0). Debt stays dollars-only. Tokens
  (Rest Week / Day Pass / Fresh Start) stay Goal and Bonus only.
- `Core/weeklyReset.js`: comment only. The Monday reset already credited any
  `reward.stars > 0`, so Low stars now pay with the reason
  "<category> category — all at Low 📂" and land in the week's history snapshot.
- Manage > Category $ (`web/ui/manage-ui.js`, `index.html`): the Low row gains a ✨
  input; the help text says Low can add stars.
- `sw.js`: cache `victoria-v53` → `victoria-v54`.
- Synced to the native app (VictoriaTracker-Native 1.3.1).
- Config set with it: `system/category_config` → Personal and Sexual `low = { stars: 1 }`.

**Rollback**
1. Config: restore `Claude Projects/_backups/victoria/category_config-2026-12-11-pre-low-stars.json`
   to `system/category_config` (or clear the Low ✨ boxes for Personal and Sexual in
   Manage > Category $).
2. Code: rollback tag `pre-low-stars-2026-12-11`. Revert the "Category Low tier can pay
   stars" commit (`git revert <commit>`), bump `CACHE` in `sw.js` to the next number, and
   push `main`. Do the same in VictoriaTracker-Native (same tag name) and push `master`.
   Either step alone stops Low stars paying: old code ignores stars on Low, and with
   the config restored there is nothing to pay.
