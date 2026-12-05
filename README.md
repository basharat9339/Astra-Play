<div align="center">

<img src="assets/icon.png" width="110" alt="Astra Play logo">

# Astra Play

**A beautiful, Netflix-style IPTV player for Windows 10 and 11**

Live TV · Movies · Series · Built-in player · No VLC needed

[![Download](https://img.shields.io/badge/Download-Astra%20Play%20Setup-8b5cf6?style=for-the-badge&logo=windows)](../../releases/latest)
&nbsp;
![Windows 10 | 11](https://img.shields.io/badge/Windows-10%20%7C%2011-22d3ee?style=for-the-badge)

**Developed by [Basharat Ahmad Hassan](#developer)**

<img src="docs/screenshots/home.png" width="900" alt="Astra Play home screen">

</div>

---

## Download and install

1. Open the **[latest release](../../releases/latest)** and download **`Astra Play Setup x.x.x.exe`**.
2. Double-click it and click **Install**.
3. Astra Play opens, and its icon is placed on your **desktop** and in the **Start menu**.

> **"Windows protected your PC"?** Astra Play is not code-signed yet, so Windows shows this for new apps.
> Click **More info → Run anyway**. You only see it once.

Sign in with the **server URL, username and password** from your IPTV provider (Xtream Codes).
You can also paste a full M3U link (`get.php?username=…&password=…`) into the server box.

> Astra Play is a **player only**. It does not include any channels, movies or subscriptions.
> Use it with a service you are allowed to use.

To uninstall: **Settings → Apps → Astra Play → Uninstall**.

---

## Features

| | |
|---|---|
| 📺 **Live TV** | Categories, channel search, logos, now and next TV guide on every channel, preview player, favorites, recently watched, ↑ ↓ channel switching, auto-reconnect |
| 🎬 **Movies** | Poster grid, category chips, sort by newest, rating, A–Z or year; details with backdrop, plot, cast, trailer, *More like this*; resume where you stopped |
| 🍿 **Series** | Seasons and episodes with thumbnails and progress, resume last episode, auto-play next episode |
| 🎧 **Audio and subtitles** | Pick the audio language and subtitles in the player; load your own `.srt` / `.vtt`; remembers your language |
| ⚡ **Fast** | Library opens instantly from cache; loads in the background with retries; posters resized and cached on the PC |
| 🔎 **Search and My List** | Search everything at once; save titles; Continue Watching |
| 🔒 **Parental lock** | Hide Adult / XXX / 18+ categories with a PIN |
| 🌐 **Works with VPN** | Uses the Windows proxy / VPN; tries other ports and https automatically if sign-in fails |
| 🎨 **Personal** | Six accent colours, several playlists ("Who's watching?"), passwords encrypted with Windows |

### Keyboard shortcuts

| Key | Action | Key | Action |
|---|---|---|---|
| `Space` | Play / pause | `A` | Next audio language |
| `F` | Full screen | `S` | Next subtitle |
| `M` | Mute | `C` | Channel list (live) |
| `← →` | Seek 10 seconds | `N` | Next episode |
| `↑ ↓` | Change channel (live) / volume | `Ctrl+F` | Search |

---

## Screenshots

| Live TV | Movies |
|---|---|
| <img src="docs/screenshots/live-tv.png" alt="Live TV"> | <img src="docs/screenshots/movies.png" alt="Movies"> |
| **Movie details** | **Series episodes** |
| <img src="docs/screenshots/movie-details.png" alt="Movie details"> | <img src="docs/screenshots/series.png" alt="Series"> |
| **Audio and subtitles** | **Settings** |
| <img src="docs/screenshots/player-audio.png" alt="Audio menu"> | <img src="docs/screenshots/settings.png" alt="Settings"> |
| **Sign in** | **Installer** |
| <img src="docs/screenshots/login.png" alt="Sign in"> | <img src="docs/screenshots/installer.png" alt="Installer"> |

*Screenshots use demo content.*

---

## Developer

<table>
<tr>
<td><img src="assets/icon.png" width="64"></td>
<td>
<b>Basharat Ahmad Hassan</b><br>
Designer and developer of Astra Play
</td>
</tr>
</table>

If you like Astra Play, please ⭐ **star this repository** and share it.

Found a problem or have an idea? Open an **[issue](../../issues)**.

---

## License

© 2026 Basharat Ahmad Hassan. All rights reserved.
Astra Play is free to download and use. Redistribution or modification is not allowed without permission.

Astra Play uses [hls.js](https://github.com/video-dev/hls.js) and [mpegts.js](https://github.com/xqq/mpegts.js) (Apache-2.0), downloaded on first use.
