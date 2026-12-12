# Privacy policy

_Last updated: 12 December 2026_

Nativune is an unofficial, open-source Windows app for YouTube Music, made by one person (Hantu-Raya). This page explains what leaves your PC when you use it.

**The short version:** Nativune has no accounts, no analytics, no telemetry and no server of its own. The developer receives nothing about you or what you play. The network traffic it makes goes to YouTube Music and to the few services listed below, each for a feature you can see.

## What Nativune itself sends

| When | Sent to | What is sent | Can you turn it off? |
| --- | --- | --- | --- |
| Always, while the app is open | YouTube Music (`music.youtube.com`) and Google's sign-in and image servers | Whatever the YouTube Music website normally sends, as in a browser. Nativune does not add to it. | No. This is the app's purpose. Google's [privacy policy](https://policies.google.com/privacy) applies. |
| Update checks (on by default) | GitHub (`api.github.com`, `github.com`) | An anonymous request for this repository's releases. The request names only "Nativune" and its version. Downloading an update fetches the release files from GitHub. | Yes: **Settings › General › Check for updates automatically**. Manual checks happen only when you click. |
| Time-synced lyrics (on by default) | Better Lyrics (`api.betterlyrics.org`), and if needed LRCLIB (`lrclib.net`) | The playing song's title, artist, album and length. | Yes: **Settings › Lyrics**. Nothing is sent while it is off. |
| Lyric translation (off by default) | Google Translate (`translate.googleapis.com`) | The lyric lines being translated. | Off unless you turn it on in the lyric settings. |
| Discord status (off by default) | The Discord desktop app on your PC, which then shows it to people who can see your activity | The song's title, artist, artwork link and song link. | Off unless you turn it on. Discord's own privacy settings decide who sees it. |
| OBS overlay (off by default) | Apps on your own PC only (`http://localhost:47813/`) | The song's title, artist, artwork and playback time. Requests from other PCs are refused. | Off unless you turn it on. |
| Installing (Setup) | Microsoft download servers | Requests to download missing Windows components: the Visual C++ runtime, .NET runtime, Windows App Runtime and WebView2 Runtime. | Only when a component is missing. |

Every service above sees your IP address when it is contacted, as with any internet request. Their own privacy policies apply to what they receive.

The **Donate on Ko-fi** link and links to this repository open in your normal web browser only when you click them.

## What stays on your PC

- **Your YouTube sign-in and site data.** Cookies and site data live in Nativune's own browser profile in its `data/` folder (by default `%LOCALAPPDATA%\Nativune\data`). Nativune does not read passwords and does not import data from other browsers. You sign in on Google's own pages.
- **Settings** are saved in `data/settings.json`.
- **The log** (`data/nativune.log`) records errors and memory measurements. It does not record page content, cookies or what you play, and it is never uploaded.

Uninstalling keeps the `data/` folder. Delete it yourself to remove your profile, settings and log.

## Other software Nativune relies on

- **Microsoft Edge WebView2** shows the YouTube Music website. It may send diagnostic data to Microsoft according to your Windows diagnostic data settings. See the [Microsoft privacy statement](https://privacy.microsoft.com/privacystatement).
- **uBlock Origin Lite** is bundled to block trackers on YouTube Music. It filters requests on your PC and sends nothing.

## Children

Nativune collects no personal information from anyone, including children.

## Changes and contact

Changes to this policy are made in this file, and its history shows every change. Questions can be asked in the [issue tracker](https://github.com/Hantu-Raya/Nativune/issues). Report security problems privately as described in [SECURITY.md](SECURITY.md).
