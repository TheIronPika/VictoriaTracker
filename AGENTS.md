# VictoriaTracker — Claude Code Guidelines

**One-liner:** A personalized PWA habit tracker for Victoria that pays out real money weekly, runs entirely on GitHub Pages + Firebase, and resets itself every Monday via GitHub Actions.

## Where to go

| If you're working on | Read |
|---|---|
| Branches, commits, merging, rolling back | `context/git-workflow.md` |
| Running locally, deploying, the manual weekly reset | `context/stack-and-runtime.md` |
| Finding a file or module in `Core/` or `web/` | `context/project-map.md` |
| Firestore documents, state fields, localStorage | `context/data-model.md` |
| Firebase, Pages, GitHub Actions, weather, Google Calendar | `context/external-services.md` |
| Any UI change | `context/ui-styling.md` |
| Anything non-obvious (read before editing a feature) | `context/gotchas.md` |
| Past changes | `notes/_index.md`, `CHANGELOG.md`, `FIXES.md` |

## Always

- Use a feature branch. Never commit directly to `main`. A push to `main` deploys to Victoria in about 30 seconds.
- `Core/` is the source of truth for the native app too. After a `Core/` change, the native repo needs `scripts/sync-core-from-pwa.mjs`.
- A new app-shell file goes in the `SHELL` array in `sw.js`, and `CACHE` gets bumped.
- Take tier and overflow colors from `Core/config.js`. Never hardcode them.
- Show a mockup and get Drew's approval before any significant UI change.
- The repo and this site are public. Never commit secrets.

## When you finish a change

1. Bump `CACHE` in `sw.js` if shell files changed, and add a `CHANGELOG.md` entry.
2. If it fixes an overnight-review finding, add a `FIXES.md` entry.
3. Add one file under `notes/` from `notes/_template.md`, then run `python tools/build_notes_index.py`.
4. If a rule or fact changed, update the matching `context/` file, not this one.

## Layout

```
AGENTS.md            ← this router (CLAUDE.md is the one-line pointer @AGENTS.md)
context/             ← one topic per file, loaded only when the table above sends you there
notes/               ← one file per change + generated _index.md
tools/               ← build_notes_index.py
CHANGELOG.md, FIXES.md ← unchanged; the overnight reviewer reads FIXES.md
```
