# Run Club Sticker Chart — Project Plan

## 1. Recommended Tech Stack

### Frontend
| Layer | Choice | Why |
|-------|--------|-----|
| **Markup / Structure** | HTML5 | Semantic, zero-config, universal browser support |
| **Styling** | Vanilla CSS3 | CSS Grid, Flexbox, custom properties, gradients, and `@keyframes` cover every visual need — no preprocessor or utility framework required for a single-view app |
| **Logic** | Vanilla JavaScript (ES6+) | DOM manipulation, localStorage, date math — all native. No framework overhead for a single-page, single-component app |
| **Fonts** | Google Fonts (Fredoka One, Righteous, Nunito) | Free, CDN-hosted retro/bold typefaces that nail the 80s Lisa Frank aesthetic |
| **Icons / Graphics** | Native emoji + CSS effects | Emoji are cross-platform, colorful, and require zero asset loading. CSS `filter: drop-shadow` and gradients add the neon glow |

### Storage
| Layer | Choice | Why |
|-------|--------|-----|
| **Persistence** | `localStorage` | Perfect for this scope — max 70 day entries + 10 prize flags. No auth, no server, no database needed. Data survives browser refreshes and sessions |

### Hosting / Distribution
| Layer | Choice | Why |
|-------|--------|-----|
| **Deployment** | Static file (open locally) or GitHub Pages | Single HTML file — just double-click to run. Optionally deploy to GitHub Pages for mobile access from any device |

### What was considered and rejected
| Option | Why rejected |
|--------|-------------|
| **React / Vue / Svelte** | Massive overkill for one view with ~70 interactive cells. Adds build step, node_modules, and complexity with zero benefit |
| **Tailwind CSS** | Requires build tooling (PostCSS). The app has ~200 lines of CSS — a utility framework adds indirection without saving effort |
| **Firebase / Supabase** | No multi-user or cross-device sync needed. localStorage is simpler and works offline |
| **Canvas / SVG for stickers** | Emoji are already colorful and high-res on all platforms. Custom SVG stickers would look better but triple the development effort |
| **PWA / Service Worker** | Nice-to-have for offline mobile, but the app already works offline as a static file. Could be a future enhancement |

---

## 2. File Structure

```
running-challenge/
├── index.html          # The entire app — HTML + CSS + JS in one file
├── plan.md             # This plan document
└── README.md           # (optional, only if sharing/deploying)
```

### Why a single file?
- **Zero friction**: no `npm install`, no build step, no server — just open the file
- **Portable**: email it, put it on a USB stick, host it anywhere
- **Maintainable**: at ~1000 lines total (CSS + JS + HTML), a single file is easy to navigate with ctrl+F
- **No dependency rot**: nothing to update, nothing to break

### When to split (future thresholds)
If the app grows beyond these, consider splitting:
- **> 2000 lines**: extract CSS to `styles.css` and JS to `app.js`
- **Custom assets**: if emoji are replaced with SVG/PNG stickers, add an `assets/` folder
- **Multiple pages**: if adding a settings page or history view, introduce a simple file structure

---

## 3. Design Considerations

### Visual Identity — 80s / Lisa Frank / Retro
- **Color palette**: neon pink (`#ff6ec7`), cyan (`#00ffff`), purple (`#b16eff`), gold (`#ffe66d`), lime (`#7dff6e`) on deep dark purple/blue backgrounds
- **Gradients everywhere**: rainbow text gradients, gradient borders (via `mask-composite`), glowing box shadows
- **Typography**: thick, rounded, playful fonts (Fredoka One for headings, Righteous for labels)
- **Starfield background**: subtle twinkling radial gradients on `body::before`
- **Neon glow effects**: `filter: drop-shadow` on emoji, `box-shadow` with color spread on cells and race day

### Sticker Reward Chart Metaphor
- Each day cell = a blank sticker spot (dashed border, transparent)
- Adding a run = "placing a sticker" (pop animation, rainbow gradient border, emoji icon)
- Sticker selection is deterministic per date (hash-based) so the same day always shows the same sticker
- The chart reads like a physical reward card: rows are weeks, columns are days

### Race Day Treatment
- April 26 cell has a persistent golden glow animation (`raceGlow` keyframes)
- Shows a checkered flag emoji and "RACE DAY" label when no entry exists
- Gold border distinguishes it from regular cells at a glance

### Prize System UX
- Prize column on the right edge of each week row
- Shows progress (`0/3`, `1/3`, `2/3`) when under threshold
- Pulses with animation when claimable (3+ stickers)
- Turns to a star when claimed
- **Revokes automatically** if stickers are deleted and count drops below 3

### Responsive Strategy
| Breakpoint | Target | Layout approach |
|------------|--------|----------------|
| **> 768px** | Desktop / landscape tablet | Full 7-column grid, all details visible |
| **481–768px** | Portrait tablet | Slightly compressed cells, smaller fonts |
| **361–480px** | Standard phones | 2x2 stats grid, single-letter day headers, hide sticker detail text, compact cells |
| **≤ 360px** | Small phones (SE, older Android) | Further size reductions, minimal labels |

### Touch UX
- `touch-action: manipulation` prevents double-tap zoom
- `-webkit-tap-highlight-color: transparent` removes blue flash
- `:active` state gives tactile press feedback
- Modal inputs use `font-size: 16px` to prevent iOS Safari auto-zoom
- Modals close on overlay tap and Escape key

### Accessibility
- Color is not the only indicator — shapes (dashed vs solid borders), text labels, and emoji all reinforce state
- High contrast: bright colors on dark backgrounds
- Keyboard support: Escape to close modals, Enter to submit

---

## 4. Step-by-Step Implementation Plan

### Phase 1: Core Chart Structure
1. **Set up HTML skeleton** — container, header, stats bar, chart area, legend, modals
2. **Define date constants** — `START_DATE` (Feb 16, Mon), `END_DATE` (Apr 26, Sun), `RACE_DATE`
3. **Generate week data** — `getWeeks()` function that produces 10 arrays of 7 day objects (Mon–Sun), with `null` for out-of-range slots
4. **Render the grid** — `buildChart()` iterates weeks, creates week rows with day cells, applies `.empty` class to null days
5. **Style the grid** — CSS Grid/Flexbox layout, dashed borders for empty spots, day number labels

### Phase 2: Sticker Entry System
6. **Build entry modal** — overlay + form with km input, minutes input, save/cancel buttons
7. **Wire click handlers** — clicking a day cell opens the modal, pre-fills if entry exists
8. **Save to localStorage** — on save, write `{ km, minutes }` to `data[dateKey]`, call `buildChart()`
9. **Display stickers** — if entry exists, show emoji (hash-based selection), gradient border, pop animation
10. **Show run details** — display `Xkm · Ym` text below the sticker icon
11. **Edit existing entries** — re-open modal with pre-filled values, show delete button
12. **Delete entries** — remove from data, revoke prize if week drops below 3, re-render

### Phase 3: Prize System
13. **Add prize column** — one button per week row on the right edge
14. **Track sticker count per week** — count entries during `buildChart()` render loop
15. **Show progress** — display `N/3` when under threshold
16. **Enable claiming** — when count ≥ 3, show pulsing gift button, open prize modal on click
17. **Claim and persist** — write `prize_week_X: true` to data, show star icon
18. **Revoke on delete** — `deleteEntry()` checks if the affected week drops below 3 stickers and removes the prize flag

### Phase 4: Race Day & Special States
19. **Mark race day** — add `.race-day` class to Apr 26 cell, golden glow animation
20. **Race day content** — show checkered flag emoji and "RACE DAY" label when no entry
21. **Today marker** — add `.is-today` class with cyan inner border and bold day number
22. **Stats bar** — count total runs, km, time, prizes from data on each render

### Phase 5: Visual Polish — 80s / Lisa Frank Aesthetic
23. **Apply color palette** — neon gradients on headings, borders, buttons
24. **Starfield background** — `body::before` with radial gradients and twinkle animation
25. **Typography** — load Google Fonts (Fredoka One, Righteous, Nunito), apply to elements
26. **Glow effects** — `drop-shadow` filters on stickers, `box-shadow` on hover states
27. **Animations** — `stickerPop` for new stickers, `prizePulse` for claimable prizes, `raceGlow` for race day

### Phase 6: Mobile Responsiveness
28. **Tablet breakpoint (≤ 768px)** — proportionally scale fonts, padding, cell sizes
29. **Mobile breakpoint (≤ 480px)** — 2x2 stats grid, single-letter day headers, hide sticker text, compact cells
30. **Small phone breakpoint (≤ 360px)** — further reductions for narrow screens
31. **Touch UX** — `touch-action: manipulation`, active states, 16px input font
32. **Resize handler** — debounced `window.resize` listener to rebuild chart (for orientation changes and responsive day header text)

### Phase 7: Data Integrity & Edge Cases
33. **Input validation** — reject zero/negative/empty values, highlight invalid fields in red
34. **Consistent date keys** — use `toISOString().split('T')[0]` to avoid timezone issues
35. **Prize consistency** — always recount stickers before showing prize state (no stale cache)
36. **Modal dismissal** — close on overlay click, Escape key, and Cancel button
37. **Enter to submit** — keyboard shortcut for quick entry

---

### Status

| Phase | Status |
|-------|--------|
| Phase 1: Core Chart Structure | Done |
| Phase 2: Sticker Entry System | Done |
| Phase 3: Prize System | Done |
| Phase 4: Race Day & Special States | Done |
| Phase 5: Visual Polish | Done |
| Phase 6: Mobile Responsiveness | Done |
| Phase 7: Data Integrity & Edge Cases | Done |
