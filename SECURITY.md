# Security policy

## Reporting a vulnerability

Please report security problems **privately**, not in a public issue.

1. Open the **Security** tab of this repository and choose **Report a vulnerability** (GitHub private vulnerability reporting). This is the preferred route.
2. If that form is unavailable, open an issue that only asks the maintainer to enable a private channel — leave out exploit details, proof-of-concept code and personal data.

Helpful reports include:

- the Lilt version and Windows version,
- the part affected (update verification, artwork downloads, local dashboard server, WebView2 window, shortcuts, data/backup files),
- step-by-step reproduction and the impact,
- any suggested fix.

Please do not include real Discord tokens, other people's data, or unnecessary personal information. Lilt's logs contain song titles and local paths, so trim them before sharing.

## Supported versions

Security fixes target the latest release on this repository's [releases page](https://github.com/ady-exe/lilt/releases). Starting with **2.4.5**, releases include a `SHA256SUMS.txt.sig` manifest signed with the Ed25519 release key embedded in the app (key id `462b9d69151dd697`). Windows in-app updates verify it before installing; Linux updates are manual downloads verified by the same signed checksum file. Older releases only checked `SHA256SUMS.txt` from the same GitHub release.

`Lilt.exe` is not Authenticode-signed yet, so Windows SmartScreen may still warn about a fresh download. The Linux tarball is also unsigned; verify its SHA-256 against `SHA256SUMS.txt`. The signed update manifest protects the in-app update path; it does not replace code signing.

## Scope

In scope:

- `Lilt.exe` and the embedded `LiltBackend.exe`, `LiltMedia.exe` and WebView2 loading,
- the local dashboard HTTP server and its API,
- the Linux MPRIS helper (`lilt-media`), launcher and installer scripts,
- update download and signature verification,
- artwork download and parsing in the native mini-player and track-change notifications,
- local data, statistics and backup handling.

Out of scope: vulnerabilities in Spotify, Discord, Microsoft Edge/WebView2, Windows or third-party websites; reports that need local administrator access or physical access; social engineering.

This is a volunteer project with no bug bounty. Reports are handled on a best-effort basis, and a fix will be released before details are made public.
