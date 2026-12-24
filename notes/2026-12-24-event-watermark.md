---
date: 2026-12-24
version: victoria-v55
---

## Seasonal events can't be paid twice (victoria-v55)

Drew: "deploy the tracker fixes please"

- `Core/weeklyReset.js`: `lastPaidCompletions` never goes down at the Monday reset. Overnight review 2026-12-21, H1.
- Checked by running the real reset with a fake `io` through pay, undo, reset, re-complete, reset: old code pays twice, new code once.
- Limit: undoing a paid completion does not take the money back. That is unchanged.
