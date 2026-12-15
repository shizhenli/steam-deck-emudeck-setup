---
title: "EmuDeck Save Migration Stalls: Restore the Old Save to the Active Slot"
description: "A save exists in the old EmuDeck location but the emulator starts with an empty slot. Follow these checks to complete the save migration and verify the result."
seo_title: "emudeck migrate saves: Fix Save Stuck in Old Location"
seo_description: "A save exists in the old EmuDeck location but the emulator starts with an empty slot. Follow these checks to complete the save migration and verify the result."
keywords:
  - "emudeck migrate saves"
date: 2026-12-15T11:07:37+08:00
publishDate: 2026-12-15T11:07:37+08:00
draft: false
categories:
  - "Handheld Emulation"
category_slug: "handheld-emulation"
---

## Confirm the save is actually in the old location

You are in Gaming Mode on your Steam Deck, EmuDeck is installed, and your emulator opens to an empty save slot even though you know a save file exists in the old directory. Start by opening the file manager in Desktop Mode and navigating to the old save folder for that emulator. Confirm the file is present and note its exact name and extension. If the file is missing there, stop: the issue is not migration but a missing save, so restore from a backup before continuing.

![Steam ROM Manager parser preview on a Steam Deck](/images/service-detail-960.webp "Steam ROM Manager parser and shortcut check")

## Check the expected destination and permissions

Next, open the destination folder that EmuDeck uses for that emulator's saves. Compare the folder path against the emulator's configured save directory in its settings. If the paths differ, the emulator is writing to a different location than the one you are checking. Also verify the destination folder is writable; a read-only or incorrectly owned folder will silently block a copy. When you run **emudeck migrate saves**, watch for any error line in the terminal output and read it literally rather than assuming success.

## Verification test

After correcting the path or permissions, launch the emulator and open the save menu. The previously empty slot should now list the save with its original timestamp. Load it and confirm in-game progress matches the old file. If the slot is still empty, close the emulator fully and reopen it once more, since some emulators cache the save directory at startup.

## Rollback and recovery

Before retrying any migration, copy the original save file to a separate backup folder. If a migration attempt overwrites or renames the file incorrectly, restore that backup to the old location and repeat the checks above. For guided diagnosis, [Ask for help](/#consult).
