---
name: release
description: Cut a new revision of one Duckov mod (Enhanced_ADS, Death_Rewind, Super_Black_Market, Black_Market_Price_Comparison): README note, build, version commit. Use when the owner asks to release or publish a mod change.
---
# Release a mod revision

A revision `r<N>` is a commit with the subject `<ModName> - r<N>` (directory name, `Enhanced_ADS - r18`); the history fold keeps these. There is no version file: `<N>` is the last `<ModName> - r` commit in `git log` plus one (`r1` for a mod with none).

1. Add the note at the top of `<ModName>/README.md`, under the repository link and above the previous note: `> r<N>: v<game version>` (the game version the mod was last tested on, as in the previous note), then `> - <what changed for the player>` lines.
2. If the game version changed, update the `updated for Duckov v...` text of the mod's link in the root `README.md`.
3. `dotnet build` in `<ModName>/` must succeed; it copies the mod to `$(DuckovPath)\Mods\<ModName>\` (`DuckovPath` per the root README), which is the output to check: `<ModName>.dll`, `0Harmony.dll`, `info.ini`, `preview.png` are there.
4. Commit the mod's changes with `git commit -q -m "<ModName> - r<N>"`, only that mod's files and the root `README.md` when step 2 changed it.

Upload to the Steam Workshop (the mod's `publishedFileId` is in its `info.ini`) is done by the owner from the built folder; the project documents no command for it.
