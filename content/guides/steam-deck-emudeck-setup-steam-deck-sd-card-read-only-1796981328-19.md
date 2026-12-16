---
title: "Steam Deck SD Card Read-Only: Fix the Mount Lock"
description: "Steam Deck cannot see or mounts your SD card read-only in Gaming Mode? Follow these checks to restore normal read-write access for EmuDeck and ROMs."
seo_title: "Steam Deck SD Card Read-Only: Fix the Mount Lock"
seo_description: "Steam Deck cannot see or mounts your SD card read-only in Gaming Mode? Follow these checks to restore normal read-write access for EmuDeck and ROMs."
keywords:
  - "steam deck sd card read only"
date: 2026-12-16T11:07:39+08:00
publishDate: 2026-12-16T11:07:39+08:00
draft: false
categories:
  - "Handheld Emulation"
category_slug: "handheld-emulation"
---

Your Steam Deck in Gaming Mode with EmuDeck suddenly cannot see the SD card or mounts it read-only, blocking ROM access. This is usually a filesystem or mount flag issue, not a dead card. Work through these checks before assuming hardware failure.

![Steam ROM Manager parser preview on a Steam Deck](/images/service-detail-960.webp "Steam ROM Manager parser and shortcut check")

## Check the card in Desktop Mode
Switch to Desktop Mode and open the file manager. If the card appears but is read-only, note the exact mount point. If it does not appear at all, open KDE Partition Manager and look for the card. A card listed as unallocated or with an unknown filesystem means the partition table is damaged. A card listed with a Linux filesystem but refusing writes points to a dirty bit or mount option.

## Inspect and repair the filesystem
Open Konsole and run `lsblk -o NAME,FSTYPE,MOUNTPOINT,SIZE`. Identify your SD card by size and mount point. If it shows as mounted read-only, unmount it with `sudo umount /dev/mmcblk0p1` (adjust the device name). Then run `sudo fsck.ext4 -f /dev/mmcblk0p1` for ext4 or `sudo fsck.vfat -a /dev/mmcblk0p1` for exFAT. A clean result means the filesystem is intact; errors that fsck repairs indicate the card was removed during a write.

## Verification test
Remount the card and create a test file: `touch /run/media/deck/YOURCARD/test.txt`. If the file appears without error, read-write access is restored. Eject safely, return to Gaming Mode, and confirm EmuDeck sees the ROM folder.

## Rollback note
If fsck cannot repair the card, back up any readable ROMs first, then reformat the card in Gaming Mode. This erases all data, so only do it after copying what you can. If the card still mounts read-only after reformatting, the card itself is likely failing. For guided diagnosis, [Ask for help](/#consult).

A **steam deck sd card read only** mount is often fixed by a clean unmount and fsck, but repeated read-only mounts mean the card is wearing out.
