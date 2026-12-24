# Telugu Buff v3: "Deep Cut" plan

Written 2026-12-24. Telugu only. The code would go in `sarangv/telugu-wordle`. Nothing has been built yet.

## 1. How krillion works

I loaded the site and played one prompt, "Name a chewy candy".

- **A day:** 7 prompts, the same for everyone, 25 seconds each. One dive per day.
- **Flow:** title screen, then the prompt card, a short "clock starts in" countdown, a text box with a round timer and a DIVE button, the answer sinking, the tier, and DESCEND to the next prompt.
- **Points:** 1 point is 10 m of depth.

| Tier | Points | Their description |
|---|---|---|
| Plankton | 10 | The answer everyone blurts out |
| Too Clever | 15 | A famously "obscure" pick |
| Schooler | 30 | Solid |
| Rare | 60 | Genuinely uncommon |
| Deep Cut | 85 | |
| One in a Krillion | 100 | The chosen gem |

- **Look:** pixel font (VT323), sky at the top and darkening water below, a depth ruler on the right, fish and seaweed, tier lines you sink past, sound effects. The answer drops as a tag with bubbles, then the tier name appears.
- **Answer sets** (their FAQ): merged from dictionaries, wikis and encyclopedias. Rarity comes from how often a word or name is used, or from an LLM plus a manual pass. The top "gem" is also picked for fun.
- **Server side:** the page gets only the prompts. Each guess is sent to the server, which replies with a tier or with a suggested correction.

### Autocorrect

I saw this: `starburts` came back as `"starburts" → "Starburst"`, "submit again to confirm or edit". It costs nothing until you confirm.

The exact rules below come from a [player's reverse-engineering](https://parv.bearblog.dev/krillion/). They are inferred, not official.

- Lowercase, ignore spaces and a leading "The", drop a trailing "s".
- Typos allowed by typed length: none up to 4 letters, 1 for 5 to 7, 2 for 8 or more.
- Matches whole answers and their aliases, including first names for people.
- Wrong guesses cost only time.

Its weakness: generous aliases let people type a common first name and get upgraded to an obscure answer. The FAQ admits odd matches happen.

## 2. Format

**Recommendation: 6 rounds a day, each with its own film or person and its own question type.**

One film for all six rounds means one weak film ruins the day, and the questions leak each other's answers. A "one film" theme day can be a special later.

**Three levels, using your three faces.** Today they are still photos with CSS animation; the repo has no GIFs. GIFs can be dropped in at the same paths.

| Face | Suggested name | Meaning | Points | Sink |
|---|---|---|---|---|
| red | **Mass** | what everyone says | 30 | shallow |
| yellow | **Class** | a film fan's answer | 60 | middle |
| green | **Cult** | deep cut | 100 | bottom |

A wrong or unlisted answer is not a level. The box shakes and you try again until the timer ends; then it scores 0.

## 3. The 10 questions

| # | Question (anchor shown) | Answer set | Data today |
|---|---|---|---|
| 1 | Name another film with **this actor** (still + name) | 15 to 150 | Partial: only films in our list. Full filmography needs TMDB |
| 2 | Name a **song** from this film | 4 to 8 | **Missing** |
| 3 | Name a **character** from this film (still) | 5 to 15 | Mostly there |
| 4 | Name **another actor** in this film (still) | 10 to 30 | Have top 15 cast; fuller cast from TMDB |
| 5 | Name another film by **this director** | 5 to 25 | Partial, as #1 |
| 6 | Name a film with music by **this composer** | 20 to 100+ | Partial, as #1 |
| 7 | Name someone who worked **behind the camera** | 5 to 10 | Have |
| 8 | Name another Telugu film from **the same year** (still) | 100+ | Have our list; widen it |
| 9 | Name a film song sung by **this singer** | 50+ | **Missing** |
| 10 | Name a **[genre]** film from **[decade]** | 30+ | Have |

Each day draws 6 of the 10 and never repeats an anchor. A question runs only if its anchor is famous enough to be answerable and has enough answers.

For #1, a still alone does not say which actor we mean, so the name has to be on screen.

### What the data check found

- 857 films listed; 623 are trusted Telugu matches on TMDB.
- **Characters:** 498 of those 623 have 3 or more usable names; 374 have 6 or more.
- **Actors and composers:** 39 lead actors have 10 or more films in our list. Devi Sri Prasad and Mani Sharma have 66 each.
- **Songs:** we have none. In a rough sample from iTunes India, 11 of 16 films that returned a response had 3 or more songs (8 other lookups were rate-limited). "V" and "C/o Kancharapalem" showed none, so matching needs work and a fallback.

### Where to get the missing data

| Need | Source | Notes |
|---|---|---|
| Filmographies, full cast, crew | TMDB person and movie credits | Runs in GitHub Actions, where `TMDB_TOKEN` already lives |
| Song titles, singers | iTunes Search API (primary) | Free, no key, about 20 requests a minute |
| Song titles, lyricists (gap filler) | Wikipedia soundtrack tables | Heavily rate-limited from here; use Actions. Coverage not yet measured |
| Fame of films and people | IMDb rating files; Wikipedia pageviews | IMDb data is non-commercial only |
| Song fame | YouTube view counts (optional) | Needs a Google API key; 100 searches a day by default; check their rules on storing counts |
| Aliases | TMDB alternative titles, Wikidata, a hand-kept file | |

Not useful: Spotify no longer returns a popularity score to new apps, JioSaavn has no official API, and Deezer's Telugu results were poor. MusicBrainz knows the albums but I did not check track coverage.

## 4. Ranking answers

Tiers are worked out when the puzzle is built and frozen for the day.

1. Give every answer a **fame score** from 0 to 1, as a rank within its own answer set.
   - Films: IMDb votes and Wikipedia pageviews.
   - Actors and crew: pageviews and film count; billing order within the film.
   - Characters: billing order and how often the name appears in the plot text.
   - Songs: YouTube views if we add a key. Without one, how many compilation albums reissue the song on iTunes, which needs checking.
2. Cut into levels: top quarter or so is Mass, the middle is Class, the rest is Cult. For small sets (songs), rank by hand order: the biggest hit is Mass, the least known is Cult.
3. A **review file** lists each upcoming puzzle's answers and levels, so you can override any of them. TMDB votes alone are too thin (the 200th film has 19).
4. Later, blend in what players actually typed. This needs the telemetry database connected, which it is not yet.

## 5. Matching and autocorrect

Runs on our server (`/api/v3/submit`), so answers never reach the browser. No dropdown suggestions, since they would give answers away.

1. **Normalize:** lowercase, strip punctuation, spaces, accents and a leading "the".
2. **Exact match** on a title, name or alias: accept at once.
3. **Telugu spelling key:** treat `aa/a`, `ee/i`, `oo/u`, `th/t`, `dh/d`, `w/v`, `sh/s` and doubled letters as the same. So `magadeera` finds `Magadheera`, and `keeravani` finds `Keeravaani`.
4. **Typos:** same length limits as krillion, with a swapped pair of letters counted as one.
5. **Anything but exact:** show "did you mean X?" and let the player confirm.
6. **Ties go to the most famous answer**, so sloppy typing never earns a deeper level.
7. **Aliases by hand:** NTR / Jr NTR / Tarak, AVD, "S/o Satyamurthy", initials, sequel numbers. A bare first name counts only if it is unambiguous and widely used.

Rejected guesses get logged so missing answers can be added. A test file of real misspellings guards the rules.

## 6. Screens

1. **Home:** wordmark, one line of rules, "Start" button, today's number, streak.
2. **Question:** still or name card, question, round timer (I suggest 30 s; Telugu names are slow to type), text box.
3. **Grade:** the answer drops as a ticket stub and sinks past the Mass, Class and Cult lines; it stops at its level; the face pops in with the points.
4. **Next**, six times.
5. **Result:** total depth, the six levels, one deeper answer you could have given per round, share text.

**Theme:** keep the sinking motion but use our own art, not krillion's ocean. I suggest dropping down a **film reel through Tollywood's past**, with depth markers like "First day first show", "Re-release", "Doordarshan Sunday" and "Lost reel". This needs a dark theater variant of the current paper design. Respect reduced-motion settings.

## 7. Build order

| Step | What | Done when |
|---|---|---|
| 1 | Matcher and its tests | Misspelling list passes |
| 2 | Playable prototype at `/v3` with 3 hand-checked films and questions 3, 4, 7, 10 | You have played it on your phone |
| 3 | Descent animation and result screen | Fits a small phone without scrolling |
| 4 | Data scripts and workflow: filmographies, songs, fame | Coverage report for all 10 questions |
| 5 | Puzzle builder, review file, 30-day queue | You have reviewed week one |
| 6 | Make v3 the home page, move the current game to `/classic-daily` | Your go-ahead |

New files: `lib/v3/{match,rarity,build}.js`, `pages/v3/index.js`, `pages/api/v3/{today,submit}.js`, `components/v3/`, `scripts/build-v3-data.mjs`, `puzzles/v3-queue.json`. The current game stays untouched until step 6. Other languages are not touched.

## 8. Decisions for you

1. Six mixed rounds (recommended) or one film a day?
2. Level names: Mass / Class / Cult, or your own?
3. Theme: film-reel descent, or something closer to water?
4. Will you create a free YouTube API key for song popularity? Step 2 does not need it.
