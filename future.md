# What's coming next?

Lilt 2.2.1 is out now. It is a patch release from the 2.2.0 review and new measurements: WebView2 keeps SmartScreen enabled, the updater fallback moves the old exe aside and restores it on failure instead of deleting it first, and the native `LiltMedia.exe` media helper now releases its WinRT objects every few seconds. That last fix stops a leak in 2.2.0 where the helper grew by roughly 1 MB/s (over 100 MB private after about 45 minutes) and keeps it near 30 MB working set.

2.2.0 remains the big feature release: playback controls on Now playing and in the tray, a Settings tab with Connections, Updates, Desktop app controls and Troubleshooting, first-launch setup, in-app updates (check GitHub Releases, download and verify `Lilt.exe`, swap it in and restart with your data kept), automatic backend restart, WebView2 disposal when hidden in the tray, and safety copies for settings and statistics in `Documents\Lilt Backups`.

It keeps everything from earlier releases: the native Windows app with its own window, taskbar icon and tray icon, no console, no browser tab and no administrator rights; closing or minimizing to the tray; the tabbed dashboard, local statistics, live diagnostics and scoped resets; card layout and member-list status choices with a live preview; clickable preview buttons, full-length lyrics and synced scrubbing; and the free-Spotify local playback setup.

Still on the wishlist:

- Open-window memory: a visible WebView2 window still runs Edge's own browser/renderer processes. In the 2.2.1 measurements the visible window measured **146.3 MB private working set** (365.4 MB private, 627.1 MB working set, 11 processes including 6 WebView2). Hidden in the tray, with the helper leak fixed, it measured **43–53 MB private working set** (110–121 MB private, 238–259 MB working set, 5 processes, 0 WebView2). Getting a visible window down to the 120 MB target would mean replacing WebView2 with a fully native dashboard; that is a much bigger rewrite than 2.2.x.
- A multi-hour idle soak (the 2.2.1 measurement includes a 3-minute tray soak) and the same measurements on more Windows configurations.
- Optional code signing or an independently signed update manifest; `SHA256SUMS.txt` from the same GitHub release detects corruption but is not a publisher signature.
- Windows niceties: remember window size/position on screen, optional notification preferences, and other small desktop touches
- macOS support
- Linux support
- More Discord RPC styling options (statistics and diagnostics in 1.5.0; the tabbed dashboard in 1.6.0; the native desktop app in 2.0.0; the visual refresh in 2.1.0; playback controls, Settings, in-app updates and data safety in 2.2.0; security/updater/memory fixes in 2.2.1)
- Anything else you'd like to see

If you have any suggestions, please reach out or open an issue — I'm in love with this project and have already received a bunch of feedback!
