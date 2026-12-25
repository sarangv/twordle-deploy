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

## 2. Format (decided)

- **6 mixed rounds a day**, each with its own anchor (a film, person, letter or name) and its own question type. No anchor repeats within a day.
- **Levels**, using your three faces (still photos with CSS animation today; GIFs can be dropped in at the same paths):

| Face | Level | Meaning | Points | Sink |
|---|---|---|---|---|
| red | **Mass** | what everyone says | 30 | shallow |
| yellow | **Class** | a film fan's answer | 60 | middle |
| green | **Cult** | deep cut | 100 | bottom |

A wrong or unlisted answer is not a level. The box shakes and you try again until the timer ends; then it scores 0.

## 3. The 15 questions

Composer and behind-the-camera questions are dropped. The focus is actors, characters and plots.

### Actors

| # | Question | Example | Data |
|---|---|---|---|
| 1 | Name another film with this actor | still + name | Our list; TMDB filmographies to widen |
| 2 | Name another actor in this film | still | Have top 15 cast |
| 3 | Name an actor who has shared a film with X | Prakash Raj | Have |
| 4 | Name an actor related to X | Chiranjeevi | Wikidata, tested |
| 5 | Name an actor whose name starts with a letter | "R" | Have 1,579 cast names (S 310, A 177, R 164, M 136, K 108) |
| 6 | Name a film with both A and B | Ravi Teja + Prakash Raj | Have; 25 pairs share 4 or more films |

### Characters

| # | Question | Example | Data |
|---|---|---|---|
| 7 | Name a character from this film | still | Mostly there |
| 8 | Name a character this actor has played | Mahesh Babu | Have TMDB character names; need cleanup |
| 9 | Name a film with a character called X | Priya, Ravi, Ram | Have; about 76 names appear in 8 or more films, before cleanup |

### Films, plots and songs

| # | Question | Example | Data |
|---|---|---|---|
| 10 | Name a film whose story has X | revenge, a village, a college, a double role | 512 Wikipedia plots; needs tagging |
| 11 | Name another film by this director | still + name | Our list; TMDB to widen |
| 12 | Name another Telugu film from the same year | still | Have; widen |
| 13 | Name a [genre] film from [decade] | comedy, 2000s | Have |
| 14 | Name a song from this film | still | **Missing** |
| 15 | Name a film song sung by X | singer name | **Missing** |

**Daily draw:** 6 of the 15, with at least 3 about actors or characters. A question runs only if its anchor is well known and has enough answers.

### Notes on the new questions

- **Family (#4):** a test query for Chiranjeevi returned Nagendra Babu, Pawan Kalyan, Ram Charan, Allu Arjun, Allu Sirish, Varun Tej, Sai Dharam Tej, Niharika, Allu Rama Lingaiah, Renu Desai and Anna Lezhneva. It follows up to three links, so each anchor needs a review, including whether former spouses count. Show only anchors with 4 or more relatives. NTR, ANR and Krishna also returned results.
- **Characters (#8, #9):** TMDB has entries like "Cameo" and "ACP" in place of names. These must be filtered out, and nicknames added as aliases.
- **Plot themes (#10):** word search alone is noisy. An LLM tags each plot, then you review. Films without a plot would be wrongly rejected, so pick broad themes first.
- **Letter (#5):** accept a match on the first name or the name people use (NTR, Sunil), and say so on screen.

### What the data check found

- 857 films listed; 623 are trusted Telugu matches on TMDB.
- **Characters:** 498 of those 623 have 3 or more usable names; 374 have 6 or more.
- **Songs:** we have none. In a rough sample from iTunes India, 11 of 16 films that returned a response had 3 or more songs (8 other lookups were rate-limited). "V" and "C/o Kancharapalem" showed none, so matching needs work and a fallback.

### Where to get the missing data

| Need | Source | Notes |
|---|---|---|
| Filmographies, full cast | TMDB person and movie credits | Runs in GitHub Actions, where `TMDB_TOKEN` already lives |
| Family links | Wikidata | Free; tested |
| Song titles, singers | iTunes Search API (primary) | Free, no key, about 20 requests a minute |
| Gap filler for songs | Wikipedia soundtrack tables | Heavily rate-limited from here; use Actions. Coverage not yet measured |
| Song popularity | **YouTube view counts** | Needs your API key (below) |
| Fame of films and people | IMDb rating files; Wikipedia pageviews | IMDb data is non-commercial only |
| Aliases | TMDB alternative titles, Wikidata, a hand-kept file | |

Not useful: Spotify no longer returns a popularity score to new apps, JioSaavn has no official API, and Deezer's Telugu results were poor.

**YouTube key setup (yours to do; needed at build step 4):**

1. In Google Cloud Console, create a project and enable **YouTube Data API v3**.
2. Under Credentials, create an API key and restrict it to that API.
3. In `telugu-wordle` on GitHub: Settings, Secrets and variables, Actions, add `YOUTUBE_API_KEY`. Do not paste it in chat.

The default allowance is 100 searches a day, so filling songs for hundreds of films takes several days of runs, starting with the films in the first puzzles. I have not checked YouTube's rules on storing view counts; I will before saving any.

## 4. Ranking answers

Tiers are worked out when the puzzle is built and frozen for the day.

1. Give every answer a **fame score** from 0 to 1, as a rank within its own answer set.
   - Films: IMDb votes and Wikipedia pageviews.
   - Actors and crew: pageviews and film count; billing order within the film.
   - Characters: billing order and how often the name appears in the plot text.
   - Songs: YouTube view counts.
   - Relatives, co-stars, letter and name questions: the fame of the actor or film given.
2. Cut into levels: top quarter or so is Mass, the middle is Class, the rest is Cult. For small sets (songs), rank by hand order: the biggest hit is Mass, the least known is Cult.
3. A **review file** lists each upcoming puzzle's answers and levels, so you can override any of them. TMDB votes alone are too thin (the 200th film has 19).
4. Later, blend in what players actually typed. This needs the telemetry database connected, which it is not yet.

### Favoring popular actors and films

Popular names should be what gets **asked**; lesser-known ones are what earns **Cult** as answers.

- Pick anchors (the actor, film or singer shown) from the most famous first, and start with films people know well.
- **Fetched** (`twordle/movie-data/popularity.json` in `telugu-wordle`, branch `claude/gallant-johnson-80gsme`): 622 films, 615 with IMDb votes; 1,596 actors, 902 with Wikipedia page views. Refresh with the "Fetch popularity data" workflow.
- **Limit:** English Wikipedia views are worldwide, so pan-India names rank above some Telugu favourites (Chiranjeevi is 22nd). The hand list below corrects this.
- A hand-kept list of stars and hit films boosts or removes anchors.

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

**Theme (decided): film-reel descent.** We keep krillion's sinking motion with our own art: you drop down a **film reel through Tollywood's past**, with depth markers like "First day first show", "Re-release", "Doordarshan Sunday" and "Lost reel". This needs a dark theater variant of the current paper design. Respect reduced-motion settings.

## 7. Build order

| Step | What | Done when |
|---|---|---|
| 1 | Matcher and its tests | Misspelling list passes |
| 2 | Playable prototype at `/v3` with 3 hand-checked films and questions 2, 5, 7, 13 | You have played it on your phone |
| 3 | Descent animation and result screen | Fits a small phone without scrolling |
| 4 | Data scripts and workflow: filmographies, family, songs, YouTube views, fame | Coverage report for all 15 questions |
| 5 | Puzzle builder, review file, 30-day queue | You have reviewed week one |
| 6 | Release v3 at its own address, `/v3`. The current home page stays as it is | Your go-ahead to merge to `main` |

New files: `lib/v3/{match,rarity,build}.js`, `pages/v3/index.js`, `pages/api/v3/{today,submit}.js`, `components/v3/`, `scripts/build-v3-data.mjs`, `puzzles/v3-queue.json`. The current home page and game are never replaced. Other languages are not touched.

## 8. Decisions

- Six mixed rounds a day.
- Levels: Mass, Class, Cult.
- Theme: film-reel descent.
- Song popularity: YouTube view counts, with a key you will create.
