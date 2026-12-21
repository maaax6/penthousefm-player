# PenthouseFM plan: Studio rebuild and public player page

Status: **draft for Max to review.** Nothing here is built yet. Decisions still open are marked **[decide]**.

## Goals

1. **Studio becomes the station's control room.** Everything Max does in the AzuraCast admin portal day to day
   should be doable, faster and nicer, from the Studio: media, playlists, schedule, what's playing now, listeners,
   requests and DJs. Chopping mixes and building shows stays.
2. **A public player page Max is proud of,** matching the desktop player's night-skyline look, that works on
   phones and Macs.
3. **Two AI agents can build it together** without stepping on each other (see `AGENTS.md`).

Out of scope for now: server admin (installing updates, backups, users, storage), which stays in AzuraCast, and
anything that needs root on the VPS.

## Where we start

- Studio: Python + tkinter (`app.py` ~2,000 lines, tabs Chop / Show / Station / Settings), audio engine in
  `penthouse.py` (numpy, ffmpeg, has a command line), AzuraCast link in `station.py` (uploads in 5 MB pieces,
  sets playlists and times). Station link was written against `tests/fake_station.py`; see `STATION-NOTES.md` for
  what still needs checking against the real station.
- Player: Rust, `player-rs/`, signed self-updates from GitHub Releases. Keep as it is.
- Public page: AzuraCast's built-in one at `https://radio.shopgrays.xyz/public/<station>`.

## Part 1 · Studio as an AzuraCast manager

### What it should do (in priority order)

| # | Area | Features | AzuraCast API (station 1) |
|---|---|---|---|
| 1 | **On air** | Now playing with art, up next, recent history, listener count; skip song; send a song to the queue | `GET /api/nowplaying/1`, live updates over SSE (`/api/live/nowplaying/sse`), `GET/DELETE /api/station/1/queue`, `POST /api/station/1/backend/skip` |
| 2 | **Library** | Browse, search and filter all media; edit title / artist / album / art in bulk; tidy names with Max's rules; move to folders; add to / remove from playlists; delete (with a confirm) | `/api/station/1/files`, `/files/list`, `/files/batch`, `/files/upload` |
| 3 | **Playlists** | Create, edit, enable/disable, weights, order, "play once per N songs"; see what's in each | `/api/station/1/playlists`, `/playlist/{id}/toggle`, `/playlist/{id}/order` |
| 4 | **Schedule** | A week calendar of all playlists and shows; drag to move; clash warnings | `/api/station/1/schedule`, playlist `schedule_items` |
| 5 | **Shows** (exists) | Chop, build, send, premiere/repeat times | existing `station.py` |
| 6 | **Listeners & stats** | Who's listening now (country, device), peaks, top songs, simple charts | `/api/station/1/listeners`, `/reports/overview/*` |
| 7 | **Requests** | See and clear song requests | `/api/station/1/reports/requests` |
| 8 | **DJs / live** | Streamer accounts, who's live, broadcast history | `/api/station/1/streamers` |
| 9 | **Station health** | Is it up, restart the station's audio (with a confirm) | `/api/station/1/status`, `/restart` |

Check every endpoint against the station's own API docs at `https://radio.shopgrays.xyz/docs/api` before
building on it: AzuraCast changes them between versions. The API key needs to be from an account with
rights on station 1; find the smallest set of permissions that works and write it down in `docs/`.

### How to build it **[decide]**

| Option | What it means | Good | Not so good |
|---|---|---|---|
| **A. Tauri app with a web UI** (recommended) | New app in `studio/`: Rust shell (like the player), screens in HTML/TypeScript. The existing Python engine (`penthouse.py`) is bundled and called through its command line for chopping and building shows. | Modern look is easy; tables, calendars and charts come ready-made; the public page and the Studio can share colours and pieces; also builds for Mac later; both AI models are very good at web UI. | A rewrite of the screens; two languages to bundle; bigger first step. |
| B. Keep Python, move to PySide6 (Qt) | Rewrite the screens in Qt, keep all the Python. | Reuses `station.py` and the engine directly. | Still a bespoke desktop look; Qt tables/calendars are more work; nothing shared with the web page. |
| C. Keep tkinter, add tabs | Bolt the manager onto today's app. | Fastest start. | `app.py` is already 2,000 lines; tkinter gets painful for tables, calendars and charts. |

Recommendation: **A**. Until it can do everything the old Studio does, the old one stays as it is.

Proposed shape for A:

```
studio/
  src-tauri/      Rust: window, keychain for the API key, calls to penthouse.py, file access
  src/            TypeScript UI: one screen per area above
  src/api/        one typed AzuraCast client, used by every screen
  tests/          UI logic tests + a fake AzuraCast (extend tests/fake_station.py)
```

### Milestones

| M | What | Done when |
|---|---|---|
| 0 | Source in the private `penthousefm-studio` repo; `AGENTS.md`; this plan agreed | Max agrees the plan |
| 1 | Check the current station link against the real station (`STATION-NOTES.md` checks 1–5) | Each check has a result written down |
| 2 | `studio/` skeleton: window, settings, API key in the keychain, Connect test | Opens on Windows and shows "Connected to PenthouseFM" |
| 3 | AzuraCast client + fake station covering everything in the table | Tests pass against the fake station |
| 4 | On air screen | Live now-playing updates, skip and queue work |
| 5 | Library + bulk edit | Can redo the name tidy-up from the Studio |
| 6 | Playlists + Schedule | Week view matches AzuraCast's |
| 7 | Shows: chop / build / send via the Python engine | Old Studio no longer needed for shows |
| 8 | Listeners, requests, DJs, health | |
| 9 | Installer + auto-update (same signed approach as the player) | Max retires the old Studio |

## Part 2 · Public player page

### Options

| Option | What it means | Good | Not so good |
|---|---|---|---|
| A. Custom CSS / JS in AzuraCast | Paste CSS (and optional JS) into AzuraCast's branding settings for public pages. | Quick; nothing new to host; works today. | Only restyles AzuraCast's layout; can break when AzuraCast updates its page. |
| **B. Our own page on the now-playing API** (recommended) | A small static site in `web/`: plays the stream, shows now playing / next / history with live updates, schedule, request a song. Hosted free (GitHub Pages or Cloudflare Pages) at e.g. `listen.shopgrays.xyz`, or served from the VPS. | Full control; can match the desktop player's skyline; fast; works on phones; can be added to a phone home screen. | Something new to host; needs CORS allowed for the API in AzuraCast's settings. |

Recommendation: **do A now as a quick facelift, then build B.** Once B is live, point people to it and keep
AzuraCast's page as a fallback.

### What B needs

- Data: `GET https://radio.shopgrays.xyz/api/nowplaying/1` (or the static `/api/nowplaying_static/<shortcode>.json`)
  plus SSE for live updates; schedule from `/api/station/1/schedule`; requests from `/api/station/1/requests`.
- Audio: the station's public stream URL (from `station.listen_url` in the now-playing data), HTTPS only.
- Media Session API so phone lock screens show the song and art.
- No keys or secrets in the page: public endpoints only.
- Design brief: night skyline, gold accent, big album art, one big play button, readable on a phone.

### Milestones

| M | What |
|---|---|
| W1 | CSS facelift in AzuraCast branding (kept in `web/azuracast-branding.css` so it's versioned) |
| W2 | Design mock of the new page for Max to approve |
| W3 | Page in `web/` with play, now playing, history, live updates |
| W4 | Schedule, requests, share buttons, installable on phones |
| W5 | Hosting and domain set up; announce it |

## Who does what (first pass)

Two agents can work at once because the parts barely touch:

- **Agent 1 (Claude):** M1 station checks, M2–M4 Studio skeleton and On air, reviews Agent 2's PRs.
- **Agent 2 (Codex or Gemini):** W1–W3 public page, then M3 AzuraCast client tests, reviews Agent 1's PRs.

Each milestone becomes one or more GitHub issues once Max agrees the plan.

## Open questions for Max

1. Studio approach: A (Tauri, recommended), B or C?
2. Public page: where should it live (`listen.shopgrays.xyz`, the main `shopgrays.xyz`, or keep `radio.`)?
3. Which other model: Codex (reads `AGENTS.md` natively) or Gemini CLI (reads `GEMINI.md`, which points here)?
4. Should DJs other than Max ever use the Studio, or is it just for Max?
