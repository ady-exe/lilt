# Lilt

<div align="center">
  <img src="docs/icon.png" alt="Lilt icon" width="96">
  <h3>The lyric you're hearing, on your Discord status.</h3>
  <p>Lilt shows the Spotify song you're playing <em>and the line you're hearing right now</em> on Discord Rich Presence, in sync with the music.</p>
  <p>
    <a href="https://github.com/ady-exe/lilt/releases/latest"><img alt="Download for Windows" src="https://img.shields.io/badge/download-Windows%2010%20%7C%2011-ff5f8f?style=flat-square&labelColor=1c1d22"></a>
    <img alt="Version" src="https://img.shields.io/badge/version-1.2.2-a78bfa?style=flat-square&labelColor=1c1d22">
    <img alt="Licence" src="https://img.shields.io/badge/licence-freeware%20%C2%B7%20source%20private-ffb56b?style=flat-square&labelColor=1c1d22">
  </p>
</div>

![The Lilt dashboard while Blinding Lights by The Weeknd is playing](docs/dashboard.png)

## Download

**[⬇ Download Lilt.exe](https://github.com/ady-exe/lilt/releases/latest/download/Lilt.exe)** &nbsp;·&nbsp; [All releases](https://github.com/ady-exe/lilt/releases) &nbsp;·&nbsp; [SHA-256 checksum](https://github.com/ady-exe/lilt/releases/latest/download/SHA256SUMS.txt)

- **Windows 10 or 11 (64-bit).** One file of about 89 MB (it bundles its own runtime) — no installer, no admin rights, nothing else to install.
- **Works with a free Spotify account.** No Spotify Premium, no Spotify Developer app, no Spotify login. Lilt reads what the Spotify **desktop app** is playing on the same PC through Windows' own media controls.
- **Check the download (optional).** In PowerShell run `Get-FileHash .\Lilt.exe -Algorithm SHA256` and compare the result with `SHA256SUMS.txt`.
- **Unsigned app.** Lilt has no paid code-signing certificate, so Windows SmartScreen may say *"Windows protected your PC"*. Choose **More info → Run anyway**.

Double-click **Lilt.exe**. A small console window opens and your browser shows the dashboard at `http://127.0.0.1:43820`. Keep the console window open while you listen; closing it stops Lilt (and clears your Discord status). To start Lilt with Windows, put a shortcut to `Lilt.exe` in your Startup folder (`Win+R` → `shell:startup`).

New to Lilt? Open **[guide.md](guide.md)** for a step-by-step setup walkthrough with pictures.

## What you get on Discord

![Illustration of how Lilt looks on Discord](docs/discord.png)

> An illustration of how the activity appears on Discord. The exact look depends on your Discord version and theme.

- **Title and lyric** — when the lyric fits on one line, the card reads `Blinding Lights — The Weeknd` on top with the lyric below it. A longer lyric (up to two lines' worth) is split across both lines at a word break — e.g. `I've been on my own` / `for long enough` — so the whole line stays readable on phone and PC; `Blinding Lights — The Weeknd` then moves to the album art's hover text
- **Fast passages** — during very fast lyrics Lilt can group a couple of lines into one status, e.g. `Line one, Line two`, capped so the group fits the card's two lines, keeping pace without hitting Discord's update limit
- **Album art** with the album name on hover when a confident artwork match is found (or the song and artist while a long lyric uses both lines), plus an optional **Listen on Spotify** button
- **Elapsed / remaining progress bar** that stays accurate between updates
- **Paused?** The current line stays up without a progress bar (you can turn this off)

Lilt keeps a single activity up to date, so your profile stays clean and reads like a tiny lyric screen.

## Set up

> **First time here?** Follow the step-by-step walkthrough in **[guide.md](guide.md)** — every click, screenshot, a checklist and fixes for the most common snags.

Lilt runs entirely on your PC. You need **one** free ID — the Discord Application ID — plus the Spotify desktop app playing on this PC. Nothing is a password, and nothing leaves your computer except the song details needed for lyric and artwork lookups.

### 1. Discord (about a minute)

1. Open the [Discord Developer Portal](https://discord.com/developers/applications) → **New Application** → name it `Lilt` (or anything else — this name is what friends see in *"Listening to …"*).
2. On **General Information**, copy the **Application ID**.
3. In the Lilt dashboard, paste it under **Connections → Discord Application ID** and press **Save changes**.
4. Keep the **Discord desktop app** open and signed in on the same PC. No bot, no token, no login.

### 2. Spotify desktop app (no setup inside Lilt)

1. Install the **Spotify desktop app** on the same PC and sign in with a **free or Premium** Spotify account.
2. Start a song **in the desktop app on this PC**. Lilt picks it up automatically within a couple of seconds — there is no Spotify button to press, no Client ID to paste and no browser login.
3. Keep the Spotify desktop app open while you listen. Playback on your phone, another computer, a smart speaker or the Spotify web player isn't visible to Lilt.

There is **no Spotify Developer app, Redirect URI or Spotify login** in version 1.2.2. A free account is all you need; ads simply hide the status until the music resumes.

### 3. Make sure Discord shows activities

In Discord: **User Settings → Activity Privacy** → enable *"Share your detected activities with others"* (the wording varies slightly between versions). If Spotify's own Discord status keeps replacing Lilt, open **User Settings → Connections → Spotify** and turn off *"Display Spotify as your status"*. The **Test Discord status** button in Lilt is the quickest way to check the connection.

## The dashboard

- **Now playing card** — album art (when matched), title, artist, the live lyric line, a smooth progress bar, and a small note telling you whether it's live on Discord or waiting for a free update slot.
- **Connections** — your Discord Application ID, a note about what Spotify desktop is doing, **Test Discord status** and **Reconnect Discord**.
- **Preferences**
  - **Show while paused** — keep the current line up while playback is paused.
  - **"Listen on Spotify" button** — add the button to the Discord activity.
  - **Clickable song and artwork** — clicking the title or cover on Discord opens a Spotify search for the song.
  - **Instrumental text** — what to show during intros, breaks and instrumental tracks (default `♪ ♪`).
  - **Lyric delay (ms)** — positive values show lyrics later, negative values show them earlier (±5000 ms), for when Spotify and LRCLIB disagree slightly.

Your settings are stored in `%APPDATA%\Lilt\config.json` and nowhere else.

## Good to know

- **Lyrics come from [LRCLIB](https://lrclib.net)**, a free community database of synced lyrics. Lilt searches by title, artist and track length and picks the closest match. If LRCLIB has no synced lyrics for a song, the status line says *Lyrics not available* (or your instrumental text) until the next song.
- **Cover art is a bonus, not a guarantee.** Lilt looks the track up in Deezer's public search API first and falls back to Apple's iTunes Search API, and only uses a cover when the title and artist both match confidently (punctuation, apostrophes, accents, non-Latin scripts, censored titles and common remix/sped-up/from-the-film tags are handled). If there's no match — a very new or niche track, for example — the app still shows the song and lyric with a fallback music-note icon; a failed artwork lookup is retried automatically.
- **Links open a Spotify search.** Windows' media session exposes the song title and artist but not Spotify's track ID, so the **Listen on Spotify** button and clickable title/artwork open `open.spotify.com/search/…` for that song instead of a direct track page.
- **Spotify desktop on this PC only.** Lilt follows the Windows media session of the Spotify desktop app on the same PC as Discord. Phone, web-player and other-device playback won't show up.
- **Ads, a closed Spotify app and silence clear the status** until music comes back. Lyrics and artwork from the current song are cached, so returning to it is instant.
- **Discord limits apps to 5 activity updates per 20 seconds.** Lilt plans ahead for this. Slow songs stay line by line; when lines arrive faster than Discord allows, Lilt groups the next few lines into one status (joined with `, ` or a space after sentence punctuation, capped at about 68 characters so the group fits Discord's two card lines) and places each change on a free update slot. A single longer lyric is split across both card lines at a word break so it isn't cut off with `…`; anything longer than both lines is truncated with `…`. As soon as the lyrics slow down or there's a break, it goes back to single lines, so the status stays in time instead of lagging behind or being rejected.
- **Seeking and pausing** are picked up within a couple of seconds. A new song holds the previous status briefly (up to 1.5 s) while its lyrics load, so the activity doesn't flash a placeholder unnecessarily.
- **Podcasts** can appear as the current item, but synced lyrics exist only for music tracks.
- **Upgrading from an older version?** Replace `Lilt.exe`; your Discord Application ID and preferences are kept. Version 1.2.2 improves cover-art matching and adds Deezer as the first lookup source with iTunes as fallback, and retries a failed artwork lookup. Version 1.2.1 splits long lyric lines across both Discord card lines so they stay readable on phone and PC, and caps grouped fast lines to fit the card. Version 1.2.0 added automatic grouping of fast lyrics — nothing to configure. Coming from 1.0.0, the old Spotify Client ID in `config.json` is ignored and the old `secrets.json` sign-in file is deleted automatically; you no longer need the Spotify Developer app or Spotify login.

## Privacy

Lilt is local-first. There is no Lilt account, no Lilt server and no analytics.

| What | Where it goes |
| --- | --- |
| Spotify playback | Stays on your PC — read locally from the Spotify desktop app's Windows media session. Lilt never contacts Spotify's servers and has no Spotify login or tokens. |
| Lyrics lookup | LRCLIB (`lrclib.net`) — song title, artist, album and length are sent to find lyrics |
| Cover art lookup | Deezer (`api.deezer.com`) first, then Apple iTunes Search API (`itunes.apple.com`) as fallback — song title and artist are sent to look for cover art; the matched image itself is loaded from Deezer's or Apple's image servers |
| Discord status | Your local Discord desktop app, through its own IPC pipe — nothing leaves your PC for this |

The dashboard runs on `127.0.0.1` only and rejects requests from other websites. `%APPDATA%\Lilt` holds just your `config.json` and `lilt.log`; any old Spotify sign-in file from version 1.0.0 is removed on launch.

## Troubleshooting

| Symptom | Try this |
| --- | --- |
| Browser doesn't open | Go to `http://127.0.0.1:43820` yourself. If Lilt was already running, the new launch just opens the existing dashboard. |
| Discord says **Open Discord** | Start the Discord **desktop** app and sign in; the browser version can't show Rich Presence. Then press **Reconnect Discord**. |
| Discord says **Connected** but nothing shows | Check Activity Privacy in Discord (see [step 3](#3-make-sure-discord-shows-activities)), turn off Spotify's own Discord status, and try **Test Discord status**. |
| Spotify pill says **Open Spotify** | Open the Spotify desktop app on this PC and play a song. Playback from your phone or another device isn't visible. |
| Spotify pill says **Problem** | Lilt couldn't read Windows' media session. Hover the pill for the message, restart Lilt, and check `%APPDATA%\Lilt\lilt.log` if it continues. |
| No cover art, only the music-note icon | Lilt found no confident cover-art match for that track; song, lyric and progress still work. |
| **Lyrics not available** | LRCLIB has no synced lyrics for that track. Instrumentals and podcasts never have lyrics. |
| Status is behind or ahead of the music | Adjust **Lyric delay** in Preferences. |
| Port 43820 is already used by something else | Launch with another port, e.g. `set LILT_PORT=43821 && Lilt.exe` (PowerShell: `$env:LILT_PORT=43821; .\Lilt.exe`). No Spotify setting needs changing. |
| Want a clean slate | Close Lilt and delete `%APPDATA%\Lilt`; you'll only need to paste your Discord Application ID again. |

Still stuck? `%APPDATA%\Lilt\lilt.log` has a short, plain-text history of what Lilt tried to do.

## How it works

```
  Spotify desktop app  ──▶  Windows media session  ──▶  Lilt  ──(lyrics lookup)──▶  LRCLIB
                                                       │
                                                       ├── picks the current line, grouping fast lines to fit Discord's limit
                                                       ├── (checks for seeks and pauses)
                                                       ├── (artwork lookup)──▶  Deezer, then Apple iTunes Search
                                                       └──▶  Discord (local IPC)  ──▶  your status
```

Lilt reads the Spotify desktop app's playback from Windows' media controls several times a second, extrapolates the playback position between readings, finds synced lyrics on LRCLIB (and remembers them for the songs you've played), and works out which line — or compact group of lines during a fast passage — belongs to the current moment. It fits long lyric lines across both card lines so phone and PC show the whole line, plans a few seconds ahead so each update lands on a free slot in Discord's five-per-20-seconds budget, then pushes it to Discord. Cover art is looked up separately in Deezer first and Apple's iTunes Search API as a fallback, and shown only when the title and artist match confidently. Learn more about [Discord Rich Presence](https://discord.com/developers/docs/rich-presence/overview).

## About this repository

**Lilt is freeware, not open source.** You can download and use the app for free, but the source code is kept private; this repository only contains the documentation, licence and ready-to-run releases. Please don't redistribute or modify the app except as allowed in the [LICENSE](LICENSE).

- **Setup help** — [guide.md](guide.md) explains every step from download to your first lyric.
- **Built with** TypeScript, Node.js, [LRCLIB](https://lrclib.net) and Discord's local Rich Presence IPC. No Spotify, Discord, Apple, Deezer or LRCLIB affiliation; all trademarks belong to their owners.
- **Version 1.2.2** — Windows 10/11 64-bit. Works with a free Spotify account — no Premium, no Spotify Developer app, no Spotify login. Found a bug? [Open an issue](https://github.com/ady-exe/lilt/issues) and mention your Windows version, what you were playing and what the dashboard showed.

---

## Important

This tool is partially AI. 

Yes, I can programme/code in many languages fluently, I just wanted this kind of tool quickly, and didn't have time to commit to it fully.

**The parts that are written by AI are the following:**
- guide.md
- readme.md (excluding this portion)
- any images that you find on the tool (such as the icon, the images in the readme, etc)
- parts of the CSS on https://127.0.0.1:43820

All genuine code is human-written by myself, as this kind of tool is fairly simple. I just don't have experience in GFX, and couldn't be bothered to write out the guide/readme.
The model I used is Deepseek 4.1 via Opencode
This is also written in "important.md" 

---

<p align="center"><sub>Lilt — the lyric you're hearing, on your Discord status. © 2026 ady. All rights reserved.</sub></p>
