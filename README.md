<p align="center"><img src="images/banner.png" alt="Kaze: a video-first, one-handed Android browser"></p>

<p align="center">
  <a href="https://github.com/hafizosina/Kaze-Browser-Release/releases/latest"><img src="https://img.shields.io/github/v/release/hafizosina/Kaze-Browser-Release?label=download&color=FFB44A&labelColor=0D1B24" alt="Download the latest version"></a>
  <img src="https://img.shields.io/badge/Android-10%2B-93AAB6?labelColor=0D1B24" alt="Android 10 or newer">
  <img src="https://img.shields.io/badge/size-under%204%20MB-93AAB6?labelColor=0D1B24" alt="Under 4 MB">
</p>

Kaze is a small Android browser made for watching video with one hand. Everything you tap is at the bottom of the screen, ads and pop-ups are blocked, and it can forget everything when you close it.

## Preview

| Home | Video on a page | Save a video | Menu |
|:---:|:---:|:---:|:---:|
| <img src="images/home.webp" width="200" alt="Home page with bookmarks at the bottom"> | <img src="images/video.webp" width="200" alt="Video controls above the address bar"> | <img src="images/save.webp" width="200" alt="Saving a video with an editable name"> | <img src="images/menu.webp" width="200" alt="Menu at the bottom of the screen"> |

<p align="center"><img src="images/fullscreen.webp" width="800" alt="Full-screen video while dragging to change the volume"><br><sub>Full screen: drag on the right half to change the volume</sub></p>

## Features

**Video**
- Full-screen, speed and save buttons for the video on the page
- Gestures for brightness, volume, seeking and skipping
- Picture-in-picture, and sound that keeps playing in the background

**Blocking**
- Blocks ads and trackers with EasyList, ABPindo and StevenBlack's hosts list, updated weekly
- Stops pop-ups, and pages that send you to shop ads. An **Open** button lets you go there anyway

**Privacy**
- Wipes logins, history, cache and tabs on exit. Bookmarks stay
- Private DNS (DNS over HTTPS) and your own HTTP or SOCKS5 proxy
- Websites can't use your camera, microphone or location

**Downloads**
- Up to 8 connections per file, with pause and resume
- Saves video files and HLS streams as MP4

**Made for one hand**
- Left-handed mode mirrors the controls
- Four themes: Night wind, True black, Kelp and Fog

<p align="center"><img src="images/themes.webp" width="800" alt="The four themes"></p>

## Gestures

| Where | Gesture | What it does |
|---|---|---|
| Address bar | swipe left or right | next or previous tab |
| Address bar | swipe up | all tabs |
| Tabs button | hold | new tab |
| Back button | hold | forward |
| Full-screen video | drag up or down on the left half | brightness |
| Full-screen video | drag up or down on the right half | volume |
| Full-screen video | drag sideways | seek |
| Full-screen video | double-tap left, centre or right | back 10 s, play or pause, forward 10 s |
| Full-screen video | hold | 2× speed until you let go |

## Install

1. On your phone, open the [latest release](https://github.com/hafizosina/Kaze-Browser-Release/releases/latest) and download the `.apk` file.
2. Open it. Android asks you to allow installs from that app; allow it, then tap **Install**.

After that, Kaze looks here for a new version once a day and offers to install it.

## Good to know

- Ads that come from the same address as the video, as on YouTube, aren't blocked.
- Copy-protected, encrypted and live videos can't be saved. Only save videos you have the right to keep.
- Private DNS isn't a VPN: it doesn't hide your IP address, and it can't run beside a VPN app.
- Google sign-in may refuse to work.

## Check a download

Each release comes with a `.sha256` file. Every APK is signed with the same key, whose certificate has this SHA-256:

```
70:4F:A8:78:D0:43:14:EF:60:4A:B8:C9:53:A6:F7:DE:DD:BD:93:87:39:14:0D:52:8B:59:F4:42:B9:D8:61:CD
```

---

<sub>Kaze (風) is Japanese for wind. This is a personal project, and this page holds only the installable versions.<br>The film in the pictures is <a href="https://peach.blender.org">Big Buck Bunny</a>, © 2008 Blender Foundation, <a href="https://creativecommons.org/licenses/by/3.0/">CC BY 3.0</a>. Site names and logos belong to their owners.</sub>
