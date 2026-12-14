# Offline build (ChipClip)

This fork makes no internet connections at runtime. Only build-time `cargo fetch` from crates.io is expected.
Every change is marked `OFFLINE BUILD` in the code. Most of them sit behind an `OFFLINE_BUILD` const, so they are easy to find and undo.

## What was cut, and where

| Online part | How it is stopped | File |
|---|---|---|
| All HTTP in the shared core (Echo Cloud API, uploads, share links, multipart uploads, GitHub release lookups, ffmpeg/rclone/whisper/PresentMon/rnnoise downloads) | `net.rs` is a stub: every function returns `Err(OFFLINE)` at once. `reqwest` and `rustls` were removed from echo-core | `src-tauri/src/net.rs`, `prototype-native/echo-core/Cargo.toml` |
| All HTTP in the app (update check, anonymous stats, Echo Cloud calls, profile pictures, update download) | `request` / `get_bytes` / `download` / `ec_call` in `lib_net.rs` return errors and send nothing | `prototype-native/src/lib_net.rs` |
| Update checks (30 s, 10 min, every 2 h, on window focus), install signal `first=1`, crash flag `cr=1`, perf numbers, stats on quit | The timers were removed. `check_updates`, `focused` and `report_on_quit` return early | `prototype-native/src/setup.rs` |
| Silent auto-install | `autoupd::start` is no longer called. `fetch` refuses to run | `prototype-native/src/setup.rs` |
| Linux tar.gz "curl \| tar" update command | `linux_update_cmd` always returns `None` | `prototype-native/src/setup.rs` |
| Language-pack downloads, "What's new" list from the server | `lang_pack` and `changes_since` return early (built-in languages still work) | `prototype-native/src/setup.rs` |
| Remote config / kill switches (`flags` from the update answer) | Ignored, including an old `flags.json`. League auto-clips are always available | `prototype-native/src/autoclip/mod.rs` |
| rclone (Google Drive, pCloud, MEGA, Filen, WebDAV/SFTP/S3, NAS, Echo Cloud storage, `rclone serve http`) | `ensure_rclone` fails, so rclone is never downloaded or started | `src-tauri/src/recorder/clouds.rs` |
| ffmpeg auto-download (Windows) | Not downloaded. Put `ffmpeg.exe` and `ffprobe.exe` next to Echo or on PATH | `src-tauri/src/recorder.rs` |
| Caption model / whisper download (`curl`) | Not downloaded. Captions still work if you put `whisper-cli` and `ggml-base.bin` in the whisper folder by hand | `prototype-native/src/edrender.rs` |

## Still there (local only)
Recording and replay buffer, hotkeys, library and editor, the `127.0.0.1` media server, CS2/Dota GSI listeners on `127.0.0.1`, the League poll of `https://127.0.0.1:2999` (the only remaining `reqwest` user), Rocket League on `127.0.0.1`, notifications, local settings. Discord Rich Presence also stays: it only writes to the local Discord app's IPC pipe (`\\.\pipe\discord-ipc-N` or `discord-ipc-N` sockets) and never opens a network connection itself.

## Not changed
- **Cloud and update UI** is still visible. Using it now shows an "offline" error instead of connecting.
- **Links that open your web browser** (changelog, Discord invite, echoclip.link pages) still open the browser. That is the browser going online, not Echo.
- **Build/CI scripts** (`.github/workflows/build.yml`, `setup.cmd`, `build-proto.cmd`, `build.sh`) still download mpv, ffmpeg, rustup etc. at build time, and the workflow still has the upstream release steps (echoclip.link push, Discord webhook). Those steps fail without upstream's secrets.
- The legacy Tauri app (`src-tauri/Cargo.toml`) still lists reqwest, but it isn't built (build.cmd), and its `net.rs` is the stub above.
