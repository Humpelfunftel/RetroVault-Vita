<p align="center">
  <img src="IMG-20261202-WA6302.jpg" width="700">
</p>

# RetroVault Vita — Beta 

A native PS Vita game library with integrated emulation, offline game information, online cover/details lookup, and manual customization. Browse your collection, open a game's details, and play from the same RetroVault installation.

**Public beta:** feedback is welcome. Users must supply their own lawful game files. No game ROMs, dumped BIOS, commercial box art, or DS device plugins are included in the installer or application source.

## Screenshots

<p align="center">
  <img src="Menu.jpg" width="700">
</p>
<p align="center">
  <img src="Load Screen.jpg" width="700">
</p>
<p align="center">
  <img src="Online Cover.jpg" width="700">
</p>

## Downloads

Open this repository's **Releases** page and select **RetroVaultBeta 1.10 — Public Beta**. If a beta does not appear under “Latest,” open the full Releases list.

- **Play on Vita:** download `RetroVaultBeta-1.10.vpk`.
- **Complete corresponding source and build recipes:** download `RetroVaultBeta-1.10-source.zip` from the same release.
- **Install/update instructions:** download `RetroVaultBeta-1.10-Upgrade-Guide.md`.
- **Build evidence and checksums:** download `RetroVaultBeta-1.10-Build-Report.md` and `RetroVaultBeta-1.10-SHA256SUMS.txt`.

This repository initially hosts the project page, guides, and feedback templates. **GitHub's automatically generated “Source code (zip)” and “Source code (tar.gz)” contain this repository snapshot, not the complete application source.** Use the explicitly attached `RetroVaultBeta-1.10-source.zip` for the full matching source, dependencies, notices, and build workflow.

## Supported systems

NES, SNES, Game Boy, Game Boy Color, Game Boy Advance, Nintendo DS, Sega Master System / Mark III, Sega Game Gear, and Sega Mega Drive / Genesis.

The included players do not require a separate RetroArch installation or core download. Nintendo DS has separate device prerequisites and remains experimental; compatibility and speed vary by game. Neo Geo, Sega CD, and 32X are not supported.

## Features

- Cover-based library browsing, alphabetical sorting by default, search, filters, Favorites, and Recent.
- Bundled offline metadata and optional per-game online lookup for approved cover and description sources.
- Manual cover selection, cover enlargement, and editing of displayed titles and metadata.
- Integrated playback, configurable hotkeys, screenshots, and a screenshot gallery.
- For the eight non-DS systems: two savestate slots, confirmed state-only deletion, Original/4:3/Full-screen display modes, and an FPS option.
- Nintendo DS: large main screen with a small centered secondary screen, quick double-tap screen swap, and a separate native pause menu.
- Temporary Wi-Fi file imports, storage information, clock/battery display, selectable fonts, and music settings.

## Installation and updating

Use an already homebrew-enabled PS Vita with VitaShell. RetroVault does not install firmware modifications or device plugins. Have sufficient free storage for installation and your data: the two bundled metadata databases alone occupy about 418 MiB uncompressed.

1. If updating, close RetroVault and back up `ux0:/data/RetroVault/`.
2. Copy `RetroVaultBeta-1.10.vpk` to the Vita and install it with VitaShell.
3. **When updating, install over the existing RetroVault bubble. Do not uninstall or wipe the data folder first.** The title ID remains `RETROVLT1`.
4. Launch RetroVault once so it can create its data folders, then close it before copying game files externally.
5. Put your extracted game files directly inside the relevant console folder below. The scan is not recursive; do not leave games in ZIP archives or nested game folders for playback.
6. Open RetroVault and use **START → Rescan ROMs → X**.
7. Highlight a console tab, confirm with **X**, select a game, and press **X** for Details. Press **X** again for the Play prompt.

```text
ux0:/data/RetroVault/roms/nes/
ux0:/data/RetroVault/roms/snes/
ux0:/data/RetroVault/roms/gb/
ux0:/data/RetroVault/roms/gbc/
ux0:/data/RetroVault/roms/gba/
ux0:/data/RetroVault/roms/nds/
ux0:/data/RetroVault/roms/sms/
ux0:/data/RetroVault/roms/gg/
ux0:/data/RetroVault/roms/md/
```

The VPK already includes the offline metadata; a separate database download is not required to start. Existing compatible database files and installed covers do not need to be recopied for 1.10.

**Nintendo DS:** separately installed **kubridge 0.3.1 or newer** and **libshacccg.suprx** are required. RetroVault does not include or install them. DS uses its own PS-button pause menu rather than the common quick-menu shortcut. See the full user guide before using DS.

## Everyday controls

- **START:** Settings, including Rescan ROMs.
- **Triangle in the library:** library Options/Filters, including Sort and local Refresh.
- **Square in Game Details:** Search/add cover & details online.
- **SELECT in Game Details:** edit Year, Genre, Players, Studio, Title, Developer, or a short Description. Scroll to find the later fields. Each changed field saves immediately.
- **L + R + START during non-DS gameplay:** common quick menu. Return normally to the library to allow saves to flush.
- **Square in Favorites or Recent:** confirmed removal from that list only; it does not delete the ROM or saves.

Editing the displayed Title does not rename the ROM. External file renames require a rescan and can break filename-based associations. There is no general in-app Delete ROM action in this build.

## Covers, descriptions, and known limitations

Online lookup needs Wi-Fi, a correct Vita date/time, and the temporary LAN transfer session closed. It uses approved indexed libretro-thumbnails artwork and accepted DS GameTDB routes; descriptions use verified Wikipedia/Wikidata identities. It is **not an unrestricted internet image search** and does not upload ROM contents.

Missing information does not necessarily mean a bad ROM. Playable revisions, alternate dumps, patches, filenames, and unavailable source mappings can affect identification or coverage. Some ordinary revision and alternate-title entries also have known artwork-mapping gaps in 1.10, even when a suitable image exists upstream. Metadata and artwork can succeed independently. Automatic lookup preserves existing/manual covers and manual metadata.

If a cover is missing, use **Details → L → X → Choose cover manually** to select artwork you have the right to use. Changing a display title is not an identity override. Avoid repeatedly renaming games just to force a cover match.

The on-device Description editor supports short notes up to 512 characters; longer existing text is preserved. Metadata editing can pause while opening the Vita keyboard or saving a large library. Compatibility, performance, state portability, and universal artwork coverage are not guaranteed.

Temporary Wi-Fi transfer is a session-only, **unencrypted trusted-LAN service**. Do not expose it to the internet. RetroVault 1.10 has no in-app update checker/downloader.

## Guides and feedback

- [Complete menu and operating guide](docs/USER-GUIDE-1.09.md): historical 1.09 filename; still applicable to the retained menus in 1.10.
- [1.10 installation and online correction](docs/UPGRADE-1.10.md): takes precedence for the current version and correction.
- [Known issues and reporting](docs/KNOWN-ISSUES.md).
- [Building from the complete source](docs/BUILDING.md).
- [1.10 build report](docs/BUILD-REPORT-1.10.md).

Please use **Issues** for reproducible bugs or requests. Include version, console, exact filename, steps, expected/actual results, and relevant screenshots. For lookup problems, include request/byte counters and the full error. **Do not attach ROMs, BIOS, saves, credentials, or personal data.**

The maintainer reports successful on-device testing across their library. Host/native-build checks and those reports are not a compatibility guarantee for every Vita or game. Back up important saves and keep a known-working installer.

## Licensing and credits

Original RetroVault frontend code is MIT-licensed under [LICENSE](LICENSE). **The entire VPK is not MIT-only:** its bundled components retain separate GPL, LGPL, noncommercial, and other terms. Read [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) and the complete corresponding source before redistribution. The bundled SNES and Genesis Plus GX components have noncommercial restrictions; do not sell or commercially redistribute this combined build.

Thanks to VitaSDK, vita2d, FCEUmm, Gambatte, Snes9x2005, VBA Next, DSVita, Genesis Plus GX, SQLite, mbedTLS, and the other credited upstream contributors. Metadata attribution includes Wikipedia contributors under CC BY-SA 4.0, Wikidata, and [GameTDB](https://www.gametdb.com/). Source-specific credits, revision links, modifications, and licenses are retained in the complete source and packaged notices.

Commercial box-art copyrights remain with their respective rights holders. Public source availability and attribution do not by themselves grant public redistribution rights. **Personal-use cover ZIPs are not included in this public release unless the necessary rights are obtained.** This project is not affiliated with or endorsed by console manufacturers or game publishers.
