# Lilt setup guide

This guide walks you through setting up Lilt from a fresh download to a live lyric on your Discord profile. It takes about **five minutes**, and everything you need is free — a free Spotify account works, and you do **not** need Spotify Premium or a Spotify Developer app.

You don't need to install any tools, write any code, or share any passwords with Lilt.

**Contents**

1. [Before you start](#before-you-start)
2. [Step 1: Start Lilt](#step-1-start-lilt)
3. [Step 2: Create your Discord application](#step-2-create-your-discord-application)
4. [Step 3: Let Discord show your activity](#step-3-let-discord-show-your-activity)
5. [Step 4: Play a song in the Spotify desktop app](#step-4-play-a-song-in-the-spotify-desktop-app)
6. [Step 5: Adjust your preferences (optional)](#step-5-adjust-your-preferences-optional)
7. [Everyday use](#everyday-use)
8. [Troubleshooting](#troubleshooting)
9. [Questions and answers](#questions-and-answers)
10. [Setup checklist](#setup-checklist)

## Before you start

**You will need:**

- A Windows 10 or Windows 11 PC (64-bit).
- The **Discord desktop app**, installed, open and signed in on the same PC. The browser version of Discord cannot show Lilt.
- The **Spotify desktop app** on **this PC**, signed in with a **free or Premium** account, playing your music on this PC.
- A web browser for signing in to the Discord Developer Portal.

**What you'll be doing.** Discord only shows an activity from an app it recognises, so you'll create one small, free "application" on Discord to get an **Application ID**. That's the only ID Lilt needs.

Lilt reads what the Spotify desktop app is playing through Windows' own media controls. There is no Spotify login, no Spotify Developer app and no Spotify password involved:

| ID | Where it comes from | Where it goes |
| --- | --- | --- |
| Discord **Application ID** | Discord Developer Portal | Lilt dashboard → Connections |

The Application ID is not a password. Lilt ships without any shared IDs, so this quick registration is yours alone. Nothing about your Spotify account is ever given to Lilt.

Here is how Lilt looks on Discord once it's set up:

![Illustration of Lilt on a Discord profile](docs/discord.png)

> Illustration — the exact look depends on your Discord version and theme.

## Step 1: Start Lilt

1. Go to the [releases page](https://github.com/ady-exe/lilt/releases/latest) and download **Lilt.exe**.
2. *(Optional but recommended)* Check the download. In PowerShell, in the folder where you saved it, run:

   ```powershell
   Get-FileHash .\Lilt.exe -Algorithm SHA256
   ```

   The result should match the hash in `SHA256SUMS.txt` from the same release.

3. Double-click **Lilt.exe**. Lilt isn't code-signed, so Windows SmartScreen may say *"Windows protected your PC"*. Choose **More info → Run anyway**.
4. A small **console window** opens. Leave it open — closing it stops Lilt. You can minimise it.
5. Your browser opens the **Lilt dashboard** at <http://127.0.0.1:43820>. If it doesn't open by itself, type that address into your browser.

At this point the two pills in the top-right corner say **Spotify · Open Spotify** and **Discord · Not set up**. That's expected. The dashboard has three parts:

- **Now playing** (left) — the album art, song, live lyric line and progress bar.
- **Connections** (top right) — where your Discord Application ID goes.
- **Preferences** (bottom right) — optional tweaks for how your status looks.

![The Connections card](docs/guide-connections.png)

> The Connections card. The ID in this picture is only an example.

> **Already running?** If Lilt is already open, launching `Lilt.exe` again simply opens the existing dashboard. If another program is using port 43820, see [Everyday use](#everyday-use) for how to pick another port.

## Step 2: Create your Discord application

1. Open the [Discord Developer Portal](https://discord.com/developers/applications) and sign in with your Discord account.
2. Click **New Application**, give it a name and confirm. The name you choose is what friends see in *"Listening to …"* — so name it **Lilt** (or "Lyrics", "Spotify Lyrics", anything you like).
3. You land on the **General Information** page. Find **Application ID** and click **Copy**. It's a 17–20 digit number such as `123456789012345678`.
4. Switch back to the Lilt dashboard. Under **Connections → Discord Application ID**, paste the number and press **Save changes**. You should see a *"Connections saved."* message.
5. Look at the Discord pill in the top-right corner of the dashboard:
   - **Connected** — Discord was found.
   - **Open Discord** — start the Discord desktop app and press **Reconnect Discord**.
   - **Connecting** — give it a few seconds.
   - **Problem** — the Application ID was rejected; re-copy it and check for missing or extra digits.

That's all Discord needs. You do **not** need to create a bot, copy a token, invite anything to a server or fill in the Rich Presence page.

> **Optional:** On the General Information page you can upload [the Lilt icon](docs/icon.png) as the application's **App Icon**. It's the little picture Discord shows next to *"Listening to Lilt"*. Your app works fine without it.

## Step 3: Let Discord show your activity

Discord can hide activities even when Lilt is connected correctly, so check these two settings in the **Discord desktop app**:

1. **Allow activity sharing.** Open **User Settings** (the gear icon) → **Activity Privacy** → switch on **"Share your detected activities with others"**. Depending on your Discord version this option may be called **"Activity Status"** or **"Display current activity as a status message"** — turning it on is what matters.
2. **Stop Spotify's own status from competing.** Open **User Settings → Connections → Spotify** and switch off **"Display Spotify as your status"**. Otherwise Discord may show Spotify's plain "Listening to Spotify" instead of Lilt's lyric.

Now test the connection:

3. In Lilt, press **Test Discord status**. For about eight seconds your Discord profile shows a Listening activity with the text *"Lilt test - Discord RPC works"* and *"Play a song on Spotify to go live"*.
4. To see your own profile, click your avatar in the bottom-left corner of Discord. (Friends see the same activity on your profile.)

If the test appears, Lilt and Discord are talking to each other. If it doesn't, see [Troubleshooting](#troubleshooting).

## Step 4: Play a song in the Spotify desktop app

1. Open the **Spotify desktop app** on the same PC where Lilt and Discord are running. A **free** Spotify account is fine — no Premium needed.
2. Press play on a song **in the desktop app on this PC**. (Playback on your phone, another computer, a speaker or the Spotify web player won't appear — Lilt reads the Windows media session of the desktop app on this PC.)
3. Within a couple of seconds the **Now playing** card fills in: album art (when available), song title, artist, and the moving progress bar. The lyric line appears as soon as the lyrics have loaded.
4. Check Discord (click your avatar) — you should see **Listening to Lilt** with the song, the current lyric, a progress bar and a **Listen on Spotify** button.

A few things that are completely normal:

- **The first seconds show `♪ ♪`.** That's the instrumental text, used during intros and breaks before the first lyric line.
- **Long lyric lines use both lines of the activity card.** Discord cuts off each text line with `…` when it gets too long. When a lyric fits on one line, the song and artist stay on top (`Song — Artist`) with the lyric below and the album on the cover's hover text. When the lyric is longer — up to two lines' worth — Lilt splits it at a word break across both lines so you can read the whole thing on phone and PC, and `Song — Artist` moves to the album cover's hover text. Anything longer than both lines ends with `…`.
- **Fast lyrics can show a short group of lines.** Discord accepts only five status updates every 20 seconds, so during a fast passage Lilt combines the next couple of lines into one status (for example `Line one, Line two`) instead of falling behind. Groups are capped to fit the card's two lines. Slow parts still show one line at a time.
- **A new song briefly keeps the previous status.** Lilt holds it for up to 1.5 seconds while the new lyrics load, then switches. You shouldn't see a flash of "Finding lyrics…".
- **Paused?** The current line stays on your profile without a progress bar.
- **Ads clear the status.** Free accounts play ads; Lilt hides your Discord activity while an ad is playing and brings it back when the music resumes.
- **Closing Spotify clears the status.** Lilt shows nothing until you play again in the desktop app.
- **No cover art?** Artwork is looked up separately (Deezer first, then Apple's iTunes Search API) and only shown when the title and artist match confidently. A failed lookup is retried automatically twice; very new or niche tracks can still have no match and show the fallback music-note icon, while everything else still works.
- **"Lyrics not available"** means LRCLIB, the free lyrics database Lilt uses, has no synced lyrics for that song. Instrumentals and podcasts don't have lyrics either. The next song with lyrics works normally.
- **Lyrics a little early or late?** You can nudge them under Preferences — see the next step.

## Step 5: Adjust your preferences (optional)

The **Preferences** card controls how your status looks and behaves. Change what you like and press **Save preferences** — it applies straight away, even while a song is playing.

| Setting | What it does |
| --- | --- |
| **Show while paused** | Keeps the current lyric on Discord while playback is paused, without a progress bar. Turn it off to clear the status when you pause. |
| **"Listen on Spotify" button** | Adds the button under the activity on Discord. It opens a Spotify search for the song. |
| **Clickable song and artwork** | Makes the song title and cover art open a Spotify search for the song when clicked on Discord. |
| **Instrumental text** | What to show when there's no lyric line: intros, breaks and instrumentals. Default is `♪ ♪`; emoji and any short text work (up to 128 characters in settings; the card shows up to about 68 across its two lines, then `…`). |
| **Lyric delay (ms)** | Nudges the lyrics in time. A **positive** number shows lyrics **later**, a **negative** number shows them **earlier** (from −5000 to +5000 ms). Example: if a line appears half a second too soon, enter `500`. |

> **Why a search link?** Windows' media session tells Lilt the song and artist, but not Spotify's track ID. The button and links therefore open Spotify with a search for *"Artist Title"* instead of a direct track page.

## Everyday use

- **Starting Lilt:** double-click `Lilt.exe`. The dashboard opens automatically; keep the console window open (minimised is fine) and keep both the Discord desktop app and the Spotify desktop app running. Pressing **Ctrl+C** in the console or closing the window stops Lilt and removes your Discord activity.
- **Start with Windows (optional):** press `Win+R`, type `shell:startup` and press Enter. In the folder that opens, right-click → **New → Shortcut**, browse to `Lilt.exe`, and finish the wizard. Lilt now starts when you sign in and opens your browser with the dashboard (add `--no-open` to the shortcut's *Target* if you'd rather it didn't).
- **Another port:** if port 43820 is taken by something else, start Lilt on a different port. In PowerShell:

  ```powershell
  $env:LILT_PORT = "43821"; .\Lilt.exe
  ```

  In Command Prompt: `set LILT_PORT=43821 && Lilt.exe`. Then open <http://127.0.0.1:43821>.
- **Start without opening the browser:** run `Lilt.exe --no-open` and open the dashboard address yourself.
- **Where Lilt keeps things:** `%APPDATA%\Lilt` contains `config.json` (your Discord Application ID and preferences) and `lilt.log` (a short plain-text log that helps if something goes wrong).

## Troubleshooting

| What you see | What to do |
| --- | --- |
| Browser doesn't open after starting Lilt | Open <http://127.0.0.1:43820> yourself. If an existing Lilt is already running, the new launch just opens its dashboard. |
| Discord pill says **Open Discord** | Start the Discord **desktop** app and sign in. Wait until it finishes loading, then press **Reconnect Discord**. The browser version of Discord doesn't work. |
| Discord pill says **Problem** | The Application ID was rejected. Re-copy the **Application ID** (not the Public Key) from the Discord Developer Portal, paste it, and press **Save changes**. |
| Discord says **Connected**, but nothing appears there | Turn on activity sharing in Discord (see [Step 3](#step-3-let-discord-show-your-activity)); turn off Spotify's own Discord status; press **Test Discord status**; check the test on your own profile by clicking your avatar. |
| Test status shows, but songs don't | The Discord side is fine. Check the Spotify pill and the Now playing card — is the Spotify **desktop app** on this PC playing a song? Look at the note under the Connections buttons for a hint. |
| Spotify pill says **Open Spotify** | Open the Spotify desktop app on this PC and start a song. Lilt only sees playback from the desktop app on the same PC — not your phone, another device or the web player. |
| Spotify pill says **Problem** | Lilt couldn't read Windows' media session. Hover the pill for the message, then press **Start → Relaunch** or close and reopen Lilt. If it persists, check `%APPDATA%\Lilt\lilt.log` and include the error when reporting it. |
| Status says **Lyrics not available** | LRCLIB has no synced lyrics for that song. Nothing is broken — the next track with lyrics will show them. |
| No cover art, only the music-note icon | Lilt couldn't find a confident artwork match in Deezer or iTunes for that track (it already retries a failed lookup automatically). The song, lyric and progress still work; there's nothing to fix. |
| Lyrics are consistently early or late | Enter a **Lyric delay** in Preferences (positive = later, negative = earlier) and save. |
| Nothing changes for a few seconds during fast lyrics | During a fast passage Lilt groups the next couple of lines into one status (e.g. `Line one, Line two`), because Discord accepts only five activity updates per 20 seconds. Groups are capped to fit the card's two lines. It returns to single lines as soon as the lyrics slow down, so this isn't a fault. |
| Status disappears when Spotify is paused, closed or playing an ad | Check **Show while paused** in Preferences for the pause case. Closing Spotify and ads deliberately clear the activity; it returns when your music resumes. |
| Port 43820 is already in use | Start Lilt on another port (see [Everyday use](#everyday-use)). No Spotify settings change is needed. |
| Windows warns about the app when downloading or starting it | Lilt is new and not code-signed, so this can happen. Check the SHA-256 hash if you like, then choose **More info → Run anyway**. |
| Still stuck | Open `%APPDATA%\Lilt\lilt.log` — it's plain text and usually says exactly what went wrong. When [opening an issue](https://github.com/ady-exe/lilt/issues), include the relevant lines. |

## Questions and answers

**Is Lilt free?**

Yes. Lilt is free to download and use. It is freeware, not open source: the source code is kept private. See the [LICENSE](LICENSE).

**Do I need Spotify Premium?**

No. A free Spotify account works in the Spotify desktop app. Ads play as usual; your Discord lyric simply hides while an ad is on and comes back with the music.

**Do I need to create a Spotify Developer app or log in to Spotify inside Lilt?**

No. Lilt reads the Windows media session that the Spotify desktop app already exposes on this PC. There is no Spotify login, no Client ID, no Redirect URI and no Spotify password.

**Can I listen on my phone or another device?**

No — Lilt follows the **Spotify desktop app on this same PC**. Playback has to happen in that app for the lyric to appear. Playback on your phone, another computer, a smart speaker or the Spotify web player isn't visible to Lilt.

**Does Lilt know my Spotify password?**

No. Lilt never asks you to sign in to Spotify and never receives Spotify credentials or account access. It only reads the title, artist and playback position that Windows shows for the Spotify desktop app on this PC.

**Why can't I see my status on Discord?**

The most common reasons are activity sharing being off, the Discord window not being the desktop app, or Spotify's own activity replacing Lilt. Work through [Step 3](#step-3-let-discord-show-your-activity) and the [Troubleshooting](#troubleshooting) table. Also remember that friends see activities on your profile only if activity sharing is enabled.

**A song shows the wrong lyric or no lyric.**

Lyrics come from LRCLIB, a community database. If a song has no synced lyrics, Lilt shows *"Lyrics not available"*. Wrong matches are rare because Lilt compares artist, title and song length, but they can happen with live versions or covers.

**Why open a Spotify search instead of the song page?**

Windows' media session gives Lilt the song and artist but no Spotify track ID. The **Listen on Spotify** button and the clickable title/artwork open a Spotify search for that song and artist, where you can pick the right result.

**Why is a lyric split across two lines, with the song and artist on the cover hover?**

Discord shows two text lines in an activity card but cuts each one off with `…` when it is too long. A short lyric fits on one line, so the card keeps the song and artist on top and the lyric below. A longer lyric uses both lines (split at a word break) so the whole line stays readable on phone and PC; for those lines `Song — Artist` appears when you hover the album cover. If the lyric is longer than both lines, the end is shortened with `…`. During fast passages the grouped `Line one, Line two` text fits the same two-line limit.

**What happens with ads and local files?**

Ads clear your activity and the music brings it back. Local files show up like any other song in the desktop app, so their lyric and artwork are looked up by title and artist like everything else.

**How do I upgrade from an older version of Lilt?**

Just replace `Lilt.exe` with the new version. Your Discord Application ID and preferences are kept. Version 1.2.2 improves cover art: Lilt checks Deezer first and falls back to iTunes, handles more title variants (punctuation, accents, non-Latin scripts, censored titles and remix/sped-up tags) and retries a failed artwork lookup. Version 1.2.1 splits long lyric lines across both lines of the Discord card so they stay readable on phone and PC, and caps grouped fast lines to fit the card instead of ending in `…`. Version 1.2.0 added automatic grouping of fast lyric lines — there's nothing to set up. If you're coming from 1.0.0, Lilt 1.2.0 ignores the old Spotify Client ID and automatically deletes the old Spotify sign-in file (`secrets.json`), since Spotify access is no longer used. You can also delete your old Spotify Developer app and remove Lilt's access from your [Spotify account apps](https://www.spotify.com/account/apps/).

**How do I uninstall everything?**

Close Lilt, delete `Lilt.exe`, and delete the folder `%APPDATA%\Lilt`. If you like, also delete the Discord application you created in the Discord Developer Portal (and any Spotify Developer app you made for version 1.0.0).

**Does Lilt collect data or send it anywhere?**

No. Lilt has no accounts, servers or analytics. It talks only to LRCLIB (song title, artist, album and length to find lyrics), Deezer and Apple's iTunes Search API (title and artist to look for cover art) and your local Discord app. It never contacts Spotify's servers and has no Spotify login.

**Is there a Mac or Linux version?**

Not right now — Lilt is a Windows 10/11 app.

## Setup checklist

Tick these off as you go:

- [ ] `Lilt.exe` downloaded, started, and the dashboard opens at <http://127.0.0.1:43820>
- [ ] Discord application created and its **Application ID** saved in Lilt
- [ ] Discord desktop app open, **activity sharing** on, Spotify's own status off
- [ ] **Test Discord status** appeared on my Discord profile
- [ ] Spotify **desktop app** open and signed in on this PC (a free account is fine — no Premium, no Developer app, no login inside Lilt)
- [ ] A song is playing in the Spotify desktop app; the Spotify pill shows **Listening**
- [ ] The Now playing card shows the song, lyric line and progress bar
- [ ] Discord shows **Listening to Lilt** with the song and lyric

All done — enjoy the music! For what's new, see the [README](README.md), or report a problem on the [issues page](https://github.com/ady-exe/lilt/issues).
