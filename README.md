# Lilt

<div align="center">
  <img src="docs/icon.png" alt="Lilt icon" width="96">
  <h3>The lyric you're hearing, on your Discord status.</h3>
  <p>Lilt shows the Spotify song you're playing <em>and the line you're hearing right now</em> on Discord Rich Presence, in sync with the music.</p>
  <p>
    <a href="https://github.com/ady-exe/lilt/releases/latest"><img alt="Download for Windows" src="https://img.shields.io/badge/download-Windows%2010%20%7C%2011-ff5f8f?style=flat-square&labelColor=1c1d22"></a>
    <img alt="Version" src="https://img.shields.io/badge/version-1.0.0-a78bfa?style=flat-square&labelColor=1c1d22">
    <img alt="Licence" src="https://img.shields.io/badge/licence-freeware%20%C2%B7%20source%20private-ffb56b?style=flat-square&labelColor=1c1d22">
  </p>
</div>

![The Lilt dashboard while Blinding Lights by The Weeknd is playing](docs/dashboard.png)

## Download

**[⬇ Download Lilt.exe](https://github.com/ady-exe/lilt/releases/latest/download/Lilt.exe)** &nbsp;·&nbsp; [All releases](https://github.com/ady-exe/lilt/releases) &nbsp;·&nbsp; [SHA-256 checksum](https://github.com/ady-exe/lilt/releases/latest/download/SHA256SUMS.txt)

- **Windows 10 or 11 (64-bit).** One file of about 89 MB (it bundles its own runtime) — no installer, no admin rights, nothing else to install.
- **Check the download (optional).** In PowerShell run `Get-FileHash .\Lilt.exe -Algorithm SHA256` and compare the result with `SHA256SUMS.txt`.
- **Unsigned app.** Lilt has no paid code-signing certificate, so Windows SmartScreen may say *"Windows protected your PC"*. Choose **More info → Run anyway**.

Double-click **Lilt.exe**. A small console window opens and your browser shows the dashboard at `http://127.0.0.1:43820`. Keep the console window open while you listen; closing it stops Lilt (and clears your Discord status). To start Lilt with Windows, put a shortcut to `Lilt.exe` in your Startup folder (`Win+R` → `shell:startup`).

New to Lilt? Open **[guide.md](guide.md)** for a step-by-step setup walkthrough with pictures.

## What you get on Discord

![Illustration of how Lilt looks on Discord](docs/discord.png)

> An illustration of how the activity appears on Discord. The exact look depends on your Discord version and theme.

- **Title** — `Blinding Lights — The Weeknd`
- **Status line** — the lyric you're hearing at that moment, e.g. `I've been on my own for long enough`
- **Album art** with the album name on hover, plus an optional **Listen on Spotify** button
- **Elapsed / remaining progress bar** that stays accurate between updates
- **Paused?** The current line stays up without a progress bar (you can turn this off)

Lilt keeps a single activity up to date, so your profile stays clean and reads like a tiny lyric screen.

## Set up

> **First time here?** Follow the step-by-step walkthrough in **[guide.md](guide.md)** — every click, screenshot, a checklist and fixes for the most common snags.

Lilt runs entirely on your PC. You need two free IDs so it can talk to Spotify and Discord on your behalf. Neither is a password, and both stay on your computer.

### 1. Discord (about a minute)

1. Open the [Discord Developer Portal](https://discord.com/developers/applications) → **New Application** → name it `Lilt` (or anything else — this name is what friends see in *"Listening to …"*).
2. On **General Information**, copy the **Application ID**.
3. In the Lilt dashboard, paste it under **Connections → Discord Application ID** and press **Save changes**.
4. Keep the **Discord desktop app** open and signed in on the same PC. No bot, no token, no login.

### 2. Spotify (about two minutes)

1. Open the [Spotify Developer Dashboard](https://developer.spotify.com/dashboard) → **Create app**. Any name and description will do; tick **Web API**.
2. Add this **Redirect URI** exactly: `http://127.0.0.1:43820/callback` → **Save**.
3. Open your new app → **Settings** → copy the **Client ID**.
4. In Lilt, paste it under **Connections → Spotify Client ID**, press **Save changes**, then **Connect Spotify** and approve access in the browser tab that opens.
5. Press play on a song in Spotify. The dashboard comes alive and Discord updates within a few seconds.

> The Redirect URI must match character for character (including `http`, `127.0.0.1` and `/callback`). If you launch Lilt with a different `LILT_PORT`, use that port in the Redirect URI too.

### 3. Make sure Discord shows activities

In Discord: **User Settings → Activity Privacy** → enable *"Share your detected activities with others"* (the wording varies slightly between versions). If Spotify's own Discord status keeps replacing Lilt, open **User Settings → Connections → Spotify** and turn off *"Display Spotify as your status"*. The **Test Discord status** button in Lilt is the quickest way to check the connection.

## The dashboard

- **Now playing card** — album art, title, artist, the live lyric line, a smooth progress bar, and a small note telling you whether it's live on Discord or waiting for a free update slot.
- **Connections** — the two IDs, the Redirect URI with a copy button, Connect / Reconnect / Disconnect Spotify, Test Discord status and Reconnect Discord.
- **Preferences**
  - **Show while paused** — keep the current line up while playback is paused.
  - **"Listen on Spotify" button** — add the button to the Discord activity.
  - **Clickable song and artwork** — clicking the title or cover on Discord opens the track in Spotify.
  - **Instrumental text** — what to show during intros, breaks and instrumental tracks (default `♪ ♪`).
  - **Lyric delay (ms)** — positive values show lyrics later, negative values show them earlier (±5000 ms), for when Spotify and LRCLIB disagree slightly.

Your settings and Spotify sign-in are stored in `%APPDATA%\Lilt` and nowhere else.

## Good to know

- **Lyrics come from [LRCLIB](https://lrclib.net)**, a free community database of synced lyrics. Lilt searches by title, artist and track length and picks the closest match. If LRCLIB has no synced lyrics for a song, the status line says *Lyrics not available* (or your instrumental text) until the next song.
- **Ads, private sessions and silence clear the status** until music comes back. Lyrics from the current song are cached, so returning to it is instant.
- **Discord limits apps to 5 activity updates per 20 seconds.** Lilt handles this for you: when the limit is full it waits for the next free slot and sends whichever line is current *then*. During very fast lyrics a line may stay up a bit longer instead of the status lagging behind the music.
- **Seeking and pausing** are picked up within a couple of seconds. A new song holds the previous status briefly (up to 1.5 s) while its lyrics load, so the activity doesn't flash a placeholder unnecessarily.
- **Podcasts** can appear as the current item, but synced lyrics exist only for music tracks.
- **Spotify session expired?** Press **Connect Spotify** again. If you replace your Spotify app or Client ID, Lilt signs out automatically so the old tokens can't be mixed with the new app.

## Privacy

Lilt is local-first. There is no Lilt account, no Lilt server and no analytics.

| What | Where it goes |
| --- | --- |
| Spotify playback & account | Spotify Web API (`api.spotify.com`, `accounts.spotify.com`) — read-only "currently playing" scope, sign-in with PKCE so no client secret is involved |
| Lyrics lookup | LRCLIB (`lrclib.net`) — song title, artist, album and length are sent to find lyrics |
| Discord status | Your local Discord desktop app, through its own IPC pipe — nothing leaves your PC for this |
| Album art | Loaded by Discord from the artwork URL Spotify provides |

Your Spotify tokens are stored in `%APPDATA%\Lilt\secrets.json` on your PC. The dashboard runs on `127.0.0.1` only, rejects requests from other websites, and never sends tokens to the browser.

## Troubleshooting

| Symptom | Try this |
| --- | --- |
| Browser doesn't open | Go to `http://127.0.0.1:43820` yourself. If Lilt was already running, the new launch just opens the existing dashboard. |
| Discord says **Open Discord** | Start the Discord **desktop** app and sign in; the browser version can't show Rich Presence. Then press **Reconnect Discord**. |
| Discord says **Connected** but nothing shows | Check Activity Privacy in Discord (see [step 3](#3-make-sure-discord-shows-activities)), turn off Spotify's own Discord status, and try **Test Discord status**. |
| Spotify says **Invalid redirect URI** | Add `http://127.0.0.1:43820/callback` exactly to your Spotify app's Redirect URIs and save it. |
| Spotify login fails with *client* or *session expired* | Re-copy the Client ID from the Spotify dashboard, save, and press **Connect Spotify** again. |
| **Lyrics not available** | LRCLIB has no synced lyrics for that track. Instrumentals and podcasts never have lyrics. |
| Status is behind or ahead of the music | Adjust **Lyric delay** in Preferences. |
| Port 43820 is already used by something else | Launch with another port, e.g. `set LILT_PORT=43821 && Lilt.exe` (PowerShell: `$env:LILT_PORT=43821; .\Lilt.exe`), and add `http://127.0.0.1:43821/callback` to your Spotify app. |
| Want a clean slate | Close Lilt and delete `%APPDATA%\Lilt`; you'll reconnect Spotify on the next launch. |

Still stuck? `%APPDATA%\Lilt\lilt.log` has a short, plain-text history of what Lilt tried to do.

## How it works

```
 Spotify  ──(currently playing, every 2 s)──▶  Lilt  ──(lyrics lookup)──▶  LRCLIB
                                                │
                                                ├── picks the current synced line
                                                ├── (checks for seeks and pauses)
                                                └──▶  Discord (local IPC)  ──▶  your status
```

Lilt asks Spotify what's playing every two seconds, extrapolates the playback position between answers, finds synced lyrics on LRCLIB (and remembers them for the songs you've played), works out which line belongs to the current moment, and pushes it to Discord when an update slot is free. Learn more about the [Spotify Web API](https://developer.spotify.com/documentation/web-api) and [Discord Rich Presence](https://discord.com/developers/docs/rich-presence/overview).

## About this repository

**Lilt is freeware, not open source.** You can download and use the app for free, but the source code is kept private; this repository only contains the documentation, licence and ready-to-run releases. Please don't redistribute or modify the app except as allowed in the [LICENSE](LICENSE).

- **Inspired by** the idea of [Statusify](https://github.com/KurepaBoss/Statusify) — Lilt is an independent project with its own design, code and features.
- **Setup help** — [guide.md](guide.md) explains every step from download to your first lyric.
- **Built with** TypeScript, Node.js, [LRCLIB](https://lrclib.net) and Discord's local Rich Presence IPC. No Spotify, Discord or LRCLIB affiliation; all trademarks belong to their owners.
- **Version 1.0.0** — Windows 10/11 64-bit. Found a bug? [Open an issue](https://github.com/ady-exe/lilt/issues) and mention your Windows version, what you were playing and what the dashboard showed.

---

<p align="center"><sub>Lilt — the lyric you're hearing, on your Discord status. © 2026 ady. All rights reserved.</sub></p>
