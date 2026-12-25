<div align="center">

<img src="pictures/icon.png" width="112" alt="ReCord icon">

# ReCord

**A Discord client for Windows, written in Rust.**

[![Latest version](https://img.shields.io/github/v/release/swaub/ReCord-Downloads?label=version&color=7c3aed)](https://github.com/swaub/ReCord-Downloads/releases/latest) ![Windows](https://img.shields.io/badge/for-Windows-0078d4) ![Written in Rust](https://img.shields.io/badge/written_in-Rust-b7410e)

<a href="https://github.com/swaub/ReCord-Downloads/releases/latest/download/ReCordSetup.exe"><img src="pictures/download.svg" width="300" height="60" alt="Download for Windows"></a>

[Website](https://get-record.vercel.app) · [What's new](https://get-record.vercel.app/changelog) · [Plugins](https://get-record.vercel.app/plugins) · [Privacy](https://get-record.vercel.app/privacy) · [Report a problem](https://github.com/swaub/ReCord-Downloads/issues/new/choose)

<img src="pictures/chat.webp" width="900" alt="ReCord showing a chat, with channels on the left and members on the right">

</div>

<br>

Log in with your normal account and your servers, DMs and friends are all there. ReCord runs natively instead of in a browser, so it opens fast and needs little memory.

> [!WARNING]
> ReCord is unofficial. It isn't made or approved by Discord, and Discord can suspend accounts that use other apps. Only log in with an account you can afford to lose.

## What you can do with it

| Feature | What you get |
|---|---|
| **Chat** | Servers, DMs, group chats, threads, forums, reactions, stickers, GIFs and voice messages |
| **Call** | Voice channels and calls in DMs and groups, with a volume for each person and a soundboard. A call can have its own window |
| **Camera** | See everyone's camera and turn on yours, with a blurred background or your own picture behind you |
| **Share your screen** | A window or the whole screen, with sound. You pick the resolution and frame rate, without Nitro |
| **Favorites** | Your favorite GIFs, stickers and emoji from Discord are already there |
| **Plugins** | 130 of them, all built in. [See the full list](https://get-record.vercel.app/plugins) |

## Make it yours

Pick one of 20 gradients or mix your own, and change the accent color and the fonts. You also choose how fast the animations are, or turn them off.

| Aurora | Dusk |
|:---:|:---:|
| <img src="pictures/aurora.webp" width="430" alt="ReCord with the Aurora gradient"> | <img src="pictures/dusk.webp" width="430" alt="ReCord with the Dusk gradient"> |
| **Cherry** | **Blossom** |
| <img src="pictures/cherry.webp" width="430" alt="ReCord with the Cherry gradient"> | <img src="pictures/blossom.webp" width="430" alt="ReCord with the Blossom gradient"> |

## What it uses

Both apps after a minute on the Friends page, on the same laptop:

| | ReCord | Discord |
|---|---:|---:|
| Memory | **21 MB** | 722 MB |
| Processes | **1** | 8 |
| Space on disk | **80 MB** | 1,406 MB |

*Measured on Windows 11: the official Discord app on December 23, 2026 and ReCord 1.0.10 on December 24, 2026. Memory is what Task Manager shows, added up over all processes. ReCord gives memory it isn't using back to Windows, so it takes more while you scroll, watch videos or are in a call. Each app had a different account logged in, and the one in Discord is in more servers, so your numbers will be different.*

## Install it

1. [Download ReCordSetup.exe](https://github.com/swaub/ReCord-Downloads/releases/latest/download/ReCordSetup.exe).
2. Open it, pick another folder or drive if you like, and click **Install**. You need 64-bit Windows, but no admin rights.
3. Log in on Discord's own page.

ReCord keeps itself up to date after that. You can uninstall it from Windows settings like any other app.

<details>
<summary><b>Windows shows a warning</b></summary>

<br>

ReCord isn't signed yet, so Windows may say it protected your PC. Click **More info**, then **Run anyway**.

<img src="pictures/warning.webp" width="400" alt="The Windows warning, opened up to show the Run anyway button">

<br>

Some PCs have Smart App Control turned on, which blocks unsigned apps completely. ReCord won't open on those yet.

</details>

<details>
<summary><b>Check your download first</b></summary>

<br>

Open PowerShell in your Downloads folder and run:

```powershell
(Get-FileHash .\ReCordSetup.exe).Hash
```

The result should match the SHA-256 that GitHub shows next to the file on the [release page](https://github.com/swaub/ReCord-Downloads/releases/latest). Capital letters don't matter. If it doesn't match, delete the file and download it again.

</details>

## Questions

<details>
<summary><b>Does ReCord see my password?</b></summary>

<br>

No. You log in on Discord's own page. ReCord gets a login key from Discord, and Windows encrypts that key on your PC.

</details>

<details>
<summary><b>What does it send about me?</b></summary>

<br>

ReCord doesn't send us your messages, what you do in the app, or crash reports. It checks for updates, and it sends one anonymous number to count how many people are using it. You can turn the number off in Settings. The [privacy page](https://get-record.vercel.app/privacy) lists everything.

</details>

<details>
<summary><b>Can my account get banned?</b></summary>

<br>

It can happen. Discord doesn't allow other apps, so there is always a risk. Use an account you can afford to lose.

</details>

<details>
<summary><b>Where is the source code?</b></summary>

<br>

It isn't public. This repository has the installers and the release notes.

</details>

<details>
<summary><b>Does it run on Mac, Linux or phones?</b></summary>

<br>

Not yet. ReCord is for Windows right now. A Linux version is planned, then Android.

</details>

## Something not working?

[Report it here](https://github.com/swaub/ReCord-Downloads/issues/new/choose) and say what you did and what happened. Please don't post your login, your email or private messages, because everyone can read reports.

---

ReCord is a third-party app. Discord is a trademark of Discord Inc., which has nothing to do with this project.
