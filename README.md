# IDM Beater · All-in-one Video Downloader · HuntGet · Windows Download Manager

> **Visit the official site → [https://shiyi8686.github.io/HuntGet-Web-Downloader/english.html](https://shiyi8686.github.io/HuntGet-Web-Downloader/english.html)** (中文版：[中文官网](https://shiyi8686.github.io/HuntGet-Web-Downloader/))

> **Beats IDM**: direct links with multi-threaded acceleration, magnet / BitTorrent,
> video & audio extraction, and subtitles — all in one client.
> Bundles **yt-dlp / ffmpeg / aria2c / node**, so there is nothing to install or configure.

![Platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-0078D4)
![Type](https://img.shields.io/badge/type-download%20manager-2E7D32)
![IDM](https://img.shields.io/badge/IDM-alternative-C62828)
![Price](https://img.shields.io/badge/price-free-success)

[简体中文](README.md) | **English**

> This repository only hosts **release builds and documentation**. No source code.

---

## ✨ Four jobs, one app

| What you need | How HuntGet does it |
|---|---|
| Ordinary files (zip / exe / iso / pdf…) | Paste the direct link — **multi-threaded chunking + resume** |
| Magnet links / `.torrent` files | Built-in BitTorrent engine (aria2c); inspect the file list before downloading |
| Video, audio and subtitles on web pages | Paste the page URL — **4K down to 144P**, audio-only, multi-select subtitles |
| Whole pages, channels, playlists | Bilibili collections, YouTube playlists, profile pages — select and queue them all at once |

## 🚀 Highlights

- **Every quality listed** — resolution, container (MP4 / WebM), codec (H.264 / VP9 / AV1), frame rate, HDR and file size, one row each; tick the one you want
- **Multi-select subtitles** — one `.srt` per language, or burn them into the video; duplicate auto-generated / original tracks are de-duplicated automatically
- **Rate-limit recovery** — when a site throttles subtitles (`refused (too many requests)`), the client keeps retrying in the background for up to half an hour and drops the files in as soon as they arrive
- **Partial download** — set start / end time; fast cut (keyframe, seconds) or precise cut (re-encode, exact timing)
- **Chapters** — embed chapter markers, or split the video into one file per chapter
- **Parse cache** — the same video parses instantly for 10 minutes
- **Browser takeover** — one-click video sniffing, automatic hand-off of browser downloads, and cookie push so logged-in HD sources work
- **Resume anywhere** — pause, stop, close the app and continue later; closing the window keeps downloads running in the tray
- **Queue & scheduler** — line up tasks during the day, let them run at night
- **Proxy support** — manual HTTP / SOCKS with a test button; overseas sites go through it, domestic sites stay direct
- **Localized UI** — Simplified Chinese / Traditional Chinese / English, five built-in themes (Clean / Dark / Cyber / Tech / Pink)
- **Self-updating kernels** — check, install and roll back yt-dlp, ffmpeg, aria2c and node from inside the app

## 🌐 Supported sites (mainstream)

- **China**: Bilibili, Douyin, Kuaishou, Weibo, Xiaohongshu, Xigua, Tencent Video, Youku, iQIYI, AcFun, Mango TV, CCTV
- **Global**: YouTube, X (Twitter), TikTok, Instagram, Facebook, Vimeo, Dailymotion, Twitch
- **Music**: NetEase Music, QQ Music, Kugou, Kuwo
- **Other**: magnet / BitTorrent links, `.torrent` files, mp4 / m3u8 streams, any direct file link

> For the rare site that cannot be parsed automatically, the floating bar from the browser extension still works.

## 🖼️ Screenshots

**Main window — category tree on the left, task list on the right, total speed at the bottom**

![Main window](docs/images/01-main.png)

**Add a download**

![Add URL](docs/images/02-add-url.png)

**Download a video from a page — qualities, subtitles and partial download**

![Video dialog](docs/images/03-video-dialog.png)

| Quality list (eight renditions at a glance) | Subtitles and partial download |
|---|---|
| ![Qualities](docs/images/04-formats.png) | ![Subtitles](docs/images/05-subtitles.png) |

**Settings and menus**

| HuntGet settings | Task menu |
|---|---|
| ![Settings](docs/images/06-options.png) | ![Task menu](docs/images/07-task-menu.png) |

![View menu](docs/images/08-view-menu.png)

## ⬇️ Download

Grab the latest build from [**Releases**](https://github.com/shiyi8686/HuntGet-Web/releases/latest):

| File | Description |
|---|---|
| `HuntGet_v1.0.0_Setup_win64.exe` | Installer edition (setup wizard + shortcuts; same program files) |
| `HuntGet_v1.0.0_portable_win64.zip` | Portable build (client + four kernels + browser extension + manual) |

Run the installer and follow the wizard, or unzip the portable build anywhere and run `HuntGet.exe`. Nothing is written to system folders, no service is installed, and the portable folder can live on a USB stick.

**Requirements**: Windows 10 / 11 (64-bit), about 400 MB of disk space. A proxy of your own is required for overseas sites.

> Keep the `内核` (kernels) folder next to the exe — yt-dlp, ffmpeg, aria2c and node live there. Without it video parsing fails and audio/video cannot be merged.

## 🔧 Install

1. Unzip — you get a single `HuntGet` folder
2. Run `HuntGet.exe`
3. On first launch a welcome dialog asks for language and whether to install the browser extension; afterwards it never appears again
4. Install the browser extension (Chrome / Edge / 360):
   - Open `chrome://extensions` (`edge://extensions` on Edge)
   - Turn on **Developer mode** (top right)
   - Click **Load unpacked** and select the `extension` folder
   - If an older copy is already installed, remove it first — two copies with the same name are easy to confuse

> Chrome 137+ disables self-signed `.crx` files by default; **Load unpacked** is the reliable path.

Firefox: `about:debugging` → **This Firefox** → **Load Temporary Add-on** → pick `extension\Firefox\manifest.json`.

## 📖 How to use

### Main window

| Area | Contents |
|---|---|
| Menu bar | Tasks · File · Downloads · View · Activate |
| Toolbar | Add URL, Add torrent, Resume, Stop, Stop all, Delete, Clear completed, Options, Scheduler, Start queue, Stop queue, Preview |
| Left | Category tree: All downloads, Archives, Documents, Music, Programs, Video, Torrents, Unfinished, Finished, Queue |
| Right | Task list: Source / File name / Size / Status / Time left / Download speed / Upload speed / Peers |
| Bottom | Task count, active downloads, total speed |

Click a column header to sort; the funnel icon filters. Status values: Completed / Downloading / Stopped / Queued / Error.

### Direct links and ordinary files

Four ways to add a task: toolbar **Add URL** or `Ctrl+N`; drag a link into the window; copy a link and confirm the prompt; or **Tasks → Add batch download** and paste one link per line.

Tick **Use authentication** for links that need a login. Save folder and file name can be changed before the download starts.

### Video and audio

Menu **Tasks → Download video from page**, paste the **page URL** (not a `.mp4` direct link) into the address field and click **Find**.

- **Qualities** — one row per rendition: resolution, container, codec, frame rate, HDR, file size. Tick one.
- **Subtitles** — multi-select, one `.srt` per language. Tick **Embed subtitles into video** to burn them in (needs ffmpeg, MP4 / MKV output only).
- **Partial download** — set start / end time. Fast cut finishes in seconds and snaps to the nearest keyframe; precise cut is exact but slower.
- **Chapters** — embed chapter markers, or split into one file per chapter.
- Then click **Download now**, or **Download later** to queue it.

### Subtitles

- Multiple languages at once is fine — each becomes its own file
- When an auto-generated track and the original track are byte-identical, only one is kept
- If the video finished but subtitles did not arrive, the site is usually throttling. The client retries in the background for up to half an hour and clears the warning once the files land
- Still missing? Check whether you are logged in (some tracks need a session — push cookies with the extension), or switch network node
- Subtitles are independent files with their own row in the list; deleting one does not touch the video

### Magnet / BitTorrent

**Tasks → Open torrent file** for a `.torrent`, **Tasks → Add magnet link** for a `magnet:` URL, or just drag the file into the window. Right-click a task to download only some files, cap up/down speed, or inspect peers.

### Browser extension

It does three things: **video sniffing**, **taking over browser downloads**, and **pushing your login state** to the client (needed for HD sources behind a login).

Open a supported video page, move the mouse over the player and a floating bar appears in the top-right corner — one click sends that video to HuntGet. The bar stays semi-transparent so it never blocks playback controls.

If the bar does not appear: check that the video has loaded, the extension is enabled, HuntGet is running, and — if you edited extension files — that you reloaded it.

> The extension talks to the client over `127.0.0.1`, so **the client must be running**. If it reports it cannot connect, close and reopen the client.

### Proxy

**Options → Proxy/SOCKS → Manual**, type **HTTP**, address `127.0.0.1`, port from your proxy app (Clash usually `7890` or `55325`, v2rayN usually `10809`), then tick both HTTP and HTTPS.

Use the **Test** button to verify. A proxy that is down shows up as endless spinning on parse, or `502` / timeout errors.

### Themes

**View** menu: hide categories, show the preview pane (`Alt+P`), choose columns, dark mode, theme, UI scale, fonts, language.

Five themes, applied instantly: Clean (default), Dark, Cyber, Tech, Pink.

## ❓ FAQ

**Parsing spins forever, or 502 / timeout**
Overseas sites need a proxy. Check that the proxy is configured, the proxy app is running, and the node works.

**Why is the second parse of the same video instant?**
Parse results are cached for ten minutes.

**Video plays but there is no sound, or sound but no picture**
Audio and video are separate streams that ffmpeg must merge. Make sure `ffmpeg.exe` is still in the `内核` folder and was not removed by antivirus.

**Subtitles say “rate limited”**
The site is throttling requests — the client is not broken. It keeps retrying in the background for up to half an hour; otherwise switch node and try again later.

**Extension installed but nothing happens / no floating bar**
Make sure it was installed with **Load unpacked**, the toggle is on, and HuntGet is running. Some pages keep the player inside an iframe — wait for it to load, then hover the video.

**Do downloads continue after closing the window?**
By default yes — the window hides to the notification area and keeps downloading (change it in **Options → General**). Use **Tasks → Exit** to quit completely.

**Downloads are slow**
Check the proxy node first, then whether a speed limit is set, then how many tasks run at once.

## 🆕 Changelog

### v1.0.0 (2026-12-06)

- First public release
- Multi-threaded direct downloads, resume, batch, queue, scheduler, speed limits
- Web video parsing: full quality list, multi-select and embedded subtitles, partial download, chapter split
- Background subtitle retry when a site rate-limits (up to half an hour, files land automatically)
- De-duplication of identical auto-generated and original subtitle tracks
- 10-minute parse cache
- Magnet / BitTorrent via aria2c
- Browser extension: floating-bar sniffing, download takeover, cookie push
- Five themes, three UI languages, proxy settings, self-updating kernels

## 🔒 Verify

Every release asset ships with a `sha256` file:

```powershell
Get-FileHash .\HuntGet_v1.0.0_portable_win64.zip -Algorithm SHA256
```

Compare it with the value inside the `.sha256` file — matching means the download is intact.

## ⚠️ Disclaimer

- This tool is only for downloading content **you have the right to access and keep**: your own files, publicly released resources, or material you are licensed or explicitly permitted to download.
- Follow the laws of your jurisdiction and the terms of service and copyright rules of the sites you visit. Any copyright dispute or legal consequence arising from use of this software is the user's responsibility.
- The software does not bundle, host or proxy any copyrighted content, and does not bypass paywalls or membership restrictions.
- Parsing relies on third-party open-source components (yt-dlp and others); site redesigns may temporarily break individual sites.
- This software is released under GNU GPL v3 or later; open an issue in this repository if you need the corresponding source. Video parsing uses [yt-dlp](https://github.com/yt-dlp/yt-dlp), BitTorrent uses [librqbit](https://github.com/rmartin16/librqbit), media processing uses [FFmpeg](https://ffmpeg.org/), each under its own license.

---

**HuntGet 1.0.0** · Windows 10 / 11 64-bit
