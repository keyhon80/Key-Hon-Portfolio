# Review log

Daily site reviews. Each entry lives on a `review/YYYY-MM-DD` branch until Key Hon squash-merges it.

## 2026-12-02

**Reviewed:** live site https://keyhon80.github.io and the repo. The root still served the CareCompare prototype, so a visitor (or recruiter) saw a hackathon app with `noindex`, not a portfolio. No name, no about, no links to other work. No secrets found. CareCompare's external links already use `rel="noopener"`.

**Changed:**
- Moved CareCompare (`index.html`, `README.md`, `screenshots/`) into `carecompare/`. It has no local relative links except the README screenshots, which moved with it, so it works unchanged at `/carecompare/`.
- Added a first portfolio `index.html`: hero, about, three project cards (CareCompare links to `/carecompare/`), contact. Includes title, meta description, favicon, skip link, visible focus, dark mode, and a single `h1` with ordered headings.
- Added a short root `README.md`.
- Why: the domain is the first thing a recruiter clicks. It should say who Key Hon is in five seconds.

**Contact TODOs:** LinkedIn, Medium, email and resume PDF are placeholders (HTML comment in the Contact section) until Key Hon supplies them.

**Next queued:**
1. CTF profile section: CDDC 2024 finalist, TISC 2026 Level 4, CDDC and GreyCTF 2026, TryHackMe Level 12, focus areas.
2. Fill out projects: add FlowState Bot and Heads Up, and an achievements list (MuleRun Ideathon 4th of 18, SMUX Skating).
3. SEO and sharing: Open Graph and Twitter card tags, canonical URL, a share image.

## 2026-12-02 (second pass, with Key Hon's site files)

**Context:** Key Hon shared his space-theme portfolio (from a private workspace zip) and an updated résumé (2 Dec 2026). He will commit and push this himself, so it was prepared as files, not pushed.

**Changed:**
- Replaced the placeholder homepage with his site: `index.html`, `assets/`, `plan/`, `public-map.json`, `.nojekyll`, `.gitignore`, `README.md`. CareCompare stays at `carecompare/`.
- Left out the private workspace files (`CLAUDE.md`, `command-center/`, `vm/`, `docs/`) and `CNAME`, because a CNAME before the DNS is ready would point the site at a domain that doesn't resolve yet.
- `resume.pdf` rebuilt from the new Word résumé with the phone number removed. The only content change was the TryHackMe link (now `Keyhon`).
- Filled both `TODO(Key)` cards: CareCompare (description, link to `/carecompare/`, source) and Delta, renamed to Heads Up (road-safety computer vision minigame, Delta Challenge 2026). Added the paper-trading risk gate and audit trail to Meridian.

**Next queued:**
1. Sharing: `og:image`, `og:url`, canonical URL and a Twitter card. No share image exists yet.
2. Accessibility pass on the space theme: text contrast on panels, focus order around ship mode, and reduced-motion check.
3. Performance: self-host or trim the three Google Fonts families, and lazy-start `game.js` only when ship mode is entered.
