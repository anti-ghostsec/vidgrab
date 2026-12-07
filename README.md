# VidGrab

A LibreWolf and Firefox add-on that downloads videos from YouTube and the 1000+ other sites [yt-dlp](https://github.com/yt-dlp/yt-dlp) supports.

YouTube changes its player every few weeks, which breaks in-browser downloaders. VidGrab leaves the downloading to yt-dlp, so when a site stops working you press **Update yt-dlp** in settings instead of waiting for a new add-on.

```
add-on  →  host/vidgrab_host.py  →  yt-dlp  →  ffmpeg  →  ~/Downloads
```

## Install

```bash
./install.sh --fetch-ytdlp   # the helper and yt-dlp
sudo apt install ffmpeg      # for HD video and MP3
./build.sh                   # makes dist/vidgrab.xpi
```

In LibreWolf, set `xpinstall.signatures.required` to `false` in `about:config`, then install `dist/vidgrab.xpi` from `about:addons` → gear → **Install Add-on From File…**

## Use

- The toolbar button downloads the video on the page, in the quality you pick
- Right-click a page or link to download it, or save it as MP3
- On sites yt-dlp doesn't know, a green dot means it spotted a video stream (start the video first)

Settings cover the folder, quality, file names, playlists, subtitles, SponsorBlock and extra yt-dlp options. Options that run programs or write outside the download folder are refused. When a site wants you signed in, VidGrab retries with your LibreWolf cookies.

## Trouble

- **"Native helper not found":** run `./install.sh` again and restart LibreWolf
- **A site stopped working:** Settings → Update yt-dlp
- **Flatpak LibreWolf:** its sandbox blocks the helper; use the distro package or AppImage
- **Uninstall:** `./install.sh --uninstall`

Only download what you have the right to.
