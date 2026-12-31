### English · [Español](README.es.md)

# Joey the Passion: native port (closed beta)

Unofficial, fan-made port of **Yu-Gi-Oh! Power of Chaos: Joey the Passion** (PC, 2004) for **Android, Windows and Mac**. You can also [play in your browser](https://mdallagata.github.io/joey-landing/jugar/).
The game was rewritten in C with SDL3 by studying the original executable. It is still a beta: some animations may differ from the original.

> **This repo contains no files from the original game.** To play, you need your own copy of Joey the Passion for PC. That is where `data.dat` (required) and `Voice.dat` (voices, optional) come from.
> Personal, non-profit project, not affiliated with Konami. Yu-Gi-Oh! and Power of Chaos are trademarks of their respective owners.

**Latest version** · Android 1.89, Windows 174 and Joey.app 132

[Website](https://mdallagata.github.io/joey-landing/) · [Report a bug](https://mdallagata.github.io/joey-landing/reportar.html)

## Contents

- [Features](#features)
- [Installation](#installation): [Android](#android) · [Windows](#windows) · [Mac](#mac)
- [HD images](#hd-images-optional)
- [Online](#online)
- [Reporting bugs](#reporting-bugs)

## Features

- Full campaign against Joey, with levels, win streaks and card prizes.
- The 350 cards from Joey's set, with their effects.
- Tournament mode (best of 3 against Joey), duelist rank and replays.
- Portrait duels and touch controls on phones. On PC it plays like the original.
- Sharp graphics and text in Full HD, 2K and 4K, with no black bars on 16:9 screens.
- ATK and DEF always visible on the field.
- Joey comments on the duel with his original voice and lines.
- Online duels, private or Ranked, with friends, chat, voice notes, spectators and rematches.
- Cloud saves with your Google account: same progress on every device.
- Automatic updates.

## Installation

You need a Google account. The first time, you also need an internet connection. After that you can play the campaign offline.

### Android

1. Download [joey.apk](https://github.com/mdallagata/joey-releases/raw/main/joey.apk).
2. Open it and allow installing apps from unknown sources if your phone asks.
3. Copy `data.dat` from your PC copy to your phone. `Voice.dat` and `hd.dat` are optional.
4. Open the game, tap **Elegir archivos** (Choose files) and select them.
5. Sign in with Google.

### Windows

1. Download [joey_windows.zip](https://github.com/mdallagata/joey-releases/raw/main/windows/joey_windows.zip) and unzip it.
2. Open `joey.exe`. If you see "Windows protected your PC", choose **More info → Run anyway**.
3. In the launcher, click **Elegir archivos** (Choose files) and select `data.dat` and, if you have them, `Voice.dat` and `hd.dat`.

To update, just open `joey.exe` again from the same folder.

### Mac

Apple silicon or Intel, macOS 11 or later.

1. Download [Joey.zip](https://github.com/mdallagata/joey-releases/raw/main/mac/app/Joey.zip), unzip it and move **Joey.app** to Applications.
2. The first time, macOS says it can't verify the developer. Go to **System Settings → Privacy & Security → Open Anyway**.
3. In the launcher, click **Elegir archivos** (Choose files) and select `data.dat` and any optional files.

## HD images (optional)

The game can use upscaled interface images from a separate file, `hd.dat`. It isn't distributed, because it contains artwork from the original game. Without it, the game looks the same as always.

## Online

Both players need compatible versions. If the game asks you to update, do it before playing.

- **Normal match:** create a room, join with a six-letter code or invite a friend.
- **Ranked:** finds an opponent automatically and counts toward your ELO.
- **Players:** friends, profiles, rankings and match history.
- **Live duels:** watch your friends' normal matches and any Ranked match. Hands and face-down cards stay hidden.

## Reporting bugs

[Tell us what happened](https://mdallagata.github.io/joey-landing/reportar.html): which version you were using and how to make it happen again. You need a Google account. Reports are private.
