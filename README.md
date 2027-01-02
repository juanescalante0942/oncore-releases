<p align="center">
  <img src="assets/oncore-icon.png" alt="Oncore" width="100" />
</p>

<h1 align="center">Oncore</h1>
<h3 align="center">Floating Spotify and Apple Music lyrics for your desktop.</h3>

<div align="center">

<img src="assets/oncore-hero.jpg" alt="Oncore lyrics floating over a desktop workspace" width="100%" />

<p align="center">
  <a href="https://github.com/juanescalante0942/oncore-releases/releases"><img src="https://img.shields.io/github/downloads/juanescalante0942/oncore-releases/total?style=flat&logo=github&logoColor=F8F8F8&label=Downloads&labelColor=212123&color=E5383B" alt="Total downloads" /></a>
  <a href="https://github.com/juanescalante0942/oncore-releases/releases/tag/mac-v1.8.24"><img src="https://img.shields.io/badge/macOS-1.8.24-E5383B?style=flat&logo=apple&logoColor=F8F8F8&labelColor=212123" alt="macOS 1.8.24" /></a>
  <a href="https://github.com/juanescalante0942/oncore-releases/releases/tag/windows-v0.9.33"><img src="https://img.shields.io/badge/Windows-0.9.33-E5383B?style=flat&logo=windows&logoColor=F8F8F8&labelColor=212123" alt="Windows 0.9.33" /></a>
  <a href="#homebrew"><img src="https://img.shields.io/badge/Homebrew-cask-E5383B?style=flat&logo=homebrew&logoColor=F8F8F8&labelColor=212123" alt="Homebrew cask" /></a>
  <img src="https://img.shields.io/badge/Price-Free-E5383B?style=flat&labelColor=212123" alt="Free" />
</p>

<p align="center">
  <a href="https://oncore-lyrics.vercel.app/"><b>Website</b></a> ·
  <a href="https://github.com/juanescalante0942/oncore-releases/releases"><b>All releases</b></a> ·
  <a href="https://github.com/juanescalante0942/oncore-releases/issues"><b>Report a bug</b></a> ·
  <a href="https://buymeacoffee.com/juandev_"><b>Buy me a coffee</b></a>
</p>

</div>

## About

Oncore puts the lyrics of whatever you're playing on top of your desktop, synced to the song. They stay see-through and out of your way, so you can check a line without leaving your work.

It follows the Spotify desktop app or Apple Music, whichever is playing. No Spotify login, no screen recording, no microphone. Lyrics come from [LRCLIB](https://lrclib.net/), and you can bring your own when a song is missing.

**Good for:** coding, writing, studying, design work, anything where you want the music without the context switch.

## Highlights

- 🎵 **Synced lyrics.** Line by line, and word by word when the lyrics have real timestamps. Nudge early or late songs with an offset.
- 🔒 **Lock and click through.** Lock the overlay and your clicks pass straight to the app underneath. Triple-click the lyrics to unlock.
- 🎨 **Make it yours.** Fonts, colours, glass, album art, and image or muted-video backgrounds. Built-in presets, your own saved looks, and per-song styles.
- 🍎 **Spotify and Apple Music.** Follows whichever is playing, or the one you pick in Quick Access.
- 📝 **Bring your own lyrics.** Import an LRC file when a song is missing or off. Up to 300 songs or 50 MB stay cached offline.
- 🖥️ **Control your workspace.** Pick the display, hide the overlay in fullscreen apps or apps you choose, or tuck it into the MacBook notch.
- ⌨️ **Shortcuts.** Bind the actions you use most, from showing lyrics to locking the overlay.
- 🌏 **Translation and romanization.** Show a translation you imported. Romanization is made on your computer.
- ♿ **Small things, done right.** Instrumental-gap countdowns, battery saver, high contrast, larger text and reduced motion.
- 🔄 **Signed in-app updates.** Every update is checked against a signed release policy before it installs.
- 🎤 **Karaoke (experimental).** Remove the vocals from Spotify's audio live, on your computer, and sing along in fullscreen.

## Download

Two ways in:

1. **[The website](https://oncore-lyrics.vercel.app/)** gives you the right build for your machine. Start here.
2. **[GitHub Releases](https://github.com/juanescalante0942/oncore-releases/releases)** has every build, with checksums and release notes.

**Platforms**

| Platform | Version | Download |
| --- | --- | --- |
| ✅ **macOS** · Apple Silicon, macOS 13+ | 1.8.24 | [Oncore-1.8.24-mac-arm64.dmg](https://github.com/juanescalante0942/oncore-releases/releases/download/mac-v1.8.24/Oncore-1.8.24-mac-arm64.dmg) |
| ✅ **Windows** · x64 | 0.9.33 | [Oncore-Setup-0.9.33-x64.exe](https://github.com/juanescalante0942/oncore-releases/releases/download/windows-v0.9.33/Oncore-Setup-0.9.33-x64.exe) |
| 🧪 **Linux** · x64 `.deb` | 0.10.24 | [Oncore-0.10.24-experimental-linux-amd64.deb](https://github.com/juanescalante0942/oncore-releases/releases/download/linux-v0.10.24-experimental/Oncore-0.10.24-experimental-linux-amd64.deb) |

✅ Supported · 🧪 Experimental

### Homebrew

On an Apple Silicon Mac with [Homebrew](https://brew.sh/):

```sh
brew install --cask juanescalante0942/tap/oncore
```

### WinGet

On Windows x64 with [WinGet](https://learn.microsoft.com/windows/package-manager/winget/):

```powershell
winget install --id JuanEscalante.Oncore -e
```

WinGet can trail the newest release while Microsoft reviews it. Oncore offers the update when you open it.

### Linux

```sh
sudo apt install ./Oncore-0.10.24-experimental-linux-amd64.deb
```

The Linux build follows the Spotify desktop app through MPRIS. It doesn't update itself yet: install a newer `.deb` to update.

## First launch

Oncore isn't signed with a paid certificate yet, so your system will ask before opening it the first time.

- **macOS:** the app is ad-hoc signed and not notarized by Apple. Drag Oncore into Applications, then open it. If macOS says it can't verify the app, click **Done**, open **System Settings › Privacy & Security**, and click **Open Anyway** next to the message about Oncore. The same steps are in the app under **Help › macOS first-launch help**.
- **Windows:** if SmartScreen stops the installer, click **More info › Run anyway**.

Only allow a copy you downloaded from this repository or [the website](https://oncore-lyrics.vercel.app/). Never override a warning that says an app contains malware or is damaged.

On macOS, Oncore asks for **Automation** permission so it can read what Spotify or Music is playing.

## Experimental: Oncore with Karaoke

The full Oncore app plus a Karaoke menu that removes the vocals from Spotify's audio, live and on your computer, while Oncore shows the lyrics in time. Remove all vocals or keep the backing vocals, mix some of the singer back in, and sing over album art or your webcam in fullscreen. Nothing is recorded or uploaded.

| Platform | Version | Notes |
| --- | --- | --- |
| 🧪 **macOS** · Apple Silicon | [1.9.5](https://github.com/juanescalante0942/oncore-releases/releases/tag/mac-v1.9.5-experimental) | Karaoke needs macOS 14.2 or later |
| 🧪 **Windows** · x64 | [0.10.8](https://github.com/juanescalante0942/oncore-releases/releases/tag/windows-v0.10.8-experimental) | Setup includes [VB-CABLE](https://vb-audio.com/Cable/) by VB-Audio (donationware). A DirectX 12 GPU is recommended |

It installs over regular Oncore and keeps your settings. The vocal model (53–67 MB) downloads on first use, after you agree. Karaoke works with Spotify only. To go back, install the latest regular release.

## Privacy

| Stays on your computer | Uses the network | Never asked for |
| --- | --- | --- |
| What Spotify or Apple Music is playing, read locally | Song details go to LRCLIB to find lyrics | A Spotify login |
| Cached lyrics, imports, profiles, translations and backgrounds | Optional album artwork | Microphone or audio recording |
| Romanization, made locally | Update checks | Screenshots or screen recording |

## Updates

Oncore checks for updates from inside the app. Each platform's release policy is signed, and the downloaded installer is checked against the signed size and checksums before it installs. Optional updates can wait. Required updates must be installed to keep using Oncore.

## How to help

> [!IMPORTANT]
> The best way to help is to use Oncore and say where it breaks. [Open an issue](https://github.com/juanescalante0942/oncore-releases/issues) with your platform, your Oncore version (shown on the About page), the music app you use, and what you expected to happen.
>
> Enjoying it? You can [buy me a coffee](https://buymeacoffee.com/juandev_), or find other ways to support in the app.

## What's in this repository

This repository is where Oncore is distributed. Oncore's source code is private.

- **[Releases](https://github.com/juanescalante0942/oncore-releases/releases):** compiled installers and SHA-256 checksums for every version.
- **[`updates/`](updates):** the signed release policies and update feeds the apps read.
- **[`winget/`](winget):** the WinGet package manifests.

## FAQ

<details>
<summary><b>Does Oncore need Spotify Premium?</b></summary>

Oncore doesn't use Spotify account authorization, so it never asks you to sign in. It reads playback from the Spotify desktop app. Compatibility with specific account types hasn't been verified, so there's no promise either way.
</details>

<details>
<summary><b>Where do the lyrics come from?</b></summary>

From [LRCLIB](https://lrclib.net/). Coverage and timing vary by song. Word highlighting needs real word timestamps, so songs without them are highlighted line by line. You can import your own LRC file when something is missing or off.
</details>

<details>
<summary><b>Does it work offline?</b></summary>

Lyrics you've already cached or imported work offline. Oncore still needs Spotify or Apple Music running, and songs that aren't cached need LRCLIB.
</details>

<details>
<summary><b>Can I move my settings between Mac and Windows?</b></summary>

Yes. A settings JSON export carries your appearance settings, presets and shortcuts between them. Full backups only restore on the same platform.
</details>

## Licence

- Oncore is free to download and use. It's made by [Juan Escalante](https://www.linkedin.com/in/juanescalante0942/). The source code is private, and no source-code licence is granted.
- Oncore is an independent app and isn't affiliated with, endorsed by or sponsored by Spotify, Apple or LRCLIB.
- The experimental Windows karaoke setup includes [VB-CABLE](https://vb-audio.com/Cable/) by VB-Audio, which is donationware. Third-party notices ship inside each app.
