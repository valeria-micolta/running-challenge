# Run Club - Sticker Reward Chart

A mobile-first running habit tracker designed as a retro sticker reward chart. Built to prepare for a race on April 26, 2026, tracking every run from February 16 to race day.

## What It Does

- **Sticker chart** — 10 weeks laid out as rows (Mon-Sun). Tap any day to log a run with distance (km) and duration (minutes). A sticker appears on the cell.
- **Weekly prizes** — Complete 3+ runs in a week to unlock a claimable prize. Deleting a run revokes the prize if the week drops below 3.
- **Race day** — April 26 is highlighted with a golden glow and checkered flag.
- **Stats dashboard** — Tracks total runs, kilometers, time, and prizes earned.
- **Data persistence** — All entries are saved in `localStorage`. No account needed, works offline.

## How to Run Locally

1. Clone the repo:
   ```
   git clone https://github.com/valeria-micolta/running-challenge.git
   ```
2. Open `index.html` in your browser:
   ```
   open index.html
   ```

That's it. No dependencies, no build step, no server required.

## Tech Stack

- **HTML5 + CSS3 + Vanilla JavaScript** — single file, zero dependencies
- **Google Fonts** — Ranchers (titles), Poppins (body text)
- **localStorage** — client-side data persistence
- **Emoji** — cross-platform sticker icons with CSS neon glow effects

## Design

80s / Lisa Frank retro aesthetic with neon pink, cyan, purple, and gold on a dark starfield background. Mobile-first responsive layout with breakpoints at 360px, 400px, 500px, 700px, and 900px.
