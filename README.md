# keyhon80.github.io

Live at https://keyhon80.github.io.

My portfolio: a space-explorer star map where each planet is a project, followed by plain, fast sections for anyone who just wants the facts. Hand-written HTML, CSS and canvas, with no framework, no build step and no trackers.

- `index.html`: hero star map (`assets/sky.js`), profile and toolkit, flight log (work and education), missions, clearances (certs, training, awards), CTF log, crew (leadership), contact with hover previews
- `assets/game.js`: Ship mode. Hover the sun (or press "Ship mode") and a ship launches over the page itself. It chases the pointer in any direction and fires on its own; hold the mouse to stop and aim, Space to boost. The page scrolls with the ship, enemies slide out from behind panels (`.panel` and `[data-spawn]` elements), and every few kills you level up and pick one of 12 upgrades. The ship evolves at levels 4, 8 and 12, and a Warden boss arrives every 5 levels. No assets and no network requests, so it works offline. The rules (`createGame`) have no DOM, so they can be balance-tested in Node. Calm by design: no screen shake or flashing, and fewer particles under `prefers-reduced-motion`.
- `assets/space.js`: the backdrop below the hero. Three star layers drift at different speeds as you scroll, with short faint streaks on a fast scroll, and a soft nebula eases to each section's colour. A thin progress line runs under the top bar. It only animates while the page moves and is static under `prefers-reduced-motion`.
- `resume.pdf`: public copy of the Word résumé (2 Dec 2026), with the phone number removed. It still shows the email.
- `carecompare/`: the CareCompare hackathon prototype, served at `/carecompare/` (source: https://github.com/keyhon80/Carecompare)
- `REVIEW_LOG.md`: daily review notes and the queue of next improvements
- `plan/`: read-only star chart of my public roadmap, rendered from `public-map.json` (`assets/plan.js`)
- `public-map.json`: exported from my private Command Center. It holds only nodes marked public, and for each one only the public title, branch, status, progress, position and public text.

## Design rules
- Animation is slow and optional. It stops when the hero is off screen or the tab is hidden, and it is fully static under `prefers-reduced-motion`.
- The canvas is decorative. The "Navigate" buttons and the sections below give the same content to keyboards, screen readers and recruiters skimming on a phone.
- All data from JSON goes into the DOM through `textContent`, never `innerHTML`.
- Project links (demos like `carecompare/` and source repos) open in a new tab, so the portfolio stays open behind them. Use `target="_blank" rel="noopener"`, a visible `&#8599;` and the hidden "(opens in a new tab)" text, like the CareCompare card.

## Before going public (checklist)
- [x] Add `resume.pdf` to the root (public copy, phone number removed)
- [x] Real links for LinkedIn, GitHub (keyhon80), Medium and TryHackMe (Keyhon)
- [ ] Optional: drop a profile photo in `assets/` for the LinkedIn hover preview (see the comment in `index.html`)
- [x] Fill in the Heads Up (Delta Challenge) and CareCompare descriptions
- [ ] Refresh `public-map.json` from the Command Center's "Public snapshot" button
- [ ] Run gitleaks over the full history: `gitleaks detect --source . --log-opts="--all"`
- [ ] Never link the Command Center artifact or include any of its private data

## Deploy: GitHub Pages
This repo is a GitHub Pages user site, so it is served at https://keyhon80.github.io straight from the root of `main`. There is no build step and no custom domain: push to `main` and the site updates within a minute or two.

1. Settings, then Pages: source is "Deploy from a branch", `main`, `/ (root)`.
2. Keep **Enforce HTTPS** ticked.
3. Don't add a `CNAME` file. It would move the site off keyhon80.github.io.

Other projects get their own repos and are linked from the Missions section. A small static demo can also live in a folder here, like `carecompare/`.

## Local preview
`npx http-server -c-1 .` from this folder, then open http://localhost:8080. (The `/plan` page fetches JSON, so opening the file directly won't work.)
