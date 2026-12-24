# FIXES.md — VictoriaTracker

Log of issues found by overnight review and subsequently fixed.
Add a new entry each time you resolve a finding. The nightly reviewer reads this file and will not re-flag resolved items.

## Format

```
### YYYY-MM-DD — <short title>
**Finding:** <what the reviewer flagged and where>
**Fix:** <what was changed and why>
```

---

<!-- Add entries below this line -->

### 2026-12-24 — background particles redrew every frame
**Finding:** Overnight review 2026-12-21, M1. `initParticles()` in `web/ui/animations.js` ran unthrottled and called `getComputedStyle` every frame.
**Fix:** Draws are capped at about 30 a second, scaled by elapsed time so the drift speed is unchanged, skipped while `document.hidden`, and the colour is read once a second.

### 2026-12-24 — double taps in the shop and water card
**Finding:** Same pattern as the native review. Shop handlers in `web/ui/shop-ui.js` could run twice before the first save finished (two items, double stars, double redemption); `addWaterTap()` could celebrate the goal twice.
**Fix:** `once()` guard on the shop handlers; `addWaterTap()` reads its own total before awaiting the save.

### 2026-12-24 — seasonal event could be paid twice after an undo
**Finding:** Overnight review 2026-12-21, H1. `Core/weeklyReset.js` set `lastPaidCompletions` to `completions` at every reset, so undoing a paid completion lowered the paid marker and re-completing it later paid again.
**Fix:** The marker is now `Math.max(lastPaidCompletions, completions)`, so it never goes down within a year. The New Year reset in `completeEvent()` still zeroes both.

### 2026-07-07 — doRedeem ignored spendStars result (free token bug)
**Finding:** Overnight review 2026-06-29, H1. `web/ui/shop-ui.js` `doRedeem` awaited `spendStars(...)` but never checked its return value, so if the star balance dropped between opening the confirm sheet and confirming (e.g. another device redeemed/awarded in between), the spend silently no-op'd while the excuse/streak-reset/mark-off token was still granted for free.
**Fix:** `doRedeem` now captures `const ok = await spendStars(...)` and returns early (closing the confirm sheet, re-rendering the shop) without granting any token when `ok` is false.

### 2026-12-24 — perfect week judged through the viewed day
**Finding:** Native overnight review 2026-12-24, M5.
**Fix:** Perfect week is judged on the whole week, matching Native 1.3.4.

### 2026-12-24 — per-habit helpers rebuilt on every render
**Finding:** Overnight review 2026-12-21, M2. `web/ui/render.js` redeclared helpers and reparsed `mspCatCollapsed` inside the render loops.
**Fix:** Helpers are module-level; per-render values are computed once before the loops.

### 2026-12-24 — review 2026-12-21 Lows, L1 to L11
**Finding:** Eleven Low items in the 2026-12-21 overnight review.
**Fix:** L1 to L10 fixed in victoria-v59 (see `CHANGELOG.md`). L11 (daily-reminder interval) is left as it is on purpose: the reminder has to fire while the tab is hidden, so gating it on `document.hidden` would break it. Don't re-flag.
