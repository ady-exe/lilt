# Lilt setup guide

This walkthrough takes you from a fresh download to a live lyric on your Discord profile. It takes about **five minutes**, and everything you need is free — a free Spotify account works, with no Premium and no Spotify Developer app.

You don't need to install any tools, write any code, or share any password with Lilt.

> **Windows 10/11 or Linux (x86_64) with the Spotify desktop app on this PC only.** Lilt reads what the Spotify **desktop app** plays on the same computer as Discord. Playback on another device or in the Spotify web player will not show up. On Linux, Lilt opens its dashboard in your browser (the Windows tray, mini-player, notifications, global shortcuts and in-app self-update are Windows-only).

Here's how Lilt looks on Discord once it's set up:

![Illustration of Lilt on a Discord profile](docs/discord.png)

> An illustration — the exact look depends on your Discord version and theme.

**Contents**

1. [Before you start](#before-you-start)
2. [Step 1: Start Lilt](#step-1-start-lilt)
3. [Step 2: Create your Discord application](#step-2-create-your-discord-application)
4. [Step 3: Let Discord show your activity](#step-3-let-discord-show-your-activity)
5. [Step 4: Play a song in the Spotify desktop app](#step-4-play-a-song-in-the-spotify-desktop-app)
6. [Step 5: Adjust your preferences](#step-5-adjust-your-preferences)
7. [Everyday use](#everyday-use)
8. [Troubleshooting](#troubleshooting)
9. [Questions and answers](#questions-and-answers)
10. [Setup checklist](#setup-checklist)

## Before you start

You need:

- A **Windows 10 or 11 PC (64-bit)**, or **Linux (x86_64)** with glibc 2.35+ (Ubuntu 22.04+, Debian 12+, Fedora 36+), a D-Bus session and GLib/GIO (see the Linux steps in [Step 1](#step-1-start-lilt)).
- The **Discord desktop app**, open and signed in on this PC. The browser version of Discord cannot show Lilt.
- The **Spotify desktop app** on this PC, signed in with a **free or Premium** account and playing music in that app. Playback from another device or the web player is not visible.
- On Windows: the **Microsoft Edge WebView2 Runtime**, which already comes with Windows 10 and 11 (Lilt's own window uses it; if it is missing, Lilt falls back to your default browser).
- A web browser for signing in to the Discord Developer Portal (and, on Linux, for Lilt's dashboard).

**No administrator rights are needed.** Lilt runs as your normal user account, so Windows never shows a UAC prompt for it. Lilt reads playback from Windows' own media controls. There is **no Spotify login, no Spotify Developer app, no Client ID and no Spotify password**:

| What you need | Where it comes from | Where it goes |
| --- | --- | --- |
| Discord **Application ID** | Discord Developer Portal | Lilt dashboard → Connections |

The Application ID is not a password. Lilt ships without any shared IDs, so this quick app registration is yours alone. Nothing about your Spotify account is given to Lilt.

## Step 1: Start Lilt

### On Linux (x86_64)

1. Go to the [latest release](https://github.com/ady-exe/lilt/releases/latest) and download **Lilt-linux-x64.tar.gz**.
2. *(Optional)* Check the download: run `sha256sum Lilt-linux-x64.tar.gz` and compare it with the `Lilt-linux-x64.tar.gz` line in `SHA256SUMS.txt` from the same release.
3. Unpack it (`tar -xzf Lilt-linux-x64.tar.gz`), enter the folder and run `./install.sh`. This needs no root rights: it installs to `~/.local/share/lilt`, links `~/.local/bin/lilt` and adds a **Lilt** entry to your applications menu. You can also run `./lilt` straight from the unpacked folder.
4. Start `lilt` (or open **Lilt** from the applications menu). Lilt runs in the background and opens its dashboard in your default browser at <http://127.0.0.1:43820>. Running `lilt` again while it is already running reopens the dashboard. `lilt --stop` stops it.
5. To start automatically at login, open **Settings → Desktop app** and turn on **Start with Linux**. Lilt then starts in the background when you sign in; opening **Lilt** from the menu opens the dashboard.
6. On Linux, Lilt needs the Spotify desktop app (MPRIS over D-Bus) and the Discord desktop app (native, Flatpak or Snap Unix-socket IPC). If something is not detected, run `lilt --doctor` for a checklist of the helper, D-Bus/MPRIS, Discord sockets, browser opener and autostart. The native tray, mini-player, track-change notifications, global shortcuts and in-app self-updating are Windows-only; update checks on Linux link to the release page instead.

### On Windows 10/11

1. Go to the [latest release](https://github.com/ady-exe/lilt/releases/latest) and download **Lilt.exe**.
2. *(Optional)* Check the download. In PowerShell, in the folder where you saved it, run:

   ```powershell
   Get-FileHash .\Lilt.exe -Algorithm SHA256
   ```

   The result should match `SHA256SUMS.txt` from the same release.
3. Double-click **Lilt.exe**. Lilt isn't code-signed, so Windows SmartScreen may say *"Windows protected your PC"*. Choose **More info → Run anyway** — Lilt runs as a normal user and won't ask for administrator rights.
4. A **Lilt window** opens with the Lilt icon in its title bar and taskbar, and a Lilt icon appears in the system tray (click the `^` arrow if Windows hides new tray icons). There is **no console window**. Closing the window with its **X** (or minimizing it) hides Lilt to the tray so your lyric keeps updating and releases its browser window from memory; right-click the tray icon to reopen it or choose **Quit Lilt**.
5. On first launch with no Discord Application ID yet, Lilt opens the **Settings** tab with a short **Set up Lilt** checklist. The pills in the top-right say **Spotify · Open Spotify** and **Discord · Not set up** until those connections are live.

   Left-clicking the tray icon opens Lilt. Right-clicking it gives you the current song at the top (click it to open Lilt), direct **Play/Pause**, **Next track** and **Previous track** items, **Pause Discord presence** (temporarily clears your Discord activity until you choose **Resume Discord presence**), **Compact mini-player**, **Track-change notifications**, **Reconnect Discord**, **Open in browser**, **Start with Windows**, **Check for updates…**, and **Quit Lilt**. While a song is playing, hovering the tray icon also shows its title and artist.
6. On a brand-new installation a short **Welcome tour** opens by itself. It walks through Now playing, the tabs, Connections and Updates without blocking anything. Press **Next** to move through it, **Back** to go back, or **Skip tour** (or **Esc**) to close it straight away. Lilt remembers that you have seen it; to see it again later, open **Settings → Troubleshooting → Replay tour**.

> **If the dashboard opens in your browser instead of the Lilt window**, the Microsoft Edge WebView2 Runtime isn't installed or couldn't start. Lilt falls back to your default browser from the tray and shows a message; install the WebView2 Runtime from <https://developer.microsoft.com/microsoft-edge/webview2/> to get the built-in window. Everything else still works in the browser.

![The Lilt dashboard](docs/dashboard.png)

The dashboard is split into five tabs:

- **Now playing** (the default tab) — the live card with album art, song, artist, the current lyric line, **previous / play-pause / next** buttons and a progress bar you can drag to seek. The Spotify and Discord status pills stay in the top-right corner on every tab.
- **Customize** — **Preferences**: choose your **Activity card layout** and **Member-list status text**, see a live preview that updates as you switch, and tweak how your status looks and behaves. The **Appearance** section adds an **Accent colour** (Coral, Violet, Mint, Amber or Sky), **Density** (Comfortable or Compact), and switches for **Animate artwork** and **Reduce motion**.
- **Statistics** — optional local counts of your listening: total time, songs played, top artists and songs, the last seven days and **Recently played** (cover art, song, artist, when it played and how long it was listened to). Turn them off or clear them at any time; nothing is uploaded.
- **Logs** — live **Diagnostics** (whether Spotify, lyrics, Discord and your last status update are working, plus recent log activity and **Copy** diagnostics) and **Local data** (where Lilt keeps its files and the buttons to clear statistics, clear logs or reset everything).
- **Settings** — **Connections** (where your Discord Application ID goes, plus **Test Discord status**), **Updates** (check, download and install a new version), **Desktop app** (**Start with Windows**, open the dashboard when a song starts, pause/resume Discord presence, **Compact mini-player**, **Track-change notifications**, **Global shortcuts**, **Reconnect Discord**, **Reconnect Spotify**, **Open in browser** and **Quit Lilt**) and **Troubleshooting** (a live tip about what to check plus **Replay tour**, **Copy diagnostics** and the data/backup paths). On first launch it opens here with the three-step setup card and the skippable welcome tour.

Click a tab to switch, or use the left/right arrow keys (**Home** and **End** jump to the first and last tab). The open tab is kept in the address — for example <http://127.0.0.1:43820/#settings> opens Settings directly — so reloading keeps you where you were. The active tab has a gradient pill that slides to it, the tab bar stays pinned at the top while you scroll, and on narrow windows the tabs become a horizontal strip that scrolls the active tab into view.

> If Lilt is already running, launching `Lilt.exe` again just brings its window to the front. If another program uses port 43820, the desktop app picks the next free port for you — see [Everyday use](#everyday-use).

## Step 2: Create your Discord application

1. Open the [Discord Developer Portal](https://discord.com/developers/applications) and sign in.
2. Click **New Application**, give it a name and confirm. The name you choose appears in *"Listening to …"* — so name it **Lilt** (or "Lyrics", "Spotify Lyrics", anything you like). If you pick **App name** as your Member-list status text, this name is what member lists show.
3. On the **General Information** page, find **Application ID** and click **Copy**. It's a 17–20 digit number such as `123456789012345678`.
4. Back in the Lilt window, open **Settings → Connections → Discord Application ID**, paste the number and press **Save changes**. You should see a *"Connections saved."* message. The **Set up Lilt** checklist disappears once an ID is saved.

![The Settings tab with Connections, Updates, Desktop app and Troubleshooting](docs/guide-settings.png)

> The ID in this picture is only an example.

![The Preferences card on the Customize tab](docs/guide-customize.png)

Check the **Discord** pill in the top-right:

| Pill says | Meaning |
| --- | --- |
| **Connected** | Discord was found. |
| **Open Discord** | Start the Discord desktop app, then press **Reconnect Discord**. |
| **Connecting** | Give it a few seconds. |
| **Problem** | The Application ID was rejected — re-copy it and check for missing or extra digits. |

That's all Discord needs. You do **not** need to create a bot, copy a token, invite anything to a server or fill in the Rich Presence page.

> **Optional:** On the General Information page you can upload [the Lilt icon](docs/icon.png) as the application's **App Icon**. It's the little picture Discord shows next to *"Listening to Lilt"*.

## Step 3: Let Discord show your activity

Discord may hide activities even when Lilt is connected correctly. In the **Discord desktop app**:

1. Open **User Settings** (the gear icon) → **Activity Privacy** and switch on **"Share your detected activities with others"**. Depending on your Discord version this may be called **"Activity Status"** or **"Display current activity as a status message"** — turning it on is what matters.
2. Open **User Settings → Connections → Spotify** and switch off **"Display Spotify as your status"**. Otherwise Spotify's plain status can replace Lilt's lyric.
3. In Lilt, press **Test Discord status**. For about eight seconds your Discord profile shows a test activity with *"Lilt test — Discord RPC works"* and *"Play a song on Spotify to go live"*.
4. To see your own profile, click your avatar in the bottom-left corner of Discord. Friends see the same activity on your profile.

If the test appears, Lilt and Discord are talking. If not, see [Troubleshooting](#troubleshooting).

## Step 4: Play a song in the Spotify desktop app

1. Open the **Spotify desktop app** on this same PC. A **free** Spotify account is fine.
2. Press play on a song **in the desktop app on this PC**. Playback on another device, a speaker or the web player won't appear.
3. Within a couple of seconds the **Now playing** card fills in: album art (when available), title, artist and the moving progress bar. The lyric line appears as soon as lyrics have loaded.
4. Check Discord — you should see **Listening to Lilt** with the lyric-first activity card, cover art and a progress bar. Other people viewing your profile also see a **View in GitHub** button and (when enabled) a **Listen on Spotify** button — Discord hides activity buttons from the account that owns them, so you won't see them on your own profile. The buttons in Lilt's dashboard preview are clickable so you can check their links. In server and DM member lists, the text after *"Listening to…"* follows your **Member-list status text** choice (by default, the current lyric).

Use the **previous**, **play/pause** and **next** buttons on the Now playing card (or the tray's **Play/Pause**, **Next track** and **Previous track** items) to control the Spotify desktop app. You can also **drag the progress bar** (or focus it and use the left/right arrow keys) to jump to another point in the song. Release to seek; Lilt asks Spotify to move there, updates the lyric straight away and ignores Spotify's old timeline briefly, so the lyric stays in sync after scrubbing or skipping. Previous follows Spotify's own rule: if the current song has played for a few seconds it restarts that song; press it again quickly to go back to the previous one.

A few things that are completely normal:

- **The first seconds show `♪ ♪`.** That's the instrumental text used during intros and breaks. Instrumental text always shows on its own line and is never joined to a lyric.
- **The card leads with your lyric by default.** With the default **Lyric first** card layout, the current lyric sits on top, sent whole up to Discord's 128-character field limit (Discord itself decides how much fits on screen), with `Song — Artist` below. The lyric and the song keep those same lines for the whole song, so they never swap places. Choose **Song first** in Preferences to keep `Song — Artist` on top with the lyric below.
- **Card layout and member-list status text are separate choices.** **Activity card layout** changes which line sits on top of the card. **Member-list status text** only changes what Discord shows after *"Listening to…"* in **server and DM member lists** — your profile popout and the full activity card always show both text lines. Any combination works: for example, pick **Song first** for the card and **Lyric** for member lists to keep the song on top while member lists still show the lyric.
- **Fast lyrics can show a short group of lines.** Discord accepts only five status updates every 20 seconds, and Lilt spaces them at least four seconds apart. During a fast passage Lilt combines the next couple of lyric lines into one status (for example `Line one, Line two`) when they fit Discord's 128-character field and are close together. Slow parts stay one line at a time; if lines arrive too fast to fit, Lilt shows the line playing at each free update. Instrumental text is never grouped with lyrics; it always appears as its own line when it gets an update slot.
- **Every activity links to the project.** The **View in GitHub** button under the activity opens the public Lilt page (`github.com/ady-exe/lilt`). It sits alongside the optional **Listen on Spotify** button and doesn't change the lyric or song lines. Discord only shows these buttons to **other people** viewing your profile — you won't see them on your own — and the buttons in Lilt's dashboard preview open the same links so you can check them.
- **Cover art can arrive with a later update.** If a cover lookup finishes while Discord's update window is busy, Lilt waits and lets the artwork travel with the next lyric or settings update instead of spending a slot on its own — lyrics never wait for it.
- **Links open the song's Spotify page.** Lilt matches the song on Deezer and looks up its Spotify track ID through BiniLink, so the **Listen on Spotify** button and clickable card lines open the actual track page (for example `open.spotify.com/track/…`). If the page can't be found, for example on a very new or niche track or while offline, they open a Spotify search for *"Artist Title"* instead.
- **A new song briefly keeps the previous status** for up to 1.5 seconds while its lyrics load, so you don't see a placeholder flash.
- **Paused?** The current line stays up without a progress bar (you can turn this off in Preferences).
- **Ads clear the status.** Free accounts play ads; Lilt hides the activity during an ad and brings it back when the music resumes.
- **Closing Spotify clears the status** until you play again in the desktop app.
- **No cover art?** Artwork is looked up separately (Deezer first, then Apple's iTunes Search API) and only shown when the title and artist match confidently. A failed lookup is retried twice; a very new or niche track may still have no match and shows the music-note icon while everything else works.
- **"Lyrics not available"** means LRCLIB, the free lyrics database Lilt uses, has no synced lyrics for that song. Instrumentals and podcasts don't have lyrics either; the next song with lyrics works normally.
- **Lyrics a little early or late?** Use **Lyric delay** in Preferences.

## Step 5: Adjust your preferences

On the **Customize** tab, the **Preferences** card controls how your status looks and behaves. Change what you like and press **Save preferences** — it applies immediately, even while a song is playing.

As you pick an **Activity card layout** or **Member-list status text** option, the preview beneath them updates straight away to show how your member-list line and activity card will look — using the current song when Spotify is playing, or an example song otherwise. Discord only changes the line after *"Listening to…"* in **server and DM member lists**; your profile and the full activity card always show both lines. Discord also hides activity buttons from the account that owns them, so the two buttons in the preview are clickable links you can use to check where they go.

The **Record listening statistics** switch at the top of the **Statistics** tab is separate from **Save preferences** and applies the moment you flip it.

The **Settings** tab holds the desktop controls and updates. Besides the Discord Application ID, you can turn **Start with Windows** on or off (the same per-user entry as the tray menu), let Lilt **Open dashboard when a song starts**, pause/resume Discord presence, open the **Compact mini-player**, turn on **Track-change notifications**, assign optional **Global shortcuts**, reconnect Discord or Spotify, open the dashboard in your default browser, or quit Lilt. **Updates** checks GitHub Releases for a new version, downloads it, verifies its checksum and then restarts Lilt on it while keeping your settings and statistics. **Check for updates automatically** runs the same check at startup and every few hours; when an update is ready the top bar shows an **Update** pill and the tray icon shows a notification.

The **mini-player** is a small always-on-top card in the corner of the screen with the cover art, song, artist, elapsed/total time, a progress line and previous / play-pause / next buttons. It uses the same accent colour you picked in **Customize → Appearance** (Coral, Violet, Mint, Amber or Sky), and changes with it straight away. Drag it anywhere; click the song to open the full dashboard; click **×** to close it (which also turns the setting off). It stays visible while Lilt runs, even when the main window is hidden in the tray. **Track-change notifications** appear at the bottom-right with artwork, title and artist for about six seconds whenever a new song starts; they don't take focus, and clicking one opens Lilt. **Global shortcuts** are optional and off by default: pick `Ctrl + Alt +` a key (A–Z, 0–9, Space, arrows or F1–F12) for Play / pause, Next track, Previous track, Show / hide Lilt and Toggle Discord presence. If another app or a game already owns a key combination, Lilt skips that one and shows a tray notice so you can choose another; the other shortcuts keep working.

![An available update under Settings → Updates, with the Update pill in the top bar](docs/guide-update.png)

![The Statistics tab](docs/guide-statistics.png)

| Setting | What it does |
| --- | --- |
| **Activity card layout** | Which line sits on top of your Discord activity card: **Lyric first** (default) puts the current lyric on top with `Song — Artist` below; **Song first** puts `Song — Artist` on top with the lyric below. |
| **Member-list status text** | What Discord shows after *"Listening to…"* in **server and DM member lists**: **Song**, **Lyric** (default) or **App name** (your app's name, for example *Lilt*). It works with either card layout and never reorders the card lines. |
| **Show while paused** | Keeps the current line on Discord while paused, without a progress bar. Turn it off to clear the status when you pause. |
| **Record listening statistics** | Optional and on by default, at the top of the **Statistics** tab. Counts plays, listening time, top artists and songs, the last seven days and **Recently played** (with cover art, title, artist and listened time) in `statistics.db` inside Lilt's data folder. A song counts once it has played for five seconds. Switch it off to stop counting; saved plays stay until you clear them. Nothing is uploaded. |
| **"Listen on Spotify" button** | Adds the Listen on Spotify button under the activity on Discord, alongside the always-present **View in GitHub** button. It opens the song's actual Spotify track page, or a Spotify search for the song if the page couldn't be found. |
| **Clickable song and lyrics** | Makes both card text lines and the cover art open the song's Spotify track page (or the search fallback) on Discord. |
| **Instrumental text** | What to show when there's no lyric line: intros, breaks and instrumentals. Default is `♪ ♪`; any short text or emoji works (up to Discord's 128-character field limit). |
| **Lyric delay (ms)** | Nudges lyrics in time. A **positive** number shows them **later**, a **negative** number **earlier** (−5000 to +5000 ms). If a line appears half a second too soon, enter `500`. |
| **Accent colour** | Recolours Lilt's primary buttons, progress bars, switches, selected tab and highlights. **Coral** (the default), **Violet**, **Mint**, **Amber** or **Sky**. Saved with **Save preferences**. |
| **Density** | **Comfortable** (default) or **Compact** for tighter padding on desktop-sized windows. Saved with **Save preferences**. |
| **Animate artwork** | On by default; gives the cover art on Now playing a slow, gentle float while music is playing. Saved with **Save preferences**. |
| **Reduce motion** | Turns off animations and transitions throughout the dashboard, including the artwork motion. Windows' own reduced-motion setting is respected as well. Saved with **Save preferences**. |
| **Compact mini-player** | Opens the small always-on-top player described above. Applies immediately; turning it off (or closing the mini-player with **×**) closes the window. The same switch is in the tray menu. |
| **Track-change notifications** | Shows a native notification with artwork, title and artist when a new song starts. Off by default. Applies immediately; the same switch is in the tray menu. |
| **Global shortcuts** | Optional `Ctrl + Alt + key` shortcuts for Play / pause, Next track, Previous track, Show / hide Lilt and Toggle Discord presence. **Off** by default; each action can use a different key, and a key can only be used for one action. Saved as soon as you pick one. |

> **Why a search fallback?** Windows' media session tells Lilt the song and artist, but not Spotify's track ID. Lilt matches the song on Deezer and asks BiniLink for the Spotify track ID behind its ISRC (or Deezer ID). For songs it can't resolve, the button and links fall back to opening Spotify with a search for *"Artist Title"*.

## Everyday use

![The Logs tab: live diagnostics next to Local data and its reset buttons](docs/guide-logs.png)

- **Starting Lilt:** double-click `Lilt.exe`. The Lilt window opens and the tray icon appears; keep both the Discord and Spotify desktop apps running. Closing or minimizing the window hides Lilt in the tray and releases its WebView2 window (the Edge helper processes exit); reopening from the tray builds the window again. To stop Lilt completely, right-click the tray icon and choose **Quit Lilt** (or run `Lilt.exe --quit`, or use **Quit Lilt** in Settings): it flushes statistics, removes your Discord activity and closes cleanly. There is no console window to keep open or close by accident.
- **Playback controls:** the Now playing card, the mini-player and the tray's **Play/Pause**, **Next track** and **Previous track** items can pause/resume Spotify, skip to the next track and go back. Seeking by dragging the bar stays in sync even across repeated scrubs because Lilt ignores stale pre-seek samples until Spotify reports the new position.
- **Compact mini-player:** turn on **Compact mini-player** in **Settings → Desktop app** or the tray menu for a small always-on-top player with cover art, song, artist, progress and playback buttons. It follows the accent colour selected in **Customize → Appearance** (the track-change notification does too), and opens fully inside the bottom-right corner of the screen. Drag it anywhere, click the song text or art to open Lilt, or click **×** to close it. It works while the main window is hidden in the tray and adds no browser process; its cover art is fetched over HTTPS from the same artwork providers.
- **Track-change notifications:** turn on **Track-change notifications** in Settings or the tray menu to get a bottom-right notification with artwork, title and artist when a new song starts. It disappears after about six seconds (or immediately when clicked, opening Lilt) and never steals focus from what you are doing.
- **Global shortcuts:** assign optional `Ctrl + Alt + key` shortcuts in **Settings → Desktop app → Global shortcuts** for Play / pause, Next track, Previous track, Show / hide Lilt and Toggle Discord presence. They only work while Lilt is running. Because they all use Ctrl + Alt, they stay out of the way of single-key game controls; if another app already owns a combination, Lilt shows a tray notice and skips that one.
- **Appearance:** in **Customize → Appearance** pick an **Accent colour** and **Density**, and choose whether the artwork floats while playing or **Reduce motion** turns animations off. Press **Save preferences** to keep them.
- **Start with Windows (optional):** right-click the tray icon (or open **Settings → Desktop app**) and turn on **Start with Windows**. Lilt then starts hidden in the tray when you sign in, with no window or console in the way; turn it off the same way. The entry points at wherever `Lilt.exe` is now, so move the exe before enabling it.
- **Open the dashboard automatically when music starts:** turn on **Open dashboard when a song starts** in **Settings → Desktop app**. Lilt then brings its window up whenever a new song starts playing while it is hidden in the tray. Leave it off to stay in the tray.
- **Start hidden in the tray:** run `Lilt.exe --tray` (or `Lilt.exe --no-open`) and open Lilt from the tray icon when you want it.
- **Use the dashboard in your browser:** choose **Open in browser** from the tray icon, or run `Lilt.exe --browser` to open your default browser straight away. The browser dashboard is at <http://127.0.0.1:43820> (or whichever port Lilt chose — see below) and keeps the tabs and `#statistics`-style links.
- **Another port:** if port 43820 is taken by another program, the desktop app automatically uses the next free port (43821, 43822…) and opens its window there, so normally you don't need to do anything. To force a particular port, set `LILT_PORT` before starting Lilt (if that port is busy, Lilt shows an error dialog naming it). In PowerShell:

  ```powershell
  $env:LILT_PORT = "43920"; .\Lilt.exe
  ```

  Then the dashboard is at <http://127.0.0.1:43920>, and **Open in browser** uses that address. In Command Prompt use `set LILT_PORT=43920 && Lilt.exe`.
- **Checking that everything works:** open the **Logs** tab. Its **Diagnostics** card shows a live check for each part of Lilt — whether Spotify playback is detected, whether lyrics were found, whether Discord is connected, whether your last status update reached Discord (or is waiting for a rate-limit slot) and whether statistics are being recorded. A green dot is healthy, amber is usually a normal wait and red points at the problem. Open **Recent log activity** to read the newest log lines without opening the file.
- **Where Lilt keeps things:** `%APPDATA%\Lilt` holds `config.json` (your Discord Application ID and preferences), `statistics.db` (optional listening statistics), `lilt.log` (the background service's plain-text log), `host.log` (a small log for the Lilt window and tray icon) and `data-version.json` (a small marker recording the data format). `lilt.log` rotates to `lilt.log.old` at 512 KB and records the artist, title and lookup results while music plays, so it can show what you listened to recently. `Documents\Lilt Backups` holds Lilt's safety copies: `config.json` (the newest settings), `config.prev.json`, `statistics.db` (the newest stats snapshot) and `statistics.prev.db`. `%LOCALAPPDATA%\Lilt` is only a disposable app cache — the runtime files Lilt unpacks from itself on first run, its WebView2 profile and downloaded updates waiting to install; old versions are cleaned up automatically. Nothing in these folders is uploaded.
- **Data safety:** Lilt refreshes its settings mirror on every save and snapshots `statistics.db` at startup, while a song plays (every 30 seconds) and whenever a play ends. If `config.json` or `statistics.db` is missing or damaged (or `%APPDATA%\Lilt` is wiped), Lilt restores the newest good copy on the next launch, so uninstalling or replacing `Lilt.exe` does not reset your Application ID or listening history. A damaged database is kept aside as `statistics.db.damaged-<time>` rather than deleted.
- **Listening statistics and Recently played:** the **Statistics** tab totals your plays and listening time on this PC, with top artists and songs, a seven-day chart and **Recently played** rows showing each song's cover art (or a music-note placeholder when none was found), title, artist, when it played and how long it was listened to. Plays and their artwork are written to `statistics.db` as you listen (and any song in progress is saved when you quit Lilt), so they survive quitting Lilt, replacing `Lilt.exe` and crashes. Older saved plays fill in their artwork the next time that song is played. Switch **Record listening statistics** off if you'd rather not keep them; the card still shows what was already saved.
- **Clearing your local data:** on the **Logs** tab under **Local data**, **Clear statistics** deletes saved plays (and the previous stats safety copy) but keeps your settings and logs, **Clear logs** empties both logs but keeps your settings and statistics, and **Reset everything** returns every setting to its default, deletes plays and logs, and clears old settings backup copies for a completely fresh start. Each asks for a second click to confirm. Clearing deliberately also updates the safety copies, so cleared data does not come back on the next launch. Deleting the `%LOCALAPPDATA%\Lilt` app cache is always safe.
- **Upgrading:** open **Settings → Updates** and press **Check for updates**, then **Download update** and **Restart & update** once a newer version is found (or wait for the automatic check and click the **Update** pill). Lilt downloads the new `Lilt.exe`, verifies it against the release's SHA-256 checksum, closes cleanly, swaps the executable and reopens on the new version. Your settings, Discord Application ID, statistics and backups are kept. You can still update manually by quitting Lilt, replacing `Lilt.exe` and starting it again.
- **If an update fails:** Lilt shows the reason in the **Updates** card and in the tray notification and leaves the old version working. Click **Try again** on the update check, or download the new `Lilt.exe` from the releases page and replace it yourself. Nothing in your data folder is touched by a failed update.

## Troubleshooting

| What you see | What to do |
| --- | --- |
| No Lilt window appears | Look for the Lilt icon in the system tray (click the `^` arrow if Windows hides new icons) and choose **Open Lilt**. Launching `Lilt.exe` again also brings the running window to the front. If nothing is running, start `Lilt.exe`; if it still won't start, check `%APPDATA%\Lilt\host.log`. |
| The dashboard opened in my browser instead of the Lilt window | The Microsoft Edge WebView2 Runtime isn't installed or couldn't start, so Lilt opened your default browser from the tray instead. Install the WebView2 Runtime from <https://developer.microsoft.com/microsoft-edge/webview2/> to get the built-in window; the tray menu keeps working either way. |
| No tray icon appears | Make sure Lilt is still running (Task Manager shows `Lilt.exe` and a `LiltBackend.exe` child). Windows may hide new icons under the `^` arrow; you can drag the Lilt icon onto the taskbar. If it's missing entirely, check `%APPDATA%\Lilt\host.log`. |
| Closing the window didn't stop Lilt | That's expected: the X (or minimizing) hides Lilt to the tray so your lyric keeps updating and releases the window's WebView2 processes. Right-click the tray icon and choose **Quit Lilt** (or run `Lilt.exe --quit`, or use Settings) to stop it cleanly. |
| My settings or statistics disappeared after an update or reinstall | Lilt keeps safety copies in `Documents\Lilt Backups` and restores missing or damaged `config.json`/`statistics.db` automatically on the next launch. If you used **Clear statistics** or **Reset everything**, those clears are intentional and also clear the old copies. Check the Backups path under **Logs → Local data** or **Settings → Troubleshooting**; include the paths when reporting a problem. |
| The update check says it couldn't reach GitHub | Check the internet connection and click **Try again**. GitHub can also rate-limit anonymous checks; wait a few minutes, or download `Lilt.exe` from the releases page and replace it manually. Downloading or installing never changes your settings or statistics. |
| The update downloaded but didn't install | The Updates card shows the reason and keeps the verified file ready. Press **Restart & update** again, or quit Lilt from the tray and start it normally; if the exe is in a read-only folder, move `Lilt.exe` somewhere you can write (for example your Desktop) and try again. |
| A notification says the background service restarted | Lilt restarts its background service automatically after an unexpected exit (up to five attempts). Settings and statistics are kept. If it stops again, open Lilt from the tray to start it again and check **Logs → Recent log activity**. |
| Discord pill says **Open Discord** | Start the Discord **desktop** app and sign in, wait for it to load, then press **Reconnect Discord**. The browser version of Discord doesn't work. |
| Discord pill says **Problem** | The Application ID was rejected. Re-copy the **Application ID** (not the Public Key) from the Discord Developer Portal, paste it and press **Save changes**. |
| Discord says **Connected**, but nothing appears | Turn on activity sharing in Discord (Step 3), turn off Spotify's own status, press **Test Discord status**, and check your profile by clicking your avatar. |
| Buttons don't show on my own Discord profile | Discord only shows activity buttons to **other people** viewing your profile, never to you. Ask a friend or check with a second account; the buttons in Lilt's dashboard preview are clickable and open the same links. |
| Test status shows, but songs don't | The Discord side is fine. Check the Spotify pill and the Now playing card — is the Spotify **desktop app** on this PC playing a song? Read the note under the Connections buttons. |
| Spotify pill says **Open Spotify** | Open the Spotify desktop app on this PC and start a song. Lilt automatically recognises if Spotify is open or needs to be opened, so if it isn't open, then open it, if it is, please report the issue with the relevant lines from `%APPDATA%\Lilt\lilt.log`. Lilt needs Spotify open as it only sees playback from the desktop app on the same PC. |
| Spotify pill says **Problem** | Lilt couldn't read Windows' media session. Hover the pill for the message, then restart Lilt. If it persists, check `%APPDATA%\Lilt\lilt.log` and include the error when reporting it. |
| Status says **Lyrics not available** | LRCLIB has no synced lyrics for that song. The next track with lyrics will show them. |
| No cover art, only the music-note icon | Lilt couldn't find a confident artwork match in Deezer or iTunes for that track. The song, lyric and progress still work. |
| "Listen on Spotify" opens a search instead of the song | Lilt couldn't resolve that track's Spotify page (common for very new or niche tracks, or while offline). The search still finds the song; the card links behave the same way. |
| Lyrics are consistently early or late | Set a **Lyric delay** in Preferences (positive = later, negative = earlier) and save. |
| Seeking shows a message and doesn't move | Spotify refused or the current item doesn't allow moving its position. Playback is left where it was; try again on a regular track. If lyrics ever seem out of step, press **Reconnect Spotify** in **Settings → Desktop app** to restart the media helper. |
| Play/pause, Next or Previous does nothing | Spotify may be between sessions or the current item (for example a local file or ad) may not allow it. Open the Spotify desktop app, then choose **Reconnect Spotify** in Settings or use the tray's **Play/Pause**, **Next track** and **Previous track** items. |
| A global shortcut doesn't work | Another app or game may already own that key combination. Lilt shows a tray notice and skips it; choose a different `Ctrl + Alt +` key under **Settings → Desktop app → Global shortcuts**. Shortcuts only work while Lilt is running, and on Windows a key used by an elevated (administrator) app cannot be captured by a normal app. |
| The mini-player or a notification is missing | Check **Compact mini-player** / **Track-change notifications** in **Settings → Desktop app** or the tray menu. The mini-player opens near the bottom-right corner of the main screen; if it is off-screen, turn the switch off and on again. Notifications only appear when a new song starts while Lilt is running, and close by themselves after a few seconds. `%APPDATA%\Lilt\host.log` records mini-player and notification activity. |
| Status disappears when Spotify is paused, closed or playing an ad | Check **Show while paused** for pauses. Closing Spotify and ads deliberately clear the activity until music resumes. |
| Port 43820 is already in use | The desktop app normally picks the next free port automatically and still opens its window. If you forced `LILT_PORT` to a busy port, close the other program or choose a different port (see [Everyday use](#everyday-use)). |
| A second Lilt window doesn't open | Only one Lilt runs at a time: launching `Lilt.exe` again brings the existing window to the front. Use **Open Lilt** from the tray icon. |
| Windows warns about the app when downloading or starting it | Lilt isn't code-signed, so SmartScreen may warn. Check the SHA-256 hash if you like, then choose **More info → Run anyway**. You do not need administrator rights; the warning is about an unknown unsigned download, not permissions. |
| Not sure whether Lilt is working | Open the **Logs** tab and check the **Diagnostics** card. It shows a live row for Spotify playback, lyrics, Discord, your last status update and statistics, and **Recent log activity** lists the newest log lines. The Discord status row says **Rate-limited** with a countdown while an update waits for Discord's next free slot. |
| A song didn't count in my statistics | Songs count after five seconds of playback while **Record listening statistics** is on. Pauses and quick skips don't count, and paused time isn't listening time. The Statistics row in Diagnostics confirms whether recording is on. |
| I want to clear my listening history | On the **Logs** tab under **Local data**, press **Clear statistics** (keeps settings and logs) or **Reset everything** (fresh start). Both also refresh/remove the stats safety copies so old plays don't come back. |
| Still stuck | Open **Logs → Recent log activity**, or open `%APPDATA%\Lilt\lilt.log` and `%APPDATA%\Lilt\host.log` — they're plain text and usually say what went wrong. Include the relevant lines when [opening an issue](https://github.com/ady-exe/lilt/issues). |

## Questions and answers

**Is Lilt free?**

Yes. Lilt is free and open source under the [MIT License](LICENSE). You can use, modify and share it, including in commercial projects, as long as the copyright and licence notice are kept. The source code is at <https://github.com/ady-exe/lilt-source>. The application code is human-written, with AI assistance for review, error correction, clarification and testing, plus documentation and visual assets.

**Does Lilt need administrator rights?**

No. Lilt runs as your normal Windows user and its manifest asks for `asInvoker`, so Windows shows no UAC prompt. Its own window and tray icon, reading Spotify's playback through Windows' media session, talking to Discord, storing settings in `%APPDATA%\Lilt` and adding itself to your per-user Start with Windows list all work without elevation. You don't need to "Run as administrator" — and doing so isn't recommended. If Windows SmartScreen warns when you first run the download, that's because Lilt isn't code-signed, not because it needs admin rights: choose **More info → Run anyway**.

**Do I need a browser or console window open?**

No. Lilt opens its own window with its own taskbar and tray icons, and closing or minimizing that window leaves it running quietly in the tray while releasing the WebView2 window. The window uses the Microsoft Edge WebView2 Runtime already included with Windows 10/11, so Lilt doesn't bundle a browser engine. If you want the browser dashboard, choose **Open in browser** from the tray or **Settings → Desktop app**, or run `Lilt.exe --browser`.

**Do I need Spotify Premium?**

No. A free Spotify account works in the Spotify desktop app. Ads play as usual; Lilt hides your Discord lyric while an ad is on and brings it back with the music.

**Do I need a Spotify Developer app or to log in to Spotify inside Lilt?**

No. Lilt reads the Windows media session that the Spotify desktop app already exposes on this PC. There is no Spotify login, Client ID, Redirect URI or Spotify password inside Lilt.

**Can I listen on another device?**

No — Lilt follows the **Spotify desktop app on this same PC**. Playback on another computer, a mobile device, a smart speaker or the Spotify web player isn't visible to Lilt.

**Does Lilt know my Spotify password?**

No. Lilt never asks you to sign in to Spotify and never receives Spotify credentials or account access. It only reads the title, artist and playback position Windows shows for the Spotify desktop app on this PC.

**Does Lilt keep statistics? Can I turn them off?**

Optionally, and only on this PC. The **Statistics** tab can count your plays, listening time, top artists and songs, a seven-day chart and **Recently played** rows (with cover art, title, artist and listened time) in `statistics.db` inside `%APPDATA%\Lilt`. Recording is on by default so the card has something to show; switch **Record listening statistics** off at any time to stop counting. Saved plays stay until you clear them. Nothing is uploaded or synced, and replacing `Lilt.exe` for an update keeps them.

**How do I clear statistics, logs or everything?**

On the **Logs** tab under **Local data**: **Clear statistics** deletes saved plays and the previous stats safety copy but keeps your settings and logs; **Clear logs** empties `lilt.log` and `host.log` but keeps your settings and statistics; **Reset everything** returns every setting to its default, deletes plays and logs, and clears the old settings backup copies. Each asks for a second click. If you delete `%APPDATA%\Lilt` by hand while Lilt is stopped, the newest safety copies in `Documents\Lilt Backups` are restored on the next launch; delete that folder too if you want a completely blank slate. `%LOCALAPPDATA%\Lilt` is only an app cache (plus downloaded updates) and is always safe to delete while Lilt is stopped.

**Why can't I see my status on Discord?**

The usual reasons are activity sharing being off, the Discord browser version being used instead of the desktop app, or Spotify's own activity replacing Lilt. Work through [Step 3](#step-3-let-discord-show-your-activity) and [Troubleshooting](#troubleshooting). Friends only see activities on your profile when activity sharing is enabled.

**A song shows the wrong lyric or no lyric.**

Lyrics come from LRCLIB, a community database. If a song has no synced lyrics, Lilt shows *"Lyrics not available"*. Wrong matches are rare because Lilt compares artist, title and song length, but they can happen with live versions or covers.

**Why is a long lyric cut off on Discord?**

Discord activity cards show two text lines, each accepting up to 128 characters. How much fits on screen depends on your Discord version, theme and window size, and Discord clips anything wider with `…`. Lilt sends the lyric whole up to that 128-character limit rather than shortening it itself, and keeps the lyric and `Song — Artist` on their own fixed lines for the whole song so they never swap places mid-song. With the default **Lyric first** card layout the lyric sits on top with `Song — Artist` below; **Song first** puts `Song — Artist` on top and the lyric below. Fast lyric lines from a passage can be grouped within the same limit, but instrumental text always stays on its own line and a lyric longer than 128 characters is shortened with `…` rather than split across the song's line.

**What happens with ads and local files?**

Ads clear your activity and the music brings it back. Local files appear like any other song in the desktop app, so their lyrics and artwork are looked up by title and artist like everything else.

**How do I upgrade from an older version?**

Open **Settings → Updates** and press **Check for updates** → **Download update** → **Restart & update**. Lilt downloads the new `Lilt.exe` into `%LOCALAPPDATA%\Lilt\updates`, verifies it against the release's signed `SHA256SUMS.txt.sig` manifest and `SHA256SUMS.txt`, closes every part of Lilt cleanly, swaps the executable and reopens the new version. Your Discord Application ID, preferences, listening statistics and safety copies are kept. Automatic checks run at startup and every six hours (turn **Check for updates automatically** off in Settings if you prefer manual checks; the top-bar **Update** pill and tray notification still appear when a check finds a new version). You can still update by hand: quit Lilt, replace `Lilt.exe` and start it again. Version 2.5.1 hardens Linux support: Flatpak and Snap Discord socket discovery, an Ubuntu 22.04/glibc 2.35 build baseline, installer/uninstaller CI coverage and `lilt --doctor`. Version 2.5.0 adds Linux support: a native MPRIS media helper, a per-user Linux package and installer, browser dashboard, Start with Linux autostart, `lilt --stop`, and manual update links; Windows keeps every existing feature. Version 2.4.5 checks cover-art dimensions before decoding, expires failed artwork lookups after five minutes, rescales the mini-player and notification when they move between monitors with different display scaling, and verifies in-app updates with an Ed25519-signed manifest; there are no visual changes. Version 2.4.4 hardens mini-player and notification artwork (owned bitmaps, bounded failure memory, HTTPS-only redirects and size limits) and adds the widget stress benchmark; there are no visual changes. Version 2.4.3 polishes the mini-player and track notifications: previous / play-pause / next are centred under the song details, elapsed and total time sit at either end of a full-width progress bar with more breathing room below it, the outline around the rounded corners is gone, and track-change notifications use a roomier layout with larger artwork. Version 2.4.2 is a small mini-player spacing fix: the play/pause button is now 34 px (was 40 px) and sits below the artist line with a clear gap, flanked by 26 px previous/next buttons. Version 2.4.1 makes the mini-player and track-change notifications follow the accent colour chosen in **Customize → Appearance**, gives the mini-player a roomier redesigned 376×120 layout (larger art, clearer title/artist, larger playback buttons, time beside the controls and a progress bar under the text column), and places the card fully inside the working area. Version 2.4.0 adds the compact always-on-top mini-player, direct tray controls with the current song, optional `Ctrl + Alt +` global shortcuts, track-change notifications with artwork, artwork and listening time in Recently played, and appearance options (five accent colours, density, artwork animation and reduced motion); the tray, dashboard and helper memory/CPU targets stay the same and the exe stays under 100 MB. Version 2.3.0 adds a skippable first-run welcome tour (replayable from **Settings → Troubleshooting → Replay tour**), trims the dashboard renderer for lower memory and CPU, and brings the open-window private working set under 120 MB while keeping tray CPU under 1%. Version 2.2.1 is a patch release: WebView2 keeps SmartScreen protection enabled (the argument that disabled it was removed), the updater's fallback now moves the old `Lilt.exe` aside instead of deleting it and restores it if installing the new copy fails, and the native media helper releases its WinRT objects periodically so its memory stays flat instead of growing over a long session. Version 2.2.0 adds in-app updates, playback controls on Now playing and in the tray, the Settings tab (Connections, desktop controls, Updates, Troubleshooting), a first-launch setup card, optional open-on-play, automatic restart if the background service exits, WebView2 release when hidden/minimized, a native low-memory `LiltMedia.exe` helper, a synced seek clock that ignores stale pre-seek samples, and settings/statistics safety backups. Version 2.1.0 was a visual polish pass with no behaviour changes: a dark title bar matched to the window, icons and a sliding gradient pill on the tabs, a sticky glass tab bar, a Good to know card on Customize, slimmer chart bars, styled dark scrollbars and smoother transitions. Version 2.0.0 turns Lilt into a native Windows desktop app: the single `Lilt.exe` opens its own window with the Lilt icon and taskbar entry (no console window, no browser tab), closing the window hides it to the system tray, and the tray menu offers **Open Lilt**, **Pause/Resume Discord presence**, **Reconnect Discord**, **Open in browser**, **Start with Windows** and **Quit Lilt**. Quit stops the hidden background service cleanly, and if the window disappears the service follows it. There are no administrator rights or UAC prompts, and the browser dashboard is still available from the tray or with `--browser`. It keeps the native window lightweight (using Windows' own Microsoft Edge WebView2 Runtime instead of bundling Electron). Version 1.6.0 splits the dashboard into four tabs — **Now playing**, **Customize**, **Statistics** and **Logs** — so each part has room to breathe: Connections and Preferences are under Customize, listening counts under Statistics, and live diagnostics, recent log lines and Local data under Logs. Links like `#statistics` open a tab directly, a reload keeps the tab you were on, and the left/right arrow keys (plus Home and End) move between tabs. Version 1.5.0 adds optional local **Listening statistics** (plays, listening time, top artists and songs, a seven-day chart and recent history saved in `statistics.db`) and a live **Diagnostics** card to the dashboard, showing whether Spotify, lyrics, Discord and your last status update are working, with recent log lines and **Clear statistics**, **Clear logs** and **Reset everything** controls. Statistics start counting straight away and can be switched off at any time. Version 1.4.4 splits the old presets into two independent choices: **Activity card layout** (Lyric first or Song first) sets which line sits on top of the card, and **Member-list status text** (Song, Lyric or App name) sets what appears after *"Listening to…"* in server and DM member lists. Any combination works, the preview updates as soon as either choice changes, and existing choices upgrade to the same card they had before (Song stays song-first; Lyric and App name stay lyric-first). It keeps 1.4.3's clickable buttons in the dashboard preview and the note that Discord only shows activity buttons to other people, not on your own profile. It also keeps 1.4.2's standalone instrumental text and always-present **View in GitHub** button, everything from 1.4.1 — full lyrics up to Discord's 128-character field limit, no album hover text and safer busy-port handling — and from 1.4.0: a live Discord status preview, clickable links on both card lines, fixed card lines that never swap, updates spaced at least four seconds apart, actual Spotify track pages from the button and links, and artwork-only updates that never delay lyrics; older `details`/`state`/`name` configs are migrated automatically. It keeps the free-Spotify, no-login setup from 1.1.0, automatic fast-lyric grouping from 1.2.0, improved cover-art lookup from 1.2.2 and dashboard seeking from 1.3.0. Coming from 1.0.0, Lilt ignores the old Spotify Client ID and automatically deletes the old Spotify sign-in file (`secrets.json`).

**How do automatic updates work?**

Lilt checks GitHub's latest public release about three seconds after starting and every six hours after that. If a newer version exists, it shows an **Update** pill in the top bar, updates the tray's **Check for updates…** item and shows a tray notification. Nothing is downloaded until you open **Settings → Updates** and press **Download update** (or the pill). The new `Lilt.exe` is saved in `%LOCALAPPDATA%\Lilt\updates`, checked against the release's `SHA256SUMS.txt`, and shown as ready. Pressing **Restart & update** asks Lilt to quit cleanly, waits for the old process to exit, swaps the exe and starts the new version; your data folders are not touched. If anything fails, the card says why, the old version keeps running, and you can retry or install manually from the releases page. You can turn automatic checks off in **Settings → Updates**; manual checks still work.

**How do I uninstall everything?**

Quit Lilt from the tray icon (turn off **Start with Windows** there or in Settings first if it was on), delete `Lilt.exe`, and delete your data: use **Reset everything** before quitting, or delete both `%APPDATA%\Lilt` (live settings, statistics and logs) and `Documents\Lilt Backups` (the safety copies). If you delete only `%APPDATA%\Lilt`, Lilt restores your settings and statistics from `Documents\Lilt Backups` on the next launch — that is what keeps them safe across updates and reinstalls. You can also delete `%LOCALAPPDATA%\Lilt`, which is only Lilt's app cache, WebView2 profile and downloaded updates; it is recreated when needed. If you like, also delete the Discord application you created in the Discord Developer Portal. For a fresh start without uninstalling, use **Reset everything** on the **Logs** tab under **Local data**.

**Does Lilt collect data or send it anywhere?**

No. Lilt has no accounts, servers or analytics. It talks only to LRCLIB (song details to find lyrics), Deezer (title and artist to look for cover art and match the song for its Spotify page), Apple's iTunes Search API (title and artist for cover art), the artwork image hosts behind those results (only to download the cover image for the optional mini-player and track notifications), BiniLink (the matched song's ISRC or Deezer track ID, to look up its Spotify track ID), GitHub's public Releases API (to check the latest Lilt version, and to download an update only when you press Download update) and your local Discord app. The mini-player and notifications are native Windows drawing inside Lilt itself — no browser, web service or telemetry is involved. It never contacts Spotify's servers and has no Spotify login. Local plain-text logs (`%APPDATA%\Lilt\lilt.log` and `host.log`, rotated to `.old`) record startup messages, the songs Lilt sees, tray actions and lookup results to help with troubleshooting; they are never uploaded. Optional listening statistics stay in `%APPDATA%\Lilt\statistics.db` on this PC only, with local safety copies in `Documents\Lilt Backups`; recording can be switched off, and everything can be cleared from the dashboard (see [Clearing your local data](#everyday-use)). `%LOCALAPPDATA%\Lilt` holds only extracted app/runtime files, the WebView2 profile and downloaded updates — no account, no cloud sync, no telemetry. The desktop window shows Lilt's own local page in the Microsoft Edge WebView2 Runtime already on Windows and never loads remote code into it.

**Is there a Mac or Linux version?**

Not right now — Lilt is a Windows 10/11 app.

## Setup checklist

- [ ] `Lilt.exe` downloaded and started; the **Lilt window** opens with its own taskbar icon and a Lilt icon is in the system tray (no console window)
- [ ] *(Optional)* Closing or minimizing the window hides Lilt to the tray; **Quit Lilt** from the tray or Settings stops it cleanly (`Lilt.exe --quit` also works)
- [ ] Discord application created and its **Application ID** saved in Lilt under **Settings → Connections**
- [ ] Discord desktop app open, **activity sharing** on, Spotify's own status off
- [ ] **Test Discord status** appeared on your Discord profile
- [ ] Spotify **desktop app** open and signed in on this PC (a free account is fine)
- [ ] A song is playing in the Spotify desktop app; the Spotify pill shows **Listening**
- [ ] The Now playing card shows the song, lyric line, playback buttons and progress bar
- [ ] Discord shows **Listening to Lilt** with the song and lyric
- [ ] *(Optional)* **Settings → Updates** shows **Lilt is up to date** (or offers a newer version you can download and install in the app)
- [ ] *(Optional)* On the **Logs** tab, the **Diagnostics** card shows green rows for Spotify desktop, Lyrics, Discord and Discord status
- [ ] *(Optional)* The **Statistics** tab is counting plays (with artwork in **Recently played**), or you've switched **Record listening statistics** off if you'd rather not keep them
- [ ] *(Optional)* Try the **Compact mini-player**, a **Track-change notification**, an accent colour in **Customize → Appearance**, or a global shortcut under **Settings → Desktop app**

All done — enjoy the music! For what's new, see the [README](README.md), or report a problem on the [issues page](https://github.com/ady-exe/lilt/issues).
