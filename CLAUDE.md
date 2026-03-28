# CLAUDE.md

## Project Overview

This repository contains a single-page interactive presentation on **"Designing for the Trigger: Buyer-Initiated Growth"** — a research synthesis on how organizations operationalize Category Entry Points (CEPs) and buyer-initiated moments to drive revenue.

The project is a static HTML document with no build system, no package manager, and no server-side code.

## Repository Structure

```
Category-Entry-Points/
├── Visual          # Main HTML presentation file (single-page app)
├── CLAUDE.md       # This file
└── .git/
```

- **`Visual`** — The sole source file. A self-contained HTML document (~594 lines) with embedded CSS and JavaScript.

## Tech Stack & Dependencies

All dependencies are loaded via CDN at runtime. There is no `package.json` or local dependency installation.

| Dependency | Purpose | CDN |
|---|---|---|
| Tailwind CSS v3 | Utility-first CSS framework | `cdn.tailwindcss.com` |
| Chart.js | Interactive chart rendering | `cdn.jsdelivr.net/npm/chart.js` |
| Inter (Google Fonts) | Typography (weights: 300, 400, 600, 700) | `fonts.googleapis.com` |

## How to Run

Open the `Visual` file in any modern web browser. No build step, no install, no server required.

## Code Architecture

The `Visual` file follows this structure:

1. **`<head>`** — Meta tags, CDN imports, embedded `<style>` block with custom CSS
2. **`<body>`** — Semantic HTML sections using Tailwind utility classes
   - Hero header
   - 6 content sections (each with a distinct accent color)
   - Footer
3. **`<script>`** — Chart.js configuration and 4 chart instances:
   - Doughnut chart (95-5 Rule)
   - Radar chart (B2C vs B2B maturity)
   - Bubble chart (Trigger priority mapping)
   - Grouped bar chart (Metric evolution)

## Design Conventions

- **Layout**: 12-column responsive grid (`md:` and `lg:` Tailwind breakpoints)
- **Cards**: Glassmorphism style (`.card-glass` with `backdrop-blur`)
- **Color palette**:
  - Background: deep navy `#0f172a`
  - Cyan accent: `#22d3ee`
  - Purple accent: `#a78bfa`
  - Orange accent: `#fb923c`
  - Emerald and pink accents for specific sections
- **Naming**: Chart canvas IDs use camelCase (`marketChart`, `maturityRadar`, `triggerBubbleChart`, `metricBarChart`)
- **Custom CSS classes**: `.card-glass`, `.chart-container`, `.text-accent-cyan`, `.text-accent-purple`, `.text-accent-orange`

## Development Guidelines

- This is a static HTML file — edit `Visual` directly.
- Tailwind classes are applied inline via utility-first approach; avoid adding a separate CSS file unless the project grows significantly.
- Chart.js instances are configured in the `<script>` block at the bottom of the file. A shared `splitLabel()` helper handles text wrapping in chart labels.
- When adding new sections, follow the existing pattern: wrap content in a `<section>` with a unique accent color and use `.card-glass` for content cards.
- Keep all dependencies on CDN unless a build system is introduced.

## Testing

No automated testing infrastructure exists. Manual verification is done by opening `Visual` in a browser and checking:
- All 4 charts render correctly
- Responsive layout works on mobile and desktop viewports
- CDN resources load without errors (check browser console)

## CI/CD

No CI/CD pipelines are configured.

## Git Conventions

- **Main branch**: `main`
- **Commit style**: Descriptive imperative messages (e.g., "Add HTML structure for buyer-initiated growth presentation")
- **Author config**: Standard git user/email configuration
