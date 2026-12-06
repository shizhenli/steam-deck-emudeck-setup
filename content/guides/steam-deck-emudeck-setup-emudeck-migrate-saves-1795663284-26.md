---
title: "EmuDeck Save Migration Stuck: When the Old Save Exists but the Emulator Starts Empty"
description: "Troubleshoot EmuDeck save migration on Steam Deck when a save exists in the old location but the emulator opens an empty slot. Check paths, verify migration, and recover safely."
seo_title: "EmuDeck Migrate Saves Stuck: Fix Empty Save Slot on Steam Deck"
seo_description: "Troubleshoot EmuDeck save migration on Steam Deck when a save exists in the old location but the emulator opens an empty slot. Check paths, verify migration, and recover safely."
keywords:
  - "emudeck migrate saves"
date: 2026-12-06T11:07:36+08:00
publishDate: 2026-12-06T11:07:36+08:00
draft: false
categories:
  - "Handheld Emulation"
category_slug: "handheld-emulation"
---

You are in Gaming Mode on your Steam Deck, EmuDeck is installed, your ROMs are your own, and the emulator opens with an empty save slot even though the save file still sits in the old location.

![Steam ROM Manager parser preview on a Steam Deck](/images/service-detail-960.webp "Steam ROM Manager parser and shortcut check")

## Confirm the save file and its expected path

Open the emulator's save folder in Desktop Mode and compare it with the path EmuDeck expects. For most standalone emulators, saves live under the EmuDeck `saves` directory, often on the SD card. If the file is in a different folder, migration has nothing to move. Check the file name matches the ROM's exact title, including region tags. A save named for a different revision will not load.

## Check whether migration already ran

Look for a completed migration marker or a backup folder created by the process. If a backup exists but the active save folder is empty, the move likely completed and the emulator is pointed at the wrong directory. Confirm the emulator's configured save path in its settings, not just the file's location. If the path is correct but the slot is still empty, the file may be read-only or owned by another user; fix permissions before retrying.

## Run a controlled retry

Close the emulator fully, then run **emudeck migrate saves** again from the EmuDeck tools. Watch for a success message rather than assuming it worked. If it reports no files found, your source path is wrong; correct it and repeat.

## Verification test

Launch the same game, create a trivial in-game save, exit, and confirm a new file appears in the expected folder. Then reload and check the slot is populated.

## Rollback note

If migration overwrote or misplaced a save, restore from the backup folder before making further changes. Keep a copy of the original file until the slot loads correctly. For path-specific diagnosis, [ask for help](/#consult).
