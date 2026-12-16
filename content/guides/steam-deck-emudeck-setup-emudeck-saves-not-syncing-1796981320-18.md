---
title: "EmuDeck Saves Not Syncing: Fix the Empty Slot When a Save Exists Elsewhere"
description: "Troubleshoot EmuDeck saves not syncing on Steam Deck when a save exists in the old location but the emulator starts with an empty slot. Step-by-step checks and verification."
seo_title: "EmuDeck Saves Not Syncing: Empty Slot Fix on Steam Deck"
seo_description: "Troubleshoot EmuDeck saves not syncing on Steam Deck when a save exists in the old location but the emulator starts with an empty slot. Step-by-step checks and verification."
keywords:
  - "emudeck saves not syncing"
date: 2026-12-16T09:08:12+08:00
publishDate: 2026-12-16T09:08:12+08:00
draft: false
categories:
  - "Handheld Emulation"
category_slug: "handheld-emulation"
---

You are in Gaming Mode on your Steam Deck, you know a save file exists in the old EmuDeck folder, but the emulator opens with an empty slot and your progress is missing. This is a classic case of **emudeck saves not syncing** because the emulator is reading a different save directory than the one holding your file.

![Steam ROM Manager parser preview on a Steam Deck](/images/service-detail-960.webp "Steam ROM Manager parser and shortcut check")

## Check the emulator's actual save path

First, confirm where the emulator expects saves. In Gaming Mode, open the emulator's settings and look for its save directory. For example, RetroArch uses a `saves` folder inside its config directory, while standalone emulators often use a per-game or per-system folder. Write down the exact path shown. Then use the file manager or a terminal to verify whether your existing save is in that path or in the old EmuDeck location. If the file is not in the expected path, the emulator will start empty even though the save exists elsewhere.

## Check for a path mismatch or symlink break

Compare the old save location with the emulator's configured path. If they differ, the save was never migrated. Also check whether EmuDeck created a symlink that now points to a missing folder. A broken symlink looks like an empty directory, so the emulator sees no save. If the symlink target is wrong, recreate it or move the save file into the correct folder.

## Verification test

Copy one save file into the emulator's confirmed save path, launch the game, and check whether the slot now loads. If it does, the path was the issue. If it still shows empty, the emulator may use a different file extension or naming convention; rename the save to match an existing file the emulator created.

## Rollback and recovery

Before moving files, back up the entire save folder to another location. If a change makes things worse, restore that backup and return to the original state. For guided diagnosis, [Ask for help](/#consult).
