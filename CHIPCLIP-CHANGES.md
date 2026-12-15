# ChipClip: changes from Echo

ChipClip is a fork of [Echo](https://github.com/Resister0/echoclip) (GPL-3.0). The fork removes every online feature and renames the app. Once built, it makes no internet connections. The only network use left is at build time (cargo fetching crates, and optional tool downloads in `setup.cmd` / `build-proto.cmd`).

## Removed: online features

| What | Where |
|---|---|
| **Echo Cloud**: sign-in, profile pages, plans, uploads, streaming cloud-only clips, cloud space manager, "Backed up" badges | `cloud.rs` is now a small local remnant, and `cloud_live.rs` became `player_live.rs` (local playback only). Deleted: `lib_profile*.rs`, `profile_look.rs`, `ec_plan.rs`, `dl_smooth.rs`, `clip_thumbs.rs`, `game_sync.rs`, `discord_signin.rs`, `web_hand.rs`, `link_gate.rs`, and the profile and cloud-menu `.slint` files |
| **Share links**, plus share-page thumbnail updates | The Share and Cloud buttons were removed from the player, library cards and Home, along with the L-key shortcut. `pl_actions.rs` no longer posts thumbnails |
| **Other clouds** (Google Drive, MEGA, pCloud, Filen, WebDAV/SFTP/S3 via rclone) | rclone is never downloaded or started (`clouds.rs`). The Storage window shows only **This PC** (`storage.rs`, `storage_win.slint`) |
| **Auto-updater, update checks, "What's new" from the server** | Deleted: `autoupd.rs` and the updater in `setup.rs` (signature key, download and install). The tray's "Update to…" item is gone |
| **Telemetry**: anonymous performance numbers, install ID, crash flag, stats on quit | Deleted: `pcid.rs` and `crashmark.rs`, and the query builder in `perf.rs`. `perf.rs` still measures CPU and memory, but only for the local PC info and log |
| **Remote feature flags / kill switches** | `autoclip/mod.rs`: every auto-clip source is always available |
| **Language-pack downloads** | `i18n.rs`: the built-in languages still work |
| **Feedback, Send log, Terms and Guidelines links, Discord invite, Changelog link** | "Send log" became **Save log**, which writes the log to a file, copies it and opens its folder (`lib_set.rs`) |
| **Settings → Cloud and Settings → Profile pages, Echo Profile row, account steps in "Get started"** | `settings.rs`, `settings.slint`, `app.slint`, `main.rs` |
| **Downloads at runtime**: ffmpeg, whisper.cpp and its speech model, rclone, the Filen CLI, PresentMon (FPS test), the RNNoise mic-noise model | Never downloaded: the download code is gone (`recorder.rs` `download()` always says offline; `captions.rs`, `media.rs`, `audio.rs`, `clouds.rs`). Captions and the FPS test say which file to put where; the mic noise filter uses ffmpeg's built-in afftdn unless you put `rnnoise-sh.rnnn` in `%APPDATA%\ChipClip\` |
| **Old share-link check** | Links made by Echo Cloud are no longer checked against the server; they're simply treated as gone (`shares.rs`) |
| **HTTP code** | `lib_net.rs` (app) has no network functions left. `net.rs` (core) is a stub that always fails. `reqwest` and `rustls` were removed from the core, and `minisign-verify`, `getrandom` and `base64` from the app |

## Kept (local only)

Everything below runs on this PC only:

- Recording and the replay buffer, hotkeys, library and editor.
- The media server on `127.0.0.1`.
- Auto-clips: CS2/Dota GSI on `127.0.0.1`, the League poll of `https://127.0.0.1:2999` (the only `reqwest` user, `.no_proxy()`), and Rocket League on `127.0.0.1`.
- Notifications, local settings and Copy for Discord (a clipboard copy).

Discord status only writes to the local Discord app's pipe. It is **off** until you put your own app ID in `CLIENT_ID` in `prototype-native/src/discord.rs`.

## Renamed to ChipClip

- **Every visible "Echo"**: `i18n::tr()` swaps the whole word "Echo" for `APP_NAME` ("ChipClip") after translating, so every language keeps its translations. Toasts, popups and dialogs go through the same `i18n::brand()`. The tray, window title, desktop entries and Linux notifications were renamed directly.
- **Exe**: `ChipClip.exe`, with ChipClip version info (`build.rs`, `Cargo.toml` `[[bin]]`) and ChipClip's own logo (the camera on a blue-to-purple rounded square), with hand-drawn small sizes so it stays sharp: `ui/logo/logo-<size>.png` (16, 20, 24, 32, 48, 56 hand-drawn; 40, 64, 96, 256 shrunk from the 1080 px original). `chipclip.ico` holds 16-256 and is built into the exe; the tray and the title bar load it at the size Windows draws (`tray.rs`, `titlebar.rs`), the top bar uses `logo-56.png`, the setup screens `logo-64.png` / `logo-96.png`. Also `ui/chipclip-icon.png`, `src-tauri/icons/icon.png` / `icon.ico`, the Linux icon, and every size in `assets/icons/`. Echo's icons and banner were removed from `assets/`.
- **Its own folders**, so ChipClip and Echo never share or change each other's files:
  - settings: `%APPDATA%\ChipClip`
  - clips: `Videos\ChipClip`
  - replay buffer: `%TEMP%\chipclip_buffer`
  - single-instance lock, autostart entry and temp files are ChipClip's own
- **Installer files** (only used if you build a Windows installer): `src-tauri/tauri.conf.json` has ChipClip's name, publisher, descriptions and id `app.chipclip.ChipClip`, with the `plugins.updater` block and echoclip.link removed. `src-tauri/windows/installer-notice.txt` is rewritten for ChipClip. `src-tauri/windows/hooks.nsh` also closes a running `ChipClip.exe` and no longer handles rclone.
- **Echo's logo watermark was removed.** A share watermark now uses your own `watermark.png` / `watermark.apng` in `%APPDATA%\ChipClip\`.

## Not changed

- Internal names: the `echo-core` crate, `ECHO_*` environment variables, ` (Echo)` in clip file names and the `link.echoclip.Echo` Linux app id.
- `cloud/` (upstream's server and website), `.github/` and `ci/` (upstream's release workflow) are not part of the app. You can delete them.
- The old Tauri app (`src-tauri/Cargo.toml`) is not built.
