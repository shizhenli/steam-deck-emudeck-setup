---
title: "EmuDeck Saves Not Syncing: Why the Emulator Starts Empty and How to Fix It"
description: "Troubleshoot EmuDeck saves not syncing on Steam Deck Gaming Mode. Check save paths, verify migration, and restore your expected save slot without losing progress."
seo_title: "EmuDeck Saves Not Syncing: Fix Empty Save Slot on Steam Deck"
seo_description: "Troubleshoot EmuDeck saves not syncing on Steam Deck Gaming Mode. Check save paths, verify migration, and restore your expected save slot without losing progress."
keywords:
  - "emudeck saves not syncing"
date: 2026-11-29T09:06:02+08:00
lastmod: 2026-11-29T21:23:45+08:00
publishDate: 2026-11-29T09:06:02+08:00
draft: false
categories:
  - "Handheld Emulation"
category_slug: "handheld-emulation"
---

You copied your save into EmuDeck's save folder, but the emulator still opens with an empty slot, so the migration never completes.

## Confirm the emulator's actual save directory

In Gaming Mode, open the emulator and load the game. Then check where it writes a new save: create a throwaway save, exit, and use the file manager or Desktop Mode to locate the newest file. Compare that path to the folder where your old save sits. If the paths differ, the emulator is reading a different directory than the one you populated, which explains why **emudeck saves not syncing** appears stuck.

## Check the save file name and extension

Your old save must match the exact filename and extension the emulator expects. A common mismatch is a missing region suffix or a different extension. Rename a copy to match the emulator's generated save, then relaunch. If the slot now populates, the original name was the blocker.

## Verify with a controlled test

Back up both the old save and the current target save first. Do not overwrite the only copy of either. Replace the emulator's save with a copy of your old file, launch the game, and load the slot. Use the exact path and file format for that emulator (normal save versus save state can differ). If it loads, migration is fixed. If it stays empty, the emulator is still pointed elsewhere; recheck the path from step one.

## Rollback note

If the test fails, restore both backups: the old save and the current target save you preserved before the test. Do not delete the original save until the slot loads correctly.

If the path and filename both check out but the slot remains empty, include the emulator name and version, the save type (normal/state), both folder paths, and the exact filenames in your request. [Ask for help](/#consult) with your emulator name and both folder paths.
