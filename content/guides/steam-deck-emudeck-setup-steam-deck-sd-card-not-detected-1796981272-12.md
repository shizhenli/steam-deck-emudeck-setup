---
title: "Steam Deck SD Card Not Detected: Fix Read-Only Mount"
description: "Fix a Steam Deck SD card that is not detected or mounts read-only in Gaming Mode with EmuDeck. Step-by-step diagnosis and recovery."
seo_title: "Steam Deck SD Card Not Detected: Read-Only Mount Fix"
seo_description: "Fix a Steam Deck SD card that is not detected or mounts read-only in Gaming Mode with EmuDeck. Step-by-step diagnosis and recovery."
keywords:
  - "steam deck sd card not detected"
date: 2026-12-15T09:08:08+08:00
publishDate: 2026-12-15T09:08:08+08:00
draft: false
categories:
  - "Handheld Emulation"
category_slug: "handheld-emulation"
---

You are in Gaming Mode with EmuDeck set up, but your SD card is either missing from the storage list or appears read-only, blocking ROM access. This guide focuses on that specific mount failure.

![Steam ROM Manager parser preview on a Steam Deck](/images/service-detail-960.webp "Steam ROM Manager parser and shortcut check")

## Check Physical Connection and Basic Detection

Power off the Deck completely, remove the SD card, and inspect both the card and slot for dust or damage. Reinsert until it clicks. Boot into Gaming Mode and open Settings > Storage. If the card appears but is read-only, skip to the next section. If it is absent, try the card in a computer to confirm it is readable there. A card that fails on both devices is likely faulty; back up data if possible and replace it.

## Verify File System and Mount Status

If the card shows in Storage but is read-only, the file system may be dirty or set to read-only. In Desktop Mode, open Konsole and run `lsblk` to identify the card (usually mmcblk0). Then run `sudo mount | grep mmcblk0` to see mount options. If you see `ro`, the card is mounted read-only. Run `sudo fsck /dev/mmcblk0p1` to check and repair the file system. Answer yes to repairs. Reboot and recheck in Gaming Mode.

## Verification Test

After repair, return to Gaming Mode, open Settings > Storage, and confirm the card is listed without a read-only warning. Launch one EmuDeck game stored on the card. If it loads and saves, the mount is restored.

## Rollback and Recovery

If repairs fail or the card remains read-only, copy your ROMs and saves to a computer, reformat the card as exFAT in Desktop Mode using KDE Partition Manager, and re-copy data. This resets permissions. If the **steam deck sd card not detected** issue persists after reformatting, the card or slot may be failing. For guided diagnosis, [Ask for help](/#consult).
