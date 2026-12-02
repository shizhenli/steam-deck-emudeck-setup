---
title: "EmuDeck Migrate Saves: When the Old Save Exists but the Emulator Starts Empty"
description: "Troubleshoot EmuDeck save migration on Steam Deck when a save exists in the old location but the emulator starts with an empty slot. Step-by-step checks and verification."
seo_title: "EmuDeck Migrate Saves: Fix the Empty Slot After Migration"
seo_description: "Troubleshoot EmuDeck save migration on Steam Deck when a save exists in the old location but the emulator starts with an empty slot. Step-by-step checks and verification."
keywords:
  - "emudeck migrate saves"
date: 2026-12-02T11:07:26+08:00
publishDate: 2026-12-02T11:07:26+08:00
draft: false
categories:
  - "Handheld Emulation"
category_slug: "handheld-emulation"
---

You finished an EmuDeck setup in Gaming Mode, your ROMs are self-owned, and the emulator still opens an empty save slot even though the save file is sitting in the old folder. This article isolates that one failure: the saves do not migrate step, before you start changing anything else.

## Confirm the source file and its exact name

Open the old save location in Desktop Mode and note the full filename, including extension and capitalization. Then open the emulator's expected save folder under EmuDeck's save directory. If the filename differs by even one character, or the extension is hidden, the emulator will not see it. Result interpretation: identical name and extension means the file is discoverable; any mismatch means you have a naming problem, not a migration problem.

## Check which save path the emulator is actually reading

Launch the emulator once, create a throwaway in-game save, then close it and look for the newly created file. The folder where that new file appears is the live save path. If it is not the folder you migrated into, your **emudeck migrate saves** step targeted the wrong directory. Copy the original save into that live folder, keeping the original filename.

## Verify with a controlled test

Back up the live save folder first. Delete the throwaway save, place the original save in the live folder, and start the game. If the slot now shows your progress, migration is confirmed. If it is still empty, the file is likely corrupt or from a different emulator revision; test by loading it through the emulator's own save import menu.

## Rollback and recovery

If the test fails, restore the backed-up live folder so you return to a known state, then recheck the filename and path before retrying. When the path is confirmed but the slot stays empty,

![Steam ROM Manager parser preview on a Steam Deck](/images/service-detail-960.webp "Steam ROM Manager parser and shortcut check")

[Ask for help](/#consult) with the filenames and both folder paths.
