# Third-party notices and binary licensing

RetroVault's original application/frontend source is offered under the MIT license in `LICENSE`. This does **not** make the bundled emulator executables wholly MIT licensed or remove upstream conditions. Keep this notice, individual copyright notices and complete corresponding sources with any redistribution.

## Bundled emulator executables

`eboot.bin` combines RetroVault's native frontend with FCEUmm (NES) and Gambatte (GB/GBC). FCEUmm's main source notices are GPL-2.0-or-later; Gambatte's core source notices specify GPL version 2. Distribution of this combined executable must follow GPL-2.0-compatible terms, including GPLv2 corresponding-source requirements. Do not assume that the combined executable can be distributed as GPLv3-only. The original frontend's MIT grant remains available separately.

`player_gba.self` combines the native frontend with VBA Next, GPL version 2, plus MIT libretro-common support. GPLv2 distribution and corresponding-source requirements apply to the combined helper, not only to its static core archive.

`player_snes.self` is an independent executable containing Snes9x2005. Its upstream `copyright` contains inherited **non-commercial/personal-use restrictions**, as well as MIT-style wrapper and GPLv2-or-later component notices. This core is not uniformly GPL compatible. Its separate SELF is never statically linked into the NES/GB or GBA executable. Executable separation does not certify or resolve upstream's mixed licensing. **Do not commercially redistribute the SNES component or describe the entire VPK as MIT/GPL-only.** Preserve the complete upstream `copyright`, individual notices and `COPYING.GPLv2`. Review those restrictions before any redistribution. A build with `-DRV_EXTRA_CORES=OFF` omits both helper executables.

The corresponding application, frontend, registry, interface and build/install sources are supplied in the source archive alongside the VPK, including full retained upstream emulator trees, documented local patches and pinned revisions:

- FCEUmm: `third_party/cores/fceumm`, `fb919fb6fa881aaa6279b765d480220579e5c606`.
- Gambatte: `third_party/cores/gambatte`, `b14881d382d251c75dcf465ccc9e0f1e1bb39ca9`.
- Snes9x2005: `third_party/cores/snes9x2005`, `a79dfe9047e7fec58808aefe48ad2bf499c7af11`.
- VBA Next: `third_party/cores/vba_next`, `3368846492beb2632d8d6b013582abb3b720689e`.

See the retained `RETROVAULT_SOURCE.md` or `RETROVAULT_NOTES.md` files for provenance, build flags and tests. Core exports are renamed only at the libretro API boundary; conflicting private options tables are localized without renaming libc or SDK symbols. SNES has a documented fixed-width RTC-copy patch, and VBA Next includes its upstream aligned allocator in its static Vita build. No RetroArch frontend source is embedded in RetroVault; libretro is an API, not a requirement to use the RetroArch frontend.

## Optional Nintendo DS executable

When `player_nds.self` is present, it is a separate source-built, modified DSVita 0.9.4 executable, based on Grarak/DSVita revision `ae36f93a231751c4b0ef2f6672d50e93a3a91dca`. DSVita's GNU GPL version 3 license and complete modified corresponding source, including retained dependency submodule sources and build instructions, accompany the distribution under `third_party/dsvita/`. This is not a libretro core linked into the existing GPLv2 NES/GB or GBA executables. A separate executable is an architectural boundary, not a blanket certification of combined-work licensing; preserve all applicable notices and source obligations.

The DS changes adapt selected-ROM launching and returning to RetroVault, add stacked-screen layouts and thumbnail double-tap focus, and isolate writable data paths. Retained third-party dependencies, including vitaGL, VIXL, SoundTouch, ImGui, rcheevos and SDK/runtime libraries, keep their individual licenses. DSVita's upstream credits also identify code derived from other emulator projects. See its README, LICENSE, dependency notices and the supplied source manifest; no dependency is relicensed as MIT by this frontend.

DSVita requires separately installed `kubridge` version 0.3.1 or newer and `libshacccg.suprx` on the user's Vita. Neither plugin nor the proprietary shader-compiler module is bundled or installed by RetroVault. No dumped Nintendo BIOS, firmware, ROM or upstream DS application icon is added to the RetroVault installer. The existing original RetroVault shell artwork is retained. Experimental DS support is not a guarantee of full-speed gameplay or compatibility for every title.

## Native dependencies and fonts

Vendored `include/json.hpp` is nlohmann/json 3.11.3, MIT licensed; its complete notice is `include/JSON-LICENSE.txt`. The canonical `include/libretro.h` API header includes its MIT notice. Bundled libretro-common support sources retain their individual MIT-style notices.

VitaSDK and vita2d are separately maintained build/runtime dependencies. vita2d is MIT licensed. Linked PNG, JPEG, FreeType, zlib and bzip2 libraries retain their upstream licenses, collected under `docs/dependency-licenses/`. FreeType is used under its FreeType License option. SDK/compiler/runtime dependencies retain their own licenses and applicable runtime exceptions.

Version 1.01 includes a modified vita2d FreeType font renderer in `src/sharp_font.c`, based on xerpi/libvita2d commit `a8f15ab09d5233f0a4e4ad0e8f6ade0da888cbed`. Its original MIT license, retained upstream files and modification notes are supplied in `third_party/vita2d_font/`. The change caches glyphs at their actual requested pixel size rather than stretching an earlier-size atlas entry. The font files themselves are not modified.

Version 1.03 also includes a locally repaired vita2d texture implementation from the same pinned upstream revision. The ordinary texture allocator previously left render-target cleanup fields uninitialized. The retained original source, MIT license and modification/build notes are supplied in `third_party/vita2d_texture/`. This patch changes texture ownership and failed-allocation cleanup, not the bundled game cores or their licenses. The full corresponding modified source accompanies the release.

Bundled unmodified fonts are DejaVu Sans, DejaVu Sans Bold, Carlito Regular and Press Start 2P. Complete notices are `assets/fonts/DEJAVU-LICENSE.txt`, `CARLITO-LICENSE.txt`, and `PIXEL-LICENSE.txt`. Carlito and Press Start 2P use the SIL Open Font License; DejaVu includes Bitstream Vera terms and public-domain additions.

## Original assets and user content

The logo, LiveArea artwork, six derived generic placeholders and five fictional example covers were created for this project with AI image generation. The chiptune and piano sources were created with AI music generation, converted to PCM and circular-crossfaded for looping. No commercial game music, characters, logos or cover art was used as a reference. This project imposes no per-use royalty on these original supplied assets, to the extent rights exist; no guarantee of exclusive copyright in generated material is made.

The distribution contains no game ROM files, Nintendo BIOS dumps, Nintendo logos, commercial game screenshots or commercial soundtrack recordings. The upstream GBA HLE BIOS implementation is source code, not a dumped BIOS image. Fictional metadata/cover examples are not real games and do not populate the library without matching user content.

User-supplied ROMs, BIOS, artwork and metadata remain the user's responsibility. A metadata service account, API key or ability to download an image does not itself grant permission to redistribute copyrighted content. The offline importer reads only explicitly supplied local metadata and media; it does not fetch game assets or include provider credentials.

## SQLite and offline metadata

The unmodified SQLite 3.46.1 amalgamation in `third_party/sqlite/` is dedicated to the public domain by its authors. Its original source notice is retained. `RETROVAULT_SOURCE.md` records the official archive, release ID and verification hashes. The original RetroVault immutable stdio VFS is separate frontend code. SQLite's public-domain dedication does not determine the licensing of any database read with it.

The bundled `database/catalog.sqlite` is a transformed metadata-only subset of **libretro/libretro-database**, pinned at `ede7f0e392cc58af98e9755363bafa3e0bc6bc01`. The repository's database license is **Creative Commons Attribution–ShareAlike 4.0**, retained in `database/LICENSE-CC-BY-SA-4.0.txt`. Attribution, upstream provenance, source URLs and transformation details are in `database/SOURCES.md`; retained raw RDB sources and the deterministic exporter are supplied in the source archive. Preserve attribution and applicable share-alike terms when redistributing adapted licensed database material. This metadata license is separate from the application and emulator licenses.

Third-party metadata provenance remains relevant, including No-Intro identification data and GameTDB-derived DS descriptions. A repository license is not a blanket permission for game artwork. No OpenVGDB database or GameFAQs artwork is included: the examined OpenVGDB snapshot does not state a database redistribution license. Source-only descriptions and missing metadata are reported honestly in `database/coverage.json`; identification records are not game payloads or a count of unique retail releases.

The final catalog also includes separately attributed **Wikipedia introductory text under CC BY-SA 4.0**, credited to Wikipedia contributors. Page-specific article and permanent revision URLs, licenses and normalization/trimming notices are retained in `database/WIKIPEDIA-SOURCES.md`, the supplied JSONL layer and `database/description-sources.jsonl`. Preserve these credits, links, modification notices and applicable share-alike terms with redistributed text.

Direct GameTDB additions are included under its FAQ's explicit **software-use permission**, with the requested GameTDB link and project-contact request retained in `database/GAMETDB-SOURCES.md` and per-record attribution. They are not relabeled as CC BY-SA. No contact was sent on the user's behalf. Website-use permission is separate. The database backbone license does not erase these source-specific conditions, and none of these metadata permissions establishes publisher-artwork rights.

## Sega cartridge helper (1.07)

`player_sega.self` contains standard **Genesis Plus GX**, pinned to upstream commit `51348f65738b0c75f4b8b4488fbc67645e3769af` from https://github.com/libretro/Genesis-Plus-GX. It supports only Master System, Game Gear and Mega Drive / Genesis in this application; Sega CD, 32X and Neo Geo are not supported. The core is separate from the MIT shell and Nintendo core executables, and its license is not changed by this separation.

Genesis Plus GX's original license prohibits sale of redistributions and use in a commercial product or activity. Modified redistributions must provide complete corresponding source for every component used by their binary, subject to the stated system-component exception, and retain notices, conditions and disclaimer. This integration does not grant commercial-use permission. Read the full unmodified `third_party/cores/genesis_plus_gx/LICENSE.txt`, corresponding-source and build details in `RETROVAULT_SOURCE.md`, and the complete source distribution before redistributing.

The source and exact build script, namespacing map generation, frontend changes and provenance are supplied with the full editable application source. All original source headers and dependency licenses are retained there. `docs/sega-licenses/INDEX.json` identifies byte-identical installer copies of explicit upstream component notices with their original paths and hashes. Nuked OPN2, NTSC filtering and Blip Buffer retain LGPL-2.1-or-later terms even though heavy runtime settings are disabled; preserve applicable modification/relinking rights. Tremor, zlib, minimp3 and libretro-common retain their respective upstream terms. The main core's non-commercial restriction still applies.

The three new `sms.png`, `gg.png` and `md.png` placeholders are copies of the existing original, unbranded project placeholder. No Sega trademarks/logos, copyrighted game imagery, ROMs or BIOS are included. Optional cartridge BIOS is disabled. Native settings prioritize a practical Vita baseline, not a promise that every title runs at full speed. Device gameplay/performance and Sega audio/state behavior remain to be validated with the user's lawfully supplied content.
