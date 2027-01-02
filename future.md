# What's coming next?

Lilt 2.5.1 is out now. It is a Linux compatibility hardening follow-up to 2.5.0:

- **Flatpak and Snap Discord IPC** - Discord socket discovery now scans native `$XDG_RUNTIME_DIR`, Flatpak Discord/Canary/PTB app directories, Snap Discord directories, `$TMPDIR` and `/tmp`; Flatpak Discord works without a manual symlink. A Linux-only CI test connects through a real Unix socket at the Flatpak path.
- **Older distribution baseline** - the Linux package builds on Ubuntu 22.04 instead of `ubuntu-latest`, and CI reads `GLIBC_*` symbol requirements from both `lilt-media` and `lilt-bin`, failing above **2.35** (2.5.1 measured highest `GLIBC_2.34` for `lilt-media` and `GLIBC_2.28` for `lilt-bin`). Documented minimum: Ubuntu 22.04+, Debian 12+, Fedora 36+ and equivalent x86_64 distros.
- **Installer/uninstaller CI** - CI runs `install.sh` under a temporary `HOME`, checks files, symlink, desktop entry and icon, starts the installed `lilt`, toggles **Start with Linux**, checks the XDG autostart file, stops with `lilt --stop`, runs `uninstall.sh`, and confirms user data survives.
- **`lilt --doctor`** - reports helper path, D-Bus session, a live MPRIS probe, Discord IPC candidates, browser opener and autostart with actionable lines; tested by the package smoke test.
- **Still manual** - real Spotify/Discord apps (native and Flatpak), GNOME/KDE and physical Linux hardware have not been tested here. The Linux build remains a browser dashboard without the Windows tray, mini-player, notifications, shortcuts or in-app self-update.
- **Windows unchanged** - the Windows app keeps all 2.4.x/2.5.0 features and targets (measured on 2.5.1: 44.0 MB fresh tray, 52.2 MB after the 3-minute soak, 104.1 MB dashboard open, under 0.8% tray CPU).

### Linux verification matrix

| Area | Status |
| --- | --- |
| Backend, API, dashboard, CLI stop/start, autostart file | Automated in Ubuntu CI |
| MPRIS helper against a conforming D-Bus mock service | Automated in Ubuntu CI |
| Package build, packaged binary, installer and uninstaller | Automated in Ubuntu CI |
| GLIBC symbol ceiling (2.35) | Checked in Ubuntu CI |
| Discord native socket paths | Automated logic + socket test in Ubuntu CI |
| Discord Flatpak socket path | Real Unix-socket connection test in Ubuntu CI |
| Discord Snap path | Candidate-path only (no Snap in CI) |
| Real Spotify desktop app (native / Flatpak) | Still needs a physical Linux desktop |
| Real Discord app (native / Flatpak) | Still needs a physical Linux desktop |
| GNOME / KDE desktop integration | Still needs a physical Linux desktop |
| Linux memory/CPU benchmarks | Not measured on physical hardware |

The 2.4.x line as a whole adds the tray-first quality-of-life features:

- **Compact mini-player** - a small always-on-top card with cover art, song, artist, elapsed/total time, a progress line and previous / play-pause / next buttons. Click the song to open the full dashboard, drag it anywhere, or close it with **×** to turn the setting off. It is drawn natively inside Lilt's desktop host (no extra browser process) and is off by default.
- **Better tray controls** - the tray menu shows the current song at the top (click it to open Lilt) with direct **Play/Pause**, **Next track** and **Previous track** items, checkable **Compact mini-player** and **Track-change notifications**, plus the existing presence toggle, reconnect, browser, startup, update and quit items. Left-click the tray icon to open Lilt.
- **Optional global shortcuts** - `Ctrl + Alt + key` shortcuts for Play / pause, Next track, Previous track, Show / hide Lilt and Toggle Discord presence. They start off; if another app or game already owns a key combination, Lilt skips it with a tray notice so the other app keeps its key.
- **Recently played with artwork** - the Statistics tab's **Recently played** rows show a cover-art thumbnail (with a music-note fallback), title, artist, when it played and how long it was listened to. Artwork is stored with each play in `statistics.db`; existing databases are upgraded automatically.
- **Appearance options** - five accent colours (Coral default, Violet, Mint, Amber, Sky), Comfortable or Compact density, an **Animate artwork** switch for a gentle cover float while music plays, and **Reduce motion**. Sensible coral/comfortable defaults are kept.
- **Track-change notifications** - an optional native bottom-right notification with artwork, title and artist whenever a new song starts. It never takes focus, closes itself after about six seconds and opens Lilt when clicked.

`Lilt.exe` stays under 100 MB (about 93 MB) and the Windows RAM/CPU targets still hold with the new options off (measured on 2.5.1):

- **Dashboard open:** 104.1 MB private working set (184.7 MB private, 491.5 MB working set, 2.80% of one CPU core) - under the 120 MB target.
- **Tray after 3 minutes:** 52.2 MB private working set (under 55 MB), 0.81% of one core (under 1%).
- **Tray fresh:** 44.0 MB private working set, 0.44% of one core.
- **Media helper:** 29.8–31.6 MB working set / 15.1–17.3 MB private bytes across all states; Node backend 61.5–67.7 MB working set.
- The Linux tarball has not been memory-benchmarked on physical hardware; Linux CI verifies build, helper, API and stop behaviour only.

All new options are off by default and created lazily only when used, so a tray-only Lilt does not pay for them. With the mini-player visible the host process stayed around 34–35 MB private in testing. The Node backend runs with an 80 MB V8 old-space cap so its heap stays flat in long tray sessions. The dashboard still uses one software-rendered WebView2 process (`--single-process --disable-gpu`, SmartScreen enabled) and no blur/backdrop layers; the artwork float is a single transform animation that **Reduce motion** disables.

2.3.0 added a skippable first-run tour (replay it from **Settings -> Troubleshooting -> Replay tour**), a lighter renderer and the 2.3.0 memory/CPU targets (dashboard 105.0 MB, tray soak 49.7 MB, tray CPU 0.57%). 2.2.1 fixed the 2.2.0 helper leak, kept SmartScreen enabled, made the updater fallback rollback-safe and made browser-launched copies ignore inherited test variables. 2.2.0 brought playback controls on Now playing and in the tray, the Settings tab, first-launch setup, in-app updates, automatic backend restart, WebView2 disposal when hidden and safety copies for settings/statistics in `Documents\Lilt Backups`.

Still on the wishlist:

- Longer real-world soaks (the tray benchmark covers 3 minutes; the widget benchmark supports long isolated-desktop runs) and the same benchmarks on more Windows configurations.
- Authenticode code signing of `Lilt.exe` itself. In-app updates are now protected by the Ed25519-signed `SHA256SUMS.txt.sig` manifest since 2.4.5, but Windows SmartScreen still treats a fresh manual download as unsigned until a code-signing certificate is used.
- Windows niceties: remember the main window's size and position, remember where the mini-player was dragged, more shortcut choices (for example single-modifier combos with a warning), and other small desktop touches.
- macOS support
- Linux native desktop extras: a tray icon, mini-player, track notifications, global shortcuts and in-app self-update are not in the Linux browser-dashboard build yet. Physical Linux testing with real Spotify/Discord, Flatpak Spotify, GNOME/KDE and memory benchmarks is still needed.
- More Discord RPC styling options (statistics and diagnostics in 1.5.0; the tabbed dashboard in 1.6.0; the native desktop app in 2.0.0; the visual refresh in 2.1.0; playback controls, Settings, in-app updates and data safety in 2.2.0; security/updater/memory fixes in 2.2.1; tour and memory/CPU targets in 2.3.0; mini-player, tray controls, shortcuts, notifications, recently played artwork and appearance options in 2.4.0; accent-matched, redesigned mini-player in 2.4.1; smaller play/pause button spacing fix in 2.4.2; layout, progress bar and notification polish in 2.4.3; artwork ownership, download hardening and widget benchmark in 2.4.4; pre-decode artwork limits, DPI refresh, signed updates and C# policy tests in 2.4.5; Linux MPRIS helper, package, autostart and CI in 2.5.0; Flatpak/Snap Discord paths, glibc 2.35 baseline, installer CI and `--doctor` in 2.5.1)
- Anything else you'd like to see

If you have any suggestions, please reach out or open an issue — I'm in love with this project and have already received a bunch of feedback!
