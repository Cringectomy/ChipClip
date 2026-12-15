# ChipClip

**A free, fully offline game clipping app for Windows and Linux.** ChipClip keeps the last few minutes of your game in a replay buffer. Press one key and that moment becomes a clip, ready to trim, caption and copy into a chat.

ChipClip never connects to the internet. It has no account, no cloud, no share links, no update checks and no telemetry. Your clips stay on your PC.

ChipClip is a fork of [Echo](https://github.com/Resister0/echoclip) by Resister0, used under the GPL-3.0. The online parts were removed and the app was renamed. See [CHIPCLIP-CHANGES.md](CHIPCLIP-CHANGES.md) for the list of changes.

## Features

- **Light**: a native app written in Rust with [Slint](https://slint.dev). No Electron and no web view.
- **GPU recording** with your graphics card's encoder (NVIDIA, AMD or Intel). On Linux it uses gpu-screen-recorder and works on Wayland.
- **Copy for Discord**: copies a clip to paste into a chat. It is shrunk to Discord's upload limit first, all on your PC.
- **Auto-clips** (off until you switch them on): Counter-Strike 2, Dota 2, Rocket League, League of Legends, Minecraft (Java) and Steam achievements save a clip by themselves. Each one talks to the game on your own PC (`127.0.0.1`) only.
- **Editor built in**: trim, add text and captions, combine clips into a montage, make GIFs.
- **Sound tracks**: the mix, desktop, game, voice chat, browser, music and your mic, each on its own.
- **Imports** clips from Medal, Outplayed and SteelSeries Moments, with their dates.

## What you need next to it

ChipClip downloads nothing, so put these in place yourself:

- **ffmpeg** (needed to record): `ffmpeg.exe` and `ffprobe.exe` go in `%APPDATA%\ChipClip\ffmpeg\`, in a `tools` folder next to `ChipClip.exe`, or anywhere on PATH. Windows builds are at gyan.dev (pick "release essentials").
- **libmpv-2.dll** (the video player): next to `ChipClip.exe`. Get it from the mpv-dev 7z at github.com/shinchiro/mpv-winbuild-cmake.
- **Captions (optional)**: whisper.cpp's `whisper-cli` goes in `%APPDATA%\ChipClip\whisper\`, and `ggml-base.bin` (or `ggml-small.bin`) goes in `%APPDATA%\ChipClip\whisper\models\`.
- **Discord status (optional)**: create your own application at discord.com/developers and put its ID in `CLIENT_ID` in `prototype-native/src/discord.rs`. It talks only to the Discord app on your PC.
- **Share watermark (optional)**: put your own `watermark.png` or `watermark.apng` in `%APPDATA%\ChipClip\`.

## Build it

**Windows**

```
setup.cmd     (once: installs Rust, the MSVC build tools, ffmpeg and libmpv-2.dll)
build.cmd     (builds and starts prototype-native\ChipClip.exe)
```

**Linux**

```
bash build.sh
```

Building needs the internet for Rust crates, and `setup.cmd` / `build-proto.cmd` offer to download the tools above. Once it is built, ChipClip itself never goes online.

## Project layout

| Folder | What's in it |
|---|---|
| `prototype-native/` | The app: window, library, player, editor, settings (Rust + Slint + libmpv) |
| `src-tauri/src/` | The recorder and hotkeys (Rust; compiled by `prototype-native/echo-core`) |
| `cloud/` | Upstream Echo's server and website. Not used by ChipClip, kept only as part of the original source |

## Licence

ChipClip is free software: you can redistribute it and/or modify it under the terms of the **GNU General Public License, version 3 or (at your option) any later version**. See [LICENSE](LICENSE).

Based on Echo, Copyright (C) 2026 Resister0 ([@Resister0](https://github.com/Resister0)). ChipClip's changes are under the same licence.

ChipClip uses these tools, each under its own licence: [FFmpeg](https://ffmpeg.org) (GPL), [gpu-screen-recorder](https://git.dec05eba.com/gpu-screen-recorder/about/) (GPL-3.0, Linux), [whisper.cpp](https://github.com/ggerganov/whisper.cpp) (MIT, optional captions), [RNNoise](https://github.com/xiph/rnnoise) (BSD, noise removal), [Slint](https://slint.dev) (GPL-3.0) and [mpv](https://mpv.io) (GPL).
