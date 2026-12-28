# Lilt

<div align="center">
  <img src="docs/icon.png" alt="Lilt icon" width="96">
  <h3>The lyric you're hearing, on your Discord status.</h3>
  <p>Lilt shows the Spotify song you're playing, and the line you're hearing right now, on Discord Rich Presence — in sync with the music.</p>
  <p>
    <a href="https://github.com/ady-exe/lilt/releases/latest"><img alt="Download for Windows 10 and 11" src="https://img.shields.io/badge/download-Windows%2010%20%7C%2011-ff5f8f?style=flat-square&labelColor=1c1d22"></a>
    <img alt="Version 1.6.0" src="https://img.shields.io/badge/version-1.6.0-a78bfa?style=flat-square&labelColor=1c1d22">
    <img alt="Freeware, source private" src="https://img.shields.io/badge/freeware%20%C2%B7%20source%20private-ffb56b?style=flat-square&labelColor=1c1d22">
  </p>
</div>

<p align="center">
  <a href="https://github.com/ady-exe/lilt/releases/tag/trailer">🎬 Watch our trailer!</a>
</p>

![The Lilt dashboard while Blinding Lights by The Weeknd is playing](docs/dashboard.png)

## Download

**[Download Lilt.exe](https://github.com/ady-exe/lilt/releases/latest/download/Lilt.exe)** · [All releases](https://github.com/ady-exe/lilt/releases) · [SHA-256 checksum](https://github.com/ady-exe/lilt/releases/latest/download/SHA256SUMS.txt)

- **Windows 10 or 11, 64-bit.** One file of about 90 MB with its own runtime. No installer and no admin rights.
- **Spotify desktop app on this same PC only.** Lilt reads the playback of the Spotify desktop app running alongside Discord on this Windows PC. Playback on another device or in the Spotify web player will not appear.
- **Any Spotify account, free or Premium.** No Premium subscription, no Spotify Developer app, no Client ID and no Spotify login.
- **Unsigned freeware.** Lilt is closed-source freeware (the source is kept private). There is no paid code-signing certificate, so Windows SmartScreen may say *"Windows protected your PC"* — choose **More info → Run anyway**. You can check the download first: in PowerShell run `Get-FileHash .\Lilt.exe -Algorithm SHA256` and compare it with `SHA256SUMS.txt`.
- **A small console app with a browser dashboard.** Double-click `Lilt.exe`; a console window opens and your browser shows the dashboard at `http://127.0.0.1:43820`. Keep the console open while you listen — closing it stops Lilt. There is no tray icon or automatic updater yet; to upgrade, replace `Lilt.exe` and your settings and listening statistics are kept.

New here? **[guide.md](guide.md)** walks through every click with screenshots, a checklist and fixes for common snags.

## What you get on Discord

![Illustration of how Lilt looks on Discord](docs/discord.png)

> An illustration — the exact look depends on your Discord version and theme.

- **A tidy, tabbed dashboard** — **Now playing** keeps the live card and seek bar front and centre, **Customize** holds Connections and Preferences side by side, **Statistics** gives your local listening counts room, and **Logs** pairs live diagnostics with recent log lines and Local data controls. The status pills stay in the corner on every tab.
- **The current lyric, in sync** — the song and artist plus the line you're hearing, each on its own fixed card line so they never swap places. Lilt sends the lyric whole up to Discord's 128-character field limit and lets Discord show as much as fits in its activity card. During very fast passages Lilt can group a few short lyric lines into one update within the same limit so it keeps up with Discord's update limit; instrumental text always stays on its own line and is never joined to a lyric.
- **Album art** when a confident match is found, an always-present **View in GitHub** button that opens the public Lilt page, an optional **Listen on Spotify** button, and clickable song, lyric and artwork that open the song's actual Spotify page (or a search for it when the page can't be resolved).
- **A live progress bar you can scrub** — drag the progress bar on the dashboard (or focus it and use the arrow keys) to jump to another point in the song in Spotify.
- **Sensible pauses and ads** — the current line stays up when paused (you can turn this off), and ads or a closed Spotify app clear the status until the music returns.
- **Optional local statistics and live diagnostics** — the dashboard can count your listening time, plays, top artists and songs, a seven-day chart and recent history in a local database that survives updates. A **Diagnostics** card shows whether Spotify, lyrics, Discord and your last status update are working, with recent log lines and controls to clear statistics, clear logs or reset everything. No account, no cloud, nothing uploaded.

## Set up

You need **one free ID** — the Discord Application ID — plus the Discord and Spotify desktop apps on the same PC. Nothing is a password, and Lilt never asks you to log in to Spotify.

1. **Discord:** open the [Discord Developer Portal](https://discord.com/developers/applications) → **New Application**, name it `Lilt` (or anything — this is what friends see after *"Listening to …"*), copy its **Application ID**, paste it into Lilt under **Connections** and press **Save changes**. Keep the **Discord desktop app** open.
2. **Spotify:** play a song in the **Spotify desktop app on this PC**. Lilt picks it up within a couple of seconds. There is nothing to set up inside Lilt.
3. **Discord privacy:** in Discord, open **User Settings → Activity Privacy** and turn on *"Share your detected activities with others"*. Under **Connections → Spotify**, turn off *"Display Spotify as your status"* so it doesn't replace Lilt's lyric. The **Test Discord status** button in Lilt is the quickest way to check.

More detail, including the dashboard tour, is in **[guide.md](guide.md)**.

## Preferences

Everything is saved in `%APPDATA%\Lilt\config.json` and applies as soon as you press **Save preferences** on the **Customize** tab — except **Record listening statistics**, a switch on the **Statistics** tab that applies immediately.

| Setting | What it does |
| --- | --- |
| **Activity card layout** | Which line sits on top of your Discord activity card: **Lyric first** (default) or **Song first**. The other line stays below. |
| **Member-list status text** | What Discord shows after *"Listening to…"* in server and DM member lists: **Song**, **Lyric** (default) or **App name**. Works independently of the card layout. |
| **Show while paused** | Keeps the current line on Discord while paused, without a progress bar. |
| **"Listen on Spotify" button** | Adds the Spotify button under the Discord activity, alongside the always-present **View in GitHub** button. It opens the song's Spotify page (or a search for the song when the page can't be found). |
| **Clickable song and lyrics** | Lets both card lines and the cover on Discord open the same Spotify page or search fallback. |
| **Instrumental text** | Shown during intros, breaks and instrumental tracks (default `♪ ♪`). |
| **Lyric delay (ms)** | Nudges lyrics later (positive) or earlier (negative), from −5000 to +5000 ms. |
| **Record listening statistics** | Optional, on by default, on the **Statistics** tab. Counts plays, listening time, top artists and songs, the last seven days and recent history in `%APPDATA%\Lilt\statistics.db`. A song counts after five seconds of playback. Switch it off to stop counting; saved plays stay until you clear them. Never uploaded. |

## Good to know

- **Lyrics come from [LRCLIB](https://lrclib.net)**, a free community database of synced lyrics. Lilt matches on title, artist and track length. If LRCLIB has no synced lyrics, the card says *"Lyrics not available"*.
- **Cover art is best-effort.** Lilt checks Deezer's public search first and falls back to Apple's iTunes Search API, and only uses a cover when the title and artist both match confidently. A failed lookup is retried; a clean miss just leaves the music-note icon while everything else keeps working.
- **Links open the song's Spotify page.** Lilt matches the track on Deezer and looks up its Spotify track ID through BiniLink, so the button and links open `open.spotify.com/track/…` when it can. Windows' media session gives Lilt only the title and artist, so for a new, niche or offline lookup the links fall back to a Spotify search (`open.spotify.com/search/…`).
- **Discord allows five activity updates per 20 seconds, spaced at least four seconds apart.** Slow lyrics stay line by line. When lyric lines arrive faster than that, Lilt groups short upcoming lines into one status that fits Discord's 128-character field limit, for example `Line one, Line two`, and returns to single lines as soon as the lyrics slow down. Instrumental text is never grouped with lyrics. If lines arrive too fast to fit, Lilt shows the line playing at each free update instead of falling behind.
- **Activity buttons link to Spotify and GitHub.** The optional **Listen on Spotify** button opens the track page when Lilt can resolve it (or a Spotify search otherwise). Every activity also has a **View in GitHub** button that opens [the public Lilt page](https://github.com/ady-exe/lilt); Discord allows both buttons side by side without changing the lyric or song lines. Discord only shows activity buttons to **other people** viewing your profile, not on your own — the buttons in Lilt's dashboard preview are clickable links so you can check where they go.
- **Card layout and member-list status text are independent.** Pick which line sits on top of the activity card separately from what Discord shows after *"Listening to…"* in server and DM member lists. For example, a song-first card can still show the lyric in member lists. The dashboard preview updates as soon as either choice changes, and existing choices upgrade to the same card they had before.
- **Seeking uses Spotify's own controls.** The dashboard's progress bar asks Spotify to move to that point. If Spotify says the current track can't be repositioned, Lilt leaves playback alone and shows a message.
- **Your data survives updates.** Everything Lilt saves lives in `%APPDATA%\Lilt`, separate from `Lilt.exe`: `config.json` (Discord Application ID and preferences), `statistics.db` (optional listening statistics), `lilt.log` (local diagnostic log) and `data-version.json` (a small data-format marker). Replacing `Lilt.exe` keeps them all.
- **Reset without uninstalling.** On the **Logs** tab under **Local data**, **Clear statistics** deletes saved plays but keeps settings and logs, **Clear logs** empties the log but keeps settings and statistics, and **Reset everything** returns every setting to its default and deletes plays and logs. Each asks for a second click. You can also delete files in `%APPDATA%\Lilt` while Lilt is stopped.
- **Upgrading is a drop-in.** Replace `Lilt.exe`; your Discord Application ID, preferences and listening statistics stay. Coming from 1.0.0, the old Spotify Client ID is ignored and the old `secrets.json` sign-in file is deleted automatically.

## Version history

- **1.6.0** — The dashboard is split into four tabs — **Now playing**, **Customize**, **Statistics** and **Logs** — so each part has room to breathe. Connections and Preferences sit side by side under Customize, local listening counts get the full width under Statistics, and live diagnostics, recent log lines and Local data controls live under Logs. Tabs work with a click or the arrow keys, and the open tab is kept in the address (for example `#statistics`) so a reload stays put.
- **1.5.0** — Optional local **Listening statistics**: plays, listening time, top artists and songs, a seven-day chart and recent history in `statistics.db`, kept across updates and switchable off at any time. A live **Diagnostics** card shows Spotify, lyrics, Discord, rate-limit waits and the last status update, plus recent log lines, and **Local data** controls clear statistics, clear logs or reset everything.
- **1.4.4** — Activity card layout (**Lyric first** or **Song first**) and member-list status text (**Song**, **Lyric** or **App name**) are now separate preferences instead of one preset, so any combination works; the dashboard preview updates live as you switch either one, and existing choices upgrade to the same card they had before.
- **1.4.3** — The buttons in the dashboard status preview are now clickable links that open the song's Spotify page and the public Lilt page, and the dashboard explains that Discord only shows activity buttons to other people, not on your own profile.
- **1.4.2** — Instrumental text such as `♪ ♪` always stays on its own line and is never joined to a lyric during fast passages, and every activity now has a **View in GitHub** button that opens the public Lilt page alongside the optional Listen on Spotify button.
- **1.4.1** — Lyrics are sent whole up to Discord's 128-character field limit instead of being shortened at 34 characters, the album hover text is removed from cover art, and a busy dashboard port is handled safely: launching again opens the running dashboard only when Lilt is confirmed, otherwise Lilt reports the port conflict and suggests `LILT_PORT`.
- **1.4.0** — Live Discord status preview and a lyric-first card by default, with Song/Lyric/App name choosing what leads; the lyric and song keep fixed card lines so they never swap places; links on both card lines; the Listen on Spotify button and links open the song's actual Spotify page when it can be resolved; updates spaced at least four seconds apart; artwork-only updates no longer delay lyrics.
- **1.3.0** — Drag the progress bar to scrub within the current song; choose Song, Lyric or App name for your Discord member-list status text; refreshed dashboard styling.
- **1.2.2** — Cover art now checks Deezer first with iTunes as fallback, matches more title variants and retries failed lookups.
- **1.2.1** — Long lyrics split across both Discord card lines; grouped fast lyrics are capped to fit the card.
- **1.2.0** — Automatic grouping of fast lyrics around Discord's update limit.
- **1.1.0** — Works with a free Spotify account via the Spotify desktop app's Windows media session; no Spotify Developer app or login.
- **1.0.0** — First release.

Full notes for every version are on the [releases page](https://github.com/ady-exe/lilt/releases). Future plans and the wishlist live in [future.md](future.md).

## Privacy

Lilt is local-first: no Lilt account, no Lilt server, no analytics.

| What | Where it goes |
| --- | --- |
| Spotify playback | Stays on your PC, read from the Spotify desktop app's Windows media session. Lilt never contacts Spotify's servers. |
| Lyrics lookup | LRCLIB (`lrclib.net`) — song title, artist, album and length. |
| Cover art lookup | Deezer (`api.deezer.com`) first, then Apple's iTunes Search API (`itunes.apple.com`) — song title and artist. The chosen image is loaded from their image servers by Discord and the dashboard. |
| Spotify page lookup | Deezer (`api.deezer.com`) — song title and artist to match the song and get its ISRC or Deezer ID — then BiniLink (`link.binimum.org`) with that identifier to look up the Spotify track ID. No account is involved. |
| Discord status | Your local Discord desktop app, over its own IPC pipe. |
| Listening statistics (optional) | `%APPDATA%\Lilt\statistics.db` — plays, listening time, top artists and songs, a seven-day chart and recent history, stored only on your PC. Switch **Record listening statistics** off to stop counting, or clear them from the dashboard. |
| Local log | `%APPDATA%\Lilt\lilt.log` — a plain-text diagnostic log that stays on your PC. While songs play it records the artist, title and lookup results, so it can show what you listened to recently. The dashboard's Diagnostics card shows the newest lines. It is never uploaded. |

The dashboard listens on `127.0.0.1` only and rejects requests from other websites. `%APPDATA%\Lilt` holds only `config.json`, the optional `statistics.db`, `lilt.log` (rotated to `lilt.log.old` at 512 KB) and `data-version.json`. Clear statistics and logs from the dashboard at any time, or delete the files while Lilt is stopped to clear that local history. There is no account, cloud sync or analytics.

## Troubleshooting

| Symptom | Try this |
| --- | --- |
| Browser doesn't open | Go to `http://127.0.0.1:43820` yourself. If Lilt is already running, launching it again just opens the existing dashboard. |
| Discord pill says **Open Discord** | Start the Discord **desktop** app and sign in, then press **Reconnect Discord**. The browser version of Discord can't show Rich Presence. |
| Discord says **Connected** but nothing appears | Turn on activity sharing in Discord, turn off Spotify's own status, and press **Test Discord status**. |
| Spotify pill says **Open Spotify** | Open the Spotify desktop app on this PC and play a song. Playback from another device or the web player isn't visible. |
| Spotify pill says **Problem** | Lilt couldn't read Windows' media session. Hover the pill for the message, check the **Diagnostics** card on the **Logs** tab, then restart Lilt and look at **Recent log activity** (or `%APPDATA%\Lilt\lilt.log`). |
| Not sure whether Lilt is working | Open the **Logs** tab and check the **Diagnostics** card. It shows a live row for Spotify playback, lyrics, Discord, your last status update and statistics, and **Recent log activity** lists the newest log lines. The Discord status row says **Rate-limited** with a countdown while an update waits for Discord's next free slot. |
| A song didn't count in my statistics | Songs count after five seconds of playback while **Record listening statistics** is on. Pauses and quick skips don't count, and paused time isn't listening time. The Statistics row in Diagnostics confirms whether recording is on. |
| No cover art, only the music-note icon | Lilt found no confident match for that track; song, lyric and progress still work. |
| **Lyrics not available** | LRCLIB has no synced lyrics for that track. Instrumentals and podcasts don't have lyrics either. |
| Lyrics are consistently early or late | Adjust **Lyric delay** in Preferences. |
| Port 43820 is already in use | If Lilt is already running, launching it again opens the existing dashboard. If another program uses the port, Lilt reports this and exits; start on another port, for example `$env:LILT_PORT=43920; .\Lilt.exe` in PowerShell, then open `http://127.0.0.1:43920`. |
| Want a clean slate | Use **Reset everything** on the **Logs** tab under **Local data** to reset every setting and wipe plays and logs. To remove everything completely, close Lilt and delete `%APPDATA%\Lilt`, then paste your Discord Application ID again if you keep using Lilt. |

`%APPDATA%\Lilt\lilt.log` is a local plain-text log of what Lilt did, including the songs it saw while playing; it is never uploaded, and you can clear it from the dashboard or delete it (and `lilt.log.old`) while Lilt is stopped.

## How it works

Lilt reads the Spotify desktop app's playback from Windows' media controls several times a second and fills in the position between readings. It finds synced lyrics on LRCLIB (and remembers them, cover art and the song's Spotify page for songs you play), works out which line — or compact group of short lines during a fast passage — belongs to the current moment, and keeps the lyric and song on their own fixed card lines. Updates are planned a few seconds ahead so they land on free slots in Discord's budget (five per 20 seconds, at least four seconds apart). Scrubbing asks Spotify, through the same Windows media session, to jump to the chosen position. Cover art is looked up separately on Deezer first and Apple's iTunes Search API as fallback, and the song's Spotify page is resolved through Deezer and BiniLink with a search-link fallback. Separately and locally, Lilt can total your plays and listening time in a small SQLite file and show live diagnostics for each step; neither is uploaded. The dashboard presents all of this in four tabs — Now playing, Customize, Statistics and Logs — with the open tab kept in the address so reloads stay put.

Learn more about [Discord Rich Presence](https://discord.com/developers/docs/rich-presence/overview).

## About this repository

**Lilt is freeware, not open source.** You can download and use the app for free, but the source code is kept private; this repository holds the documentation, licence, screenshots and releases. Please don't redistribute or modify the app except as allowed in the [LICENSE](LICENSE).

- **Setup help** — [guide.md](guide.md) covers every step from download to your first lyric.
- **Built with** TypeScript, Node.js, [LRCLIB](https://lrclib.net), BiniLink and Discord's local Rich Presence IPC. Lilt is not affiliated with Spotify, Discord, Apple, Deezer or BiniLink; all trademarks belong to their owners.
- **Found a problem?** [Open an issue](https://github.com/ady-exe/lilt/issues) and mention your Windows version, what you were playing and what the dashboard showed.

---

## Important

Lilt's application logic code is 80-85% human-written. AI assistance was used for the documentation, error correction, visual assets and parts of the dashboard styling.

- **Application code** — majority written by hand: Windows media-session playback, seeking, lyric matching, Discord Rich Presence, dashboard behaviour and the local server.
- **Documentation** — `README.md` and `guide.md` were drafted and edited with AI assistance, then reviewed and checked against how Lilt behaves.
- **Artwork and illustrations** — the app icon and all media (images and videos) in `docs/` (such as the Discord preview) were created with AI tools. The dashboard and guide screenshots are captures of the real Lilt interface. Media referencing apps we do not own may not be 100% accurate, but do enough to express the idea clearly.
- **Styling** — parts of the dashboard CSS (served at `http://127.0.0.1:43820`) were written with AI assistance.

The main AI tools used were DeepSeek 4.1 Flash and Gemini 4 Argon via OpenCode. 
I used AI for the non-coding aspects of the project due to lack of experience in those fields (editing etc), and just not being bothered to write out the README.md/guide.md
If anything made/assisted with AI tools is changed to have been made by myself or another person, I will update this to be as transparent as possible. 


This disclosure is also in [important.md](important.md).

---

<p align="center"><sub>Lilt — the lyric you're hearing, on your Discord status. © 2026 ady. All rights reserved.</sub></p>
