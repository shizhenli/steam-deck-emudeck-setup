---
title: "Steam Deck SD Card Not Detected: Fix Read-Only or Missing Mount in Gaming Mode"
description: "Troubleshoot a Steam Deck SD card that isn't detected or mounts read-only in Gaming Mode with EmuDeck. Step-by-step checks, verification, and recovery."
seo_title: "Steam Deck SD Card Not Detected: Fix Read-Only or Missing Mount"
seo_description: "Troubleshoot a Steam Deck SD card that isn't detected or mounts read-only in Gaming Mode with EmuDeck. Step-by-step checks, verification, and recovery."
keywords:
  - "steam deck sd card not detected"
date: 2026-12-19T09:08:15+08:00
publishDate: 2026-12-19T09:08:15+08:00
draft: false
categories:
  - "Handheld Emulation"
category_slug: "handheld-emulation"
---

You're in Gaming Mode with EmuDeck and your ROMs, but the Deck either ignores your SD card or mounts it read-only, blocking saves and setup.

![Steam ROM Manager parser preview on a Steam Deck](/images/service-detail-960.webp "Steam ROM Manager parser and shortcut check")

## Confirm the card is seen by the Deck
Power off, remove the card, and reinsert until it clicks. Boot to Gaming Mode and open Settings > Storage. If the card appears but shows read-only, skip to the next section. If it doesn't appear at all, shut down and try the card in a computer. If the computer also fails to read it, the card or adapter is faulty—stop here and replace it. If the computer reads it fine, the Deck's slot or card contacts are the likely issue; clean the contacts gently and reseat.

## Check for read-only mounting
In Desktop Mode, open Konsole and run `lsblk` to list block devices. Look for your card (often mmcblk0). Then run `mount | grep mmcblk` to see mount options. If you see `ro` in the options, the filesystem was mounted read-only. This often follows an unclean shutdown or a failing card. Back up any accessible data first, then run `sudo fsck /dev/mmcblk0p1` (adjust the partition if needed) and reboot. If errors persist, reformat the card from Gaming Mode's Storage settings—this erases data, so copy ROMs and saves off first.

## Verification test
After rebooting, open Settings > Storage and confirm the card shows free space and is writable. Launch one EmuDeck game from the card and save in-game, then quit and relaunch to confirm the save persists. If the card still isn't detected or remains read-only, the card may be failing; test with a known-good card to isolate the slot.

## Recovery note
If a reformat or fsck fails, restore your backed-up ROMs and saves to a replacement card and re-run EmuDeck's setup for that card. For persistent **steam deck sd card not detected** issues after these checks, [Ask for help](/#consult).
