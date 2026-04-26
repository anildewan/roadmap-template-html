# Roadmap Template (HTML)

A single-file interactive HTML template for visualizing a phased product roadmap (**Now / Next / Later**), with per-phase epics, color-coded parameter blocks, and gates anchored between phase columns.

## What's here

- `index.html` — the entire artifact: HTML, CSS, vanilla JS, and the roadmap data as embedded JSON. No build step, no dependencies, no framework.

## Use

1. Open `index.html` in any modern browser, or serve it from any static file server.
2. Edit the JSON block at the top of the file (look for `<script type="application/json" id="roadmap-data">`) to update content. Refresh to see changes.
3. Use **Print / PDF** in the toolbar to export a printable copy.
4. Use **Export JSON** to download the current roadmap data.

## Data model

Each roadmap has:

- `phases[]` — each with `horizon` (`now` | `next` | `later`), a `timeline` (array of month or quarter labels), `epics[]` (each with a title, optional grouped "actor can:" bullets, and an optional chip color), and four parameter arrays: `integrations`, `discovery`, `decisions`, `risks`.
- `gates[]` — each anchored between two phase columns via `col` (1-based phase index after which the gate sits), with a `title` and `bullets`.

See the JSON inside `index.html` for a complete example.

## Accessibility

The template targets **WCAG 2.0 AA** — semantic headings, labelled regions, keyboard-reachable actions, visible focus, contrast-checked palette, decorative elements marked `aria-hidden`.

## Deployment

Fully self-contained — any static host works (Netlify, Vercel, GitHub Pages, S3 + CloudFront, etc.). No build configuration needed.
