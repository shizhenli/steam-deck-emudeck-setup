---
title: "EmuDeck Saves Not Syncing: When the Old Save Exists but the Emulator Opens Empty"
description: "Steam Deck Gaming Mode with EmuDeck: a save exists in the old location but the emulator starts empty. Diagnose the sync path and restore the expected save migration."
seo_title: "EmuDeck Saves Not Syncing: Fix the Empty Slot"
seo_description: "Steam Deck Gaming Mode with EmuDeck: a save exists in the old location but the emulator starts empty. Diagnose the sync path and restore the expected save migration."
keywords:
  - "emudeck saves not syncing"
date: 2026-12-07T11:07:36+08:00
publishDate: 2026-12-07T11:07:36+08:00
draft: false
categories:
  - "Handheld Emulation"
category_slug: "handheld-emulation"
---

You are in Gaming Mode on your Steam Deck, EmuDeck is installed, your ROMs are your own, and you are stuck at the saves do not migrate step because the emulator opens an empty slot even though the save file is still in the old folder.

## Confirm the save path before changing anything

Open the emulator's save directory through EmuDeck's tools or a file manager and note the exact folder it reads. Then locate the old save file. If the old file sits under a different folder name, a different emulator core, or a different user profile, the emulator will not see it. Check the file extension too: a state file is not a battery save, and renaming one to the other does not convert it.

## Check the sync target and permissions

Verify that EmuDeck's save sync points to the folder the emulator actually reads. If the target path is on the SD card, confirm the card is mounted and writable in Gaming Mode. A read-only mount or a path that changed after a card swap explains why **emudeck saves not syncing** leaves the old file behind.

## Verification test

Copy the old save into the confirmed target folder, launch the emulator, and load the slot. If the save appears, the path was the fault. If it stays empty, the file format or profile is wrong, so test with a fresh in-emulator save and compare its name and location to the old one.

## Rollback note

Before overwriting, keep a copy of the old save outside both folders. If the test fails, restore that copy and undo any path change you made.

![Steam ROM Manager parser preview on a Steam Deck](/images/service-detail-960.webp "Steam ROM Manager parser and shortcut check")

If the paths still do not line up, [ask for help](/#consult) with both folder listings.
