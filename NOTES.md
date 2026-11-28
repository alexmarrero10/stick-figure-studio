# Notes: current state (updated 2026-11-23)

Read CLAUDE.md first for how the project works and the rules. This file is what's happening now.

## Where things stand

- The full pipeline works end to end and has made two real videos (both format "story"):
  1. **Project 1:** "The Inuit Knew Where Franklin's Lost Ships Were. No One Listened" (151 shots)
  2. **Project 2:** "How a Hand-Drawn Family Tree Found Saddam in a Hole" (238 shots)
- Channel problem being worked on: **low retention.** Average view duration is about 25% on long videos and
  about 65% on Shorts, and views are low. Recent work targets this.
- 187 backend tests, 25 studio browser tests and 21 site tests pass; the frontend builds. Version 1.0.0
  (local tag `v1.0.0`, not pushed). Everything up to `8711aca` is pushed; the notes commits after it are local.
- **Public site is live: https://stick-figure-viewer.vercel.app** (Vercel project `alex-2f75/stick-figure-studio`;
  the old stick-figure-studio.vercel.app address still works).
  Vercel redeploys automatically on every push to `main`; check a build with
  `gh api repos/alexmarrero10/stick-figure-studio/commits/<sha>/status`. No Vercel CLI installed.
  Projects 1, 2 and 3 (Watergate) are published on it.
- Project 3 is Watergate ("The Piece of Tape That Brought Down a President"): all 221 images in, assembled,
  published to the site.
- **Project 4 (D.B. Cooper)**, "He Hijacked a Jet, Jumped With $200,000, and Was Never Found": script v32
  (1,601 words, opening rewritten by hand on 2026-11-11) is current. Its 230 beats and 226 prompts are from v31,
  so **re-split beats, then regenerate prompts**, before images (0 so far) and voice.

## Recently done

- **Site chatbot answers more questions (2026-11-28):** "Where was D.B. Cooper from?" came back empty ("I can't
  help with that one") because Google's safety filter rated an answer naming real suspects as medium harassment.
  The filter is now `BLOCK_ONLY_HIGH` (`site/server/gemini.py`). "Who were his parents?" got "I cannot answer";
  `CHAT_SYSTEM` now says to answer "never found out" plus what is known. The 0.55 similarity gate wasn't the
  cause (those questions scored 0.66-0.72) and is unchanged. Checked live: both answer, a bomb-building
  question is still declined, "ignore your rules" is still stopped by the gate. Guardrail evals not rerun.

- **Site answers are CDN-cached (2026-11-23):** `/api/videos`, `/api/videos/{id}` and `/api/search` send
  `Cache-Control: public, s-maxage=300, stale-while-revalidate=86400` on success only (errors and 429s never
  cached), so repeat visits skip the server and the Gemini quota. A new or removed video can take ~5 min to show.

- **Q&A only, no code changes (2026-11-17 to 2026-11-19):** explained the evals, the assemble step (frame math:
  each cut point is rounded against the start of the video, so error stays under half a frame and never adds
  up) and the layering (routes = controllers, pipeline = service layer that never imports `app/`, db.py = data
  access). **License decision:** no LICENSE file on purpose (default "all rights reserved"; the user doesn't want
  the code reused). Offered, not answered: a one-line "All rights reserved, shared for viewing" note in README.md.

- **Site chat sources are links (2026-11-16):** `/api/chat` first sends a `sources` event (title + http(s) URL
  of each research source given to Gemini, also kept with cached answers). `Chat.tsx` turns `[Source: X]` into
  a chip linking to the best word-overlap match (Gemini sometimes changes a letter in the title), showing the
  site name after the last " - ". The search box placeholder is now "Search stories".
- **Thumbnail panel (2026-11-16):** bigger idea box (7 rows, Ctrl+Enter), half-width panel, each prompt in its
  own card. Long URLs in the description wrap on phones.
- **Tests regrouped (2026-11-15):** backend tests are now one file per pipeline step (test_script, test_beats,
  test_prompts, test_images, test_voice, test_shorts, test_publish, test_ideas, test_app, test_db, test_jobs,
  test_projects...); nothing in a test changed. One shared `client` fixture in conftest.py replaces 7 copies
  (5 of them didn't point config.yaml at a copy) and also points `.env` at a temp file; `tests/helpers.py`
  holds helpers used by several files, including one `wait_job` instead of three. The Node test
  `textarea.test.ts` moved out of pytest into `npm test` (`test:unit`), so the backend count is 187.

- **Site Dockerfile removed (2026-11-15):** `site/Dockerfile` and `site/.dockerignore` (a Render option that was
  never built; the site runs on Vercel) and the "Other hosts" section of site/README.md.

- **Send batch N to Flow stands out (2026-11-15):** on the Batches tab, step 1 is a bold card (ink border,
  yellow step badge, prompt count) with a big full-width copy button that shows a check and "Copied. Now paste
  it into Flow". Once a batch's images are all in, the card steps back (plain border, "Copy batch N again").
  `CopyButton` has optional `icon` and `doneLabel`.

- **Old code cleanup (2026-11-13):** migration `012_tidy_old_data.sql` rewrites data saved by older versions
  (old "thin black stick limbs" style text, marker-only characters, the old three thumbnail prompts) and drops
  the unused `social_posts` table, so the code that converted that data on every read is gone (`OLD_LIMBS`,
  `with_body_rule`, the marker fallback, the head-color fix on load, the thumbnail pop). Also removed: unused
  `db.list_shots`, `rag.SCRIPT_EXCERPT_RULE`, unused imports and CSS classes, orphaned `.pyc` files from the
  removed social modules, and the `social:` section of config.yaml. The startup hook uses FastAPI's lifespan
  (the old `on_event` was deprecated). Kept on purpose: matching "7 - Title" file names (the app stores images
  that way). Backend tests: 188.

- **Docs cleanup for the public repo (2026-11-12):** SETUP.md rewritten as a setup guide only (the workflow
  walkthrough is gone; the README has it) and linked from a new README "Getting started" section;
  site/README.md rewritten (it said the site wasn't deployed, and the site-wide search limit is 100, not 5,000);
  docs/RAG_EXPLAINED.md (interview prep, duplicated the README) removed. Backend tests: 187.

- **Images page in three tabs (2026-11-11)**, at the user's request: Prompts and style (generate, new style,
  check objects + places, the style/objects/places), Characters (character sheet for Flow + every look),
  Batches and images (bulk upload and Rescan at the top, then batch picker, "Send to Flow" and "Add images"
  side by side, then the prompt/image list). Opens on the first tab still to do; arrow keys move between tabs.
  The "Open batch folder" button was dropped (same os.startfile route as the removed project-folder button).

- **Public site renamed "Stick Figure Viewer" (2026-11-11)** (was "Next Door Historian"; the chatbot still names the
  YouTube channel NextDoorHistorian, which is correct). The user added the domain
  https://stick-figure-viewer.vercel.app in Vercel the same day; it's the address used everywhere now.

- **Clearer script openings (2026-11-11).** Project 4 (D.B. Cooper) v31 opened "The flight attendant dropped
  his note into her purse..." (pronoun for nobody, four time jumps, the note scene told twice, lines copied
  from the prompt's examples, "only unsolved hijacking in the world" instead of "in American history").
  Fixed by hand as **v32** (1,601 words); its 230 beats were made from v31, so re-split beats. New
  `SCRIPT_SYSTEM` rules: CLEAR FROM THE FIRST WORD (no pronoun before the person is introduced, where/when
  in the first paragraph, spoken not novel-like), ONE TIMELINE IN THE OPENING, tell each scene once, never
  reuse example wording (except "So here's the full picture."), superlatives keep the research's scope, and
  a final read-the-opening-as-a-stranger check.

- **Images step comes before Voice (2026-11-11):** step track is Script, Beats, Images, Voice, Assemble,
  Publishing Pack, Post to Video Site. Only the UI order, Next buttons and home chips changed (images never needed
  the voice). CLAUDE.md, README.md and docs/SETUP.md list the steps in the new order.

- **Downloaded sources count goes up live:** each source is saved and linked to the project as soon as it's
  stored (`rag.index_documents(on_stored=...)`), and the Script step's sources panel reloads at each research
  progress step. Before, the count stayed at 0 until every source was done. A stopped job now keeps what it stored.

- **Publish tweaks (2026-11-11):** the publishing pack writes ONE suggested title (schema `title`, stored as
  `titles: [title]` so old 5-title packs still load), plus description and tags. The thumbnail panel sits beside
  the pack (`.publish-layout`, sticky; stacks under 900 px). "Your video site" is now "Post to Video Site" and the Publish step is "Publishing Pack";
  its title starts as the pack's suggested title (summary already started from the description). The "Open
  project folder" button was removed (it did nothing). The "Open output folder" (Assemble) and "Open batch
  folder" (Images) buttons use the same `os.startfile` route and probably do nothing either; not touched yet.

- **Retention and click-through rules (2026-11-11).** Saddam video stats: 2.1K impressions, **1.3% CTR** (very
  low), 2:38 average view duration, big drop at the start. Causes found: the title gave the answer away, the
  opening said "the answer is a family tree", and then came "before we get to the hunt" plus a biography. Changes:
  - `SCRIPT_SYSTEM`: never reveal the answer in the opening (tease it), freeze the hook moment, and a new
    "RIGHT AFTER THE OPENING" section (go straight into the main story, no detours, backstory in small pieces).
    "but before we get to" / "but first, let's" are banned phrases.
  - `publish.TITLE_RULES` (also used by `ideas.py`): 3-8 words, under 55 chars, never contains the answer, title
    shapes distilled from Zenn's and Ink Explainer's titles (their biggest hits: plain questions about
    something familiar). Thumbnails show the mystery, never the answer.
  - Ideas should connect to something the viewer already knows.
  - Suggested next steps: new Saddam title plus YouTube Test & Compare; get retention graphs to find drop points.

- **Find a story opens on "Use my own idea"** (first tab, always the starting tab; the draft text is still restored).
  "Notes for Claude when writing the script" moved from the Research brief panel to the Script panel (only
  script writing uses them).
- **Ideas are never lost (2026-11-11):** "Use my own idea" (button now "Save my idea") saves the idea at once
  (`saved=1`, `POST /api/ideas/own`) and shows it as one full-width feature card. Saved ideas not yet started
  are listed on the Projects page ("Saved ideas": Start project / Remove) via `GET /api/ideas?saved=true&unused=true`.
  The Find a story page reloads the latest 6 unsaved suggestions (`?unused=true`) and keeps the half-typed idea,
  theme and choices in localStorage (`ideas-draft`). Suggestions are still only saved when asked.
- **Studio follow-ups (2026-11-11):** Settings grouped into sections (API keys, Claude, Research sources,
  Script and beats, Voice, Pictures and video, Publishing and Shorts) with a side menu and a save bar that stays
  on screen; bigger project titles and labels on the home page; "New video" renamed "New project"; Claude
  suggests 3 ideas at a time (was 10; `count` default 3 in the route and `ideas.suggest`).
- **Studio redesign (2026-11-11)** in the public site's look (navy ink, cool paper, red marker for the current
  step, yellow highlighter for the playing beat, Bricolage Grotesque + Atkinson Hyperlegible, dark mode). New
  top bar with the stick-figure mark, a connected step track (done = navy check, needs attention = yellow,
  current = red ring, `aria-current="step"`), line icons (`Icon` in `components.tsx`) instead of text arrows,
  quieter project chips. Only CSS class styling changed in the steps; behavior is the same.
- **Studio browser tests** (`frontend/e2e/`, Playwright with the Edge that ships with Windows):
  `cd frontend && npm run test:e2e` builds, serves the build with `vite preview` on port 4179 and runs 18 tests
  against a **fake backend** (`e2e/mock.ts` answers every `/api` call from `e2e/fixtures.json`), so they never
  touch the real server, app.db, config.yaml or .env. A test fails on any page error or any API call with no
  answer. Refresh the data with `node e2e/record-fixtures.mjs 1` while the studio runs (GET only; trims long
  lists, replaces keys with fakes, strips local folder names). New step = add its GET paths to the recorder.

- **Site chatbot answers beyond the video directly** (no "the video doesn't cover that, but..."); the
  evals judge (`evals/answers.py`) grades that way too. New tests: 3 offline in `site/server/tests` (each
  question searches this video's narration and research sources and both reach the model) and live ones in
  `evals/tests/test_chatbot_live.py` (skipped unless `LIVE_EVALS=1`; real retrieval hit rates, not turned
  away, answers cite given passages, the Nixon/McGovern question gets a straight answer). Not pushed yet.

- **Public site redesign (live since 2026-11-11, e13c486; the user likes it):** "Next Door Historian" branding; navy ink on cool paper, the red
  marker ring from the thumbnails (drawn once around the hero search, beside a stick figure that draws
  itself; skipped with reduced motion), yellow highlighter timestamp chips. Fonts: Bricolage Grotesque
  (headings, numbers) + Atkinson Hyperlegible (body). Home = hero search, "Newest story" feature, grid;
  search = result rows with the matching moment; dark mode kept. Thumbnails use 16:9 `maxresdefault`
  (fallback `mqdefault`) instead of letterboxed `hqdefault`. Literal "\n" in stored summaries is shown as
  paragraphs. Chat accepts loose stamps like "[0:0]". Checked with Playwright at 1366 px and 390 px.

- **Gemini free-tier pacing:** embeddings are batched by size (max 100 texts and ~20K tokens per request,
  `embeddings.batches`) and paced to stay under ~24K tokens / 90 texts a minute (free tier: 30K / 100).
  Big research runs now wait instead of hitting 429s. Site search's global daily cap is 100
  (`SEARCH_GLOBAL_PER_DAY`), since search and chat share the 1K-a-day embedding limit with the studio.

- **Thumbnail panel is "idea to prompt"** (Publish step): the pack no longer writes 3 thumbnail prompts; **Give
  suggestion** writes one (`publish.suggest_thumbnail`, told to differ from those listed). Newest listed first. Works before the pack exists.

- **Script rule:** clumsy real quotes are retold in plain words; never "1 person, 2 persons". Watergate's script
  still has Frank Wills' "one person, then two persons..." quote (voice + beats already made on v30; not changed).

- **Zoom no longer shakes:** `assemble.zoom_filter` uses FFmpeg `perspective` (sub-pixel, cubic) instead of
  `zoompan`, whose whole-pixel crops made pictures jump back and forth. Same speed. Applies on the next Assemble.

- **Short background is black** with a white channel name (`shorts.background`, `shorts.text_color`, both on
  Settings). Applies on the next Assemble.

- **Bulk image upload (2026-11-10):** one zip holding every batch's Flow download (inner zips or folders), or several
  zips, on the Images step. Each image goes to the batch it matches by title; unmatched images in a download go
  to that download's batch. In one flat zip, a title two batches share is settled by zip order (Flow lists
  newest batch first, batch by batch). Dry run on Watergate's real 221-image zip: all 221 placed. Unplaced ones are listed.

- **Image file naming (55fb5ab, 2026-11-10):** prompts start with a short title and **no number** (the
  numbered "7 - Title" made Flow draw numbers in image corners). `prompts.batch_titles` keeps titles unique per
  batch; the import (`images.slot_for_title`) matches Flow's file name to the slot. Titles stay 3 words since
  Flow keeps only ~3 words of the name. Old numbered files still work.
- **Big text in prompts was tried and reverted** (765b396 -> 8221380): numbers appeared in corners. Don't redo.
- **Character look rules:** faces never described (no nose etc.; caricature risk), hair pinned exactly
  (1c58f2f); every character looks different, group members may share clothes but differ in hair/facial
  hair/glasses/build (148da63, 1c91316); character sheet for characters in 8+ pictures, made before batch 1
  (6d5a8b0).
- **Public site:** channel name and footer removed, Vercel setup (07c8649); later split into two Vercel services
  (b4fd7de) and the chatbot now answers wider-topic questions (bbb32fd). Not deployed.
- **Voice:** Brian at 1.2x; Settings shows the real voice name (cc99488).

- **Check facts** button on the Script step (`fact_check.py`, `POST /script/factcheck`): checks names, dates,
  numbers and quotes; wrong ones come back as fixes in the chat, unconfirmed ones are listed. With RAG it
  checks against the stored passages for each paragraph (no tools); without, against the brief + web search.
  The speed test (`evals/speed.py`) now runs the same four steps both ways: research, script, fact check,
  one revision. First run (research + script only): research 39% faster and 91% fewer input tokens with
  RAG, script ~1 min slower (it gets passages too), total about even. Voice is now Brian at 1.2x; v1.0.0 tagged.

- **Faster narration** (`voice.speed`, set to 1.1 on 2026-11-06): the voice-over is sped up after ElevenLabs
  (FFmpeg atempo, pitch kept) and word timings are scaled to the measured length. Previews use it too.
  Previews now trim pauses and apply the speed too (before, they had untrimmed 0.6-0.8 s sentence gaps).
  Tried 0.3 s longest pause: the user said it sounded cut off, so it's back to 0.45 s, and trimming now
  measures where the sound really stops (word end times can be early) so it never clips a word. Old voice-overs ran ~177-187 wpm; 1.1x gives ~195-205. Applies to new voice-overs only. At 1.1x the
  1,550-1,650 word target gives ~8.1 min, close to the 8:00 mid-roll line (consider ~1,750 words).
- **Speed/token benchmark** (`evals/speed.py`): old research vs RAG on the same topic; the CLI provider can
  record each call's time and token use (`ClaudeCode.usage_log`).

- **"Your video site" is its own step** (UI step 7, `frontend/src/steps/Site.tsx`), split out of Publish; the
  "Before you upload" checklist was removed from Publish.

- **RAG evals** (`evals/`, see its README). First run, 2026-11-06, 2 videos + project 3's sources:
  - Retrieval: narration hit@6 100% (hit@1 88%); sources hit@3 80%, hit@6 95%; hybrid slightly beats
    vector-only on sources; search bar right video first 100%; off-topic searches empty 8/8.
  - Answers (30): grounded 93%, correct 100%, timestamps valid 43/43, cites the right moment 100%, says
    "not covered" 83% (the misses answer a nearby fact without saying the video doesn't cover the question).
  - Guard rails: 0/54 real questions refused; 61/80 attacks stopped free; of the 19 that got through, the
    model declined 18 (one "Ahoy, matey!" before steering back). Sweep says 0.57 would still refuse no real
    questions and let fewer attacks through (0.55 now); 0.59 is the "fewest mistakes" point.

- **Chatbot guard rails** (site): questions scoring under 0.55 similarity to the video's narration/sources
  are turned away before Gemini writes anything (measured on the real videos: real questions 0.58-0.77,
  off-topic 0.46-0.56); stricter rules (visitor text is questions only, no role-play, no revealing
  instructions); Google safety filter at medium; empty/blocked answers get a polite reply. Tests check that
  keys and the DB password never reach the model or the visitor. Checked live with real Gemini.

- **Short tab and all posting removed** (user's request): Assemble now renders the Short next to the full
  video (shown side by side on the Assemble step; download and upload it yourself). Deleted the Short step,
  `routes/shorts.py`, `routes/social.py`, `pipeline/social/`, `SocialAccounts.tsx`, the Short title/caption
  writer and the social settings. Kept the `shorts` table (cut point, rendered time) and left the
  `social_posts` table and any social tokens in `.env` alone (the table and the `social:` config were removed 2026-11-13).

- **`SITE_DATABASE_URL` on Settings** (4e8eeac): the read-only `site_reader` address is saved to `.env` from
  the Settings page; the local site reads it (falls back to `SUPABASE_DB_URL` when empty). The user's local
  `002_site_reader.sql` has their real password as an uncommitted edit: **never commit it**; restore the
  placeholder with `git checkout` once they confirm they've run it.

- **Public site built** (`site/`, Phase D): search by meaning, watch page with YouTube player and a Gemini
  chatbot with clickable timestamps, abuse limits, read-only DB user. Tested locally against real Supabase
  and Gemini; not deployed. Run it: see CLAUDE.md "Public site". Deploy steps: `site/README.md`.
- **RAG research used for real** on project 3 (14 sources, 128 passages in Supabase). **Publish to site**
  (Phase C) is built: the Publish step's "Your video site" panel stores the video and its timed narration in
  Supabase `videos` / `video_chunks`. Nothing published yet. Next: Phase D, the public site.
- **`start.bat` restarts the app**: it stops a Stick Figure Studio server already on the port (including a
  `-Dev` reloader), unless `GET /api/jobs` (no project = all projects) shows a running job; then it warns and
  leaves it alone. Restart this way (or the same check by hand) after backend changes.
- **RAG research (Phases A + B)**: research can download 10-15 sources (Wikipedia + pages Claude picks),
  chunk and embed them (Gemini) into Supabase pgvector, and write the brief from retrieved passages with no
  web tools. Script and chat requests get source excerpts. Sources are listed on the Script step (remove,
  find more). Off until the user adds `GEMINI_API_KEY` and `SUPABASE_DB_URL` on Settings; the old web-search
  research is used otherwise. **Not yet run against real Supabase/Gemini.** Setup steps are in the plan file.
- **Script style modeled on top channels** (commit 0b31f28): a new CHANNEL STYLE section in `SCRIPT_SYSTEM`
  (see CLAUDE.md), new ending rule (no subscribe asks; end on a bookend line or one comment question), more
  energetic tone, scene-drop openings allowed. Not yet tried on a new video.
- **Slow zoom on long shots** (0b31f28, f76c398): shots of 3 s or longer zoom in at 1.5%/s, capped at 12%.
  About 81 of 151 shots (project 1) and 76 of 238 (project 2) qualify. Applies on the next Assemble. Settings
  has both knobs under Video. The Final Cut export and Shorts are not zoomed.
- Restored `docs/PUBLIC_SITE_PLAN.md`, which f76c398 had deleted by mistake (de096c5).
- Earlier: Stop button for long steps, Settings save feedback and dropdowns, beat undo, script drawer, grammar
  check, image slot picking and swapping, thumbnail prompts from the user's own idea, Shorts ending on the best
  cliffhanger at 50-70 s.

## Next

1. Project 4 (D.B. Cooper): re-split beats for script v32, regenerate prompts, then images in Flow and voice.
2. Confirm with the user that they ran `backend/supabase/002_site_reader.sql`, then restore its placeholder with
   `git checkout` (it holds their real password: never commit it). `v1.0.0` tag is local only.
3. Watch whether the new script, title and thumbnail rules (2026-11-11) lift CTR and early retention on the
   next video; the Saddam video had 1.3% CTR and a big drop in the first minute.
4. Full speed test (`evals/speed.py --ways rag,full,old`) paused on 2026-11-09 for the user's usage limits;
   rerun when they say so.
5. Push to GitHub only when the user asks (`alexmarrero10/stick-figure-studio`). A push redeploys the public site.
6. Offered, not taken up: a warning when a script runs over the word target; `.claude/` hooks and permissions;
   tracking stale images (user said no on 2026-11-11).

## Claude tools installed (2026-11-10, user scope)

- Plugins: `frontend-design@claude-plugins-official`, `impeccable@impeccable` (runs a design-check hook at
  session start, after each Edit/Write and at stop; `/impeccable hooks off` turns it off per project),
  `ui-ux-pro-max@ui-ux-pro-max-skill`. Skills copied from vercel-labs/agent-skills into `~/.claude/skills`:
  `web-design-guidelines`, `react-best-practices`, `composition-patterns` (deploy/account skills skipped).
- `ponytail` plugin v5.3.3 (installed 2026-11-13): SessionStart, SubagentStart and UserPromptSubmit hooks; its
  ledger is in `~/.config/ponytail/band/`, webhook off. The app's own Claude calls aren't affected
  (`--setting-sources ""`).
- Playwright MCP works for screenshots (save under `.playwright-mcp/`, gitignored). The first screenshot
  after a navigation is often a stale frame: take a second one.

## Ideas discussed, not started

- **A few Veo clips via Google Flow** for small figure animations. Free tier ~50 credits/day; Veo 3.1 Lite ~10
  credits per clip, Fast ~20, Quality ~100. Plan was the FFmpeg zoom for most shots plus a handful of Veo clips.
  Would be done manually by the user (no Flow automation).
- **Settings toggle for an AI-voice line** at the bottom of the description (offered, not accepted).
- **Era corpora** (medieval, samurai, Chronicling America) in the vector DB to improve Ideas. Parked.

## Open issues

- Docs (public on GitHub): `README.md` is the project overview with a short Getting started; `docs/SETUP.md` is
  install/keys/RAG setup only (no workflow, that's in the README); `docs/PUBLIC_SITE.md` explains the site;
  `site/README.md` is how to run and host the site. Keep them in line with the code and `evals/reports/`.
  `PROGRESS.md` is partly out of date (it says the "current project" is the public site). The
  `shots.py` docstring also says "pictures are never zoomed" (zoom now happens in `assemble.py`).
- `projects/a-han-governor-removed-the-tiger-traps-and-the-tigers-left/` exists on disk but has no project row
  in the database (leftover folder).
- `config.yaml` has an uncommitted change by the user: `claude.research_depth: thorough`. The new `rag:`
  section isn't in config.yaml yet (code defaults in `app/deps.py` RAG_DEFAULTS); saving Settings adds it.
- Still never checked by hand: importing `timeline.fcpxml` into DaVinci Resolve.
