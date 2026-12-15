# UI styling reference

Part of the VictoriaTracker context. Routing lives in `AGENTS.md`. Paths are relative to the project root.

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
