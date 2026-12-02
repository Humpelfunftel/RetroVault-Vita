# RetroVaultBeta 1.09 — step-by-step PS Vita guide

## Quick Start — get to your first game

**Everyday use is simple: choose a console → choose a game → open its details → Play.** You do not need to adjust every setting, install every cover pack, or use the online features first.

1. **If you are updating, back up first.** Close RetroVault and copy `ux0:/data/RetroVault/` somewhere safe. Install `RetroVaultBeta-1.09.vpk` through VitaShell **over the existing RetroVault Vita bubble**. Do not uninstall the old app first.
2. Open **RetroVault Vita** once. Read the first-launch notice and press **X** on **Continue**. RetroVault creates its data folders. It does not include or download games.
3. Close the app and use VitaShell to copy one of your own **extracted ROM files** into its console folder. For example, a Game Boy file goes directly into `ux0:/data/RetroVault/roms/gb/`. The complete folder list is below. Do not leave the ROM inside a ZIP or another subfolder.
4. Reopen RetroVault. If the game does not appear, press **START**, select **Rescan ROMs** with Up/Down, and press **X**. Press **Circle** to return to the library.
5. Use **Left/Right or L/R** to highlight the console tab. Press **X** to apply it and enter its games. Use the D-pad or left stick to highlight a game, then press **X** for its details.
6. On the details screen, press **X** again. Confirm **Play**, or choose **Continue** if you want to restore an existing state. **New game** skips state restoration; it does not erase your normal game saves.
7. For the eight non-DS systems, open the in-game quick menu with **L + R + START**. Choose **Return to library** when finished. Use the game's own save function too; returning normally allows battery-save data to be written safely.

**Nintendo DS is the exception:** it needs separately installed prerequisites and uses its own **PS-button pause menu**. Read [Nintendo DS setup and controls](#nintendo-ds-setup-and-controls) before trying DS.

Covers and descriptions are optional. A missing picture or description is not a reason to delay trying a correctly supported ROM.

---

## Find the part you need

- [What RetroVault includes](#what-retrovault-includes)
- [Install or update safely](#install-or-update-safely)
- [Put ROMs in the correct folders](#put-roms-in-the-correct-folders)
- [Install the nine separate cover packs](#install-the-nine-separate-cover-packs)
- [Understand the four menu layers](#understand-the-four-menu-layers)
- [Browse, search, sort, and favorite games](#browse-search-sort-and-favorite-games)
- [Search/add covers and details online](#searchadd-covers-and-details-online)
- [Find or choose a cover locally](#find-or-choose-a-cover-locally)
- [Edit game information yourself](#edit-game-information-yourself)
- [Play, save states, change the display, and take screenshots](#play-save-states-change-the-display-and-take-screenshots)
- [Nintendo DS setup and controls](#nintendo-ds-setup-and-controls)
- [Import files locally or over Wi-Fi](#import-files-locally-or-over-wi-fi)
- [Global Settings explained](#global-settings-explained)
- [Controller and touch reference](#controller-and-touch-reference)
- [Troubleshooting](#troubleshooting)
- [Coverage, testing, and release notes](#coverage-testing-and-release-notes)
- [Rights, source, and future features](#rights-source-and-future-features)

## What RetroVault includes

RetroVault is a game library with **bundled emulation** for these nine systems:

**NES, SNES, Game Boy, Game Boy Color, Game Boy Advance, Nintendo DS, Sega Master System / Mark III, Game Gear, and Mega Drive / Genesis.**

The normal release plays games from the same RetroVault installation. You do **not** need a separate RetroArch installation, a separate emulator bubble, or a core download for the included players. DS uses a bundled DSVita-based helper, but its device prerequisites must be installed separately.

The VPK and application source contain **no ROMs, BIOS, commercial game box art, or DS device plugins**. Supply only games and other content you have the right to use. Offline information and any installed covers remain usable without Wi-Fi. Online lookup is an optional, per-game action, not a requirement for ordinary play.

The project targets an already homebrew-enabled PS Vita. A firmware target or a successful build is not a guarantee for every firmware, device, ROM, mapper, hack, or game.

## Install or update safely

### First installation

1. Have VitaShell and a working homebrew setup already installed. RetroVault does not modify firmware or set up plugins for you.
2. Copy `RetroVaultBeta-1.09.vpk` to a convenient location on the Vita.
3. Open VitaShell, select the VPK, and install it using VitaShell's prompts.
4. Open the **RetroVault Vita** bubble. Acknowledge **Before you play** with **Continue**.
5. Add your ROMs using the folders or import methods in this guide.

If your existing homebrew setup requires **Enable Unsafe Homebrew** for same-application helper executables, enable it through that setup. Do not change unrelated system configuration just to install a cover pack.

### Updating an existing RetroVault installation

1. Leave any running game normally and close RetroVault.
2. Back up the whole folder `ux0:/data/RetroVault/`. This includes ROMs, saves, states, metadata, custom covers, screenshots, online cache, and settings.
3. Keep your previous working VPK as a fallback.
4. Install the 1.09 VPK **over the existing bubble** in VitaShell. **Do not uninstall or delete the data folder first.**
5. Open Settings and check that the version is **1.09**. The title ID remains **`RETROVLT1`**, and the package version is **`01.09`**.
6. Test an existing game and its normal save before changing anything else.

The data folder is still **`ux0:/data/RetroVault/`**, not `RetroVaultBeta` or a new version-numbered folder. Existing artwork files do not need to be recopied simply because the app version changed.

### If you installed an old external database

RetroVault has a bundled offline catalog. However, an external file at:

```text
ux0:/data/RetroVault/database/catalog.sqlite
```

can override it. An old external catalog may therefore hide improvements in a new VPK.

**1.09 also adds a safe compatibility supplement:** when an external row has exactly the same original ID, title, and cover path as the bundled row, missing detail fields can be read from the new bundled catalog. The external file and its nonempty fields are left unchanged. You do not need to delete an older matching catalog merely to gain those missing details.

If you want to install the matching 1.09 external metadata files, close RetroVault, back up the existing files, and merge the supplied `RetroVaultBeta-1.09-Database.zip` into `ux0:/data/RetroVault/`. Replace only the supplied metadata files after backing them up; preserve covers, manual edits, ROMs, and saves. Alternatively, moving only an old external `catalog.sqlite` outside the active database folder lets the bundled catalog take over. Reopen and **Rescan ROMs**. Do not install an older release's database ZIP over 1.09.

**Do not delete `database/`, `database/covers/`, your saves, or your metadata to fix an old catalog override.** The nine image ZIPs below contain covers, not a replacement catalog.

## Put ROMs in the correct folders

Use these folders exactly. The right column lists the usual extracted cartridge formats to start with.

| System | Put the ROM directly here | Usual file extensions |
|---|---|---|
| NES | `ux0:/data/RetroVault/roms/nes/` | `.nes` |
| SNES | `ux0:/data/RetroVault/roms/snes/` | `.sfc`, `.smc` |
| Game Boy | `ux0:/data/RetroVault/roms/gb/` | `.gb` |
| Game Boy Color | `ux0:/data/RetroVault/roms/gbc/` | `.gbc` |
| Game Boy Advance | `ux0:/data/RetroVault/roms/gba/` | `.gba` |
| Nintendo DS | `ux0:/data/RetroVault/roms/nds/` | `.nds` |
| Master System / Mark III | `ux0:/data/RetroVault/roms/sms/` | `.sms` |
| Game Gear | `ux0:/data/RetroVault/roms/gg/` | `.gg` |
| Mega Drive / Genesis | `ux0:/data/RetroVault/roms/md/` | `.md`, `.gen`, `.smd`, `.bin` |

For example:

```text
Correct: ux0:/data/RetroVault/roms/gba/Example Game.gba
Wrong:   ux0:/data/RetroVault/roms/gba/Example Game/Example Game.gba
Wrong:   ux0:/data/RetroVault/roms/roms/gba/Example Game.gba
```

The ROM scan reads files **directly inside each console folder**, not a recursive tree of game subfolders. After copying or removing ROMs outside the app, use **START → Rescan ROMs → X**.

The scanner also recognizes NES `.fds`, `.unf`, and `.unif`, and SNES `.swc` and `.fig`. Recognition alone is not a promise that every such file plays. In particular, disk-system content is not covered by the normal cartridge BIOS-free setup. Start with an ordinary cartridge file if you are unsure.

**ZIP files can appear in the library and can be imported, but bundled playback requires an extracted ROM.** Extract the archive on your computer and copy the actual game file. Renaming `.zip` to `.nes`, `.gba`, or another ROM extension does not extract it.

Normal supported cartridges for the eight non-DS systems do not need a separate BIOS installation. Sega playback is cartridge-only, with a **32 MiB** cartridge limit. Sega CD, 32X, Neo Geo, and other unlisted systems are not included.

Avoid renaming or replacing ROMs after you have started saving. The console and exact filename help identify your game and its associated data. A different ROM revision can also make a state incompatible even if its filename is unchanged.

## Install the nine separate cover packs

The optional artwork is supplied as **nine separate personal-use ZIPs**, one for each console. Install only the systems you want; installing none does not prevent play.

| Cover ZIP | Destination inside `ux0:/data/RetroVault/` | Actual images |
|---|---|---:|
| `RetroVaultBeta-1.09-NES-Covers.zip` | `database/covers/nes/` | 2,012 |
| `RetroVaultBeta-1.09-SNES-Covers.zip` | `database/covers/snes/` | 2,181 |
| `RetroVaultBeta-1.09-GB-Covers.zip` | `database/covers/gb/` | 1,322 |
| `RetroVaultBeta-1.09-GBC-Covers.zip` | `database/covers/gbc/` | 1,104 |
| `RetroVaultBeta-1.09-GBA-Covers.zip` | `database/covers/gba/` | 2,096 |
| `RetroVaultBeta-1.09-NDS-Covers.zip` | `database/covers/nds/` | 4,958 |
| `RetroVaultBeta-1.09-SMS-Covers.zip` | `database/covers/sms/` | 401 |
| `RetroVaultBeta-1.09-GG-Covers.zip` | `database/covers/gg/` | 409 |
| `RetroVaultBeta-1.09-MD-Covers.zip` | `database/covers/md/` | 1,200 |

### Safe installation, one ZIP at a time

1. Close RetroVault and back up your existing covers and assignment files.
2. Extract the selected ZIP on your computer.
3. Open the extracted contents. The archive already contains a `database/covers/<console>/` path.
4. Copy/merge that **`database` folder into `ux0:/data/RetroVault/`**. If your file manager asks, **merge folders and skip existing files by default**. Do not delete or replace a whole folder. Different existing files may be your own artwork.
5. Leave all coded JPEG filenames unchanged. For example, an NES image should end up at:

   ```text
   ux0:/data/RetroVault/database/covers/nes/nes_0014e94dc07d.jpg
   ```

6. Repeat for any other console ZIPs you want. Keep the ZIPs' installation, coverage, source, credit, and rights notices with your copy; the documentation can stay on your computer.
7. Reopen RetroVault. To reload artwork without adding/removing ROMs, press **Triangle** in the library, scroll to **Refresh**, and press **X**. Use **Rescan ROMs** instead if you also added games.

**Do not create an extra enclosing folder.** These are wrong:

```text
ux0:/data/RetroVault/RetroVaultBeta-1.09-NES-Covers/database/covers/nes/...
ux0:/data/RetroVault/database/database/covers/nes/...
```

The coded filenames are stable catalog cover IDs, not filenames you should rename to match each ROM. Existing manual/custom artwork takes priority; installing a pack does not mean replacing your chosen pictures. Preserve `covers/custom/`, `artwork.json`, all other console folders, saves, ROMs, and settings.

The packs contain **15,683 actual images in total**, reused unchanged from verified existing artwork, **not 15,683 newly found covers**. Coverage is incomplete: **10,859 of the 26,542 catalog groups still have no pack image**. Groups include variants, hacks, and prototypes; they are not a count of distinct commercial games. If a cover remains missing, try the online or local/manual methods below.

Third-party artwork remains copyrighted. Separate personal use is **not** royalty-free status or permission to redistribute it. Keep commercial artwork out of the application VPK/source and do not publish these packs without the necessary rights.

## Understand the four menu layers

The names can sound similar, but they do different jobs. You can leave almost all of them alone when you just want to play.

| Where you are | How to open it | What it changes |
|---|---|---|
| **Global Settings** | **START** from the normal library/details screens | App appearance, language, audio, hotkeys, startup scanning, imports, storage, and maintenance |
| **Library Options / Filters** | **Triangle** from the library grid | Which games you see, sorting/search filters, rescanning, local Refresh, and selected-game media/online shortcuts |
| **One game's Details** | Highlight a game and press **X** | Play, favorite, view that game's information, artwork, screenshots, sources, manual metadata, and state management |
| **In-game quick menu** | **L + R + START** during non-DS play; **PS** during DS play | Pause/resume, states, display, screenshots, reset/return or DS-specific controls |

In particular, **Square in 1.09 game details means “Search/add cover & details” online**. It is no longer the local artwork/metadata refresh shortcut there. Local **Refresh** is a separate entry near the bottom of library Options/Filters, after **Screenshots** and before the online entries.

Square is context-dependent: in the library it still clears title search in ordinary tabs, or offers **Remove from list** in Favorites/Recent. In the folder-cover search picker it searches the selected folder. Check the screen you are on rather than treating Square as one universal command.

## Browse, search, sort, and favorite games

### Choose a console, then choose a game

At startup, the top tabs have controller focus. Use Left/Right or L/R to highlight **All**, a console, **Favorites**, or **Recent**. Press **X** to apply that tab and enter the game grid.

The **purple tab is the applied filter**. The cyan outline marks the tab you are currently highlighting. Moving the highlight alone does not immediately switch the games. This gives you time to choose the intended console before confirming.

In the grid, D-pad or left stick moves between games. Press **X** for details. **Circle** returns focus to the console tabs. L/R highlights another tab; press X to apply it. The tab strip scrolls as you move to later consoles.

### Search for a title

1. Press **SELECT** in the library.
2. Enter the title or part of it with the Vita keyboard and accept it.
3. The library shows the active search beside the game count.
4. To clear it, use **Triangle → Clear search → X**. Square also clears title search in ordinary grid tabs, but not in Favorites/Recent, where it has the list-removal role.

Search and filters can combine, so a real ROM can be present but temporarily hidden by your view.

### Sort and filter

Press **Triangle** in the library. The screen is headed **Filters**. Use Up/Down and X.

- **Sort:** cycle Title, Year, Date added, or Last played. Left/Right also changes this row.
- **Genre, Year, Players:** enter the filter text through the keyboard.
- **Favorites only:** limit the current view to favorites.
- **Clear filters:** restore the default All view and Title sort, clearing the active filters/search.
- **Rescan ROMs:** find filesystem changes to your ROM library.
- **Clear search:** remove only the title search.
- **Cover viewer / Screenshots:** open media for the selected game.
- **Refresh:** reload local metadata, covers, and screenshots. This is not an online request and is not a replacement for rescanning newly copied ROMs.
- **Search/add cover & details / Sources & more details:** work with the selected game's online lookup or source information.

Press **Circle** to leave Filters.

### Favorites and Recent

Open a game's details and press **Triangle** to add/remove its favorite flag. Choose the **Favorites** tab to see those games. The **Recent** tab shows played entries; normal completed sessions update their history.

To remove an entry from one of these lists, enter the tab's game grid, highlight the game, and press **Square**, or tap **Remove from list**. Confirm the prompt. Circle cancels.

This only changes list membership/visibility. **It does not delete the ROM, saves, states, covers, metadata, or recorded play time.** A removed favorite can be added again in Details. Playing a hidden Recent entry again makes it reappear.

## Search/add covers and details online

### Before you start

Connect the Vita to working **Wi-Fi with internet access** and set its **date and time correctly**. Online lookup uses certificate-verified HTTPS and a public CA bundle included with the app. An unset or incorrect device clock can make valid certificates fail.

**No account, login, payment, or API key is required.** You do not need to create a Wikipedia, Wikidata, GitHub, or GameTDB account for this feature. Do not disable certificate verification as a workaround.

### Search one game

1. Open that game's **Details**.
2. Press **Square**, or tap **Search/add cover & details** at the top right.
3. The **Online cover & details** screen shows the current activity, request count, received bytes, and eventual result for details and artwork.
4. Wait for the result, or choose **Keep browsing** / press **Circle** to return while it works in the background.
5. Look for **Added**, a kept-existing-data message, or an explicit reason nothing was added. Return to the game's Details to see accepted additions.

Only one game's lookup runs at a time. Starting another while one is active shows the ongoing job rather than silently queuing a whole-library download.

A small **NET** indicator appears while it is working. Tap the indicator to reopen status. **Keep browsing/Circle does not cancel the lookup.** To cancel, choose **Cancel lookup**, or press Square on the online status screen. Cancellation may need a moment to finish safely; keep the app open while it does.

The online screen also has **Choose cover manually** and **Sources & more details** actions. **SELECT** opens the selected game's metadata editor. When finished, Square becomes **Search again**.

If you start a game or choose Exit while a lookup is active, the app first requests safe cancellation. On that waiting screen, Browse/Back cancels the pending launch/exit and lets you stay in the library. Online lookup and **Wi-Fi file transfers cannot run together**: finish/cancel one before starting the other.

### What it will and will not change

Online lookup uses accepted source links or conservative exact-identity/title checks. It adds verified information only where the game has missing, unprotected fields. It does **not** replace an existing description just to make it longer, overwrite a manual title, refill a field you deliberately cleared, or replace an installed/local/manually assigned cover.

Artwork and details can have different results. A game may gain text but no image, or have an existing picture kept while missing details are checked. A stored-but-unreadable local/manual cover is still protected; repair it explicitly with the manual chooser rather than expecting online lookup to overwrite it.

**No unique exact match** is an intentional safety result, not permission to attach the nearest-looking game. Ambiguous editions, hacks, sequels, and platform mismatches are left for manual fallback. The feature does not promise a cover or complete information for every game.

### Privacy and sources

The requests send only the **selected game's title, console/platform, and public database identifiers**. They do **not** upload ROM/save bytes, local file paths, or your whole library list. The online feature is not a ROM downloader.

From Details, press **Right** for **Sources & more details**. You can also open it from Filters or the online status screen. Scroll with Up/Down, left stick, or a vertical touch drag. This view can include offline edition facts, available gameplay/story/platform text, attribution, and artwork sources. Press Circle to return; Square starts Search/add.

Some games have many regional or edition facts. These are shown in **pages of at most 32 facts**, with the visible range and total shown above the text. Press **Left/Right** for the previous/next facts page, or tap the labeled **Previous facts / Next facts** buttons at the bottom. The bottom **Back** button returns to the same game; Circle does the same. Changing a facts page does not change your game, metadata, or saves. Scroll within each page normally.

Accepted cached additions remain available offline. Network failure does not remove existing local information, pictures, manual edits, or games. The Sources view is informational; it is not a built-in web browser.

## Find or choose a cover locally

Use this if you already have a picture, do not want internet access, or online lookup cannot safely match the game.

### Open the cover controls

- **With buttons:** open the game's Details and press **L**. In the enlarged cover view, press **X** for the cover actions.
- **With touch:** tap a loaded cover in the grid or Details to enlarge it. Tap the enlarged image to show actions. Tapping a missing cover goes straight to **Cover search**.
- **From the library:** Triangle → **Cover viewer** opens the selected game's viewer.

The actions include **Enlarge cover**, **Cover search**, **Choose cover manually**, **Restore automatic cover**, and **Cover diagnostics**. Circle returns to the previous screen.

### Three local Cover search choices

**1. Search usual cover folders** checks the normal local artwork locations for an exact match. It does not contact the internet.

For your own filename-based artwork, usual locations include:

```text
ux0:/data/RetroVault/roms/<console>/covers/
ux0:/data/RetroVault/covers/
```

A ROM called `Example Game.nes` can match an image called `Example Game.nes.png` or `Example Game.jpg`. Catalog packs use the coded database cover path instead: keep those names unchanged.

**2. Choose a folder to search** lets you point the search at any folder under the picker's `ux0:/` root.

1. Select that choice with Up/Down and X.
2. Navigate through folders with X. Only subfolders are listed in this mode, so a large collection of images does not fill the navigation list.
3. If necessary, turn **Include subfolders** on by selecting its row and pressing X, tapping the checkbox, or pressing Triangle. It starts **off each time you open a new chooser**.
4. Select **Search this folder** and press X, or tap that button. **Square** is a shortcut for searching the current folder.
5. Wait for the explicit result. Circle or START requests cancellation while an operation is running; tapping the loading overlay does too.

With subfolders off, the scan checks the chosen folder's image entries. A safe catalog-relative expected path can still be checked. With subfolders on, nested directories are searched too. The scan matches an exact catalog ID, full ROM filename, or ROM stem; it does not identify a game by recognizing the picture or fuzzy-guessing a title. Conflicting equally suitable images may require manual choice.

Circle moves to the previous folder, and at the chooser root returns to the previous screen. While the picker is idle, START or SELECT exits it. The **Entries checked** count reports work done, not a promised percentage of an unknown directory total. Very large/deep searches can reach safety limits; search a smaller folder instead. An incomplete/read-failed scan is reported separately from a completed search with no match.

**3. Choose cover manually** opens the image-file picker. Browse folders, choose the intended PNG/JPG/JPEG with X, and let RetroVault prepare its copy. The source does not need a matching filename for manual selection. Existing assigned-cover replacement asks for confirmation.

### Your original picture is kept

The importer makes a proportionally resized app-managed image, fitting within **768 × 768** without stretching, cropping, or enlarging a small original. Its normalized copy is assigned to the selected game; the original file remains where it was. Malformed or oversized input is rejected rather than loaded unsafely. Importable images are bounded to **32 MiB / 16 million pixels**.

Manually copying a huge image into a display folder does not run that importer: direct runtime display has stricter limits of **1024 pixels per side, 786,432 total pixels, and 8 MiB**. Use the chooser/importer for large pictures.

**Restore automatic cover** asks before removing that game's manual assignment and managed copy. It keeps the original picture and installed box-cover pack. If no automatic artwork exists, a placeholder may return. **Cover diagnostics** shows the expected database file, match status, resolved path, and whether the image loaded; it is useful when a pack appears to be installed but a picture is missing.

## Edit game information yourself

1. Open the game's Details.
2. Press **SELECT** to open **Edit metadata**.
3. Use Up/Down to select **Year, Genre, Players, Studio, Title, Developer, or Description**.
4. Press X, edit with the Vita keyboard, and accept the keyboard's entry. Canceling the keyboard keeps the previous value.
5. Look for **Saved**. Each changed field saves immediately; there is no separate final Apply button.
6. Press Circle to return to Details.

Title, Developer, and Description follow the original Year/Genre/Players/Studio rows; scroll down to find them. This editor changes display metadata, **not the ROM filename or its bytes**. Manual values, including intentionally empty fields, are protected against automatic online filling. They are not discarded just because a later lookup finds another value.

### Short descriptions on Vita; long descriptions in a file

The Description keyboard is a **short-note editor, up to 512 characters**. If the existing description is too long for that safe editor, RetroVault shows a notice and leaves it unchanged. It does **not** silently truncate a long existing description into a short note. The Details page can scroll through the existing text.

For a long description, use a computer text editor instead:

1. Close RetroVault and back up `ux0:/data/RetroVault/RetroVault.json`.
2. Open that file as UTF-8 JSON. Find the existing game by its exact **`id`**, such as `gba/Example Game.gba`. Use the same console folder, capitalization, spaces, and full ROM filename/extension.
3. Edit only that entry's `description` string, preserving all other games and fields. In an app-saved entry, if `_rv_auto` contains a `description` member, remove **that member only** when making your manual override; leave unrelated automatic-field records alone.
4. Save valid JSON and copy it back. Quotes inside the description must be escaped as `\"`, and line breaks inside the JSON string can be written as `\n`. Do not use unescaped literal line breaks inside a quoted JSON string.
5. Reopen RetroVault. Use library **Triangle → Refresh → X** if the old text is still displayed. This explicitly reloads local metadata.

A newly created global file uses a version-1 `games` array. This is a **format example for one fictional game, not a file to paste over your existing library**:

```json
{
  "version": 1,
  "games": [
    {
      "id": "gba/Example Game.gba",
      "description": "Your own longer description.\nA second paragraph can go here."
    }
  ]
}
```

Per-console `ux0:/data/RetroVault/roms/<console>/metadata.json` is also supported, but the global `RetroVault.json` overrides it for overlapping fields. Prefer editing the existing global entry rather than creating conflicting copies. Metadata entries do not create playable games without a corresponding ROM. Keep JSON files reasonably sized; the reader has an **8 MiB per-file limit**. If a JSON file is malformed, the app will not overwrite it to repair it automatically: restore your backup or correct its syntax.

## Play, save states, change the display, and take screenshots

This section covers **NES, SNES, GB, GBC, GBA, SMS, GG, and Mega Drive/Genesis**. DS has a separate interface in the next section.

### Open the in-game quick menu

Press **L + R + START together**, then release. This recovery pause chord remains available even if you choose a different custom pause hotkey. Use **D-pad Up/Down** to select an action and **X** to activate it. **Circle** resumes play. This common quick menu uses buttons, not the library's touch controls.

| Quick-menu item | What it does |
|---|---|
| **Resume** | Continue the current game. |
| **Save state** | Write a snapshot to the selected slot. Saving again in that slot replaces that slot's snapshot. |
| **Load state** | Restore the selected compatible snapshot. This rewinds progress to the saved point. |
| **Display** | Cycle Original, 4:3, and Full screen for this game. |
| **Take screenshot** | Save the game's current picture, without the pause menu. |
| **Reset game** | Restart the emulated game while preserving battery-save memory. Unsaved running progress is lost. |
| **Return to library** | Finish the session normally and return to browsing. |

There is no need to use Reset to leave the game. Use **Return to library**.

### Understand the two kinds of save

**Normal/in-game save:** the game's own Save feature writes battery-backed cartridge data where supported. RetroVault stores it separately from snapshots. Use the normal game save as your durable progress copy, then leave the player normally.

**Save state:** a snapshot of the running emulator. The common player provides **Slot 1 and Slot 2**. Select the intended slot before saving or loading. A state is not a universal exchange format and may not work with another emulator, changed core, modified ROM, or different revision.

In the quick menu, **L or R** switches slots. Left/Right also switches slots **except when Display is selected**, where those directions change the display instead. Read the highlighted slot/status before pressing Save or Load. Settings also lets you choose the starting state slot.

On launch, **Continue** tries the selected slot; if that slot is empty, it can try the other occupied slot. A selected incompatible state is not a promise that the other slot will be tried. **New game** starts without state restoration, but keeps both saved snapshots and loads existing normal battery-save data. It is not an erase-save command.

**Returning to the library writes battery-save data, but does not automatically create a new save state.** Make a state explicitly if you want to return to that exact running moment. Avoid closing the bubble, powering off, or interrupting a write as your ordinary exit method.

### Quick hotkeys

| Default shortcut during non-DS play | Action |
|---|---|
| **L + R + START** | Pause menu / recovery pause |
| **L + R + X** | Quick save to the currently selected slot |
| **L + R + Square, held for 0.6 seconds** | Quick load from the currently selected slot |

Loading deliberately requires a hold to reduce accidental rewinds. A successful quick save/load shows status; check failures rather than assuming it worked.

To change a shortcut: **START → Settings → Pause menu hotkey / Quick save hotkey / Quick load hotkey → X**. Release all buttons, hold **2–4 permitted buttons together**, then release them. Once accepted, press X to save or Circle to cancel. Opposite directions, system/PS buttons, and overlapping/conflicting chords are rejected. **Restore default hotkeys** restores the three defaults. These settings do not rebind the DS player.

### Delete only a state slot

1. Return to the library and open the game's Details.
2. Press **R**, or tap **Save slots**.
3. Choose **Delete slot 1**, **Delete slot 2**, or **Delete both slots**.
4. Check the game and slots in the confirmation. **Cancel is selected by default.** Select Delete and press X only if intended; Circle cancels.

This deletes snapshots only. It keeps the game, normal battery SRAM, display preferences, metadata, and other unselected slot. Per-slot success/failure is reported. It is not a general file-deletion tool. For DS, this screen directs you to the native DS menu and deletes nothing.

### Display choices

In the quick menu, highlight **Display** and press Left/Right or X:

- **Original:** preserve the core's picture proportions.
- **4:3:** stretch the whole image into a 4:3 rectangle.
- **Full screen:** stretch the whole image across the Vita screen.

These are scaling/aspect choices, not higher emulation resolution. The entire picture stays visible, without cropping. The choice is saved **per game** independently of states and battery saves. If saving the preference fails, a warning explains that it is session-only.

### Screenshots and gallery

1. Pause and choose **Take screenshot → X**. Wait for **Screenshot saved**.
2. Return normally to the library.
3. Open that game's Details and press **Left** for **Screenshots**.
4. Choose an image with Up/Down, Left/Right, or L/R. Press X to enlarge it; Circle returns.
5. Press Triangle in the gallery if you want to import another image as a screenshot for this game.

Common-player screenshots contain the game framebuffer, not the pause overlay/FPS display. They are stored under:

```text
ux0:/data/RetroVault/roms/<console>/screenshots/<full-ROM-filename>-<timestamp>.png
```

DS captures use `.jpg` and its two-screen layout. Capturing a screenshot is **not** saving a state or a normal game save. The gallery can show up to 512 matching images; Details has three small previews when **Show screenshots** is on. Hiding those previews does not delete the files. The gallery does not include a screenshot-delete action.

## Nintendo DS setup and controls

### Required before launching

DS playback uses the bundled, source-built **DSVita 0.9.4-based helper** inside RetroVault. You do not need to install a separate DSVita bubble or move ROMs into another emulator's folder.

Your Vita does need these **separately installed and correctly configured** prerequisites:

- **kubridge version 0.3.1 or newer**, loaded as a kernel plugin.
- **libshacccg.suprx**, the shader compiler component.

RetroVault does not supply, install, update, or configure them. If they are missing, get help with your existing Vita homebrew setup and follow the prerequisite projects' installation guidance. Do not blindly replace an existing plugin configuration. A missing/wrong dependency can prevent startup or cause a native crash.

Place an extracted `.nds` directly in `ux0:/data/RetroVault/roms/nds/`, rescan, enter Nintendo DS, open Details, and confirm Play. The launch prompt reminds you that DS is experimental. No Nintendo BIOS or firmware download is performed.

### Two screens and stylus input

The initial RetroVault DS layout uses a **large main screen with a small second screen centered underneath**. Quickly **double-tap the small screen** to swap which DS screen is large. Only the actual DS bottom/touch screen accepts stylus input, wherever it is displayed. A single tap on a small bottom screen can be briefly delayed so it can be distinguished from the swap gesture. The swap gesture is consumed rather than treated as two stylus taps.

Default DS face buttons are **Circle = A, X = B, Triangle = X, Square = Y**. D-pad, L/R, START, and SELECT provide their corresponding DS controls. Saved DS control profiles can change these mappings.

### DS pause menu — not the common two-slot menu

**Tap and release PS** to open the DS pause menu. You can tap its labeled menu buttons directly. The native menu is in English and includes:

| DS menu item | How to use it |
|---|---|
| **Resume** | Return to the game. |
| **Display: …** | Tap to cycle the built-in Original, 4:3, and Full screen choices. The small second screen remains visible. |
| **Settings** | Open DS-specific per-game settings. If you change them, use **Save settings** to persist them. These are not RetroVault's global Settings. |
| **Savestates** | Use **Create new savestate**; choose an existing entry for **Load**, **Delete**, or **Cancel**. Loading may be disabled for an incompatible ARM7 mode. |
| **Take screenshot** | Capture both game screens in the current layout as a 960×544 JPEG, without the menu. |
| **Cheats** | Manage DS cheat entries if available; no cheats are supplied by this guide. |
| **Blow into mic** | Send the backend's microphone-blow action. |
| **Quit game** | Confirm Yes to finish the game normally and return through the bundled helper to RetroVault. No cancels. |
| **Exit emulator** | The native helper's exit action, also with confirmation; use Quit game for the ordinary return workflow. |

The DS backend also retains a separate PS-modifier layer: by default, hold PS and release **L/R** to cycle layouts, **X** to swap screens, **Square** to cycle the top-screen scale, or **Circle** to cycle the bottom-screen scale. Release all buttons afterwards. These are DS-specific layout controls, **not** RetroVault quick save/load chords. The simple double-tap gesture and Display menu are usually enough; leave advanced layout options alone unless you need them.

### DS saves and limits

DS does **not** use RetroVault's common Slot 1/Slot 2 interface or custom pause/save/load hotkeys. Its native **Savestates** menu manages its own snapshots. Check the selected entry carefully before Delete; it is not the common library slot-deletion confirmation.

Ordinary DS cartridge saves live under `ux0:/data/RetroVault/nds/saves/nds/`, and per-game settings under `ux0:/data/RetroVault/nds/settings/`. Native snapshots use the backend's ROM-adjacent `savestates` directory. Back up the entire RetroVault folder rather than trying to guess only one file to preserve. Renaming a DS ROM changes its game key; automatic migration from the old name is not implemented.

Save in the game, then use **PS → Quit game → Yes** and wait for return. The backend flushes cartridge-save data during normal shutdown. A crash, power loss, or forced termination cannot be assumed safe.

DS compatibility and speed vary substantially by game. Some 3D effects are imperfect; games using 3D on both screens may stutter. Existing user reports of successful play are not a promise for every title. This integration does **not** automatically overclock your Vita or alter its plugin/clock policy. For a first test, use one familiar, lawful game and check controls, audio, screen swap, touch, and a normal save/relaunch before relying on it.

## Import files locally or over Wi-Fi

### Local import: files already on the Vita

You can copy ROMs directly into their destination folders with VitaShell. Alternatively, RetroVault can copy files from elsewhere on `ux0:/` for you.

1. Put your source files in a convenient location, such as `ux0:/data/RetroVault/inbox/`.
2. Open **START → Settings** and scroll down to **File manager**, **Import ROM**, **Choose / replace cover**, or **Import screenshot**.
3. In File manager, select the desired action. For a ROM, choose its console if asked. For a cover/screenshot, choose an existing game.
4. Browse folders with Up/Down and X. X opens a folder or imports the selected file. Circle goes to the parent/previous view. START or SELECT cancels an idle picker. Left/Right or L/R moves by a page; Triangle refreshes the normal file picker.
5. Wait for the success message. ROM imports rescan the library; image imports refresh the selected artwork.

The importer **copies rather than moves** the source. It is not a general move/delete file manager. A local ROM with an existing destination name needs replacement confirmation. Existing saves/states are kept, but may not be compatible with different replacement ROM bytes. ZIP import does not extract the game for playback.

If there are no games yet, import a ROM first; images must be assigned to an existing entry.

### Wi-Fi import from a phone or computer

1. Connect the Vita and your phone/computer to the same **trusted local Wi-Fi network**. Internet access is not needed for the transfer itself.
2. Finish/cancel any online game lookup first.
3. Open **START → Settings → Wi-Fi file transfers → X**. Keep that screen open.
4. On your phone/computer, open the exact **`http://<Vita-IP>:8080`** address displayed on the Vita. This is a local address, not a website to search for.
5. Enter the Vita's fresh **12-character session code** and press **Connect** in the browser.
6. Choose **ROM**, **Cover**, or **Screenshot**. Select the destination console; for images, choose the existing game too.
7. Choose your file and press **Upload and import**. Replacing an assigned manual cover requires the replacement checkbox and browser confirmation.
8. Wait for the browser's successful import result. Upload one file at a time.
9. Press **Circle** or **X** on the Vita to stop transfers and refresh the library. To assign an image to a ROM uploaded in that session, close/reopen transfers after this refresh so the new game appears in the browser's list.

Each new session has a new code. Leaving the transfer screen stops the server; it is not an always-on background sharing service. Network ROM uploads **never overwrite** an existing ROM. Rename a genuinely separate lawful file or manage the destination deliberately rather than expecting a network replacement option.

**Important: this local transfer uses HTTP, not HTTPS, so it is unencrypted.** The code does not protect against someone observing your Wi-Fi traffic. Do not use untrusted/public Wi-Fi, forward port 8080, expose the service to the internet, or upload sensitive files. This is different from the optional certificate-verified HTTPS game lookup.

Upload limits are **1 GiB for a ROM** and **32 MiB for an image**; a file below the upload limit can still exceed its player/decoder limits. Allow space for both the staged upload and final imported copy. If an upload fails, keep the Vita screen open until it reports a result and check free storage. An interrupted/power-lost transfer may leave staging data in `inbox/`; do not assume an incomplete file became a playable ROM.

## Global Settings explained

Press **START** from the normal library or game details screen. Use **D-pad Up/Down** to move, **Left/Right** to change a value, and **X** to change/activate the selected row. Most values save immediately. Circle returns to the library; START toggles back to it. This is a scrolling list: continue downward to reach imports, storage, and Exit.

You do not need to customize all of these. Start with defaults, changing only something you actually want.

### Make the library comfortable

| Setting | Practical meaning |
|---|---|
| Theme | Dark or Light appearance. |
| Language | English, Deutsch, or Español. Some newer labels can fall back to English. |
| Font | Default, Pixel, Modern, or Bold. |
| Font size | Small, Medium, Large, or Extra large. Choose a comfortable size before long browsing sessions. |
| Show ROM size | Show/hide the size field in Details; it does not modify a ROM. |
| Show screenshots | Show/hide the small screenshot previews in Details; it does not delete screenshots. |

### Audio and playback helpers

| Setting | Practical meaning |
|---|---|
| Music / Track / Music volume | Optional library background music, Chiptune/Piano track choice, and its separate volume. |
| Game volume | Common-player game-audio level, separate from library music. DS has its own native player settings. |
| State slot | Starting selection of Slot 1 or Slot 2 in the common players. |
| Pause menu / Quick save / Quick load hotkey | Capture a custom permitted button combination for the non-DS players. |
| Restore default hotkeys | Restore the documented default combinations. |
| Show game FPS | Toggle the common player's frame-rate display. DS keeps its native player interface. |

### Library maintenance

| Setting | Practical meaning |
|---|---|
| Scan on startup | Automatically scan ROM folders at launch. If off, use Rescan ROMs after external file changes. |
| Rescan ROMs | Discover added/removed ROM files and redo catalog matching. |
| Reset favorites | Confirm before clearing all favorite flags; keeps ROMs and saves. |
| Clear cache | Remove the library's on-disk browsing cache; keeps ROMs, user metadata, and saves. It is not a delete-all-artwork/online-data command. |
| About | Version, notices, and offline-catalog matching information. |

### Imports, capacity, and exit

**File manager**, **Import ROM**, **Choose / replace cover**, **Import screenshot**, and **Wi-Fi file transfers** open the workflows described above. These Settings actions are shortcuts; you do not need to visit File manager first.

**Used storage (ux0)**, **Free storage (ux0)**, and **Storage details** show the active `ux0` storage volume, including other apps and files. This is **not RAM** and not only RetroVault's folder size. Values refresh while these screens are open. Open a storage row for total/used/free details; X or Circle returns to Settings.

**Exit** closes RetroVault. Leave games normally before closing the application, and allow any cancellation/write to finish.

## Controller and touch reference

The button names below refer to the Vita. **X** means the Cross button, not the emulated console's X button. Controls change with the screen; use the footer as a reminder.

### Library, details, and online screens

| Screen | Controls |
|---|---|
| Console tabs | Left/Right or L/R highlights; X applies and enters games; SELECT searches; START opens Settings. |
| Game grid | D-pad/left stick moves; X opens Details; Circle returns focus to tabs; L/R highlights another tab; Triangle opens Filters; SELECT searches. |
| Grid Square | Ordinary tabs: clear title search. Favorites/Recent: confirmed Remove from list when an entry is eligible. |
| Game Details | X: Play prompt. Triangle: favorite. Square: Search/add online. SELECT: metadata editor. Circle: library. |
| Details extras | L: cover viewer. Left: Screenshots. R: Save slots. Right: Sources & more details. Up/Down or left stick: scroll information. |
| Filters | Up/Down selects; X activates; Left/Right changes Sort; Circle returns. |
| Settings / metadata editor | Up/Down selects; X activates/edits; Settings Left/Right changes values; Circle leaves. |
| Online status | D-pad selects; X activates; Square cancels/retries; Circle keeps browsing; Triangle opens manual cover selection; SELECT edits metadata. |
| Sources | Up/Down or left stick scrolls; Left/Right changes edition-fact pages where present; Square starts Search/add; Circle returns. |
| Ordinary confirmation prompt | Left/Right chooses a button; X accepts; Circle cancels where allowed. The first-launch notice must be acknowledged. |

### Covers, gallery, and pickers

| Screen | Controls |
|---|---|
| Enlarged cover | Circle returns. X or Triangle opens cover actions. |
| Cover actions / Cover search choices | Up/Down selects; X activates; Circle returns. |
| Screenshot gallery | Up/Down, Left/Right, or L/R chooses an image; X enlarges; Triangle imports; Circle returns. |
| Enlarged screenshot | Circle returns to gallery. |
| File picker | Up/Down selects; X opens/imports; Circle goes to parent/back; Left/Right or L/R pages; idle START/SELECT cancels. |
| Folder-cover search mode | X opens a folder or activates a row; Square searches current folder; Triangle toggles subfolders. |
| Normal image/file picker | Triangle refreshes the listing; it does not toggle recursive search. |
| Active local loading/search/import | Circle or START, or a tap on the loading overlay, requests cancellation. Wait for safe completion. |
| Wi-Fi transfer screen | Circle, X, or START stops transfers and returns. |
| Common state deletion | Up/Down selects; X opens/accepts; Circle cancels/back. The delete confirmation is vertical, unlike ordinary prompts. |

### What touch actually does

The interface has helpful touch actions, but it is **not a touch-only replacement for every controller command**.

- A **tap on a console tab highlights it**. Press **X** to apply it and enter games; tapping the tab alone does not do that.
- With the grid active, tap a card's **picture** to enlarge/search its cover. Tap its **title/lower card area** to open Details. These are different actions.
- Drag vertically to scroll the active game grid, Details information, or Sources.
- In Details, tap **Save slots**, **Search/add cover & details**, or the cover. The lower media hint area opens the gallery on the left and Sources on the right.
- In the cover viewer, tap the enlarged image to show actions, or tap a labeled action. In the gallery, tap a thumbnail/list entry to select it and the large preview to enlarge it.
- Cover-search choices, folder/file rows, Include subfolders, Search this folder, file-manager rows, deletion buttons, and ordinary confirmation buttons can be tapped.
- Several media/online screens use the bottom footer as a back/browse/stop target. This is screen-specific, not a universal tap-anywhere Back gesture.
- The scrolling Settings, Filters, and metadata-edit lists use their documented **controller** controls; do not assume every row supports touch.
- The common non-DS quick menu uses the D-pad and X/Circle. DS instead has its native touch-enabled menu and touchscreen/stylus behavior.

### In-game button layout

For non-DS players, D-pad or the left stick supplies directions; START/SELECT are passed through where the system uses them. The common Nintendo button layout passes **Circle = A, X = B, Triangle = X, Square = Y, L/R = L/R**, with the applicable buttons used by each core. Some NES core behavior can use additional face buttons for turbo functions; the standard A/B buttons remain Circle/X.

For Sega Master System/Game Gear, **X and Circle** provide the two action buttons; START supplies the available pause/start function. For Mega Drive/Genesis, **Square = A, X = B, Circle = C**; when a game's pad mode uses six buttons, **L = X, Triangle = Y, R = Z, SELECT = Mode**. These are gameplay controls, not library confirmation controls.

For DS, use the default button map and native PS/touch controls in its dedicated section. Neither a metadata Players value nor a catalog multiplayer label is a promise of local second-controller, wireless, or link-play support in this build.

## Troubleshooting

### “No ROMs found” or my new game is missing

Check the exact console folder and filename extension. Put the actual ROM directly in that folder, not a nested game directory. Use **START → Rescan ROMs**. Check that the All/console tab has been **confirmed with X**, and clear title search/filters if needed. Importing metadata or a cover does not create a missing ROM entry.

### I highlighted a console, but the old games are still showing

The cyan outline is only the pending tab. Press **X** to apply it. The purple tab marks the currently applied view. Touching a tab also highlights rather than confirms it.

### A ZIP appears but will not play

Extract it on your computer and copy the actual supported game file. A filename change is not extraction. Keep the ROM in the correct console folder and rescan.

### A game is listed but fails to start

Listing/importing checks are not a complete compatibility test. Verify the actual format and file integrity, try a known-good lawful cartridge image, and note the exact error. Sega content must be a supported cartridge within its 32 MiB limit; CD/32X files will not become supported by putting them in `md/`. For DS, check both prerequisites first. A “No bundled player” message may indicate a different/incomplete build, not a reason to download random SELF files into the app.

### I installed covers, but some games still have placeholders

First check the final path: `ux0:/data/RetroVault/database/covers/<console>/<coded-id>.jpg`, without an extra archive-name or `database/database` folder. Keep coded filenames unchanged. Use **Triangle → Refresh** or restart. Open Details → L → X → **Cover diagnostics** and compare its expected path with the installed file.

Some games have no matching image in the incomplete packs, or no unique catalog identity. A manual/local cover can also take priority over the pack. Use Square in Details for optional online lookup, or choose a picture manually. Do not erase the database/covers folder to fix one missing picture.

### Square did not do the action I expected

In **1.09 Details**, Square starts **Search/add cover & details** online. Local **Refresh** is under library Triangle → Filters near the bottom. In Favorites/Recent Square is list removal; in other grid tabs it clears title search; in folder search it starts that folder's search. Return to the intended screen first.

### Online lookup failed or added nothing

Check Wi-Fi internet access and the Vita's date/time. Finish/close Wi-Fi transfers first. Retry from the online screen. A remote source can be unavailable, rate-limited, rejected for safety, or have no exact supported match. No account/API key is missing.

Read details and cover statuses separately. Existing values and installed/manual covers are deliberately kept. Ambiguous games do not receive an automatic best guess. Use **Right → Sources & more details**, SELECT manual editing, or local manual cover selection. Do not disable HTTPS verification or repeatedly hammer a failing source.

### My long description will not open in the editor

The Vita keyboard is limited to the safe short-note workflow. Existing long text is kept, not truncated. Use the backed-up JSON method above and **Refresh** to reload it. A manual empty field is protected too; online lookup is not a reset-manual-edits command.

### A folder search cannot finish, or a large picture is rejected

Try a smaller folder, reduce unnecessary recursion, or manually choose the image. A completed “not found” result is different from an incomplete scan/read error. The app has finite directory/depth/image limits. Use an ordinary PNG/JPEG and the importer for large source pictures instead of bypassing those limits by copying directly into a display folder.

### A state will not load, or Continue starts differently

Check the selected slot. Continue can fall back to the other occupied slot only if the selected one is empty; an occupied incompatible state is different. States are tied to the ROM/core configuration and are not guaranteed to work after changing a ROM, core, or emulator. Start fresh without deleting battery saves if necessary. For DS, use its native Savestates menu and compatible ARM7 mode, not the common two slots.

### I cannot open the Wi-Fi upload page

Keep the Vita transfer screen open, use the exact displayed `http://…:8080` address, and enter the current session's code. Both devices must be on the same trusted local network; guest Wi-Fi/client isolation can block them. Check that port 8080 is not already occupied. Close/reopen the transfer screen to get a fresh session, and do not try online lookup simultaneously. New ROMs become selectable for image assignment after stopping and reopening the session.

### DS crashes, touch seems wrong, or it is too slow

Confirm kubridge **≥ 0.3.1** and libshacccg are correctly installed before changing game settings. Double-tap the small screen to swap; remember that stylus input belongs to the actual bottom screen, not whichever screen happens to be large. DS compatibility/performance is game-dependent, especially with both screens rendering 3D. Use its PS menu, preserve your normal saves, and report the exact game/revision, settings, and error. Do not assume RetroVault has changed your CPU clock.

### Storage, saving, or metadata changes fail

Check **Settings → Free storage (ux0) / Storage details**. Imports may need space for staging plus the final file. Ensure storage remains mounted/readable and keep the app open until the operation finishes. Invalid JSON is preserved instead of overwritten; restore a known-good backup or fix syntax. “Clear cache” does not fix a malformed metadata file. Avoid deleting app data as a first troubleshooting step.

### Something regressed after updating

Close the app normally, preserve the error/photo and current data, and keep your backup. Reinstall your previous working VPK over the same bubble if needed; do not uninstall or erase `ux0:/data/RetroVault/` to downgrade. Newer-only features may not be visible in an older build. Test one game at a time and keep successful normal-save backups separately.

## Coverage, testing, and release notes

The retained offline catalog has **26,542 title/qualifier groups**. The nine separate cover ZIPs have **15,683 verified existing images**, with **10,859 groups missing artwork**. Metadata, descriptions, extended text, and images are not universal; a group count is not a distinct-commercial-game count, and a source link/placeholder is not a delivered cover.

**Final 1.09 offline text coverage:** **4,861 described groups**, including **385 newly sourced descriptions**, plus **274,551 edition-fact rows** and **1,084 extended-text sections**. There are still **21,681 groups without a description**. Original nonempty descriptions and game identities are preserved. Per-console described-group counts are NES 701, SNES 716, GB 354, GBC 207, GBA 361, NDS 1,762, SMS 155, GG 128, and MD 477. These are measured source-group counts, not a promise that every commercial game has complete information.

**Final release integrity:** use the separately delivered `RetroVaultBeta-1.09-SHA256SUMS.txt` to verify `RetroVaultBeta-1.09.vpk`, `RetroVaultBeta-1.09-source.zip`, `RetroVaultBeta-1.09-Database.zip`, this README, the build report, and all nine cover ZIPs. The VPK includes both metadata databases. They occupy approximately **418 MiB uncompressed together**; the VPK download is compressed. Allow additional free space for VitaShell installation, your ROMs, saves, covers, and temporary imports.

Users have reported that existing emulation works, and earlier screenshots/enlargement/Wi-Fi transfers have had positive device feedback. That does not establish compatibility for every title or qualify every new feature. **The new 1.09 online workflow has not been physically tested on a Vita here.** Build/host/fixture checks do not establish on-device HTTPS behavior, gameplay speed, sound quality, memory stability, or all-firmware compatibility.

For your first 1.09 session, keep a backup and test one familiar game, its normal save, both state slots where supported, a cover/gallery round trip, one online lookup and manual fallback, then a small Wi-Fi import separately. Test DS prerequisites and normal-save return separately from the other players.

## Rights, source, and future features

Use only content you have the right to use. RetroVault does not host/share/download ROMs or BIOS. Commercial game artwork is not part of the application VPK or source ZIP; separate personal-use access does not grant public redistribution rights. Wikipedia-derived text and other metadata retain their own attribution/license requirements, which are distinct from artwork rights. Keep source notices and use **Sources & more details** for per-game provenance where available.

The release's complete corresponding source, build inputs, upstream notices, and licenses must be preserved with any authorized redistribution. **Genesis Plus GX is non-commercial/no-sale and has complete-source obligations.** Other included components retain their own terms, including applicable LGPL modification/relinking obligations. “Bundled emulation” does not mean unrestricted commercial licensing. See `LICENSE`, `THIRD_PARTY_NOTICES.md`, and retained upstream notices in the source package.

**GitHub publishing and an in-app updater/check-for-updates workflow are future work, not included 1.09 features.** This guide does not claim that anything has been published or that the app downloads/installs its own updates. Install supplied VPK updates deliberately through VitaShell and keep your data backup.
