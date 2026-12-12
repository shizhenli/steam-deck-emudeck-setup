---
title: "EmuDeck Save Migration Stuck: Diagnose Before You Force It"
description: "A save exists in the old location but the emulator starts empty. Learn how to diagnose the emudeck migrate saves step on Steam Deck before forcing a migration."
seo_title: "EmuDeck Migrate Saves Stuck: Fix Empty Slot Before Diagnosis"
seo_description: "A save exists in the old location but the emulator starts empty. Learn how to diagnose the emudeck migrate saves step on Steam Deck before forcing a migration."
keywords:
  - "emudeck migrate saves"
date: 2026-12-12T11:11:03+08:00
publishDate: 2026-12-12T11:11:03+08:00
draft: false
categories:
  - "Handheld Emulation"
category_slug: "handheld-emulation"
---

You are in Gaming Mode on your Steam Deck, EmuDeck is set up with your own ROMs, and the emulator opens to an empty save slot even though the save file is still sitting in the old folder. The migration step has not completed, and you want to diagnose it before forcing anything.

## Check the save paths first

Open EmuDeck and go to the save migration tool. Note the source path it reports and the destination path. In Gaming Mode, use the file manager or a desktop session to confirm the save file exists at the source and check its exact filename, including extension. If the filename differs from what the emulator expects, migration will not pick it up. Also confirm the destination folder exists and is writable. If the destination is missing, create it and rerun the tool.

## Interpret the result

If the source file is present but the destination stays empty after a run, the tool is not matching the file. If the destination contains a file but the emulator still shows empty, the emulator is reading a different save directory than the one you checked.

## Verification test

Launch the emulator directly, load the game, and check the in-game save slot. Then exit and confirm the file timestamp in the destination folder updated. A changed timestamp with an empty slot means the emulator path is wrong, not the migration.

## Rollback note

Before rerunning **emudeck migrate saves**, copy the original save file to a backup folder outside both paths. If a partial migration leaves a corrupt file, restore that backup and recheck the paths.

![Steam ROM Manager parser preview on a Steam Deck](/images/service-detail-960.webp "Steam ROM Manager parser and shortcut check")

If the paths and filenames check out but the slot stays empty, [ask for help](/#consult) with both paths and the exact filename.
