# Sticker Sheet Studio 🏷️

**Built:** May 20th, 2026 — Overnight Creative Build
**By:** Jack 🎰 (for Jake @ Inspired Design)

> Press-ready kiss-cut sticker sheets in your browser. Drop in artwork, dial in dimensions, ship a print-ready file.

## What it is

A single-file, dark-mode, mobile-friendly **sticker sheet layout tool** for designers and print shops.

You set:
- **Sheet size** — Letter, Tabloid, 12×18, 13×19, A4, A3, or fully custom
- **Sticker shape** — rounded rectangle, square, or circle
- **Sticker dimensions** + corner radius
- **Gutter** between stickers + **bleed** around each sticker
- **Margin** around the sheet
- **Quantity** (or 0 to fill the sheet)

Drop in one or more images and it auto-lays out the grid — centered, with optional bleed, cut lines, registration / crop marks, and a job-info strip.

## Why it's useful (not a novelty)

- **Real workflow at Inspired Design** — every sticker job needs ganging on a press sheet
- Tells you **how many fit per sheet**, **grid dimensions**, and **% waste** instantly
- One-click **PNG export at 300 DPI** (true physical inches) or **SVG** for Illustrator/PDF workflow
- **Print** straight from the browser — works as a quick proof
- **Everything runs locally** — artwork never leaves your machine
- Mix-mode: rotate through multiple uploaded designs so a sheet gangs different stickers together
- Library persists in `localStorage`; settings persist across reloads

## Output

| Format | Use case |
|---|---|
| **PNG 300 DPI** | Drop directly into a print queue or RIP |
| **SVG** | Open in Illustrator / Affinity / Inkscape for further refinement |
| **Print** | Quick desktop proof on your office printer |

Cut lines render in **magenta (#ff00aa)** — the industry convention for cut paths.

## Tech

- One `index.html`, ~1000 lines of vanilla JS + SVG
- No build, no deps, no tracking
- Works offline once loaded
- Touch + mouse + drag-drop friendly
- Saves your job spec to `localStorage` so a refresh doesn't blow away your layout

## Tomorrow's tweaks (if Jake likes it)

- True PDF export with vector cut paths (via PDF.js or pdf-lib)
- Multiple cut-line colors / layer separation for cutters (Roland, Graphtec, Cricut)
- "Snap to die" — load a known die size from a library
- Round/rounded-rect rotation per cell (random or sequential)
- "Pricing" pill that estimates job cost based on quantity & sheet count
