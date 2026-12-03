# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this project is

**efrain.fm** is a personal music site with two modes on one page:

- **Explore** — a chat interface. Visitors describe what they want to hear (moods, genres, artists, situations) and get a song from Efrain's curated collection with an embedded player.
- **Show** — a monthly on-rails episode: a fixed order of songs and spoken "transmissions", stepped through with one button. No free text.

Built with Express + vanilla JS + the Claude API (Haiku, for keyword extraction and conversational replies). No framework, no build step.

## Running and deploying

```bash
npm start          # runs server.js on port 3000 (or $PORT)
```

- Everything in `public/` is served as static files by the Express app. Use the `efrain-fm` entry in `.claude/launch.json` to preview.
- **The server reads `data/songs.json` and `data/episodes/*.json` once at startup.** Restart it after editing data or `server.js`; frontend files only need a page reload.
- **Hosting:** Vercel. `vercel.json` routes every request, including static files, through `server.js` as a Vercel Function. Functions have a documented 4.5 MB response cap, so keep any single served file (audio especially) under that.
- **Every turn auto-publishes.** A Stop hook in `.claude/settings.json` runs `scripts/auto-publish.js`, which commits all changes and pushes to `main` at the end of each Claude turn, and `main` deploys to the live site. It then shows Efrain a one-line notice under the reply: published, saved on a branch only, or push failed. No notice means the turn changed no files. Never describe a change as local-only without checking `git status`. Do unfinished or risky work on a branch (the hook then commits there and nothing new reaches `main`), and merge when it is ready.
- After a change that matters, confirm it on the live site (`curl https://efrain.fm/...`) instead of assuming the deploy worked.

### Environment variables

| Variable | Used for | Where |
|---|---|---|
| `ANTHROPIC_API_KEY` | Haiku calls in `/api/chat`; commit messages (`scripts/commit-msg.js`) | `.env` locally, Vercel in production |
| `RESEND_API_KEY`, `NOTIFY_EMAIL` | Emailing listener notes from `/api/feedback` | Vercel only (not in the local `.env`) |

Without the two Resend variables, `/api/show` reports `notes: false` and the note form stays hidden, which is the normal state locally.

## Architecture

### Server (`server.js`)

A single Express app that loads all song and episode data into memory at startup and keeps chat sessions in memory keyed by `sessionId`. Because Vercel instances are stateless, the client mirrors session state and sends it with each request.

| Route | Purpose |
|---|---|
| `POST /api/chat` | Explore: one message in, one song (or reply) out. Rate-limited to 10/min per IP |
| `POST /api/invoke-cluster` | Play a song from a chosen Groove (from the Grooves window) |
| `POST /api/favorite` | A visitor names a favourite song; saves it, replies, and plays it if it is in the collection |
| `GET /api/groove-keystones` | Keystone list for the frontend |
| `POST /api/log` | Logs Groove unlocks to stdout (no email) |
| `GET /api/show` | The current episode with song details filled in, plus `notes` |
| `POST /api/feedback` | Listener note → email via Resend. 3 per 10 min per IP |
| `GET /library.csv` | Artist and title of every song. Read by the Library tab of Efrain's intake Google Sheet to flag songs already in the collection |
| `GET /show`, `GET /episode` | Serve the same page as `/`; the frontend opens in Show mode |

**Request pipeline for `/api/chat`:**
- Detect artist name mentions → look up by artist
- Detect "similar to [artist]" → use Haiku to infer traits
- Extract keywords via Haiku → map to trait IDs via `TRAIT_ALIASES`
- Score all songs by weighted trait sums (`scoreSongs`)
- Filter already-played songs and locked keystones
- Return the top-scoring song + commentary + streaming URLs + optional interrupt prompt

### Song data (`data/songs.json`)

`{ "songs": [...] }`, written with 2-space indentation and no trailing newline. Each song has:
- `id`: unique 4-digit string
- `traits`: trait IDs mapped to weights 0–1 (e.g. `"energy:high": 0.9`, `"genre:jazz": 1`)
- `streaming`: `{ spotify, apple_music, youtube }`, all embed URLs
- `cluster` and optional `cluster_secondary`: which Groove it belongs to
- `commentary`: Efrain's note, shown with the song in Explore (may be empty)
- `tag_title`, `tag_url`, `audio_story`: optional extras
- `for_fans_of`: optional list of artist names Efrain would play this song for. When a visitor asks for one of those artists and the collection has nothing by them, `/api/chat` plays this song with an "I don't have any X in here, but I'd play you this" preface instead of guessing from traits

### Trait system

The trait vocabulary is the central abstraction: natural language → `TRAIT_ALIASES` → trait IDs → scored against `song.traits`. Categories: `energy:`, `mood:`, `texture:`, `genre:`, `era:`, `char:`, `origin:`, `theme:`.

- `theme:` is what a song is about (`theme:war`, `theme:rejection`). `char:` also holds occasions (`char:rainy-day`, `char:dinner-party`) and specific sounds (`char:theremin`). US artists also carry a city or scene tag where one is well known (`char:new-york`, `char:detroit`, `char:athens-ga`, `char:elephant-6`), on every song by that artist; Brooklyn acts get both `char:brooklyn` and `char:new-york`. Every placed US artist also carries a state tag (`char:california`, `char:ohio`; New York State is `char:new-york-state`, and `char:nj` and `char:texas` are the state tags for those two), so a state request reaches the city-tagged acts; the scoring has no notion that a city is inside a state, so a new city tag needs its state tag added alongside. Non-US artists have no city tags, at Efrain's request. The themes, occasions and sounds come from Efrain's own notes in the intake sheet's "Buried songs" tab, and many sit on one or two songs on purpose: they give a song with no standout tag a request it can win. A theme counts triple in `scoreSongs`, because Haiku tends to pad a themed request with mood guesses. So do the `char:` tags listed in `SPECIFIC_CHAR_TRAITS` (occasions, sounds and one-off quirks such as `char:bike-ride`, `char:guitar-solo`, `char:deep-cut`); add a new tag of that kind to the set, and leave broad descriptive tags out of it, or padding with them will outscore the song that fits. `resolveTraitId` corrects a tag Haiku returns under the wrong prefix (`char:summer` for `theme:summer`). `char:christmas` (an occasion; there is no refusal for holiday music any more), `char:video-game` and `theme:artificial-intelligence` are tags of that specific kind. Don't add short aliases such as `ai` or `house` to `TRAIT_ALIASES`: partial matching would hijack "rain" and "haunted house", so leave those to the Haiku prompt's SITUATIONAL MAPPINGS. A few tags follow a fact rather than a note and belong on every song they are true of: `char:1968` (from the `year` field), `char:live`, `char:female-vocals` (so far only on the artists Efrain has annotated), `genre:riot-grrrl`, `char:garage-revival`.

- `GENRE_WORDS` and `ARTIST_STOPWORDS` are guard sets: words that must never match song titles or artist names in raw text search.
- **Adding a new trait takes three edits**, or Explore can never reach it: tag the songs, add aliases to `TRAIT_ALIASES` (append at the end, since partial matching takes the first alias that fits), and list the trait in the two Haiku keyword prompts in `server.js`. Add a line to the prompt's "SITUATIONAL MAPPINGS" if Haiku should return only that trait.
- Scores are sums, so a request that maps to several traits can be won by a song matching the extras. Keep that in mind when a request returns a surprising song.
- `HARD_NO_MATCH` and `generateNoMatchResponse` hold canned refusals for genres the collection lacks. Remove an entry when songs of that kind are added.

### Grooves (Groove Glow)

Songs belong to clusters: C1 Outsider, C2 Night, C3 Raw, C4 Cosmic, C5 Soul, C6 Loss, C7 Art, C8 Memory, C9 Static. C1–C9 each have a hidden "keystone" song with a spoken audio file; C10 is a K-pop group with no keystone or label.

- Playing 3 non-keystone songs from a cluster unlocks its keystone. If nothing is unlocked after 4 songs in a session, the most-played cluster's keystone is surfaced.
- Keystones are identified by normalized `title|||artist` against `KEYSTONE_LOOKUP` and withheld until unlocked.
- State lives in `localStorage`. The Grooves button (icon + label) is always shown in Explore once past the first-visit screen.
- The background canvas draws 9 rings; unlocked clusters make inner rings glow. It talks to `script.js` through the `grooveRingUnlock` event and `window._grooveGlowCount`.

### Frontend (`public/script.js`, `index.html`, `style.css`)

- `sessionId` is generated per page load and sent with every API request.
- The Spotify/Apple choice persists in `localStorage` as `efrain_fm_player` (default Apple, whose previews are longer). Visitors change it by typing "switch to Spotify" / "switch to Apple Music" in Explore, or with the service pill in an episode. There is no player toggle in the header.
- **Spotify playback copy depends on the browser.** Spotify's embed plays full songs in Chrome on a computer when the listener is logged in to Spotify there (confirmed by Efrain, 2026-10-09); Safari and phones are limited to 30-second previews. We can't detect a login. `spotifyPlaybackNote()` (client) and `describeSpotifyPlayback()` (server, by User-Agent) word this per browser and must stay in step; `explainPreviews()` (server) answers "why only 30 seconds?". Desktop copy tells listeners directly to log in to Spotify and come back, with no "click to hear the rest on Spotify" fallback. Safari listeners are told upfront, when they pick Spotify, to use Chrome. Don't write copy that says Spotify can never play full songs.
- `isTyping` gates all input while the assistant is responding.
- Choices appear as buttons in the footer (`#interrupt-bar`), temporarily replacing the text input. The footer's height never changes.
- `addMessageToChatWithTyping` does the typewriter effect. `createVoiceEmbed` builds the voice-message player; see "Voice message player" below before changing it.
- **First-visit flow:** "Start exploring" → welcome audio (`public/audio/AIntro.m4a`) → Spotify / Apple Music / Neither (one row on phones, via `#interrupt-buttons.is-compact`) → the text box. Nothing else stands between a new visitor and their first song; the episode is offered afterwards by the episode nudge.
- **Episode nudge** (`#episode-nudge`, built in `initShow`): a small chip under the header's episode button reading "Listen to October's episode" (month from the episode `id`). It shows once per episode (`efrain_fm_show_nudge` holds the episode id, written when it appears) to a visitor who hasn't opened that episode, and only at a pause: 20 seconds after the text box becomes available with nothing sent, or 6 seconds after a song arrives. It waits while a reply is typing, the box has text, a footer question is open, or the tab is hidden. Tapping it opens the episode. It stays until dismissed (✕ or Escape) or until the episode is opened by any route; sending a message does not close it. It has no overlay and must never block the text box or the page.
- The header holds the logo and up to three **header chips**: Grooves (Explore only), the music service control (episode only), and the **mode switch**, one button naming its destination: `EP. 01` (from the episode's `number`) in Explore and `Explore` in the episode. All three share one style (see Design system).
- **Background canvas** (inline script in `index.html`): rings + star field, 24fps, paused when the tab is hidden. With `body.mode-show` it drops the disc and rings and adds inner stars that fade in from the centre.

### Show mode

The `initShow` IIFE at the end of `script.js`, markup in `#show-view`, styles under "SHOW MODE" in `style.css`. `RADIO_SHOW_PLAN.md` is the design record: why each decision was made.

- **Data:** `data/episodes/<year-month>.json` with `id`, `number`, `edition`, `title` (full, e.g. "Episode 01: It could be Franky"), `name` (the title without that prefix), `duration_minutes`, `intro`, `outro`, and ordered `steps` (`song` by library `song_id`, or `transmission` with a `title` and `audio` path). A `song` step may also carry `messages`: Efrain's written thoughts on it, as a list of strings (or one string with blank lines between paragraphs). See "Written messages under songs". The newest file name is the current episode. An episode with an unknown `song_id` is skipped at startup with an `EPISODE SKIPPED` log line, leaving the previous one current.
- **Audio:** `public/audio/episodes/<year-month>/`, AAC at 128 kbit/s to stay under the 4.5 MB cap.
- **Switching modes:** `body.mode-show` swaps the chat thread and text input for the show view. Neither mode is torn down, so each keeps its place. The address updates (`/show` ↔ `/`), and back/forward follow it.
- **One embed at a time.** Spotify and Apple embeds can't be paused from outside, so leaving a mode takes its iframes off the page (they restart on return). Our own `<audio>` is paused and resumed.
- **Transmissions** are voice messages with a control bar (see "Voice message player"). They autoplay when the listener arrives by a tap (footer button, playlist row, or entering the episode by a button), and never on a direct page load, since browsers block audio that starts without a tap. Moving to another item or to Explore pauses one and keeps its position; returning resumes it only if leaving is what paused it. A listener who paused it themselves finds it still paused.
- **Masthead:** a label line reading "EP. 01 // OCT 2026" (the header button's wording plus the month, derived from `number` and `id`), then the episode's `name` as the title with the facts right-aligned on the same line: "4 of 15 songs • 64 min" on desktop, just "64 min" on phones. It sits on the recessed surface (`--show-well-bg`). `duration_minutes` is the whole episode, songs plus transmissions, measured with `episode-tools.js duration`.
- **Episode picker:** the masthead's label chip ("EP. 03 // DEC 2026" with a chevron, at the left of the label line, facts at the right and the title on its own line below) opens a list once there is more than one episode (with one episode it is plain text): a bottom sheet on phones, a centred card on desktop, built in `openEpisodeSheet` (`initShow`). Rows show the number, name, month and total running time, newest first, with the open one highlighted. It deliberately shows no listening progress. Picking a row calls `switchEpisode`, which stops any audio or printing, swaps the episode in place and restores that episode's own place; the address stays `/show`, which always opens the newest episode on a fresh load. `GET /api/episodes` feeds the list and `GET /api/show?id=` serves any one episode. The top row, "Next episode · Thursday, January 7", is worked out as the first Thursday of the month after the newest episode (Efrain's release day); an optional `next_episode` (`"2027-01-07"`) in the newest episode's file overrides it. It disappears once its date has passed so the site never promises an episode that did not arrive.
- **Music service control:** a header chip (`#show-service-pill-header`) shown only inside an episode, on every screen size; tapping it asks Spotify or Apple Music in the footer. On Apple devices the name is written with the Apple logo glyph (U+F8FF, " Music"); that character exists only in Apple's fonts, so every other platform gets the words "Apple Music" (`APPLE_MUSIC_LABEL`). Don't use the glyph without that check. On non-Apple phones the chip drops its icon so the words clear the site logo.
- **Desktop layout:** the playlist is a full-height 280px sidebar and the footer button sits under the content column only. `#show-view` and `.show-body` are flattened with `display: contents` so the header, masthead, sidebar, content and footer share one grid on `#app-card` (see "Desktop episode layout" at the end of `style.css`). The content column is 400px, wider than a phone, so embeds are unaffected. Playlist rows use the 8px small-control corner.
- **Phones:** song progress ("4 of 15 songs") shows in the playlist bar, since the masthead has room only for the minutes there. The playlist stacks above the current item and takes about a third of the screen. A bar above it (`#show-list-toggle`) folds it away or brings it back, and it folds itself when the final message is reached so there is room to read it and write a note. Desktop never folds; the CSS only honours `.list-collapsed` at phone widths.
- **Flow:** a spoken Introduction opens the episode. The episode never asks Spotify or Apple Music itself: Explore's first-visit flow does, and a listener who opens `/show` directly gets the default (Apple Music) with the service control in view to change it.
- **State:** progress is saved in `localStorage` as `efrain_fm_show_progress`, one entry per episode id (`{ "2026-12": { reached, current } }`, stored by position). An older single-episode format is still read. Show plays never touch Groove counts or Explore's played list.
- **Final message (the end state):** the footer and its button are hidden there (`body.show-at-end`); the header's Explore button is the way on. The footer returns while the Spotify-or-Apple question is open, because that question lives in it. On a first visit the note form and then the support link fade in one after the other once the text has typed (`.show-reveal`); on a return visit they are simply there. The star field hangs from the footer's top edge in both modes, so stars keep their positions when the mode changes; while the footer is hidden the canvas works that line out from the card's bottom edge and the footer's last measured height (`footerDrop`), so hiding the footer doesn't move the stars either.
- **Listener notes:** a form under the final message (the episode's `outro`) posts to `/api/feedback`. Guards: rate limit, length caps, strict email pattern, honeypot field, plain-text email. Nothing typed is stored or rendered back.
- **Support link:** under the final message (after the note form, and still shown on the note-sent confirmation) is a plain link to Efrain's Buy Me a Coffee page (`SUPPORT_URL` in `initShow`), opened in a new tab. It is deliberately not their widget and appears nowhere else on the site. It uses the light filled button style of the footer choices (`.interrupt-btn` colours), since it is the one prominent action on that screen; a short lead-in line ("If this hour was worth a coffee to you…") runs into the button, the same on every screen size.
- **Launch switch:** `SHOW_PUBLIC` in `initShow` (true since 2026-10-01). Set it to false to offer the episode only in browsers that have already entered Show mode.
- Text-box commands for testing: `/show` (enter), `/show-reset` (forget progress), plus `/reset`, `/push c1`–`c9`, `/groove-reset`, `/player`.

### Written messages under songs

An episode can use written text instead of recorded transmissions (Episode 03 does; Episodes 01 and 02 use audio, and both styles can mix). A `song` step with `messages` prints them under its player in `printNotes` (`initShow`):

- After the player appears there is a 3.5 second pause so the listener can press play, then each paragraph types out in its own Explore-style chat bubble (`.message.assistant`, 20ms per character), with 6 seconds (`NOTE_GAP`) between one finishing and the next starting.
- The player and the messages share one scrolling container (`.show-stage`); the player scrolls up as text arrives. There is deliberately no second, sticky panel for the player: it would cut the visible reading area.
- Typing cancels itself when the listener moves to another item (`clearStage` bumps `noteRun`). A song whose messages finished printing once shows them instantly on a return visit (`notesDone`, in memory only).
- Text is only ever set with `textContent`.
- `duration_minutes` is measured from songs and audio only, so a text-only episode's total leaves out reading time.
- The same words can be reworked into the song's `commentary` for Explore. Blank lines in `commentary` show as paragraph breaks (`white-space: pre-line` on `.song-story`).

### Voice message player (`createVoiceEmbed`)

One component, two variants. Explore and Show share it, so a change here affects both.

| | Without `controls` | With `{ controls: true }` |
|---|---|---|
| Used by | Welcome message, Groove (keystone) messages | Episode Introduction and transmissions |
| Controls | One play button, shown before and after playback | Play/pause, draggable scrubber, current and total time |
| Waveform | Live bars from a Web Audio analyser, mirrored from the centre | The whole recording's shape, left to right, played part brighter |
| Audio path | `<audio>` routed through an `AudioContext` | Plain `<audio>` only |
| Methods on the element | `startPlayback()`, `stop()` | also `resume()`, `pause()` |

Rules for the control-bar variant. Each one fixed a real bug found on an iPhone, so keep them:

- **Never route its audio through Web Audio.** iOS silences an `AudioContext` when the screen locks or Safari is backgrounded. `initAudio()` is a no-op when `controls` is on, and the waveform comes from `loadPeaks()`, which decodes the file once with an `OfflineAudioContext` (that never touches the device's audio session).
- **We position the scrubber ourselves.** iPhone sliders only respond to dragging the thumb and ignore taps on the track, so `pointerdown` / `pointermove` / `pointerup` handlers set the position: press anywhere to jump, drag to scrub. The `<input type="range">` stays for semantics and arrow-key support.
- **The thumb is never driven by `audio.currentTime` during a drag or while a seek is landing** (`scrubRatio`, `pendingSeek`). On iOS `currentTime` reports the old position until the seek completes, and following it makes the thumb snap back under the finger.
- **The audio seeks on release**, not continuously; the time readout and waveform update during the drag.
- `touch-action: none` on the scrubber stops a drag from scrolling the page. The visible track is 4px; the touch area is 44px tall, and the thumb grows to 22px on touch screens.
- `MediaMetadata` (set in `initShow`) names the transmission on the lock screen.
- After `ended`, the title returns with its length stamped on (`[57s]`); pressing play restarts from the top and the label reads "replaying transmission".

The no-`controls` variant still uses the live analyser, so the welcome and Groove messages stop if an iPhone locks mid-message. Moving them to the control-bar variant would fix that.

### Design system

The type and spacing scales are documented in a comment at the top of the "SHOW MODE" section of `style.css` and apply site-wide. In short: text is 18 / 16 / 14 / 11-mono with emphasis from weight and colour; spacing is 4 / 8 / 12 / 16 / 24 with a 16px side gutter; colours come from the CSS variables in `:root`. Put new text and spacing on those scales.

- **Touch:** interactive elements get a 44px tap area, usually by an `::after` that extends past a smaller visible control (header buttons, service pill, player button). The iOS tap highlight is turned off site-wide (`-webkit-tap-highlight-color` on `html`), so every control needs its own pressed state.
- **Contrast:** `--text-secondary` only reaches about 3:1 on a highlighted row or filled control. Use `--show-muted-strong` there to stay at WCAG AA (4.5:1).
- **Layers:** in this dark interface lighter means raised and darker means set in. On phones the playlist (bar and rows) uses `--show-well-bg`, a darker, mostly opaque tray, so the title, the playlist and the current item read as three separate blocks; stars stay bright behind the content and dim behind the list.
- **Header chips** (Grooves, mode switch, music service control) share one style at every size: icon then label, one text colour, 12px apart, and a faint fill at rest so they read as buttons without a hover. The fill steps up on hover and again when pressed: `--live-tag-bg` → `--live-tag-hover-bg` → `--live-tag-active-bg`. Desktop chips are 26px tall with 14px icons; phones use 30px and 18px, with a 44px tap area.
- **Header and footer are shared by both modes.** The header fits the logo plus two icon-and-label buttons on a 375px phone; the Grooves label drops below 360px.

## Future projects

- **A link for each episode.** Today every episode is reached from `/show`, and the picker switches in place, so one episode cannot be shared or bookmarked on its own. Tabled on 2026-12-03 because three episodes are easy to browse. When it is worth doing: serve `/show/<id>` (e.g. `/show/2026-11`) from `server.js` next to `/show` and `/episode`, have `switchEpisode` push that address and the `popstate` handler read it, and open the matching episode on load. Keep plain `/show` meaning "the newest".

## Verifying changes

- Use the preview for structure, state, and layout: read values with script, resize to phone width, check the console.
- **The preview pane is often hidden while Claude works, and a hidden page does not run animations or transitions.** Fades and entrance animations can look frozen or dim in screenshots; that is not a bug. Screenshots can also lag a state change by a moment.
- **Audio can't be heard.** Confirm playback by `audio.paused` and `currentTime` advancing, and say so.
- **iOS behaviour needs a real iPhone:** touch dragging, tap highlights, lock-screen playback, autoplay rules, and Safari's privacy prompts. Simulated pointer events and a phone-sized viewport are not proof. Ask Efrain to check, and say exactly what to try.
- After a deploy, request the live file or route and check for the change. The first response or two after a push can still be the old version.

## Publishing an episode

Use the **`new-episode` skill** (`.claude/skills/new-episode/`). It covers matching a song list against the library, getting links, tagging, audio, the episode file, checking, and publishing, and bundles `scripts/episode-tools.js` (`status`, `match`, `apple`, `spotify`, `vocab`, `check`, `duration`).

## Adding songs

Append to `data/songs.json` with the next free `id`, a `cluster`, weighted `traits` from the existing vocabulary, and embed URLs:

- Spotify: `https://open.spotify.com/embed/track/<track id>`, from the link Efrain supplies. There is no automatic Spotify lookup: its search API requires the app owner to have Premium.
- Apple Music: `https://embed.music.apple.com/us/album/<album id>?i=<track id>`. `episode-tools.js apple` searches Apple's public API; check the result is the right recording.

A keystone song must also be added to `GROOVE_KEYSTONES` in `server.js`, with its audio in `public/audio/`.

## Other scripts

- `scripts/auto-publish.js` — the Stop hook: commit, push, and the one-line notice.
- `scripts/commit-msg.js` — writes the auto-commit message with Haiku.
- `populate-apple-music.js` — fills in missing Apple Music embed URLs across the library.
- `update-sheet.js` — pushes data to a Google Sheet (needs the gitignored service account file). `songs.json` is the source of truth; nothing reads from the sheet.

## Secrets

This repo is public. Never hardcode API keys, client secrets, or tokens in any file; read them from the gitignored `.env` via `dotenv`, as `server.js` does. Service account key files must stay gitignored. Personal addresses belong in environment variables, not in code.

A Spotify client secret was once committed in a since-deleted helper script (`fetch-spotify-urls.js`). The Spotify app has been deleted, so the values in git history no longer work.

## Key invariants

- Explore and Show share one page, header, and footer. A change to shared styles or to `createVoiceEmbed` affects both.
- Keystone songs stay withheld in Explore until their cluster is unlocked; an episode may still include one.
- Haiku is used for keyword extraction, artist trait inference, short-message classification, and conversational replies. `EFRAIN_CHARACTER` sets the persona for all conversational replies.
- Nothing a visitor types is ever rendered back as HTML.
- The welcome recording (`public/audio/AIntro.m4a`) and the `EFRAIN_CHARACTER` prompt both describe how the site works: the two modes, how to switch players, and what Spotify and Apple Music can play. When that behaviour or its on-screen wording changes, update the prompt, and tell Efrain the recording may now be out of date, since only they can re-record it.
- Episode transmissions autoplay on a tap. This is only safe because Show mode keeps one item on screen at a time; if that ever changes, audio could overlap.
