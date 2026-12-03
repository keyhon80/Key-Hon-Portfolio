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
- Left out the private workspace files (`CLAUDE.md`, `command-center/`, `vm/`, `docs/`) and `CNAME`. Key Hon decided the portfolio lives at https://keyhon80.github.io with no custom domain.
- `resume.pdf` rebuilt from the new Word résumé with the phone number removed. The only content change was the TryHackMe link (now `Keyhon`).
- Filled both `TODO(Key)` cards: CareCompare (description, link to `/carecompare/`, source) and Delta, renamed to Heads Up (road-safety computer vision minigame, Delta Challenge 2026). Added the paper-trading risk gate and audit trail to Meridian.

**Next queued:**
1. Sharing: `og:image`, `og:url`, canonical URL and a Twitter card. No share image exists yet.
2. Accessibility pass on the space theme: text contrast on panels, focus order around ship mode, and reduced-motion check.
3. Performance: self-host or trim the three Google Fonts families, and lazy-start `game.js` only when ship mode is entered.

## 2026-12-03

**Reviewed:** the space-theme site on `main` (index, `plan/`, `assets/`). The live URL could not be fetched from the review environment, so the review used `main`, which GitHub Pages serves. No secrets found. Every `target="_blank"` link has `rel="noopener"`. Headings are in order and the skip link works.

**Top issues seen:**
1. (Fixed) Sharing: no `og:image`, `og:url`, canonical URL or Twitter card. Pasting the link into LinkedIn, Telegram or WhatsApp showed a text-only preview with no picture. `plan/` had no Open Graph tags at all.
2. Contrast: `--dim` (#6b7594) is 4.32:1 on the page background and 3.92:1 on panels, under the 4.5:1 WCAG AA minimum. It is used for the footer and the small labels on the contact cards.
3. Performance: three Google Fonts families load on every page, and `game.js` (945 lines) loads even when ship mode is never opened.

**Changed:**
- Added `assets/og-card.jpg` (1200x630, 59 KB): a share card in the site's space style with his name, one-line pitch and URL. Only facts already on the site.
- `index.html` and `plan/index.html`: canonical URL, `og:url`, `og:site_name`, `og:image` with size and alt text, and `twitter:card` set to `summary_large_image`. `plan/` also gets its own `og:title` and `og:description`.
- Why: recruiters mostly meet the site as a link in a message or a LinkedIn post. A large preview card with a name and pitch gets more clicks than a bare URL.

**Next queued:**
1. Contrast fix: lighten `--dim` to pass 4.5:1 on panels, and recheck badge and tag colours.
2. Performance: load `game.js` only when ship mode is entered, and trim the Google Fonts request.
3. Accessibility pass on ship mode and the hero console: keyboard order, Escape to exit, reduced motion.
