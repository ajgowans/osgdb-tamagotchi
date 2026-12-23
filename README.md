# Obscure Systems Games DB for MiSTer - Tamagotchi P1

**Public testing release.** Game files are hosted in the OSGDB Internet Archive item and installed through MiSTer Downloader.

The complete required P1 game assets for the [official 20260515 MiSTer core](https://github.com/MiSTer-devel/Tamagotchi_MiSTer/blob/master/docs/platform_installation.md). The 12,288-byte MAME P1 game ROM (MD5 `3fce172403c27274e59723bbb9f6d8e9`) is renamed to `games/Tamagotchi/rom.bin`. The original 259,200-byte P1 background and 20,000-byte spritesheet from agg23's repository are named `boot1.rom` and `boot2.rom`, as required by the core. `_Other/Tamagotchi (Play).mgl` targets the current official core and loads the game directly. The MGL is tracked directly in this repository so the standard database builder can inspect its core reference. The game ROM and graphics are hosted in the Archive bundle. The core is supplied by the official distribution. The alternate P2 graphics are preserved in the source directory; the launch candidate uses the P1 background. All required files are included; live MiSTer launch testing remains pending.

### Installation

```ini
[ajgowans/osgdb-tamagotchi]
db_url = https://raw.githubusercontent.com/ajgowans/osgdb-tamagotchi/db/db.json.zip
```
