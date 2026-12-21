# Working on PenthouseFM: rules for AI agents

This repo is shared by more than one AI coding agent (Claude, Codex, Gemini CLI or others) and by Max,
who owns it. This repo (`maaax6/penthousefm-studio`) is private and holds the code. Player downloads and
updates are published separately to the public repo `maaax6/penthousefm-player`, which holds only a README and
releases. Read this file and [docs/PLAN.md](docs/PLAN.md) before you change anything.

## What's here

| Folder / file | What it is | Status |
|---|---|---|
| `app.py`, `penthouse.py`, `station.py`, `tests/` | **PenthouseFM Studio**, the current desktop app (Python, tkinter). Chops mixes, builds shows, sends them to AzuraCast. | Live. Keep working until the new Studio replaces it. |
| `player-rs/` | **PenthouseFM Player**, the mini desktop player (Rust). Friends get it from GitHub Releases and it updates itself. | Live. Releases are signed and go to the public `maaax6/penthousefm-player` repo; see below. |
| `studio/` | The new Studio and AzuraCast manager. | Planned, see `docs/PLAN.md`. |
| `web/` | The new public player page. | Planned, see `docs/PLAN.md`. |
| `docs/` | The plan, decisions and API notes. | |

The station is AzuraCast at `https://radio.shopgrays.xyz`, station id `1`, time zone Europe/London.

## How we work together

1. **One task, one branch, one pull request.** Name branches after yourself: `claude/<topic>`, `codex/<topic>`,
   `gemini/<topic>`. Never commit straight to `main`.
2. **Claim before you start.** Every task is a GitHub issue. Comment "taking this" (or assign yourself) before you
   start, and don't start an issue someone else has claimed. If there's no issue for what you're doing, open one.
3. **Keep PRs small.** One feature or fix, ideally under ~400 changed lines. Say in the PR what you changed, how you
   tested it and what's left.
4. **The other agent reviews.** A PR by one agent is reviewed by a different agent before Max merges it. Reviewers
   check that it does what the issue asks, that tests pass, and that nothing below under "Never" is broken.
   Leave review comments on GitHub; don't push to someone else's branch unless they ask.
5. **Only Max merges.** Agents never merge, never approve their own PRs, and never force-push to `main`.
6. **Stay in your lane.** If you need to change a file another open PR is changing, say so on that PR or wait for
   it to merge, then rebase.
7. **Plan changes go through PRs too.** If you think the plan is wrong, open a PR against `docs/PLAN.md` explaining
   why. Record lasting decisions in `docs/DECISIONS.md` (one short entry each: date, decision, why).

## Never

- **Never commit secrets.** That includes `station.json` (holds the AzuraCast API key), `settings.json`,
  `player-rs/update-key.private`, `.env` files and any API key or token. `.gitignore` covers them; don't work around it.
  Use placeholders like `PFM_API_KEY` in examples. Store real keys in Windows Credential Manager (or the OS keychain).
- **Never publish a player release** or run `player-rs/release.py`. Only Max does that, on Max's own PC, because releases
  are signed with a key that only exists there. Don't change `player-rs/src/update.rs` or the public key without
  Max asking: a mistake there can stop every friend's player from updating.
- **Never commit audio or built apps** (`*.mp3`, `*.wav`, `*.exe`, the `mixes/`, `segments/` etc. folders).
- **Never change the live station** (delete media, edit playlists, restart, change settings) from code you run
  while developing. Use `tests/fake_station.py` or a test station. Any real-station change needs Max's say-so.
- **Never break the current Studio or Player** while building the new ones. They stay usable until Max retires them.

## Tests and checks

- Studio (current): `python -m unittest discover tests`. Try the station link by hand with `python tests/fake_station.py`.
- Player: `cargo build --release` and `cargo clippy` in `player-rs/`.
- New code must come with tests for its logic, and must run against the fake station, not the real one.
- Run the checks before you open a PR, and say in the PR which ones you ran.

## Style

- Windows 10/11 is the main target. Paths, fonts (Segoe UI) and file dialogs must work there.
- Keep the look: dark background `#0c0c0f`, cards `#15151a`, text `#efe9dc`, gold accent `#d4ac62`.
- Write UI text in plain, friendly English. Max isn't a developer; error messages should say what to do next.
- Comment the why, not the what.
