# Known issues — RetroVaultBeta 1.10

## Missing artwork or descriptions

Identification and source coverage are not universal. A playable ROM may be an unindexed revision, alternate dump, patch, or differently named variant. Missing information is not evidence by itself that the ROM is bad.

There are also known application artwork-mapping gaps. In the shipped database, Super Mario Bros. 2 Rev PRG0 has no artwork link while its standard entry does. Similar gaps exist for some NES Super Mario Bros. 3 and Zelda revisions, an alternate A Link to the Past title entry, and Sonic & Knuckles + Sonic 3 combined-title entries. Suitable upstream covers were found during diagnosis, but **that mapping correction is not included in 1.10**. Not every reported file's selected catalog ID has been confirmed.

The online client uses approved indexed artwork; it does not search every website or discover every newly added source image. Existing/manual covers and manual metadata are protected. Descriptions and artwork are independent, and a description may already be available offline or in cache.

Use manual cover selection for an immediate workaround. Prefer editing the displayed title with SELECT in Details instead of repeatedly renaming ROMs. A manual title is not an identity override.

## Slow metadata editing

The app loads the Vita keyboard when opening an edit and performs metadata/cache saving on the UI thread after a change. Large libraries or storage latency can contribute to pauses. The delay has not been profiled across devices. Press X once, allow the operation to finish, and do not force-close during saving.

The Description keyboard supports up to 512 characters. Longer existing descriptions are preserved rather than truncated; see the full guide for file-based editing.

## External ROM renames

Use START → Rescan ROMs after changing filenames in VitaShell. A renamed ROM is treated as a different filename-based library entry; saves, manual artwork, Favorites, and other associations may not automatically follow. Keep a backup and original names. A rescan removes an absent old ROM entry; it does not delete the old ROM's saved data.

## Nintendo DS

Requires separately installed kubridge ≥0.3.1 and libshacccg.suprx. It uses its own PS-button native pause menu, state management, and two-screen controls. It remains experimental, and not every game is guaranteed to run well.

## Other boundaries

No general in-app Delete ROM action, universal remove-all-artwork action, automatic updater, Neo Geo, Sega CD, or 32X support. Temporary Wi-Fi transfer is an unencrypted trusted-LAN-only session; do not expose it to the internet. State compatibility across ROM/core revisions or other emulators is not guaranteed.

## Report a useful issue

Include the app version, Vita model and firmware, affected console, exact filename, reproduction steps, expected result, and actual result. For a lookup issue, photograph the full result screen, including request/byte counters, separate cover/details statuses, and the complete error/hex code. For editor delays, say whether the pause occurs before the keyboard opens or after confirming text, roughly how long it lasts, and approximate library size.

Do not attach game ROMs, BIOS, saves, tokens, private IP/session information, or other personal data. Do not rename, delete, or overwrite important files merely to reproduce a bug. Back up first.
