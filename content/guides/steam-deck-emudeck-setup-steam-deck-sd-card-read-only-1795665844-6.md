---
title: "Steam Deck SD Card Read Only: Fix the Detection Step"
description: "Steam Deck can't see your SD card or mounts it read-only? Follow these controlled checks to restore normal read-write access in Gaming Mode."
seo_title: "Steam Deck SD Card Read Only: Fix Detection in Gaming Mode"
seo_description: "Steam Deck can't see your SD card or mounts it read-only? Follow these controlled checks to restore normal read-write access in Gaming Mode."
keywords:
  - "steam deck sd card read only"
date: 2026-12-09T09:07:57+08:00
publishDate: 2026-12-09T09:07:57+08:00
draft: false
categories:
  - "Handheld Emulation"
category_slug: "handheld-emulation"
---

You're in Gaming Mode with EmuDeck and your ROMs on a microSD card, but the Deck either doesn't detect the card or shows it as read-only. Let's walk through a controlled diagnosis.

## Check the card's physical state

Power off the Deck completely, then reinsert the microSD until it clicks. Inspect the card and slot for debris or bent pins. Boot back into Gaming Mode and open Settings > Storage. If the card appears but is marked read-only, the filesystem may have been mounted in a protected state.

## Test the card on another device

Remove the card and connect it to a PC with a known-good reader. If the PC also reports read-only or prompts to format, the card's lock or filesystem is the cause, not the Deck. If the PC reads and writes normally, the issue is with the Deck's mount or the card's partition table.

## Verify the mount state

On the Deck, switch to Desktop Mode and open a terminal. Run `lsblk` to confirm the card device appears. Then check `mount | grep mmcblk` to see if it is mounted with `ro`. A `ro` flag confirms a read-only mount. Unmount it with `sudo umount /dev/mmcblk0p1` (adjust the device), then remount with `sudo mount -o rw /dev/mmcblk0p1 /run/media/mmcblk0p1`.

## Verification test

Create a small test file on the card from Desktop Mode. If the file saves and persists after a reboot, the read-write state is restored. Return to Gaming Mode and confirm EmuDeck can access your ROM directory.

## Rollback and recovery

If remounting fails or the card becomes unreadable, back up any accessible ROMs first. Reformat the card to exFAT from a PC, then re-copy your files. This resets the partition state without touching the Deck's internal storage. If the card still mounts read-only after reformatting, the card itself is likely failing. For a guided diagnosis, [ask for help](/#consult).

![Steam ROM Manager parser preview on a Steam Deck](/images/service-detail-960.webp "Steam ROM Manager parser and shortcut check")

A persistent **steam deck sd card read only** state usually points to the card or its filesystem, not EmuDeck itself.
