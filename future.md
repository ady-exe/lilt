# What's coming next?

Lilt 2.5.0 is out now. It adds **Linux support (x86_64)** alongside the Windows app:

- **Linux playback through MPRIS** - a native C/GIO helper (`lilt-media`) reads the Spotify desktop app over D-Bus with the same 200 ms JSON sample protocol as Windows, including play/pause, next, previous and `SetPosition` seeking. It recovers when Spotify restarts.
- **Linux package and installer** - `Lilt-linux-x64.tar.gz` contains a single-file Node 24 binary, the MPRIS helper, a `lilt` launcher, desktop entry/icon, per-user `install.sh`/`uninstall.sh` and licences. `./install.sh` installs to `~/.local/share/lilt` and `~/.local/bin/lilt` without root.
- **Browser dashboard + Linux autostart** - on Linux Lilt opens its existing dashboard in your default browser. **Start with Linux** writes `~/.config/autostart/lilt.desktop` (`lilt --no-open`), `lilt` reopens the running dashboard, and `lilt --stop` shuts down cleanly.
- **Manual Linux updates** - update checks still report newer releases and link to the release page; the Windows in-app Download/Restart buttons are hidden (`manualOnly`).
- **Verified by Ubuntu CI** - the workflow runs the unit suite under `dbus-run-session`, builds the MPRIS helper, runs an integration test against a mock D-Bus MPRIS service, builds the Linux package and smoke-tests the packaged binary/API. Not yet tested on a physical Linux desktop with real Spotify/Discord.
- **Linux limits** - the native window, tray icon, mini-player, track-change notifications, global shortcuts and in-app self-updating remain Windows-only for now.
- **Windows unchanged** - the Windows app keeps all 2.4.x features and targets (measured on 2.5.0: 43.8 MB fresh tray, 48.3 MB after the 3-minute soak, 103.1 MB dashboard open, under 0.8% tray CPU).

The 2.4.x line as a whole adds the tray-first quality-of-life features:

- **Compact mini-player** - a small always-on-top card with cover art, song, artist, elapsed/total time, a progress line and previous / play-pause / next buttons. Click the song to open the full dashboard, drag it anywhere, or close it with **×** to turn the setting off. It is drawn natively inside Lilt's desktop host (no extra browser process) and is off by default.
- **Better tray controls** - the tray menu shows the current song at the top (click it to open Lilt) with direct **Play/Pause**, **Next track** and **Previous track** items, checkable **Compact mini-player** and **Track-change notifications**, plus the existing presence toggle, reconnect, browser, startup, update and quit items. Left-click the tray icon to open Lilt.
- **Optional global shortcuts** - `Ctrl + Alt + key` shortcuts for Play / pause, Next track, Previous track, Show / hide Lilt and Toggle Discord presence. They start off; if another app or game already owns a key combination, Lilt skips it with a tray notice so the other app keeps its key.
- **Recently played with artwork** - the Statistics tab's **Recently played** rows show a cover-art thumbnail (with a music-note fallback), title, artist, when it played and how long it was listened to. Artwork is stored with each play in `statistics.db`; existing databases are upgraded automatically.
- **Appearance options** - five accent colours (Coral default, Violet, Mint, Amber, Sky), Comfortable or Compact density, an **Animate artwork** switch for a gentle cover float while music plays, and **Reduce motion**. Sensible coral/comfortable defaults are kept.
- **Track-change notifications** - an optional native bottom-right notification with artwork, title and artist whenever a new song starts. It never takes focus, closes itself after about six seconds and opens Lilt when clicked.

`Lilt.exe` stays under 100 MB (about 93 MB) and the Windows RAM/CPU targets still hold with the new options off (measured on 2.5.0):

- **Dashboard open:** 103.1 MB private working set (184.3 MB private, 490.1 MB working set, 3.01% of one CPU core) - under the 120 MB target.
- **Tray after 3 minutes:** 48.3 MB private working set (under 55 MB), 0.48% of one core (under 1%).
- **Tray fresh:** 43.8 MB private working set, 0.77% of one core.
- **Media helper:** 30.1–30.9 MB working set / 15.2–16.4 MB private bytes across all states; Node backend 61.6–64.8 MB working set.
- The Linux tarball has not been memory-benchmarked on physical hardware; Linux CI verifies build, helper, API and stop behaviour only.

All new options are off by default and created lazily only when used, so a tray-only Lilt does not pay for them. With the mini-player visible the host process stayed around 34–35 MB private in testing. The Node backend runs with an 80 MB V8 old-space cap so its heap stays flat in long tray sessions. The dashboard still uses one software-rendered WebView2 process (`--single-process --disable-gpu`, SmartScreen enabled) and no blur/backdrop layers; the artwork float is a single transform animation that **Reduce motion** disables.

2.3.0 added a skippable first-run tour (replay it from **Settings -> Troubleshooting -> Replay tour**), a lighter renderer and the 2.3.0 memory/CPU targets (dashboard 105.0 MB, tray soak 49.7 MB, tray CPU 0.57%). 2.2.1 fixed the 2.2.0 helper leak, kept SmartScreen enabled, made the updater fallback rollback-safe and made browser-launched copies ignore inherited test variables. 2.2.0 brought playback controls on Now playing and in the tray, the Settings tab, first-launch setup, in-app updates, automatic backend restart, WebView2 disposal when hidden and safety copies for settings/statistics in `Documents\Lilt Backups`.

Still on the wishlist:

- Longer real-world soaks (the tray benchmark covers 3 minutes; the widget benchmark supports long isolated-desktop runs) and the same benchmarks on more Windows configurations.
- Authenticode code signing of `Lilt.exe` itself. In-app updates are now protected by the Ed25519-signed `SHA256SUMS.txt.sig` manifest since 2.4.5, but Windows SmartScreen still treats a fresh manual download as unsigned until a code-signing certificate is used.
- Windows niceties: remember the main window's size and position, remember where the mini-player was dragged, more shortcut choices (for example single-modifier combos with a warning), and other small desktop touches.
- macOS support
- Linux native desktop extras: a tray icon, mini-player, track notifications, global shortcuts and in-app self-update are not in the Linux browser-dashboard build yet; a physical Linux desktop test with real Spotify/Discord and memory benchmarks are still needed.
- More Discord RPC styling options (statistics and diagnostics in 1.5.0; the tabbed dashboard in 1.6.0; the native desktop app in 2.0.0; the visual refresh in 2.1.0; playback controls, Settings, in-app updates and data safety in 2.2.0; security/updater/memory fixes in 2.2.1; tour and memory/CPU targets in 2.3.0; mini-player, tray controls, shortcuts, notifications, recently played artwork and appearance options in 2.4.0; accent-matched, redesigned mini-player in 2.4.1; smaller play/pause button spacing fix in 2.4.2; layout, progress bar and notification polish in 2.4.3; artwork ownership, download hardening and widget benchmark in 2.4.4; pre-decode artwork limits, DPI refresh, signed updates and C# policy tests in 2.4.5; Linux MPRIS helper, package, autostart and CI in 2.5.0)
- Anything else you'd like to see

If you have any suggestions, please reach out or open an issue — I'm in love with this project and have already received a bunch of feedback!
