# RetroVaultBeta 1.10 — corrective upgrade and online lookup guide

This update addresses the online lookup failures reported after installing 1.09. It does not change the emulator cores, game database, cover packs, ROM filenames or save locations. The full [1.09 user guide](USER-GUIDE-1.09.md) remains the reference for all other menus and controls. This guide takes precedence for the current installer/version and corrected online behavior.

## Install without losing your library

1. Close RetroVault completely. Back up `ux0:/data/RetroVault/` using VitaShell or your usual file-transfer method. That folder includes your ROMs, saves, states, settings, manual information, screenshots and custom covers.
2. Copy `RetroVaultBeta-1.10.vpk` to your Vita and install it with VitaShell **over the existing RetroVault bubble**. Do not uninstall RetroVault first. Its title ID remains `RETROVLT1` and its application version is `01.10`.
3. Open RetroVault and check that the loading screen or Settings shows **1.10**. Your existing library and settings should still be there.
4. Keep your game filenames exactly as they are. In particular, there is no need to rename `donkey Kong country (E) V1.1).smc`; changing filenames can affect save and library associations.

The VPK already includes the offline metadata. You do not need to copy the large database again. The previously delivered `RetroVaultBeta-1.09-Database.zip` and all nine separate 1.09 cover ZIPs remain compatible because their contents are unchanged. Do not replace whole data folders or overwrite custom artwork. No new cover pack is required for this update.

## What the correction changes

**Download saving on Vita.** The 1.09 online path supplied ordinary POSIX-style creation modes. VitaSDK documents additional system read/write bits for unsafe homebrew; the corrected online paths supply them. Existing validated application-owned online directories can have their required access repaired without deleting their contents. Exclusive creation and no-overwrite protection remain. A native filesystem failure now includes the operation and actual hexadecimal return code instead of only saying that a staging directory or file could not be created.

**Filename rejection.** A strict filename comparison previously rejected some genuine games before any internet request. When a filename cannot safely establish identity, the corrected worker can read the local file in bounded chunks and compare its CRC32 and size with the selected console's offline fingerprints. This work runs in the background. The filename itself is not changed, and no ROM bytes are sent to any service. A matching fingerprint is not a guarantee that every game or modified ROM has coverage. Unknown, ambiguous or conflicting identities still stop safely rather than receive another game's information.

**Honest results.** Metadata and cover outcomes remain separate. An unrequested metadata part is no longer described as “Existing cover kept.” A result with zero network requests is labeled as a local/cache result or a stop before the network, not presented as proof that an internet search occurred. The reason below the results is important, especially for storage errors.

## Retest the two originally failing cases

Turn on Wi-Fi, check the Vita's date/time, and close the temporary Wi-Fi transfer screen before starting an online lookup. Internet lookup and the local transfer service cannot run simultaneously.

Open the existing **Donkey Kong Country** entry under **SNES**, without changing its filename. In Details, press **Square** or tap **Search/add cover & details**. Let the background check finish. You can keep browsing; do not rename or replace the ROM while a lookup is running. If the bytes match an unambiguous supported catalog fingerprint, the malformed filename must not be the sole reason for stopping. A modified or uncatalogued ROM can still require manual fallback.

Next, repeat **Dune II**, which previously downloaded the image but could not create its staging file. You should not need to create the online folders manually. If an image is accepted and saved, return to Details and verify that it appears. Close and reopen RetroVault to check that the cover remains available offline.

Also check one known game/save and try cancelling one lookup. This confirms that your existing library and playback still behave as expected. These are requested physical-device checks: successful host tests and VitaSDK compilation cannot certify the behavior on your particular Vita.

## If it still fails

Send a photo of the full online result screen, including the request/byte counters, separate metadata/cover results and the error or notice beneath them. Include the console and exact filename. If a native error appears, keep its entire hexadecimal code, for example `0x........`, and the operation name. Also check that `ux0:` has enough free space and that the clock and Wi-Fi work.

Do not delete the online directory, wipe your database, uninstall the bubble, rename ROMs or replace saves as a troubleshooting step. The new diagnostics are intended to identify the actual failing operation first. Do not send game ROMs, BIOS or private save files.

## What online lookup can and cannot retrieve

Descriptions use verified public Wikipedia/Wikidata game/platform identities; accepted records retain article and revision attribution. Automatic artwork uses the exact approved pinned libretro-thumbnails links in the index, plus explicitly accepted GameTDB routes where present. This is **not** an unrestricted internet image search. If no approved cover exists for that exact identity, the result can still be “No verified source available.” It does not search every possible website or discover every later-added thumbnail.

Installed covers and manual cover assignments are protected. If a wrong cover already exists, a normal automatic lookup does not silently replace it. Use **Details → L → X → Choose cover manually** and confirm the replacement. Restoring automatic selection removes the manual assignment/managed copy, not every installed pack or online image. There is no universal “remove all artwork / force placeholder” action in this correction.

For an online image to be added, the game must have no protected existing cover and the source must pass identity, HTTPS, content, size, hash and image checks. A missing cover result does not mean emulation failed. You can still choose a local image manually or use the unchanged console cover pack.

The app remains a native library with bundled playback of your own lawful games. This corrective release adds no ROM downloads, BIOS, commercial art inside the VPK/source, device plugins, GitHub publication or in-app updater.
