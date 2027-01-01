<div align="center">

**English** · [Español](README.es.md)

<img src="img/banner.svg" alt="Joey the Passion" width="100%">

# Joey the Passion: native port (public beta)

Duel Joey again, now on your phone, your computer or your browser. Win cards, build your deck and challenge your friends online: your save follows you everywhere.

<a href="https://github.com/mdallagata/joey-releases/raw/main/joey.apk"><img alt="Android" src="https://img.shields.io/badge/Download%20for%20Android-3DDC84?style=for-the-badge&logo=android&logoColor=white"></a>
<a href="https://github.com/mdallagata/joey-releases/raw/main/windows/joey_windows.zip"><img alt="Windows" src="https://img.shields.io/badge/Download%20for%20Windows-0078D4?style=for-the-badge"></a>
<a href="https://github.com/mdallagata/joey-releases/raw/main/mac/app/Joey.zip"><img alt="Mac" src="https://img.shields.io/badge/Download%20for%20Mac-444444?style=for-the-badge&logo=apple&logoColor=white"></a>

<a href="https://mdallagata.github.io/joey-landing/jugar/"><img alt="Browser" src="https://img.shields.io/badge/Play%20in%20your%20browser-E8912D?style=for-the-badge"></a>
<a href="https://discord.gg/F39Z9GmR7V"><img alt="Discord" src="https://img.shields.io/badge/Join%20the%20Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white"></a>

**Latest version** · Android 2.01, Windows 186 and Joey.app 144

**[How to install](#installation)** · [What's new](novedades_en.txt) · [Website](https://mdallagata.github.io/joey-landing/) · [Report a bug](https://mdallagata.github.io/joey-landing/reportar.html)

</div>

Free, unofficial, fan-made port of **Yu-Gi-Oh! Power of Chaos: Joey the Passion** (PC, 2004). It was rewritten in C with SDL3 by studying the original executable. It is in public beta: some animations may differ from the original. On iPhone, iPad and Linux, play it in the browser.

> **This repo contains no files from the original game.** To play, you need your own copy of Joey the Passion for PC. That is where `data.dat` (required) and `Voice.dat` (music and voices, optional) come from.
> Personal, non-profit project, not affiliated with Konami. Yu-Gi-Oh! and Power of Chaos are trademarks of their respective owners.

## Contents

- [Features](#features)
- [Installation](#installation): [Android](#android) · [Windows](#windows) · [Mac](#mac) · [iPhone, iPad, Linux](#iphone-ipad-linux-and-others)
- [HD images](#hd-images-optional)
- [Online](#online)
- [Community](#community)
- [Reporting bugs](#reporting-bugs)

## Features

**Single player**

- Full campaign against Joey, with levels, win streaks and card prizes.
- The 350 cards from Joey's set and the 146 from Yugi's, with their effects.
- Tournament mode (best of 3 against Joey), duelist rank and replays.
- Duels with random or swapped decks.
- Finish a duel a day for seven days and win a card pack.
- Joey comments on the duel with his original voice and lines.

**Online**

- Private and Ranked duels and tournaments with friends, with seasons, rematches and several matches at once.
- Friends, profiles, rankings, chat, emojis and voice notes.
- Watch live duels.
- Cloud saves with your Google account: same progress on every device.

**On your screen**

- Portrait duels and touch controls on phones. On PC it plays like the original.
- 60 FPS, adjustable speed, and sharp graphics and text in Full HD, 2K and 4K, with no black bars on 16:9 screens.
- ATK and DEF always visible on the field.
- In English and Spanish, with a separate language setting for the voices.
- Automatic updates.

## Installation

**Before you start:** find `data.dat` in the folder of your PC copy of the game. If you want music and voices, get `Voice.dat` too. They are not included in the download.

On Windows and Mac you can play the campaign offline and without an account. You need a Google account to play online, to save to the cloud, and to use the Android or browser version.

> **Did your system show a warning?** That's expected: the game isn't in the app stores, so your phone or computer doesn't recognize it. Each section below says what to tap. Only download it from this repo or from the [website](https://mdallagata.github.io/joey-landing/).

### Android

64-bit phone, Android 7 or later.

1. Copy `data.dat` to your phone's Downloads folder, with a USB cable or from your personal cloud. `Voice.dat` and `hd.dat` are optional.
2. Download [joey.apk](https://github.com/mdallagata/joey-releases/raw/main/joey.apk) on your phone and open it.
3. If your phone asks, allow installing apps from your browser. If Play Protect appears, tap **More details → Install anyway**.
4. Open the game, tap **Choose files** and select the files you copied.
5. Sign in with Google and tap **Play**.

### Windows

1. Download [joey_windows.zip](https://github.com/mdallagata/joey-releases/raw/main/windows/joey_windows.zip) and unzip it.
2. Open `joey.exe`. If you see "Windows protected your PC", choose **More info → Run anyway**.
3. In the launcher, click **Choose files** and select `data.dat` and, if you have them, `Voice.dat` and `hd.dat`.
4. Click **Play**. To play online and save to the cloud, sign in with Google.

To update, just open `joey.exe` again from the same folder.

### Mac

Apple silicon or Intel, macOS 11 or later.

1. Download [Joey.zip](https://github.com/mdallagata/joey-releases/raw/main/mac/app/Joey.zip), unzip it and move **Joey.app** to Applications.
2. Try to open it once. macOS will say it can't verify the developer. Go to **System Settings → Privacy & Security** and click **Open Anyway**.
3. In the launcher, click **Choose files** and select `data.dat` and any optional files.
4. Click **Play**. To play online and save to the cloud, sign in with Google.

### iPhone, iPad, Linux and others

1. Open the [browser version](https://mdallagata.github.io/joey-landing/jugar/) in Chrome, Safari or Edge.
2. Tap **Choose files** and select `data.dat`. `Voice.dat` and `hd.dat` are optional.
3. Sign in with Google and open the game.

On iPhone you can install it from **Share → Add to Home Screen**.

## HD images (optional)

The game can use upscaled interface images from a separate file, `hd.dat`. It isn't distributed, because it contains artwork from the original game. Without it, the game looks the same as always.

## Online

Both players need compatible versions. If the game asks you to update, do it before playing.

- **Normal match:** create a room, join with a six-letter code or invite a friend.
- **Ranked:** finds an opponent automatically and counts toward your ELO. If you win, you get a card. If you own 90% of the cards or more, losing costs you one, never one from your decks.
- **Random deck and Swapped decks:** quick matches with decks you don't choose.
- **Players:** friends, profiles, rankings and match history.
- **Live duels:** watch your friends' normal matches and any Ranked match. Hands and face-down cards stay hidden.

## Community

The [Discord server](https://discord.gg/F39Z9GmR7V) is the place to find someone to duel, get help with the installation and suggest ideas.

## Reporting bugs

[Tell us what happened](https://mdallagata.github.io/joey-landing/reportar.html): which version you were using and how to make it happen again. You need a Google account. Reports are private. You can also tell us on [Discord](https://discord.gg/F39Z9GmR7V).
