| **Project status:** Spider-Man 3 for iOS has been developed and only tested on an iPhone 14 Pro Max; other devices have not been verified yet. |
|:--|

<div align="center">

An unofficial native iPhone port of **Spider-Man 3** (Xbox 360), with touch controls designed for the game, haptics and its own launcher. It plays from your own game files.

<a href="https://en.wikipedia.org/wiki/Spider-Man_3_(video_game)">
  <img src="https://m.media-amazon.com/images/I/51ZwdZAJLpL.jpg" alt="Spider-Man 3 Xbox 360 cover art" width="260">
</a>

[![Latest release](https://img.shields.io/github/v/release/b4ttycre4se/Spider-Man-3-for-iOS?label=release&color=brightgreen)](https://github.com/b4ttycre4se/Spider-Man-3-for-iOS/releases/latest)
[![iOS 16.4+](https://img.shields.io/badge/platform-iOS%2016.4%2B%20(arm64)-000000?logo=apple&logoColor=white)](https://github.com/b4ttycre4se/Spider-Man-3-for-iOS/releases)
[![Built with ReXGlue](https://img.shields.io/badge/built%20with-ReXGlue-orange)](#credits)
[![Vulkan](https://img.shields.io/badge/renderer-Vulkan-AC162C?logo=vulkan&logoColor=white)](#about)
[![Open issues](https://img.shields.io/github/issues/b4ttycre4se/Spider-Man-3-for-iOS?label=issues)](https://github.com/b4ttycre4se/Spider-Man-3-for-iOS/issues)
[![Pull requests](https://img.shields.io/github/issues-pr/b4ttycre4se/Spider-Man-3-for-iOS?label=pull%20requests)](https://github.com/b4ttycre4se/Spider-Man-3-for-iOS/pulls)

[Download latest release](https://github.com/b4ttycre4se/Spider-Man-3-for-iOS/releases/latest) · [Report an issue](https://github.com/b4ttycre4se/Spider-Man-3-for-iOS/issues) · [Contribute](https://github.com/b4ttycre4se/Spider-Man-3-for-iOS/pulls)

</div>

---

<h2>About</h2>

**Spider-Man 3 for iOS** is a native port of the Xbox 360 version, not an emulator. It is built from [my recomp of *Spider-Man 3*](https://github.com/b4ttycre4se/Spider-Man-3-Recomp), which Second Coat helped with. Second Coat did the majority of the work on this port.

ReXGlue statically recompiles the game's PowerPC code to C++, which we then cross-compiled to ARM64. The graphics run on our own Vulkan renderer, which MoltenVK translates to Metal.

To get playable frame rates on an iPhone, we optimised both sides: cheaper and specialised pixel shaders, pipeline caching with multithreaded compilation, and lighter atomics and locking in the recompiled code.

No game files are included. You supply the files from your own copy. It runs at **60 FPS on an iPhone 14 Pro Max**.

<h2>Screenshots</h2>

All taken on an iPhone 14 Pro Max.

![On a rooftop above the city](screenshots/rooftop.jpg)
![Swinging past the skyline](screenshots/skyline.jpg)
![Over the bridge](screenshots/bridge.jpg)
![Above a busy junction](screenshots/traffic.jpg)
![At street level](screenshots/street.jpg)

<h2>What game files you need</h2>

**The extracted files of your own Xbox 360 copy of Spider-Man 3:** the folder containing `default.xex` and its pack files.

The PC, PS2, PS3, PSP and Wii versions will not work.

<h2>Requirements</h2>

- An iPhone on **iOS 16.4 or later**. Only the iPhone 14 Pro Max has been tested.
- A sideloading tool to sign and install the IPA.
- The game files described above.

<h2>Installing</h2>

1. Sign and install the IPA with your usual sideloading tool.
2. Copy your extracted game folder somewhere the Files app can see it.
3. Open the app, go to **Game** and tap **Choose folder**.
4. Select the folder containing `default.xex`.
5. Tap **Play**.

<h2>Touch controls</h2>

| Action | Control |
|:--|:--|
| Move | Analogue stick |
| Sprint | Push the stick past its edge |
| Swing to boost | Slide from swing to boost |
| Camera | Drag any free part of the screen |

Haptics let you feel it when a finger slides to another button, and when swing boost help gives the boost. Controllers work too.

<h2>Launcher and settings</h2>

| Graphics | Controls | Game |
|:--:|:--:|:--:|
| ![Graphics settings](screenshots/launcher-graphics.jpg) | ![Control settings](screenshots/launcher-controls.jpg) | ![Game settings](screenshots/launcher-game.jpg) |

- **Graphics:** 30, 60 or Max frame rate, fill the screen and a frame rate counter.
- **Controls:** Minimal or Xbox 360 buttons, camera speed, button size and opacity, swing boost help and haptics.
- **Game:** character, skip intro movies and title screen, sound and game data folder.

<h2>Good to know</h2>

- 30 FPS is the original frame rate and runs cooler.
- Choosing Red, Black, Goblin or Peter gives you free roam with no missions, apart from the New Goblin races. Your save remembers the choice. Pick **Story** to play the campaign.
- Turn off **Touch controls** to play with a controller only.

<h2>Credits</h2>

- **iOS port** by [Second Coat](https://github.com/SecondCoat), who did the majority of the work, and b4ttycre4se.
- **ReXGlue**, used for static recompilation.
- [MoltenVK](https://github.com/KhronosGroup/MoltenVK), for Vulkan on Metal.

<h2>Thanks to Second Coat</h2>

Thank you to the people at **Second Coat** for doing the majority of the work on this iOS port, and for all the help they gave with my [*Spider-Man 3* recomp](https://github.com/b4ttycre4se/Spider-Man-3-Recomp). They are currently working on a new PS2 engine project for *The Getaway*: [Second Coat’s project](https://github.com/SecondCoat/second-coat-london).

<h2>Reporting issues and contributing</h2>

Please include your iPhone model, iOS version, mission or location, launcher settings and steps to reproduce a problem. Logs or screenshots are useful. Pull requests and technical feedback are welcome. **Do not attach game files.**

<h2>Disclaimer</h2>

This is an unofficial fan project and is not affiliated with or endorsed by the game’s rights holders. All game names, characters, and assets remain the property of their respective owners.
