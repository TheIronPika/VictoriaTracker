---
date: 2026-12-24
version: victoria-v58
---

## Less repeated work on each redraw (victoria-v58)

Drew: "fix the web app redraw item"

- Helpers and per-render values moved out of the loops in `web/ui/render.js`.
- Checked by rendering the old and new modules in Node with a fake DOM and made-up habits, seven days, with and without a period: identical output.
