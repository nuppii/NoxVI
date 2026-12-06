# NoxVI

NoxVI is an experimental Windows x64 compatibility layer and launcher. The launcher uses game files you provide locally. The downloads include no game files or personal saves.

## Download

- [Windows launch package](https://github.com/nuppii/NoxVI/releases/download/v1.0.2/NoxVI-v1.0.2-launch.zip)
- [Source archive](https://github.com/nuppii/NoxVI/releases/download/v1.0.2/NoxVI-v1.0.2-sources.zip)
- [Release notes and SHA-256 checksums](https://github.com/nuppii/NoxVI/releases/tag/v1.0.2)

## Getting started

1. Extract the launch ZIP into a separate folder outside the game's game directory.
2. Open **Configure Nox VI.exe** and select **game_scarlett_master.exe** in your game folder.
3. Choose **No** when asked to import a save to start a new game. To continue an existing game, select that save's folder. NoxVI keeps a local copy.
4. Open **Launch Nox VI.exe**. NoxVI prepares the full discovered pipeline catalog before gameplay. If you are upgrading, copy the previous installation's NoxRuntime/cache folder into the new installation before starting it, or point NOXVI_CACHE_DIR at an existing cache. A fresh cache can take much longer to compile.

The launcher requires Windows x64, .NET Framework 4.8, and a Direct3D 12-capable GPU. Keep NoxVI and the game on the same NTFS volume, or enable Windows Developer Mode to allow symbolic links across volumes.

## Default profile

The Native profile uses 1080p, High Quality settings, hardware ray tracing, and DLSS Quality. Frame generation is off and the frame rate is uncapped.

| Key | Action |
| --- | --- |
| **F1** | Graphics and runtime settings |
| **F2** | Keyboard and mouse remapping |
| **F9** | Performance overlay |

Game settings and saves are stored in **data/7952987A**. Startup and session logs are stored in **Sessions**.

## Build from source

Extract the source ZIP and follow its README for the C# launcher and Rust runtime build instructions. License notices and contributor credits are included in the archive.
