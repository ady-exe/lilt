# What's coming next?

Lilt 2.4.3 is out now. It polishes the mini-player and track notifications:

- **Centred controls and a full-width progress bar** - previous, play/pause and next are centred under the song details; elapsed and total time sit at either end of a progress bar that spans the text column and fills to the exact played point.
- **More breathing room** - the card is 384×140 with extra space between the bar/time row and the bottom edge, and the thin outline around the rounded corners is gone (Windows 11 rounds the window itself).
- **Better track-change notification** - 368×96 with a 72 px cover, larger title and artist, the same accent wash and a rounded accent line.
- **Still theme-matched** - the mini-player and notification use the accent colour chosen in **Customize -> Appearance** (Coral, Violet, Mint, Amber or Sky) and recolour live when you change it.

The 2.4.x line as a whole adds the tray-first quality-of-life features:

- **Compact mini-player** - a small always-on-top card with cover art, song, artist, elapsed/total time, a progress line and previous / play-pause / next buttons. Click the song to open the full dashboard, drag it anywhere, or close it with **×** to turn the setting off. It is drawn natively inside Lilt's desktop host (no extra browser process) and is off by default.
- **Better tray controls** - the tray menu shows the current song at the top (click it to open Lilt) with direct **Play/Pause**, **Next track** and **Previous track** items, checkable **Compact mini-player** and **Track-change notifications**, plus the existing presence toggle, reconnect, browser, startup, update and quit items. Left-click the tray icon to open Lilt.
- **Optional global shortcuts** - `Ctrl + Alt + key` shortcuts for Play / pause, Next track, Previous track, Show / hide Lilt and Toggle Discord presence. They start off; if another app or game already owns a key combination, Lilt skips it with a tray notice so the other app keeps its key.
- **Recently played with artwork** - the Statistics tab's **Recently played** rows show a cover-art thumbnail (with a music-note fallback), title, artist, when it played and how long it was listened to. Artwork is stored with each play in `statistics.db`; existing databases are upgraded automatically.
- **Appearance options** - five accent colours (Coral default, Violet, Mint, Amber, Sky), Comfortable or Compact density, an **Animate artwork** switch for a gentle cover float while music plays, and **Reduce motion**. Sensible coral/comfortable defaults are kept.
- **Track-change notifications** - an optional native bottom-right notification with artwork, title and artist whenever a new song starts. It never takes focus, closes itself after about six seconds and opens Lilt when clicked.

`Lilt.exe` stays under 100 MB (about 93 MB) and the RAM/CPU targets still hold with the new options off (measured on 2.4.3):

- **Dashboard open:** 105.4 MB private working set (186.9 MB private, 487.7 MB working set, 3.03% of one CPU core) - under the 120 MB target.
- **Tray after 3 minutes:** 46.7 MB private working set (under 55 MB), 0.84% of one core (under 1%).
- **Tray fresh:** 42.3 MB private working set, 0.49% of one core.
- **Media helper:** 29.3–30.7 MB working set / 15–17 MB private across all states (maintained).

All new options are off by default and created lazily only when used, so a tray-only Lilt does not pay for them. With the mini-player visible the host process stayed around 34–35 MB private in testing. The Node backend runs with an 80 MB V8 old-space cap so its heap stays flat in long tray sessions. The dashboard still uses one software-rendered WebView2 process (`--single-process --disable-gpu`, SmartScreen enabled) and no blur/backdrop layers; the artwork float is a single transform animation that **Reduce motion** disables.

2.3.0 added a skippable first-run tour (replay it from **Settings -> Troubleshooting -> Replay tour**), a lighter renderer and the 2.3.0 memory/CPU targets (dashboard 105.0 MB, tray soak 49.7 MB, tray CPU 0.57%). 2.2.1 fixed the 2.2.0 helper leak, kept SmartScreen enabled, made the updater fallback rollback-safe and made browser-launched copies ignore inherited test variables. 2.2.0 brought playback controls on Now playing and in the tray, the Settings tab, first-launch setup, in-app updates, automatic backend restart, WebView2 disposal when hidden and safety copies for settings/statistics in `Documents\Lilt Backups`.

Still on the wishlist:

- A multi-hour idle soak (the current measurement includes a 3-minute tray soak) and the same benchmark on more Windows configurations.
- Optional code signing or an independently signed update manifest; `SHA256SUMS.txt` from the same GitHub release detects corruption but is not a publisher signature.
- Windows niceties: remember the main window's size and position, remember where the mini-player was dragged, more shortcut choices (for example single-modifier combos with a warning), and other small desktop touches.
- macOS support
- Linux support
- More Discord RPC styling options (statistics and diagnostics in 1.5.0; the tabbed dashboard in 1.6.0; the native desktop app in 2.0.0; the visual refresh in 2.1.0; playback controls, Settings, in-app updates and data safety in 2.2.0; security/updater/memory fixes in 2.2.1; tour and memory/CPU targets in 2.3.0; mini-player, tray controls, shortcuts, notifications, recently played artwork and appearance options in 2.4.0; accent-matched, redesigned mini-player in 2.4.1; smaller play/pause button spacing fix in 2.4.2; layout, progress bar and notification polish in 2.4.3)
- Anything else you'd like to see

If you have any suggestions, please reach out or open an issue — I'm in love with this project and have already received a bunch of feedback!
