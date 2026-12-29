# What's coming next?

Lilt 2.2.0 is out now. It adds playback controls on Now playing and in the tray, a Settings tab with Connections, Updates, Desktop app controls and Troubleshooting, first-launch setup, in-app updates (check GitHub Releases, download and verify `Lilt.exe`, swap it in and restart with your data kept), automatic backend restart, and safety copies for settings and statistics in `Documents\Lilt Backups`. The window's WebView2 processes now exit when Lilt is hidden in the tray, and a small native `LiltMedia.exe` helper replaces the PowerShell polling loop.

It keeps everything from earlier releases: the native Windows app with its own window, taskbar icon and tray icon, no console, no browser tab and no administrator rights; closing or minimizing to the tray; the tabbed dashboard, local statistics, live diagnostics and scoped resets; card layout and member-list status choices with a live preview; clickable preview buttons, full-length lyrics and synced scrubbing; and the free-Spotify local playback setup.

Still on the wishlist:

- Open-window memory: a visible WebView2 window still runs Edge's own browser/renderer processes (roughly 520–580 MB working set all-in, about 440–460 MB private). The tray-only state is much lighter (about 180 MB working set, 130 MB private including the .NET host, Node backend and native media helper). Getting a visible window down to the 120 MB target would mean replacing WebView2 with a fully native dashboard; that is a much bigger rewrite than 2.2.0's polish and controls.
- Windows niceties: remember window size/position on screen, optional notification preferences, and other small desktop touches
- macOS support
- Linux support
- More Discord RPC styling options (statistics and diagnostics in 1.5.0; the tabbed dashboard in 1.6.0; the native desktop app in 2.0.0; the visual refresh in 2.1.0; playback controls, Settings, in-app updates and data safety in 2.2.0)
- Anything else you'd like to see

If you have any suggestions, please reach out or open an issue — I'm in love with this project and have already received a bunch of feedback!
