# What's coming next?

Lilt 2.1.0 is out now, with a sleeker dashboard inside the native Windows app. The title bar is dark and matched to the window, the tabs have icons and a gradient pill that slides between them, the tab bar stays pinned while scrolling, Customize keeps Connections and a Good to know card in view beside Preferences, and the charts, cards, scrollbars and transitions have been tidied up.

It keeps everything from 2.0.0: one `Lilt.exe` with its own window, taskbar icon and system tray, no console window, no browser tab and no administrator rights. Closing the window hides Lilt to the tray, where the menu can reopen it, pause/resume Discord presence, reconnect Discord, open the dashboard in your browser, turn on Start with Windows, or quit cleanly. The window uses the Microsoft Edge WebView2 Runtime already on Windows instead of bundling Electron. It also keeps everything from 1.6.0 and earlier: the four-tab dashboard, optional local listening statistics in `statistics.db`, live diagnostics, scoped resets, separate activity card layout and member-list status text with a live preview, clickable preview buttons, standalone instrumental text, the always-present **View in GitHub** button, full-length lyrics and calmer Discord updates.

Still on the wishlist:

- Windows niceties: remember window size/position, optional notification preferences, and other small desktop touches
- macOS support
- Linux support
- More Discord RPC styling options (custom card and member-list choices shipped in 1.4.4; statistics and diagnostics in 1.5.0; the tabbed dashboard in 1.6.0; the native desktop app in 2.0.0; the visual refresh in 2.1.0)
- Anything else you'd like to see

If you have any suggestions, please reach out or open an issue — I'm in love with this project and have already received a bunch of feedback!
