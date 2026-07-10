# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A single static HTML "link-in-bio" page for Королюк А.С. (Korolyuk A.S.) — the kind of personal card service like Linktree. There is no build system, no package manager, and no server-side code: `index.html` is the entire site, self-contained with inline `<style>` and `<script>`.

## Files

- `index.html` — the whole site: markup, CSS, and JS all inline in one file.
- `photo.jpg` — the profile avatar shown in the circular avatar frame (`.av-img`). If missing/fails to load, the `onerror` handler falls back to a letter-avatar placeholder (`.av-ph`).

## Running / previewing

There's no build or dev server tooling in the repo. Just open `index.html` directly in a browser, or serve the directory statically, e.g.:

```
python3 -m http.server 8000
```

No lint, test, or build commands exist — don't invent npm scripts or config files unless the user asks for tooling to be added.

## Structure of index.html

- `:root` CSS variables define the color system: `--v/--v2/--v3` (violet), `--o/--o2/--o3` (orange), `--g/--g2/--g3` (green), plus `--bg`/`--bg2` background tones.
- Background is layered: a fixed grid overlay (`body::before`), a `<canvas id="bg">` particle animation (geometric shapes, dust, and scan lines driven by the `Geo`, `Dust`, and `ScanLine` classes in the inline `<script>`), radial `.glow` blobs, and a CRT-style scanline overlay (`body::after`).
- Page content is a single centered `.page` column: badge → avatar → name → role tagline → divider → link list → footer.
- Each contact method is a `.lc` ("link card") anchor with a modifier class (`c-ph`, `c-tg`, `c-ig`, `c-tt`, `c-wa`, `c-gm`) that sets the `--ac` accent color CSS variable used for hover glow/border effects. Each card contains an inline SVG icon (`.li`/`.is`), a label + detail text (`.lt` → `.ln`/`.ls`), and a chevron (`.la`).
- The canvas particle system runs continuously via `requestAnimationFrame` in the `loop()` function at the bottom of the script; it redraws `scans`, `geos`, and `dusts` arrays each frame.

## Conventions to follow when editing

- Keep everything in the single `index.html` file — don't split into separate CSS/JS files unless explicitly asked.
- Page text (name, role taglines, footer, labels) is in Ukrainian (`lang="uk"`); keep new user-facing text consistent with that unless told otherwise.
- When adding a new contact/link card, follow the existing `.lc` pattern: a new `c-xx` modifier class defining `--ac`, an inline SVG icon in `.li`, and `.ln`/`.ls` text — mirror an existing card (e.g. the WhatsApp or Telegram block) rather than introducing a new markup shape.
- Real personal contact info (phone number, email, social handles) is hardcoded directly in the HTML — treat edits to these as meaningful content changes, not placeholders.
