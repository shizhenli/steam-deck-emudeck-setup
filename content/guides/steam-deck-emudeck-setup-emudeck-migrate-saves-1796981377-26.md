---
title: "EmuDeck Save Migration Stuck: When the Emulator Starts with an Empty Slot"
description: "Troubleshoot EmuDeck save migration when a save exists in the old location but the emulator starts with an empty slot. Step-by-step checks and verification."
seo_title: "EmuDeck Migrate Saves: Fix Empty Slot After Migration"
seo_description: "Troubleshoot EmuDeck save migration when a save exists in the old location but the emulator starts with an empty slot. Step-by-step checks and verification."
keywords:
  - "emudeck migrate saves"
date: 2026-12-19T11:07:38+08:00
publishDate: 2026-12-19T11:07:38+08:00
draft: false
categories:
  - "Handheld Emulation"
category_slug: "handheld-emulation"
---

You are in Gaming Mode on your Steam Deck, using EmuDeck with your own ROMs, and after attempting to migrate saves, the emulator opens with an empty slot even though the save file is still in the old folder. This article walks you through a controlled diagnosis to restore the expected outcome: saves do not migrate.

![Steam ROM Manager parser preview on a Steam Deck](/images/service-detail-960.webp "Steam ROM Manager parser and shortcut check")

## Check the save path and emulator configuration

First, confirm where the emulator expects saves. Open EmuDeck's tools and note the configured save directory for the affected emulator. Then, using a file manager in Desktop Mode, verify the old save file exists and note its exact name and extension. A common cause is a mismatch between the emulator's save slot naming and the migrated file. For example, if the emulator expects `game.sav` but the old file is `game.srm`, it will not load. Also check that the emulator's save directory in its settings points to the EmuDeck-managed folder, not a default internal path.

## Verify migration completion and file permissions

Next, ensure the migration process actually completed. If you used **emudeck migrate saves**, check the log or the destination folder for the expected files. If the destination is empty or contains partial files, the migration did not finish. Also verify file permissions: the save file must be readable by the emulator. On Steam Deck, files copied from an SD card may lack correct ownership. Use `chmod` or the file manager to ensure read/write access.

## Verification test

Launch the emulator directly from Desktop Mode (not Gaming Mode) and load the game. If the save appears, the issue is with the Gaming Mode shortcut or EmuDeck's path mapping. If it still does not appear, rename the save file to match the emulator's expected slot name and test again.

## Rollback and recovery

Before making further changes, back up the old save folder. If migration caused data loss, restore from that backup and re-run the migration after correcting the path or naming issue. For personalized diagnosis, [Ask for help](/#consult).
