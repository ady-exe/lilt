# What's coming next?

Lilt 2.3.0 is out now. It adds a short, skippable first-run tour (replay it from **Settings -> Troubleshooting -> Replay tour**), trims the dashboard renderer, and hits the 2.3.0 memory/CPU targets:

- **Dashboard open:** 105.0 MB private working set (186.7 MB private, 489.7 MB working set, 3.16% of one CPU core) - under the 120 MB target.
- **Tray after 3 minutes:** 49.7 MB private working set (under 55 MB), 0.57% of one core (under 1%).
- **Tray fresh:** 45.9 MB private working set (within 2.7 MB of 2.2.1's 43.2 MB), 0.46% of one core.
- **Media helper:** 30-32 MB working set / 15-18 MB private (maintained).

The visible-window saving comes from running WebView2's local dashboard in one software-rendered browser process (`--single-process --disable-gpu`) plus removing the blur/backdrop layers and animated background orbs. SmartScreen and other security features stay enabled. `--single-process` is outside Edge's normal multi-process architecture, so it is used only for Lilt's own local page; if a future WebView2 update makes it unreliable, removing the flag returns the visible window to roughly 130 MB private working set.

2.2.1 fixed the 2.2.0 helper leak (it now stays around 15-20 MB private instead of growing past 100 MB in long tray sessions), kept SmartScreen enabled, made the updater fallback rollback-safe, and made browser-launched copies ignore inherited test variables. 2.2.0 remains the big feature release: playback controls on Now playing and in the tray, the Settings tab, first-launch setup, in-app updates, automatic backend restart, WebView2 disposal when hidden and safety copies for settings/statistics in `Documents\Lilt Backups`.

Still on the wishlist:

- A multi-hour idle soak (the 2.3.0 measurement includes a 3-minute tray soak) and the same benchmark on more Windows configurations.
- Optional code signing or an independently signed update manifest; `SHA256SUMS.txt` from the same GitHub release detects corruption but is not a publisher signature.
- Windows niceties: remember window size/position on screen, optional notification preferences, and other small desktop touches
- macOS support
- Linux support
- More Discord RPC styling options (statistics and diagnostics in 1.5.0; the tabbed dashboard in 1.6.0; the native desktop app in 2.0.0; the visual refresh in 2.1.0; playback controls, Settings, in-app updates and data safety in 2.2.0; security/updater/memory fixes in 2.2.1; tour and memory/CPU targets in 2.3.0)
- Anything else you'd like to see

If you have any suggestions, please reach out or open an issue — I'm in love with this project and have already received a bunch of feedback!
