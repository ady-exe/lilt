# Lilt

<div align="center">
  <img src="docs/icon.png" alt="Lilt icon" width="96">
  <h3>The lyric you're hearing, on your Discord status.</h3>
  <p>Lilt shows the Spotify song you're playing, and the line you're hearing right now, on Discord Rich Presence — in sync with the music.</p>
  <p>
    <a href="https://github.com/ady-exe/lilt/releases/latest"><img alt="Download for Windows 10 and 11" src="https://img.shields.io/badge/download-Windows%2010%20%7C%2011-ff5f8f?style=flat-square&labelColor=1c1d22"></a>
    <img alt="Version 2.3.0" src="https://img.shields.io/badge/version-2.3.0-a78bfa?style=flat-square&labelColor=1c1d22">
    <img alt="Freeware, source private" src="https://img.shields.io/badge/freeware%20%C2%B7%20source%20private-ffb56b?style=flat-square&labelColor=1c1d22">
  </p>
</div>

<p align="center">
  <a href="https://github.com/ady-exe/lilt/releases/tag/trailer">🎬 Watch our trailer!</a>
</p>

![The Lilt dashboard while Blinding Lights by The Weeknd is playing](docs/dashboard.png)

## Download

**[Download Lilt.exe](https://github.com/ady-exe/lilt/releases/latest/download/Lilt.exe)** · [All releases](https://github.com/ady-exe/lilt/releases) · [SHA-256 checksum](https://github.com/ady-exe/lilt/releases/latest/download/SHA256SUMS.txt)

- **Windows 10 or 11, 64-bit.** One file of about 90 MB with its own runtime. No installer, no console window and **no administrator rights** (no UAC prompt).
- **Spotify desktop app on this same PC only.** Lilt reads the playback of the Spotify desktop app running alongside Discord on this Windows PC. Playback on another device or in the Spotify web player will not appear.
- **Any Spotify account, free or Premium.** No Premium subscription, no Spotify Developer app, no Client ID and no Spotify login.
- **Unsigned freeware.** Lilt is closed-source freeware (the source is kept private). There is no paid code-signing certificate, so Windows SmartScreen may say *"Windows protected your PC"* — choose **More info → Run anyway**. That warning is about trust in a new unsigned download, not about permissions: Lilt runs as a normal user and never asks for administrator rights. You can check the download first: in PowerShell run `Get-FileHash .\Lilt.exe -Algorithm SHA256` and compare it with `SHA256SUMS.txt`.
- **A proper Windows desktop app.** Double-click `Lilt.exe` and a **Lilt window opens with its own icon and taskbar entry** — no command prompt, no browser tab. The dashboard is shown inside the Microsoft Edge WebView2 Runtime that comes with Windows 10/11 (nothing Chromium-sized is bundled). **Closing the window hides Lilt to the system tray**, where a right-click gives **Open Lilt**, **Pause/Resume Discord presence**, **Reconnect Discord**, **Open in browser**, **Start with Windows** and **Quit Lilt**. If the WebView2 Runtime is missing, Lilt falls back to opening the dashboard in your default browser from the tray. To upgrade, use **Settings -> Updates** (Lilt checks GitHub Releases, downloads the new `Lilt.exe`, verifies it and restarts on it) or replace `Lilt.exe` yourself; your settings and listening statistics are kept. The tray menu also has **Spotify playback** controls and **Check for updates...**.

**Updates happen inside the app.** Lilt checks GitHub Releases on launch and every few hours; when a newer version exists an **Update** pill and a tray notification appear. Open **Settings → Updates**, press **Download update** and then **Restart & update**: Lilt verifies the download against the release's `SHA256SUMS.txt`, closes cleanly, swaps `Lilt.exe` and reopens on the new version. Your settings, Discord Application ID, statistics and backups are kept. Replacing `Lilt.exe` by hand still works too.

**Closing or minimizing the window hides Lilt to the tray and releases WebView2**, so its browser processes stop while the lyric keeps updating. Reopening from the tray builds the window again.

New here? **[guide.md](guide.md)** walks through every click with screenshots, a checklist and fixes for common snags.

## What you get on Discord

![Illustration of how Lilt looks on Discord](docs/discord.png)

> An illustration — the exact look depends on your Discord version and theme.

- **A desktop app, not a browser tab** — its own window, title bar, taskbar icon and tray icon; closing the window keeps Lilt running quietly in the tray until you choose **Quit Lilt**. No console window to mistake for something else, and no administrator rights needed.
- **A tidy, tabbed dashboard** - **Now playing** keeps the live card, playback buttons and seek bar front and centre, **Customize** holds Preferences, **Statistics** gives your local listening counts room, **Logs** pairs live diagnostics with recent log lines, copyable diagnostics and Local data controls, and **Settings** gathers your Discord Application ID, desktop app controls, updates and troubleshooting. Tabs have icons and a gradient pill that slides to the active tab; the tab bar stays pinned at the top while you scroll, and the status pills stay in the corner on every tab. The title bar is dark and matched to the window.
- **Playback controls and synced scrubbing** - previous, play/pause and next buttons sit on the Now playing card and in the tray's **Spotify playback** submenu. Dragging the progress bar stays in sync: Lilt ignores stale pre-seek samples until Spotify reports the new position, so lyrics do not jump or drift after scrubbing or skipping.
- **A short first-run tour** - on first launch a small six-step tour highlights Now playing, the tabs, Connections and Updates, and can be skipped any time with **Skip tour**, **Esc** or the arrow keys. It is remembered after that and can be replayed from **Settings -> Troubleshooting -> Replay tour**.
- **First-launch setup and a Settings tab** - on a fresh start with no Discord Application ID, Lilt opens Settings with a short three-step setup card. Start with Windows, pause/resume Discord presence, Reconnect Discord, Reconnect Spotify, Open in browser, Quit Lilt, automatic update checks and "Open dashboard when a song starts" all live there too, with a live troubleshooting tip and one-click **Copy diagnostics**. The old Good to know box is gone and explanatory text inside the app has been trimmed.
- **The current lyric, in sync** — the song and artist plus the line you're hearing, each on its own fixed card line so they never swap places. Lilt sends the lyric whole up to Discord's 128-character field limit and lets Discord show as much as fits in its activity card. During very fast passages Lilt can group a few short lyric lines into one update within the same limit so it keeps up with Discord's update limit; instrumental text always stays on its own line and is never joined to a lyric.
- **Album art** when a confident match is found, an always-present **View in GitHub** button that opens the public Lilt page, an optional **Listen on Spotify** button, and clickable song, lyric and artwork that open the song's actual Spotify page (or a search for it when the page can't be resolved).
- **A live progress bar you can scrub** - drag the progress bar on the dashboard (or focus it and use the arrow keys) to jump to another point in the song in Spotify. Play/pause, next and previous are right above it.
- **Sensible pauses and ads** — the current line stays up when paused (you can turn this off), and ads or a closed Spotify app clear the status until the music returns.
- **Optional local statistics and live diagnostics** — the dashboard can count your listening time, plays, top artists and songs, a seven-day chart and recent history in a local database that survives updates. A **Diagnostics** card shows whether Spotify, lyrics, Discord and your last status update are working, with recent log lines and controls to clear statistics, clear logs or reset everything. No account, no cloud, nothing uploaded.

## Set up

You need **one free ID** — the Discord Application ID — plus the Discord and Spotify desktop apps on the same PC. Nothing is a password, and Lilt never asks you to log in to Spotify.

1. **Discord:** open the [Discord Developer Portal](https://discord.com/developers/applications) → **New Application**, name it `Lilt` (or anything — this is what friends see after *"Listening to …"*), copy its **Application ID**, paste it into Lilt under **Settings -> Connections** and press **Save changes**. Keep the **Discord desktop app** open.
2. **Spotify:** play a song in the **Spotify desktop app on this PC**. Lilt picks it up within a couple of seconds. There is nothing to set up inside Lilt.
3. **Discord privacy:** in Discord, open **User Settings → Activity Privacy** and turn on *"Share your detected activities with others"*. Under **Connections → Spotify**, turn off *"Display Spotify as your status"* so it doesn't replace Lilt's lyric. The **Test Discord status** button in Lilt is the quickest way to check.

More detail, including the dashboard tour, is in **[guide.md](guide.md)**.

## Preferences

Everything is saved in `%APPDATA%\Lilt\config.json` (with a safety copy in `Documents\Lilt Backups`). Preferences apply when you press **Save preferences** on the **Customize** tab; switches on the **Statistics** and **Settings** tabs (recording statistics, automatic update checks, open on play, Start with Windows, Discord presence) apply immediately.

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
| **Start with Windows** | **Settings -> Desktop app** (or the tray menu). Starts Lilt hidden in the tray when you sign in; per-user, no admin. |
| **Open dashboard when a song starts** | **Settings -> Desktop app**. Brings the Lilt window up automatically when a new song begins; off by default. |
| **Check for updates automatically** | **Settings -> Updates**. Checks GitHub Releases at launch and every six hours and shows the Update pill/tray notification; off means manual checks only. |

## Good to know

- **Lyrics come from [LRCLIB](https://lrclib.net)**, a free community database of synced lyrics. Lilt matches on title, artist and track length. If LRCLIB has no synced lyrics, the card says *"Lyrics not available"*.
- **Cover art is best-effort.** Lilt checks Deezer's public search first and falls back to Apple's iTunes Search API, and only uses a cover when the title and artist both match confidently. A failed lookup is retried; a clean miss just leaves the music-note icon while everything else keeps working.
- **Links open the song's Spotify page.** Lilt matches the track on Deezer and looks up its Spotify track ID through BiniLink, so the button and links open `open.spotify.com/track/…` when it can. Windows' media session gives Lilt only the title and artist, so for a new, niche or offline lookup the links fall back to a Spotify search (`open.spotify.com/search/…`).
- **Discord allows five activity updates per 20 seconds, spaced at least four seconds apart.** Slow lyrics stay line by line. When lyric lines arrive faster than that, Lilt groups short upcoming lines into one status that fits Discord's 128-character field limit, for example `Line one, Line two`, and returns to single lines as soon as the lyrics slow down. Instrumental text is never grouped with lyrics. If lines arrive too fast to fit, Lilt shows the line playing at each free update instead of falling behind.
- **Activity buttons link to Spotify and GitHub.** The optional **Listen on Spotify** button opens the track page when Lilt can resolve it (or a Spotify search otherwise). Every activity also has a **View in GitHub** button that opens [the public Lilt page](https://github.com/ady-exe/lilt); Discord allows both buttons side by side without changing the lyric or song lines. Discord only shows activity buttons to **other people** viewing your profile, not on your own — the buttons in Lilt's dashboard preview are clickable links so you can check where they go.
- **Card layout and member-list status text are independent.** Pick which line sits on top of the activity card separately from what Discord shows after *"Listening to…"* in server and DM member lists. For example, a song-first card can still show the lyric in member lists. The dashboard preview updates as soon as either choice changes, and existing choices upgrade to the same card they had before.
- **Seeking uses Spotify's own controls and stays in sync.** The dashboard's progress bar asks Spotify to move to that point. Lilt keeps following the requested position and ignores stale pre-seek samples until Spotify publishes the new timeline, so the lyric and progress bar don't snap back after a scrub. If Spotify says the current track can't be repositioned, Lilt leaves playback alone and shows a message. Previous, play/pause and next use the same media session (Previous restarts a song that has played for a few seconds, matching Spotify's own behaviour).
- **The window close button hides Lilt (and releases WebView2); Quit really stops it.** Clicking the window's X, Alt+F4 or minimizing leaves Discord updates running in the tray and disposes the WebView2 window so its browser processes exit; reopening builds a fresh window. If Lilt's background service exits unexpectedly, the tray host restarts it automatically up to five times without losing settings or plays. Use **Quit Lilt** in the tray menu (or run `Lilt.exe --quit`) to stop the background service cleanly — statistics are finished, Discord is tidied and the log is closed. A second launch of `Lilt.exe` just brings the running window back. `Lilt.exe --tray` starts hidden in the tray; `Lilt.exe --browser` opens the dashboard in your default browser and keeps the tray icon.
- **No administrator rights.** The window, tray icon, Start with Windows entry, reading Spotify playback through Windows' media session and talking to Discord are all normal per-user things. Start with Windows writes a single entry under your own `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` and points at wherever `Lilt.exe` is now. Lilt's manifest asks for `asInvoker`, so Windows never shows a UAC prompt for it. **Pause Discord presence** from the tray is temporary — it clears your Discord activity until you choose **Resume Discord presence**; it doesn't change your saved preferences or pause your statistics.
- **Desktop app, not Electron - with measured memory numbers.** The downloaded `Lilt.exe` is a small native Windows host around the Node background service, a tiny native `LiltMedia.exe` Spotify helper and the Microsoft Edge WebView2 Runtime already present on Windows 10/11 instead of bundling a browser engine. 2.2.1 fixed a helper leak in 2.2.0 where `LiltMedia.exe` grew by roughly 1 MB/s (over 100 MB private after about 45 minutes); it now stays around 15-20 MB private. 2.3.0 slimmed the dashboard renderer (no blur/backdrop layers or animated orbs, 10 Hz progress timer instead of a 60 fps loop) and runs WebView2's local dashboard in one software-rendered browser process (`--single-process --disable-gpu`, SmartScreen still enabled). Measured on 2.3.0 with Spotify playing and all Lilt processes summed (Task Manager-style private working set, private bytes, working set, CPU):
  - **Hidden in tray, fresh:** 45.9 MB private WS, 112.8 MB private, 241.5 MB working set, 5 processes (0 WebView2), 0.46% of one CPU core.
  - **Dashboard open:** **105.0 MB private WS**, 186.7 MB private, 489.7 MB working set, 7 processes (2 WebView2), 3.16% of one core - under the 120 MB target.
  - **Hidden after closing the window:** 48.7 MB private WS, 116.1 MB private, 254.1 MB working set, 0 WebView2 processes, 0.85% of one core.
  - **Hidden 3-minute soak:** **49.7 MB private WS**, 117.5 MB private, 256.3 MB working set, 1.03 CPU-seconds over 181 s (0.57% of one core) - under the 55 MB and 1% targets.
  - **Helper:** 30-32 MB working set / 15-18 MB private in every state (maintained).
  - `--single-process` is outside Edge's normal supported multi-process architecture; it is used only for Lilt's own local dashboard, external links go to the default browser, and Lilt falls back to the browser if WebView2 fails. Removing that one flag returns the open-window footprint to roughly 130 MB private working set. The default browser is still available from Settings, the tray or `--browser`.
- **Your data survives updates, reinstalls and accidents.** Live files live in `%APPDATA%\Lilt`, separate from `Lilt.exe`: `config.json` (Discord Application ID and preferences), `statistics.db` (optional listening statistics), `lilt.log` and `host.log` (local diagnostic logs) and `data-version.json`. Lilt also keeps safety copies in `Documents\Lilt Backups`: `config.json` (the newest settings), `config.prev.json`, `statistics.db` (the newest stats snapshot) and `statistics.prev.db`. Settings are mirrored on every save; statistics are snapshotted at startup, every 30 seconds while a song plays and whenever a play ends. If `config.json` or `statistics.db` is missing or damaged - for example after replacing the exe, a crash or an uninstall that clears `%APPDATA%\Lilt` - Lilt restores the newest safety copy on the next launch (damaged files are kept aside as `statistics.db.damaged-<time>`). `%LOCALAPPDATA%\Lilt` is only a disposable app cache (extracted runtime files, WebView2 profile and downloaded updates); old versions are cleaned up automatically and deleting it while Lilt is stopped is safe.
- **Reset without uninstalling.** On the **Logs** tab under **Local data**, **Clear statistics** deletes saved plays (and the previous stats safety copy) but keeps settings and logs, **Clear logs** empties the logs but keeps settings and statistics, and **Reset everything** returns every setting to its default, deletes plays and logs and clears old settings backups. Each asks for a second click. Intentional clears update the safety copies too, so cleared data does not come back on the next launch. If you delete `%APPDATA%\Lilt` by hand while Lilt is stopped, the newest safety copies are restored next launch; delete `Documents\Lilt Backups` as well for a blank slate.
- **Upgrading is easy and a drop-in.** Use **Settings -> Updates** (Check for updates -> Download update -> Restart & update) or wait for the Update pill/tray notification; Lilt verifies the download against the release's SHA-256 and restarts on the new version without touching your data. Replacing `Lilt.exe` by hand also works. Coming from 1.0.0, the old Spotify Client ID is ignored and the old `secrets.json` sign-in file is deleted automatically.

## Version history

- **2.3.0** - Small QOL + memory/CPU target release: a skippable first-run tour (replayable from Settings via **Troubleshooting -> Replay tour**), a lighter dashboard renderer (no backdrop-filter blur layers or animated orbs, static background, progress updated by a 100 ms timer instead of a 60 fps loop), and WebView2's local dashboard runs in a single browser process with software rendering (`--single-process --disable-gpu`), keeping SmartScreen and other security features enabled. The media helper polls at 200 ms instead of 120 ms. Measured private working set, private bytes, working set and CPU: dashboard open **105.0 MB / 186.7 MB / 489.7 MB / 3.16% of one core** (under the 120 MB target, down from 146.3 MB); hidden fresh **45.9 MB / 112.8 MB / 241.5 MB / 0.46%**; hidden after close **48.7 MB / 116.1 MB / 254.1 MB / 0.85%**; 3-minute tray soak **49.7 MB / 117.5 MB / 256.3 MB / 0.57%** (under 55 MB and 1%). `LiltMedia.exe` stayed at 30-32 MB working set (15-18 MB private). See the release notes and README for the full table.
- **2.2.1** - Patch release from the 2.2.0 review: WebView2 keeps SmartScreen protection enabled, the updater fallback is rollback-safe (moves the old `Lilt.exe` aside to `Lilt.exe.old` instead of deleting it, installs the new copy, restores the old one if that fails, keeps the previous exe if a folder is read-only/locked, and launches the exe directly so a permission-limited install folder can restart), and the native `LiltMedia.exe` helper now releases its WinRT objects every few seconds. That last fix stops a leak in 2.2.0 where the helper's memory grew by roughly 1 MB/s (over 100 MB after about 45 minutes) and keeps it near 30 MB. Checksum verification still comes from the same GitHub release, so code signing / an independently signed manifest remains future work.
- **2.2.0** - Playback controls on Now playing and in the tray, synced scrubbing that ignores stale pre-seek samples, a Settings tab (Connections, Updates, Desktop app controls, Troubleshooting), first-launch setup, optional open-on-play, and in-app updates: check GitHub Releases, download and verify `Lilt.exe`, swap it in and restart with settings and statistics kept. Closing or minimizing now disposes WebView2 (Edge processes exit; reopening builds a fresh window), an unexpected backend exit is restarted automatically, and the native low-memory `LiltMedia.exe` helper replaces the PowerShell polling loop. Settings and statistics gain safety copies in `Documents\Lilt Backups` that restore missing or damaged files after updates, crashes or uninstalls; intentional clears remove old copies too. The Good to know box and clutter copy are gone, the first-launch setup opens Settings, the tray shows the current song with playback controls and update notices, and a failing background service recovers without losing data.
- **2.1.0** - A visual polish pass for the desktop app: the window now has a dark title bar tinted to match the dashboard, the tabs have icons and a gradient pill that slides smoothly between them, the tab bar stays pinned with a glass background while scrolling, and Customize keeps Connections and a **Good to know** card in view beside Preferences. Panels, cards, buttons and inputs are tidier, the seven-day chart uses slim rounded gradient bars, the scrollbars and selection are dark-themed, and tab/hover transitions are smoother. No behaviour or data changed.
- **2.0.0** — Lilt is now a native Windows desktop app. The single `Lilt.exe` opens its own window with the Lilt icon and taskbar entry (no console window, no browser tab), using the Microsoft Edge WebView2 Runtime that ships with Windows 10/11 instead of bundling Electron. Closing the window hides Lilt to the **system tray**, where a right-click menu offers **Open Lilt**, **Pause/Resume Discord presence**, **Reconnect Discord**, **Open in browser**, **Start with Windows** and **Quit Lilt**. Quit stops the hidden background service cleanly (statistics flushed, Discord cleared, log closed), and if the window disappears the backend follows it. No administrator rights or UAC prompt: Lilt runs as a normal user, and the browser dashboard remains available for development and from the tray. Everything from 1.6.0 and earlier — tabs, statistics, diagnostics, scoped resets, independent card layout and member-list status text, clickable preview buttons, lyrics, buttons, Spotify pages and seeking — is kept.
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
| Update check | GitHub's public Releases API (`api.github.com/repos/ady-exe/lilt/releases/latest`) - no account or identifier sent. The new `Lilt.exe` and its `SHA256SUMS.txt` are downloaded from the release on GitHub only when you press Download update. Automatic checks can be switched off in Settings; manual checks still work. |
| Listening statistics (optional) | `%APPDATA%\Lilt\statistics.db` - plays, listening time, top artists and songs, a seven-day chart and recent history, stored only on your PC, with safety copies in `Documents\Lilt Backups`. Switch **Record listening statistics** off to stop counting, or clear them from the dashboard (clears the old safety copies too). |
| Settings and backups | `%APPDATA%\Lilt\config.json` and `Documents\Lilt Backups\config.json` (plus previous copies) - Discord Application ID and preferences, kept on your PC so updates and reinstalls keep them. |
| Local logs | `%APPDATA%\Lilt\lilt.log` and `host.log` — plain-text diagnostic logs that stay on your PC. While songs play `lilt.log` records the artist, title and lookup results, so it can show what you listened to recently. The dashboard's Diagnostics card shows the newest lines. They are never uploaded. |
| Desktop window | The window is shown with the Microsoft Edge WebView2 Runtime already installed on Windows, reading only Lilt's own `http://127.0.0.1` page. Lilt bundles the WebView2 loader files needed to host it (see [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt)); there is no remote code, telemetry or Lilt server. `%LOCALAPPDATA%\Lilt` holds only extracted app/runtime files for the current version, the WebView2 profile and downloaded updates waiting to install. |

The dashboard listens on `127.0.0.1` only and rejects requests from other websites. `%APPDATA%\Lilt` holds only `config.json` (plus `config.json.bak`), the optional `statistics.db`, `lilt.log` and `host.log` (rotated at 512 KB / 256 KB) and `data-version.json`; `Documents\Lilt Backups` holds the newest and previous safety copies of settings and statistics. Clear statistics and logs from the dashboard at any time (which updates/removes the old safety copies too), or delete everything while Lilt is stopped for a blank slate. There is no account, cloud sync or analytics.

## Troubleshooting

| Symptom | Try this |
| --- | --- |
| No Lilt window opens | Check the system tray (the `^` arrow if Windows hides new icons) for the Lilt icon and choose **Open Lilt**. If it isn't running at all, start `Lilt.exe` again; a second launch brings the existing window to the front. If your antivirus removed it, restore it from quarantine or re-download and verify the SHA-256. |
| No tray icon or nothing happens | Another program may be blocking startup; check `%APPDATA%\Lilt\host.log` and `lilt.log`. You can still open the dashboard in your browser at `http://127.0.0.1:43820` while Lilt is running. |
| The dashboard opened in my browser instead of the Lilt window | The Microsoft Edge WebView2 Runtime isn't installed or failed to start, so Lilt fell back to your default browser (the tray icon still works). Install the WebView2 Runtime from `https://developer.microsoft.com/microsoft-edge/webview2/` and reopen Lilt. |
| Closing the window didn't stop Lilt | That's intentional: closing or minimizing hides Lilt to the tray so your lyric keeps updating and releases the window's WebView2 processes. Right-click the tray icon and choose **Quit Lilt** (or run `Lilt.exe --quit`, or use **Quit Lilt** in Settings) to stop it cleanly. |
| My settings or statistics disappeared after an update or reinstall | Lilt restores missing or damaged `config.json`/`statistics.db` from the newest safety copy in `Documents\Lilt Backups` on the next launch. If you used **Clear statistics** or **Reset everything**, those clears are intentional and also remove the old safety copies. The Backups path is shown under **Logs -> Local data** and **Settings -> Troubleshooting**. |
| An update check says it couldn't reach GitHub | Check your internet connection and press **Try again**. GitHub can rate-limit anonymous checks, so wait a few minutes or install the release from the releases page manually. Downloading or installing never touches your settings or statistics. |
| The update downloaded but didn't install | The Updates card shows the reason and keeps the verified file ready. Press **Restart & update** again. If `Lilt.exe` sits in a read-only folder, move it somewhere you can write (for example your Desktop) and try again. |
| A tray notification says the background service restarted | Lilt restarts its background service automatically after an unexpected exit (up to five attempts) and keeps your settings and statistics. If it keeps stopping, open Lilt from the tray and check **Logs -> Recent log activity**. |
| Windows shows a SmartScreen warning | Lilt is unsigned freeware, so Windows doesn't recognise the download yet. Choose **More info → Run anyway**; no administrator rights are needed or requested. |
| Discord pill says **Open Discord** | Start the Discord **desktop** app and sign in, then press **Reconnect Discord**. The browser version of Discord can't show Rich Presence. |
| Discord says **Connected** but nothing appears | Turn on activity sharing in Discord, turn off Spotify's own status, and press **Test Discord status**. |
| Spotify pill says **Open Spotify** | Open the Spotify desktop app on this PC and play a song. Playback from another device or the web player isn't visible. |
| Spotify pill says **Problem** | Lilt couldn't read Windows' media session. Hover the pill for the message, check the **Diagnostics** card on the **Logs** tab, then restart Lilt and look at **Recent log activity** (or `%APPDATA%\Lilt\lilt.log`). |
| Not sure whether Lilt is working | Open the **Logs** tab and check the **Diagnostics** card. It shows a live row for Spotify playback, lyrics, Discord, your last status update and statistics, and **Recent log activity** lists the newest log lines. The Discord status row says **Rate-limited** with a countdown while an update waits for Discord's next free slot. |
| A song didn't count in my statistics | Songs count after five seconds of playback while **Record listening statistics** is on. Pauses and quick skips don't count, and paused time isn't listening time. The Statistics row in Diagnostics confirms whether recording is on. |
| No cover art, only the music-note icon | Lilt found no confident match for that track; song, lyric and progress still work. |
| **Lyrics not available** | LRCLIB has no synced lyrics for that track. Instrumentals and podcasts don't have lyrics either. |
| Lyrics are consistently early or late | Adjust **Lyric delay** in Preferences. |
| Port 43820 is already in use | The desktop app normally picks the next free port (43821, 43822…) automatically and still opens its window. If you set `LILT_PORT` explicitly and that port is busy, close the other program or choose another port; the error message names the port. The tray's **Open in browser** uses whichever port Lilt chose. |
| Want a clean slate | Use **Reset everything** on the **Logs** tab under **Local data** to reset every setting, wipe plays and logs and remove old settings backup copies. To remove everything completely, quit Lilt from the tray (turn off **Start with Windows** first), delete `Lilt.exe`, `%APPDATA%\Lilt`, `Documents\Lilt Backups` (the safety copies - if you leave them, they are restored next launch) and optionally the `%LOCALAPPDATA%\Lilt` app cache. |
| Seeking seems out of step after skipping around | Press **Reconnect Spotify** in **Settings -> Desktop app** to restart the media helper. Lilt already ignores stale pre-seek samples, but reconnecting recovers a stuck Spotify media session. |
| Next or Previous does nothing | Spotify may be between sessions or playing an item whose controls are limited (ads, local files). Open the Spotify desktop app and use Reconnect Spotify, or try the tray's **Spotify playback** submenu. |

`%APPDATA%\Lilt\lilt.log` and `host.log` are local plain-text logs of what Lilt and its desktop window did, including the songs Lilt saw while playing; they are never uploaded, and you can clear them from the dashboard or delete them while Lilt is stopped.

## How it works

A tiny native `LiltMedia.exe` helper reads the Spotify desktop app's playback from Windows' media controls about eight times a second, reports the timeline anchor with every sample and accepts play/pause, next, previous and seek commands. The backend fills in the position between readings, keeps a timeline-anchor clock, ignores stale pre-seek samples after a scrub and restarts the helper if Spotify or the helper crashes. It finds synced lyrics on LRCLIB (and remembers them, cover art and the song's Spotify page for songs you play), works out which line - or compact group of short lines during a fast passage - belongs to the current moment, and keeps the lyric and song on their own fixed card lines. Updates are planned a few seconds ahead so they land on free slots in Discord's budget (five per 20 seconds, at least four seconds apart). Cover art is looked up separately on Deezer first and Apple's iTunes Search API as fallback, and the song's Spotify page is resolved through Deezer and BiniLink with a search-link fallback. Separately and locally, Lilt can total your plays and listening time in a small SQLite database with safety snapshots in `Documents\Lilt Backups`, and show live diagnostics for each step; neither is uploaded. The dashboard presents all of this in five tabs - Now playing, Customize, Statistics, Logs and Settings - with the open tab kept in the address so reloads stay put. The distributed `Lilt.exe` is a small native Windows host that opens its own WebView2 window and tray icon, disposes WebView2 when hidden or minimized, starts the Node service and media helper hidden, polls a small host snapshot for tray status/playback/update notices, restarts a crashed backend automatically, verifies and swaps in downloaded updates, and asks the service to quit cleanly when you choose **Quit Lilt**; the service also notices if the window disappears and stops itself.

Learn more about [Discord Rich Presence](https://discord.com/developers/docs/rich-presence/overview).

## About this repository

**Lilt is freeware, not open source.** You can download and use the app for free, but the source code is kept private; this repository holds the documentation, licence, screenshots and releases. Please don't redistribute or modify the app except as allowed in the [LICENSE](LICENSE).

- **Setup help** — [guide.md](guide.md) covers every step from download to your first lyric.
- **Built with** TypeScript, Node.js, the .NET Framework Windows host, a small native C# Windows media helper, the Microsoft Edge WebView2 Runtime, GitHub Releases (for in-app updates), [LRCLIB](https://lrclib.net), BiniLink and Discord's local Rich Presence IPC. WebView2 SDK components are covered by [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt). Lilt is not affiliated with Spotify, Discord, Microsoft, Apple, Deezer or BiniLink; all trademarks belong to their owners.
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
