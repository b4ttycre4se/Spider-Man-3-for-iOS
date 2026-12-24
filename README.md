| **Project status:** Spider-Man 3 for iOS has been developed and only tested on an iPhone 14 Pro Max; other devices have not been verified yet. |
|:--|

<div align="center">

An unofficial native iPhone port of **Spider-Man 3** (Xbox 360), statically recompiled with ReXGlue, with touch controls built for the game and its own launcher. It plays from your own game files.

<a href="https://en.wikipedia.org/wiki/Spider-Man_3_(video_game)">
  <img src="https://m.media-amazon.com/images/I/51ZwdZAJLpL.jpg" alt="Spider-Man 3 Xbox 360 cover art" width="260">
</a>

[![Latest release](https://img.shields.io/github/v/release/b4ttycre4se/Spider-Man-3-for-iOS?label=release&color=brightgreen)](https://github.com/b4ttycre4se/Spider-Man-3-for-iOS/releases/latest)
[![iOS 16.4+](https://img.shields.io/badge/platform-iOS%2016.4%2B%20(arm64)-000000?logo=apple&logoColor=white)](https://github.com/b4ttycre4se/Spider-Man-3-for-iOS/releases)
[![Built with ReXGlue](https://img.shields.io/badge/built%20with-ReXGlue-orange)](#credits)
[![Open issues](https://img.shields.io/github/issues/b4ttycre4se/Spider-Man-3-for-iOS?label=issues)](https://github.com/b4ttycre4se/Spider-Man-3-for-iOS/issues)
[![Pull requests](https://img.shields.io/github/issues-pr/b4ttycre4se/Spider-Man-3-for-iOS?label=pull%20requests)](https://github.com/b4ttycre4se/Spider-Man-3-for-iOS/pulls)

[Download latest release](https://github.com/b4ttycre4se/Spider-Man-3-for-iOS/releases/latest) · [Report an issue](https://github.com/b4ttycre4se/Spider-Man-3-for-iOS/issues) · [Contribute](https://github.com/b4ttycre4se/Spider-Man-3-for-iOS/pulls)

</div>

---

## About

**Spider-Man 3 for iOS** is a native iOS port of the Xbox 360 version of *Spider-Man 3*. It is not an emulator. ReXGlue statically recompiles the game's PowerPC code to C++, which is then cross-compiled to ARM64. Graphics run on our own Vulkan renderer, which MoltenVK translates to Metal.

No game files are included. You supply the files from your own copy.

## Screenshots

All taken on an iPhone 14 Pro Max. [Watch the gameplay video](videos/ScreenRecording_12-24-2026%2002-06-35_1_squished.mp4).

![On a rooftop above the city](screenshots/rooftop.jpg)
![Swinging past the skyline](screenshots/skyline.jpg)
![Over the bridge](screenshots/bridge.jpg)
![Above a busy junction](screenshots/traffic.jpg)
![At street level](screenshots/street.jpg)

## Features

- **Native ARM64 code:** the game is recompiled ahead of time, not emulated.
- **Built for iPhone frame rates:** cheaper and specialised pixel shaders, pipeline caching with multithreaded compilation, and lighter atomics and locking in the recompiled code.
- **Touch controls** designed for this game, with haptic feedback.
- **Controller support**, with the option to turn touch controls off.
- **Launcher** for graphics, control and game settings.

## Touch controls

- **Sprint:** push the analogue stick past its edge.
- **Swing to boost:** slide from the swing button to the boost button.
- **Camera:** drag on any free part of the screen.
- **Haptics:** feel it when a finger slides to another button.

## Launcher

| Graphics | Controls | Game |
|:--:|:--:|:--:|
| ![Graphics settings](screenshots/launcher-graphics.jpg) | ![Control settings](screenshots/launcher-controls.jpg) | ![Game settings](screenshots/launcher-game.jpg) |

- **Graphics:** 30, 60 or Max frame rate (30 is original and runs cooler), fill the screen, and a frame rate counter.
- **Controls:** Minimal or Xbox 360 button style, camera speed, button size and opacity, swing boost help and haptics.
- **Game:** choose Story, Red, Black, Goblin or Peter, skip the intro movies or title screen, toggle sound, and choose the game data folder. Characters other than Story have no missions.

## What game files you need

The extracted files of your own **Xbox 360** copy of *Spider-Man 3*: the folder containing `default.xex` and its pack files. The PC, PS2, PS3, PSP and Wii versions will not work.

## Requirements

- An iPhone on **iOS 16.4 or later**. Only the iPhone 14 Pro Max has been tested.
- A sideloading tool to sign and install the IPA.
- The game files described above.

## Installing

1. Sign and install the IPA with your usual sideloading tool.
2. Copy your extracted game folder somewhere the Files app can see it.
3. Open the app, go to **Game** and tap **Choose folder**.
4. Select the folder containing `default.xex`.
5. Tap **Play**.

## Credits

- **iOS port** by b4ttycre4se and [Second Coat](https://github.com/SecondCoat).
- **ReXGlue** for static recompilation.
- **[MoltenVK](https://github.com/KhronosGroup/MoltenVK)** for Vulkan on Metal.
- *Spider-Man 3* and its trademarks belong to their owners. This is an unofficial fan project and includes none of the game's files.
