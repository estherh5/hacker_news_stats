# Roadmap

Committed doc, not scratch. Kept current by hand as work ships.
**Shipped** = live in production. **Next** = intended, not promised.
**Declined** = decided against, with the reason, so it doesn't get re-proposed.

## Shipped

- **2026-10 — Critique P2s: latest snapshot, post-type counts, palette bars, shareable periods.** Under the period note, "Latest snapshot Oct 28, 8:21 AM" from hacker_news_scrape's new `/api/hacker_news/last_scrape`; `checkForNewScrape` in `src/main.js` re-checks on every period pick and when the tab comes back into view, and a newer snapshot drops the session's kept periods and reloads the one on screen. Post types are four counts (`displayPostTypes`, zeros included) instead of a 89:1 pie. Bars are violet on the phone's yellow and cyan on violet, counts past each bar on the ground, no gridlines. The period lives in `?period=` and a reload or shared link opens on it. Contraction halves (`re`, `ve`, `doesn`, `us`) are gone from the word cloud, filtered in the scraper's word queries.
- **2026-10 — Whole-app critique + audit; live data again.** impeccable 18/40 → **31/40**, 2026-10-28 (snapshots in `.impeccable/critique/`). The P0 and P1s are fixed: periods are an `aria-pressed` group with 44px targets and focus rings, every panel ends in its chart, an empty message or Try again, a stale response can't overwrite a newer period, phone contrast is fixed, and the bubble chart starts at 0 with only the five users on its axis. With the scraper running hourly again (hacker_news_scrape), the archive note is gone and the page opens on past day under "From hourly snapshots of the Hacker News front page." Charts explain themselves (horizontal bars with whole titles, axis titles, bubble-size subtitle), sit in a 2x2 grid at 900px+, and live in a `<main>` with presentation-role layout tables and Highcharts' accessibility module. A panel drawn from the saved copy after a failed fetch says so, with Try again.
- **2026-10 — Sign out stays in the open menu until it lands.** The vanilla fleet kit in `src/fleet/` now holds the panel open on "Signing out…" with a spinner while the logout request runs, instead of closing it before the label could show.
- **2026-10 — Signed-in state carries over from the rest of Crystal Prism.** The menu showed signed out for everyone, because it looked for a token in this origin's `localStorage` that the account site stopped writing when sessions became the API's `cp_session` cookie. Decided 2026-10-12: join that cookie session, not a `.crystalprism.io` cookie or a token hand-off (the first sends the cookie to every fleet subdomain; the second brings back script-readable tokens). `checkIfLoggedIn` in `src/main.js` now sends a credentialed `GET /api/user/verify`, and Sign out sends `POST /api/logout`, reads "Signing out…" while it runs, then lands on `account.crystalprism.io/sign-in/?signed-out`. Both requests give up after 4s. An unreachable API still shows the cached username. Needed `hn-stats.crystalprism.io` in api.crystalprism.io's `user.ALLOWED_ORIGINS` (4df3a0a).

- **2026-10 — Fleet apps + account menu and footer.** The hand-ported site menu (top-left) and the profile / My Account / Sign In links are gone; the fleet kit's apps menu sits at the header's trailing end, listing every live app from `crystalprism.io/apps.json` (bundled fallback on failure). Its rows follow the existing Crystal Prism session check: signed in shows the username, Settings (My Account) and Sign out; signed out shows Sign in. The kit footer replaces the static copyright line. Vanilla kit copied byte-identical into `src/fleet/`; tokens in `src/style.scss`.

## Next

- [from 2027-01-11] **Upgrade sass to 2.** Held 2026-12-21 (Dependabot PR #64): `npm ci` stops on a version conflict because vite (8.4.5, the newest) accepts only sass `^1.70.0`. With that check skipped, the build and all 50 tests pass on sass 2.1.0, so only vite's limit is in the way. Recheck `npm view vite peerDependencies.sass`; once it allows 2, run `npm install -D sass@2`, build, test and push. Dependabot no longer offers this major: `.github/dependabot.yml` ignores sass majors since 2026-12-22 (the comment-based ignore did not take), so drop that entry in the same commit as the upgrade. **Model: Sonnet 5.5, low effort.** One version bump once the cap lifts.

## Declined

## Open questions
