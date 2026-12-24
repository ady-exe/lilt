# Lilt setup guide

This guide walks you through setting up Lilt from a fresh download to a live lyric on your Discord profile. It takes about **five to ten minutes**, and everything you need is free.

You don't need to install any tools, write any code, or share any passwords with Lilt.

**Contents**

1. [Before you start](#before-you-start)
2. [Step 1: Start Lilt](#step-1-start-lilt)
3. [Step 2: Create your Discord application](#step-2-create-your-discord-application)
4. [Step 3: Let Discord show your activity](#step-3-let-discord-show-your-activity)
5. [Step 4: Create your Spotify application](#step-4-create-your-spotify-application)
6. [Step 5: Connect Spotify in Lilt](#step-5-connect-spotify-in-lilt)
7. [Step 6: Play a song](#step-6-play-a-song)
8. [Step 7: Adjust your preferences (optional)](#step-7-adjust-your-preferences-optional)
9. [Everyday use](#everyday-use)
10. [Troubleshooting](#troubleshooting)
11. [Questions and answers](#questions-and-answers)
12. [Setup checklist](#setup-checklist)

## Before you start

**You will need:**

- A Windows 10 or Windows 11 PC (64-bit).
- The **Discord desktop app**, installed, open and signed in on the same PC. The browser version of Discord cannot show Lilt.
- A **Spotify account** (free or Premium) and the Spotify app on your PC or phone.
- A web browser for signing in to Discord and Spotify.

**What you'll be doing.** Discord and Spotify only let an app show your activity or read what you're playing if that app is registered with them. So you'll create one small, free "application" on each service to get two IDs:

| ID | Where it comes from | Where it goes |
| --- | --- | --- |
| Discord **Application ID** | Discord Developer Portal | Lilt dashboard → Connections |
| Spotify **Client ID** | Spotify Developer Dashboard | Lilt dashboard → Connections |

Neither ID is a password. Lilt ships without any shared IDs, so these two quick registrations are yours alone. You never give Lilt your Spotify password: signing in happens on Spotify's own page.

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

At this point the two pills in the top-right corner say **Spotify · Not set up** and **Discord · Not set up**. That's expected. The dashboard has three parts:

- **Now playing** (left) — the album art, song, live lyric line and progress bar.
- **Connections** (top right) — where the two IDs go and where you sign in to Spotify.
- **Preferences** (bottom right) — optional tweaks for how your status looks.

![The Connections card](docs/guide-connections.png)

> The Connections card. The IDs in this picture are only examples.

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

## Step 4: Create your Spotify application

> **Use the account you listen with.** Create the Spotify app while logged in to the same Spotify account you play music on. (If you need to use a different account, add your listening account's email under the app's **User Management** later.)

1. Open the [Spotify Developer Dashboard](https://developer.spotify.com/dashboard) and log in.
2. Click **Create app**.
3. Fill in the form:
   - **App name:** `Lilt`
   - **App description:** anything, e.g. `Shows my current lyric on Discord`
   - **Website:** leave blank (optional)
   - **Redirect URI:** paste this **exactly**:

     ```text
     http://127.0.0.1:43820/callback
     ```

     (You can copy it from the dashed box in Lilt's Connections card with the **Copy** button.) Then click **Add** if the form shows an Add button next to the field.
   - **Which API/SDKs are you planning to use?** Tick **Web API**.
4. Click **Save**.
5. Open the app you just created, open its **Settings** (or *View client ID* on the overview), and copy the **Client ID**. It's 32 characters made of `0–9` and `a–f`, for example `0123456789abcdef0123456789abcdef`.
6. Ignore the **Client Secret** — Lilt does not need it and you should never paste it into Lilt or share it.

> **Changed ports?** If you start Lilt on a different port, use the Redirect URI shown in Lilt's Connections card (with that port) instead of `43820`. It must match character for character.

**Redirect URI checklist** — these are the most common mistakes:

| Wrong | Right |
| --- | --- |
| `https://127.0.0.1:43820/callback` | `http://127.0.0.1:43820/callback` (no `s`) |
| `http://localhost:43820/callback` | `http://127.0.0.1:43820/callback` |
| `http://127.0.0.1:43820/callback/` | no trailing slash |
| `http://127.0.0.1:43820` | include the path `/callback` |
| `http://127.0.0.1:8888/callback` | port `43820` (or whichever port Lilt is using) |

If you edit the Spotify app afterwards, remember to press **Save** again.

## Step 5: Connect Spotify in Lilt

1. In Lilt's **Connections** card, paste the 32-character **Client ID** into **Spotify Client ID** and press **Save changes**.
2. Press **Connect Spotify**. Your browser opens Spotify's own sign-in page.
3. Log in (if asked) and press **Agree** / **Allow** to let Lilt see what you're playing.
4. Spotify sends you back to a local Lilt page that says *Spotify is connected*. You can close that tab.
5. Back on the dashboard, the Spotify pill changes from **Not connected** to **Connecting** and then to a green **Listening**. The note under the buttons reads *"Spotify is connected. Play a song in the Spotify app and its lyric will appear here."*

That's it — you won't need to sign in again. Lilt remembers the sign-in in `%APPDATA%\Lilt\secrets.json` and refreshes it quietly.

If this step fails:

- **"Invalid redirect URI" on Spotify's page** — the Redirect URI in your Spotify app doesn't match. Compare it with the table in [Step 4](#step-4-create-your-spotify-application), fix it, save, then press **Connect Spotify** again.
- **The dashboard says Spotify rejected the Client ID** — the Client ID is wrong or has extra characters. Re-copy it from your Spotify app, save it, and try again.
- **"Sign-in link expired or was already used"** — sign-in links work once. Press **Connect Spotify** to get a fresh one.
- **"Could not reach Spotify"** — check your internet connection and try again.

> Changing the Spotify Client ID later signs you out on purpose, so old tokens are never mixed with a new app. Just press **Connect Spotify** again after saving the new ID.

## Step 6: Play a song

1. Open Spotify and start playing a song. It can be on this PC or on your phone — Lilt reads the playback of your Spotify account. (Lilt itself stays on the PC with Discord.)
2. Within a couple of seconds the **Now playing** card fills in: album art, song title, artist, and the moving progress bar. The lyric line appears as soon as the lyrics have loaded.
3. Check Discord (click your avatar) — you should see **Listening to Lilt** with the song, the current lyric, a progress bar and a **Listen on Spotify** button.

A few things that are completely normal:

- **The first seconds show `♪ ♪`.** That's the instrumental text, used during intros and breaks before the first lyric line.
- **A new song briefly keeps the previous status.** Lilt holds it for up to 1.5 seconds while the new lyrics load, then switches. You shouldn't see a flash of "Finding lyrics…".
- **Paused?** The current line stays on your profile without a progress bar.
- **Ads and silence** remove the Discord activity while they last; it comes back when music resumes.
- **"Lyrics not available"** means LRCLIB, the free lyrics database Lilt uses, has no synced lyrics for that song. Instrumentals and podcasts don't have lyrics either. The next song with lyrics works normally.
- **Lyrics a little early or late?** You can nudge them under Preferences — see the next step.

## Step 7: Adjust your preferences (optional)

The **Preferences** card controls how your status looks and behaves. Change what you like and press **Save preferences** — it applies straight away, even while a song is playing.

| Setting | What it does |
| --- | --- |
| **Show while paused** | Keeps the current lyric on Discord while playback is paused, without a progress bar. Turn it off to clear the status when you pause. |
| **"Listen on Spotify" button** | Adds the button under the activity on Discord. It opens the song on Spotify. |
| **Clickable song and artwork** | Makes the song title and cover art open the track on Spotify when clicked on Discord. |
| **Instrumental text** | What to show when there's no lyric line: intros, breaks and instrumentals. Default is `♪ ♪`; emoji and any short text work (up to 128 characters). |
| **Lyric delay (ms)** | Nudges the lyrics in time. A **positive** number shows lyrics **later**, a **negative** number shows them **earlier** (from −5000 to +5000 ms). Example: if a line appears half a second too soon, enter `500`. |

## Everyday use

- **Starting Lilt:** double-click `Lilt.exe`. The dashboard opens automatically; keep the console window open (minimised is fine) and keep the Discord desktop app running. Pressing **Ctrl+C** in the console or closing the window stops Lilt and removes your Discord activity.
- **Start with Windows (optional):** press `Win+R`, type `shell:startup` and press Enter. In the folder that opens, right-click → **New → Shortcut**, browse to `Lilt.exe`, and finish the wizard. Lilt now starts when you sign in and opens your browser with the dashboard (add `--no-open` to the shortcut's *Target* if you'd rather it didn't).
- **Another port:** if port 43820 is taken by something else, start Lilt on a different port. In PowerShell:

  ```powershell
  $env:LILT_PORT = "43821"; .\Lilt.exe
  ```

  In Command Prompt: `set LILT_PORT=43821 && Lilt.exe`. Then open <http://127.0.0.1:43821> and add `http://127.0.0.1:43821/callback` to your Spotify app's Redirect URIs as well.
- **Start without opening the browser:** run `Lilt.exe --no-open` and open the dashboard address yourself.
- **Where Lilt keeps things:** `%APPDATA%\Lilt` contains `config.json` (IDs and preferences), `secrets.json` (your Spotify sign-in) and `lilt.log` (a short plain-text log that helps if something goes wrong).

## Troubleshooting

| What you see | What to do |
| --- | --- |
| Browser doesn't open after starting Lilt | Open <http://127.0.0.1:43820> yourself. If an existing Lilt is already running, the new launch just opens its dashboard. |
| Discord pill says **Open Discord** | Start the Discord **desktop** app and sign in. Wait until it finishes loading, then press **Reconnect Discord**. The browser version of Discord doesn't work. |
| Discord pill says **Problem** | The Application ID was rejected. Re-copy the **Application ID** (not the Public Key) from the Discord Developer Portal, paste it, and press **Save changes**. |
| Discord says **Connected**, but nothing appears there | Turn on activity sharing in Discord (see [Step 3](#step-3-let-discord-show-your-activity)); turn off Spotify's own Discord status; press **Test Discord status**; check the test on your own profile by clicking your avatar. |
| Test status shows, but songs don't | The Discord side is fine. Check the Spotify pill and the Now playing card — is Spotify playing and connected? Look at the note under the Connections buttons for a hint. |
| Spotify pill stays **Not connected** | Make sure your Client ID is saved, then press **Connect Spotify**. With nothing playing, a connected Spotify still shows **Listening** once it has answered. |
| **Invalid redirect URI** on Spotify's page | Fix the Redirect URI in your Spotify app's settings using the [checklist](#step-4-create-your-spotify-application), save, then press **Connect Spotify** again. |
| **"Spotify rejected the Client ID"** | Re-copy the 32-character Client ID from your Spotify app, save it and connect again. |
| Spotify pill says **Sign in again** | Your Spotify session expired or was revoked. Press **Connect Spotify** and approve again. |
| Status says **Lyrics not available** | LRCLIB has no synced lyrics for that song. Nothing is broken — the next track with lyrics will show them. |
| Lyrics are consistently early or late | Enter a **Lyric delay** in Preferences (positive = later, negative = earlier) and save. |
| Nothing changes for a few seconds during fast lyrics | Discord allows only five activity updates every 20 seconds. Lilt waits for the next free slot and then sends whatever line is current, so you may briefly see an older line rather than a laggy backlog. |
| Port 43820 is already in use | Start Lilt on another port (see [Everyday use](#everyday-use)) and add the matching Redirect URI to your Spotify app. |
| Windows warns about the app when downloading or starting it | Lilt is new and not code-signed, so this can happen. Check the SHA-256 hash if you like, then choose **More info → Run anyway**. |
| Still stuck | Open `%APPDATA%\Lilt\lilt.log` — it's plain text and usually says exactly what went wrong. When [opening an issue](https://github.com/ady-exe/lilt/issues), include the relevant lines (they never contain passwords or tokens). |

## Questions and answers

**Is Lilt free?**
Yes. Lilt is free to download and use. It is freeware, not open source: the source code is kept private. See the [LICENSE](LICENSE).

**Do I need Spotify Premium?**
No. A free Spotify account works.

**Can I listen on my phone?**
Yes. Lilt runs on your PC next to Discord and follows the playback of your Spotify account, so controlling Spotify from your phone works. Both devices just need to use the same Spotify account.

**Does Lilt know my Spotify password?**
No. You sign in on Spotify's own page and Lilt only receives permission to read what is currently playing. Lilt never sees your password, and your ID is not a password either.

**Why can't I see my status on Discord?**
The most common reasons are activity sharing being off, the Discord window not being the desktop app, or Spotify's own activity replacing Lilt. Work through [Step 3](#step-3-let-discord-show-your-activity) and the [Troubleshooting](#troubleshooting) table. Also remember that friends see activities on your profile only if activity sharing is enabled.

**A song shows the wrong lyric or no lyric.**
Lyrics come from LRCLIB, a community database. If a song has no synced lyrics, Lilt shows *"Lyrics not available"*. Wrong matches are rare because Lilt compares artist, title and song length, but they can happen with live versions or covers.

**What happens with ads, private sessions and local files?**
Ads pause your status and music returns it. Spotify's Web API doesn't expose private sessions or local files, so during those Lilt shows nothing playing.

**How do I uninstall everything?**
Close Lilt, delete `Lilt.exe`, and delete the folder `%APPDATA%\Lilt`. Optionally remove Lilt's access in your [Spotify account apps](https://www.spotify.com/account/apps/), and delete the two developer apps you created in the Discord Developer Portal and the Spotify Developer Dashboard.

**Does Lilt collect data or send it anywhere?**
No. Lilt has no accounts, servers or analytics. It talks only to Spotify (to read playback), LRCLIB (song title, artist, album and length to find lyrics) and your local Discord app.

**Is there a Mac or Linux version?**
Not right now — Lilt is a Windows 10/11 app.

## Setup checklist

Tick these off as you go:

- [ ] `Lilt.exe` downloaded, started, and the dashboard opens at <http://127.0.0.1:43820>
- [ ] Discord application created and its **Application ID** saved in Lilt
- [ ] Discord desktop app open, **activity sharing** on, Spotify's own status off
- [ ] **Test Discord status** appeared on my Discord profile
- [ ] Spotify application created with Redirect URI `http://127.0.0.1:43820/callback` (or the port shown in Lilt)
- [ ] Spotify **Client ID** saved in Lilt
- [ ] **Connect Spotify** completed; Spotify pill is green
- [ ] A song is playing; the Now playing card shows the lyric line and progress bar
- [ ] Discord shows **Listening to Lilt** with the song and lyric

All done — enjoy the music! For what's new, see the [README](README.md), or report a problem on the [issues page](https://github.com/ady-exe/lilt/issues).
