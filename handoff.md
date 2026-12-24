# Handoff: Telugu Buff (telugu-wordle)

Read this first in a new session. Written 2026-12-24.

## What this is
- Repo: `sarangv/telugu-wordle` (private), deployed on Vercel at https://telugu-movie-buff.space. Daily Telugu-movie quiz branded "Telugu Buff".
- Clone it fresh (add via `add_repo`). The app is in `twordle/`, scripts in `scripts/`, workflows in `.github/workflows/`.
- `sarangv/twordle-deploy` (the session's default working dir) is an old 2022 repo. It is untouched, ignore it. This file only lives there so it can be opened.
- Everything below is pushed to `main`. Latest commit at handoff: `0349482`.

## Stack
Next.js 12.1.5 (pages router), React 18, Node 22, Vercel. Tests: `cd twordle && npm test` (88 tests, 2 skipped DB tests need `TEST_DATABASE_URL`).
Design system "Matinee" is in `DESIGN.md` (paper/ink/turmeric/kumkum/leaf; hard shadows; no gradients). `styles/globals.css` is the one stylesheet.

## Game architecture
- `lib/quizbuilder.js`: `createBuilder({movies, extras, plots, wiki, images})` gives `buildQuizData(line, seed)` and `buildOptions`. `line = index in movie array + 2`.
- Telugu daily puzzles come from `twordle/puzzles/queue.json` via `/api/puzzle` (Pacific date, `lib/pacific.js`; `PUZZLE_TEST_NOW` test override).
- Easy: title, oddFrame, year slider, director, actors, plot line. Hard: month, plotOrder, musicDirector, notInFilm or rightFrame, characters, length slider. Fallbacks: tagline, genres, rating.
- UI: `components/daily/{Game,Inputs,Reveal,Scenes,Timer,GameBoundary}.js`. Scoring: `lib/scoring.js`.
- Secret random page: password is only a salted scrypt hash in the repo. Never put the plaintext in the repo, build or tests.
- Telemetry on our own Postgres (`tb_players`, `tb_events`, `tb_plays`), `/admin/stats` and `/admin/player?id=`, behind `ADMIN_TOKEN`. Inert until the user connects Neon in Vercel and sets `ADMIN_TOKEN` + `POSTGRES_URL`, then redeploys. See `TELEMETRY.md`.

## Done this session
1. **Language data (Hindi, Tamil, Marathi, Gujarati).** `scripts/build-language-lists.mjs` uses Wikidata + English Wikipedia categories + IMDb rating files + TMDB. Output `twordle/movie-data/languages/<language>.json`. Counts: Hindi 200, Tamil 200, Marathi 200 (tail is low-vote, about 10 IMDb votes), Gujarati 81 (about 107 qualify at all).
2. **Packs.** `scripts/build-language-pack.mjs` + workflow `build-language-packs.yml` (one job per language) produce `<language>-pack.json` (extras, images, Wikipedia plots). Built and committed. Plots found: Hindi 200, Tamil 200, Marathi 187, Gujarati 74.
3. **Language endpoints, not linked in nav, `noindex`:** `/hindi`, `/tamil`, `/marathi`, `/gujarati` (`pages/[lang]/index.js`), API `/api/lang/<slug>/puzzle`. Code: `lib/languages.js` (registry), `lib/langPuzzle.js` (seeded no-repeat daily pick; day 0 is 2026-12-19), `lib/langPack.js` (loader). A film is eligible only if it has 3+ stills, or 1+ still plus a title card, and its two modes get 12 distinct question types. Eligible: Hindi 192, Tamil 188, Marathi 40, Gujarati 20, so Marathi and Gujarati repeat after 40 and 20 days.
   - Progress and history are namespaced by language (`twordle-daily-<lang>-...`, `twordle-daily-history-<lang>`). Telemetry sends `line: 0` for language games.
   - Mastheads in each script: Yatra One (Hindi, Marathi), Baloo Thambi 2 (Tamil), Shrikhand (Gujarati), subsetted woff2 in `public/fonts/`.
4. **Scoring and UI tweaks (latest):** month question now costs 10 points per month off (6 months off = 40). Plot-order picker shows bold numbered badges; reveal shows the correct order as the big number and a "you: N" tag per line.

## Open items / suggestions
- **Not linked yet.** The user wanted only links. Add nav buttons when they ask.
- Link-preview image and description on language pages still use the Telugu ones (only the og/twitter titles are overridden).
- Telemetry is not broken out by language yet (would need a `tb_plays.lang` column and dashboard filter).
- `language-data.test.mjs` asserts Hindi/Tamil/Marathi have exactly 200 films and Gujarati at least 20. Update if lists are rebuilt.
- Marathi and Gujarati would need more TMDB stills (or another image source) to grow the playable pool.
- IMDb dataset licence is non-commercial. Flag to the user if the site is monetised.
- Telugu today's puzzle was swapped to V earlier and seven queue days replaced for incomplete data. Check the queue runs far enough ahead before it empties.

## Standing rules from the user
- Never ask the user to paste secrets in chat. `TMDB_TOKEN` is only a GitHub Actions secret.
- Don't create PRs unless asked. The user has been happy with direct pushes to `main`.
- Commit trailers: `Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>` and `Claude-Session: https://claude.ai/code/session_01ED3C8d3LbNopefCYntnwKY`. No model names elsewhere in commits.
- Stop only test servers and databases you started.

## Sandbox notes
- Allowed extra hosts: `en.wikipedia.org`, `query.wikidata.org`, `datasets.imdbws.com`. `image.tmdb.org` is blocked here, so pictures never load in local browser tests.
- Node `fetch` needs `NODE_USE_ENV_PROXY=1`; `curl` works directly.
- Wikipedia is heavily rate-limited from the sandbox. Use the GitHub Actions workflows for bulk fetches (`gh api -X POST repos/sarangv/telugu-wordle/actions/workflows/<file>/dispatches -f ref=main`).
- Browser checks: Playwright is preinstalled (`require('playwright')`). Run `npx next build && npx next start -p <port>` in `twordle/`.
- A throwaway Postgres 16 exists for telemetry tests (data dir `/var/lib/postgresql/telemetry-test`, port 5544); it is stopped.
