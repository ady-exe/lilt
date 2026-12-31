# What's coming next?

Lilt 2.4.5 is out now. It closes the remaining items from the 2.4.4 review:

- **Image limits before decoding** - dimensions are read from PNG, GIF, BMP and JPEG headers before GDI+ decodes the image; anything over 4096 px per side or 16 million pixels is rejected, with a post-decode fallback for other formats.
- **Failed artwork retries and LRU** - failed artwork URLs expire after five minutes (still capped at 64), and the 8-entry cover cache is now a true LRU; temporary network errors no longer hide a cover for the whole session.
- **Mixed-DPI refresh** - the mini-player and notification rescale their layout, fonts and rounded region when moved to a monitor with different display scaling, and the mini-player clamps back inside the working area.
- **Signed in-app updates** - releases publish `SHA256SUMS.txt.sig`, an Ed25519 signature over `SHA256SUMS.txt` verified with the public key embedded in the app (key id `462b9d69151dd697`). Missing, tampered or wrong-key manifests are refused before any download is installed. `Lilt.exe` itself is still not Authenticode-signed.
- **Real C# tests and unattended soak** - `npm test` now compiles and runs C# artwork policy tests on Windows CI (206 tests in 23 files); `npm run widget-benchmark -- --isolated-desktop` runs long soaks on a separate Windows desktop. A 2.4.5 run with 20 open/close cycles, a 30-minute mini-player soak and 110 real track changes completed with 110 notifications and steady host growth of +6 GDI objects, +13 handles and +9.1 MB private WS; the Node backend reached about 41 MB private WS under its 80 MB cap.
- **No visual changes** - 2.4.3's centred controls, full-width progress bar and roomier 368×96 notification are kept, still theme-matched to the accent colour chosen in **Customize -> Appearance** (Coral, Violet, Mint, Amber or Sky).

The 2.4.x line as a whole adds the tray-first quality-of-life features:

- **Compact mini-player** - a small always-on-top card with cover art, song, artist, elapsed/total time, a progress line and previous / play-pause / next buttons. Click the song to open the full dashboard, drag it anywhere, or close it with **×** to turn the setting off. It is drawn natively inside Lilt's desktop host (no extra browser process) and is off by default.
- **Better tray controls** - the tray menu shows the current song at the top (click it to open Lilt) with direct **Play/Pause**, **Next track** and **Previous track** items, checkable **Compact mini-player** and **Track-change notifications**, plus the existing presence toggle, reconnect, browser, startup, update and quit items. Left-click the tray icon to open Lilt.
- **Optional global shortcuts** - `Ctrl + Alt + key` shortcuts for Play / pause, Next track, Previous track, Show / hide Lilt and Toggle Discord presence. They start off; if another app or game already owns a key combination, Lilt skips it with a tray notice so the other app keeps its key.
- **Recently played with artwork** - the Statistics tab's **Recently played** rows show a cover-art thumbnail (with a music-note fallback), title, artist, when it played and how long it was listened to. Artwork is stored with each play in `statistics.db`; existing databases are upgraded automatically.
- **Appearance options** - five accent colours (Coral default, Violet, Mint, Amber, Sky), Comfortable or Compact density, an **Animate artwork** switch for a gentle cover float while music plays, and **Reduce motion**. Sensible coral/comfortable defaults are kept.
- **Track-change notifications** - an optional native bottom-right notification with artwork, title and artist whenever a new song starts. It never takes focus, closes itself after about six seconds and opens Lilt when clicked.

`Lilt.exe` stays under 100 MB (about 93 MB) and the RAM/CPU targets still hold with the new options off (measured on 2.4.5):

- **Dashboard open:** 109.3 MB private working set (192.2 MB private, 424.6 MB working set, 3.98% of one CPU core) - under the 120 MB target.
- **Tray after 3 minutes:** 50.9 MB private working set (under 55 MB), 0.61% of one core (under 1%).
- **Tray fresh:** 42.7 MB private working set, 0.69% of one core.
- **Media helper:** 28.8–30.6 MB working set / 14.5–16.2 MB private bytes across all states; Node backend 56.1–62.9 MB working set.

All new options are off by default and created lazily only when used, so a tray-only Lilt does not pay for them. With the mini-player visible the host process stayed around 34–35 MB private in testing. The Node backend runs with an 80 MB V8 old-space cap so its heap stays flat in long tray sessions. The dashboard still uses one software-rendered WebView2 process (`--single-process --disable-gpu`, SmartScreen enabled) and no blur/backdrop layers; the artwork float is a single transform animation that **Reduce motion** disables.

2.3.0 added a skippable first-run tour (replay it from **Settings -> Troubleshooting -> Replay tour**), a lighter renderer and the 2.3.0 memory/CPU targets (dashboard 105.0 MB, tray soak 49.7 MB, tray CPU 0.57%). 2.2.1 fixed the 2.2.0 helper leak, kept SmartScreen enabled, made the updater fallback rollback-safe and made browser-launched copies ignore inherited test variables. 2.2.0 brought playback controls on Now playing and in the tray, the Settings tab, first-launch setup, in-app updates, automatic backend restart, WebView2 disposal when hidden and safety copies for settings/statistics in `Documents\Lilt Backups`.

Still on the wishlist:

- Longer real-world soaks (the tray benchmark covers 3 minutes; the widget benchmark supports long isolated-desktop runs) and the same benchmarks on more Windows configurations.
- Authenticode code signing of `Lilt.exe` itself. In-app updates are now protected by the Ed25519-signed `SHA256SUMS.txt.sig` manifest since 2.4.5, but Windows SmartScreen still treats a fresh manual download as unsigned until a code-signing certificate is used.
- Windows niceties: remember the main window's size and position, remember where the mini-player was dragged, more shortcut choices (for example single-modifier combos with a warning), and other small desktop touches.
- macOS support
- Linux support
- More Discord RPC styling options (statistics and diagnostics in 1.5.0; the tabbed dashboard in 1.6.0; the native desktop app in 2.0.0; the visual refresh in 2.1.0; playback controls, Settings, in-app updates and data safety in 2.2.0; security/updater/memory fixes in 2.2.1; tour and memory/CPU targets in 2.3.0; mini-player, tray controls, shortcuts, notifications, recently played artwork and appearance options in 2.4.0; accent-matched, redesigned mini-player in 2.4.1; smaller play/pause button spacing fix in 2.4.2; layout, progress bar and notification polish in 2.4.3; artwork ownership, download hardening and widget benchmark in 2.4.4; pre-decode artwork limits, DPI refresh, signed updates and C# policy tests in 2.4.5)
- Anything else you'd like to see

If you have any suggestions, please reach out or open an issue — I'm in love with this project and have already received a bunch of feedback!
