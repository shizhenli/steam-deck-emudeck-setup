---
title: "Steam Deck SD Card Not Detected: Fix Read-Only Mount in Gaming Mode"
description: "Troubleshoot a Steam Deck SD card that isn't detected or mounts read-only in Gaming Mode with EmuDeck. Step-by-step checks and a verification test."
seo_title: "Steam Deck SD Card Not Detected: Fix Read-Only Mount in Gaming Mode"
seo_description: "Troubleshoot a Steam Deck SD card that isn't detected or mounts read-only in Gaming Mode with EmuDeck. Step-by-step checks and a verification test."
keywords:
  - "steam deck sd card not detected"
date: 2026-12-02T09:07:46+08:00
publishDate: 2026-12-02T09:07:46+08:00
draft: false
categories:
  - "Handheld Emulation"
category_slug: "handheld-emulation"
---

You're in Gaming Mode with EmuDeck and your ROMs on a self-owned SD card, but the Deck either can't see the card or mounts it read-only, and you want to restore normal read-write access.

## Check physical connection and card state
Power off the Deck, remove the SD card, and inspect the slot for lint or debris. Reinsert the card until it clicks. Boot into Gaming Mode and open Settings > Storage. If the card appears but shows read-only, note the exact label. If it doesn't appear at all, the Deck isn't detecting it at the hardware level.

## Test the card on another device
Use a card reader with a PC. If the PC also fails to read or write, the card is likely failing or the lock switch (on full-size adapters) is engaged. If the PC reads and writes normally, the issue is Deck-side.

## Check for filesystem errors
In Desktop Mode, open Konsole and run `sudo dmesg | grep mmc` after inserting the card. Look for I/O errors or read-only remount messages. Then run `sudo fsck /dev/mmcblk0p1` (confirm the device with `lsblk` first). If fsck reports errors it cannot fix, back up data before proceeding.

## Verify write access
Create a test folder on the card in Desktop Mode. If it succeeds, return to Gaming Mode and confirm EmuDeck can write saves. If the folder creation fails with a read-only error, the card's filesystem or controller is the culprit.

## Rollback and recovery
If you recently formatted the card or changed partitions, reformat it in Gaming Mode (Settings > Storage > Format) only after backing up ROMs and saves. This erases data. If the card remains read-only after reformatting, replace it.

If these steps don't resolve your **steam deck sd card not detected** issue,

![Steam ROM Manager parser preview on a Steam Deck](/images/service-detail-960.webp "Steam ROM Manager parser and shortcut check")

[Ask for help](/#consult) before trying further repairs.
