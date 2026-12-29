# What's coming next?

Lilt 2.0.0 is out now, and it's a proper Windows desktop app. One `Lilt.exe` opens its own window with the Lilt icon and taskbar entry and sits in the system tray — no console window, no browser tab, no administrator rights. Closing the window hides Lilt to the tray, where the menu can reopen it, pause/resume Discord presence, reconnect Discord, open the dashboard in your browser, turn on Start with Windows, or quit cleanly. The window uses the Microsoft Edge WebView2 Runtime already on Windows, so Lilt stays light instead of bundling Electron. Everything from 1.6.0 and earlier is kept: the four-tab dashboard (Now playing, Customize, Statistics, Logs), optional local listening statistics in `statistics.db`, live diagnostics, scoped resets, separate activity card layout and member-list status text with a live preview, clickable preview buttons, standalone instrumental text, the always-present **View in GitHub** button, full-length lyrics and calmer Discord updates.

Still on the wishlist:

- Windows niceties: remember window size/position, optional notification preferences, and other small desktop touches
- macOS support
- Linux support
- More Discord RPC styling options (custom card and member-list choices shipped in 1.4.4; statistics and diagnostics arrived in 1.5.0; the tabbed dashboard in 1.6.0; the native desktop app in 2.0.0)
- Anything else you'd like to see

If you have any suggestions, please reach out or open an issue — I'm in love with this project and have already received a bunch of feedback!
