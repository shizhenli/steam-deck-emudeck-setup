---
title: "Steam Deck SD Card Read Only: Fix Mount and Write Errors"
description: "Diagnose a read-only SD card on Steam Deck: check mount flags, filesystem errors, and permissions, then repair safely with a backup and rollback plan."
seo_title: "Steam Deck SD Card Read Only: Repair Mount and Write Errors"
seo_description: "Diagnose a read-only SD card on Steam Deck: check mount flags, filesystem errors, and permissions, then repair safely with a backup and rollback plan."
keywords:
  - "steam deck sd card read only"
date: "2026-11-16T09:05:50+08:00"
publishDate: "2026-11-16T09:05:50+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Handheld Emulation"
category_slug: "handheld-emulation"
---

A Steam Deck SD card that mounts read-only usually means the filesystem was remounted to protect itself after an error, or the card is being mounted with the wrong options. You will see it as **steam deck sd card read only** behavior: ROM Manager cannot write shortcuts, EmuDeck cannot create folders, saves fail, and file managers refuse to copy anything to the card. The card still appears in the list, which is why this gets mistaken for a permissions problem rather than a mount or filesystem problem.

## Quick triage: match the symptom to the cause

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Card appears in Dolphin but every write fails | Filesystem remounted read-only after an I/O error | `mount \| grep mmcblk0p1` for the `ro` flag |
| Card mounts read-only only in Gaming Mode | Mount options or automount unit applied by the desktop session | Compare `mount` output in Desktop Mode and a TTY |
| Card is read-only and shows 0 bytes free | exFAT/FAT corruption or an unclean removal | `sudo dmesg \| tail -40` for filesystem errors |
| Card works on a PC but not on the Deck | Partition table or filesystem type the Deck does not auto-mount | `lsblk -f` to confirm type and label |
| Writes work, then fail after a few minutes | Failing card or overheating reader | `sudo dmesg -w` while copying a large file |

## Confirm the read-only state before changing anything

Switch to Desktop Mode, open Konsole, and identify the card device. The internal drive is `mmcblk0`; the SD card is usually `mmcblk0p1` on the internal reader or `mmcblk1p1` on some models. Confirm with `lsblk` rather than assuming.

```bash
lsblk -o NAME,SIZE,FSTYPE,LABEL,MOUNTPOINTS
mount | grep -E 'mmcblk|/run/media'
sudo dmesg | grep -iE 'mmc|exfat|fat|i/o error|remount' | tail -40
```

Read the output carefully:

- `ro` in the mount options means the kernel or a mount unit forced read-only. This is the most common finding.
- `rw` in the mount options but writes still fail points to permissions or a full filesystem, not a read-only mount.
- `FSTYPE` showing `exfat` is normal for cards formatted by the Deck. `vfat` is normal for cards formatted elsewhere.
- Lines containing `I/O error`, `Buffer I/O error`, or `FAT-fs ... error` in `dmesg` indicate the card or its filesystem is failing, not a configuration mistake.

If the card is mounted read-write and you still cannot write, check free space and ownership before touching mount options:

```bash
findmnt -no OPTIONS /run/media/deck/<LABEL>
df -h /run/media/deck/<LABEL>
ls -la /run/media/deck/<LABEL>
```

## Reproduce the failure in a controlled way

A controlled reproduction separates a mount problem from a card problem. Unmount the card cleanly, remount it manually, and attempt a single small write.

```bash
sudo umount /run/media/deck/<LABEL>
sudo mkdir -p /mnt/sdtest
sudo mount -o rw /dev/mmcblk0p1 /mnt/sdtest
sudo touch /mnt/sdtest/write-test && echo WRITE_OK
sync
sudo umount /mnt/sdtest
```

If `WRITE_OK` prints and the file survives a remount, the card hardware is fine and the problem is in how the desktop session or Gaming Mode mounts it. If the manual mount itself comes back read-only, the filesystem is refusing writes and needs repair. If the mount succeeds read-write but the write fails with an I/O error, stop and treat the card as suspect.

For Gaming Mode specifically, the mount is handled by the session's automount path, so a card that behaves in Desktop Mode can still fail there. Boot to Desktop Mode, run the manual mount test above, then reboot into Gaming Mode and repeat the write test from a terminal. A difference between the two confirms a session-level mount issue rather than a dead card.

## Repair steps, in order of risk

Work from least destructive to most destructive. Stop as soon as a step resolves the problem.

1. **Clean unmount and remount.** Eject the card from Dolphin, remove it, reinsert it, and check `mount` again. An unclean removal is the most common trigger for a read-only remount.
2. **Check for a full filesystem.** A card at 100% capacity can behave like a read-only mount in some tools. Free space or move ROMs off the card.
3. **Run a filesystem check.** Unmount first, then check the filesystem type from `lsblk -f` and run the matching repair. For exFAT, use `sudo fsck.exfat -y /dev/mmcblk0p1`. For FAT32, use `sudo fsck.vfat -a /dev/mmcblk0p1`. Never run a check on a mounted card.
4. **Remount read-write manually.** If the check reports and fixes errors, mount with `-o rw` and repeat the write test.
5. **Reformat only as a last resort.** Back up first. Reformatting erases everything, including ROMs, saves, and EmuDeck folders.

If the card passes the filesystem check but returns to read-only within minutes, the card is likely failing. Replace it rather than reformatting repeatedly.

### Verification pass condition

The repair is complete when all of these are true: `mount` shows `rw` for the card, a test file written to the card survives an unmount and remount, `dmesg` shows no new I/O errors during a copy of at least a few hundred megabytes, and Gaming Mode can write to the card after a reboot. If any of these fail, do not proceed to reinstalling emulators or regenerating shortcuts; fix the card first.

### Backup and rollback

Before any repair beyond a clean remount, copy the card's contents to the internal drive or a PC. On the Deck:

```bash
mkdir -p ~/sd-backup
rsync -a --info=progress2 /run/media/deck/<LABEL>/ ~/sd-backup/
```

If the repair makes things worse, you can restore with `rsync -a ~/sd-backup/ /run/media/deck/<LABEL>/` after the card mounts read-write again. Keep the backup until you have confirmed that emulators launch and saves load. If you reformat, restore from this backup rather than re-downloading ROMs.

## When the card is fine but Gaming Mode still misbehaves

A healthy card can still produce read-only symptoms in Gaming Mode when the emulation layer is misconfigured. If shortcuts fail to appear after a repair, check [Steam ROM Manager parsers missing](/guides/steam-deck-emudeck-setup-steam-rom-manager-parsers-missing-1794652253-4/) and [Steam ROM Manager detects a game but no Steam shortcut appears](/guides/steam-deck-emudeck-setup/). If games launch but immediately return or show a black screen, see [EmuDeck games not launching in Gaming Mode](/guides/steam-deck-emudeck-setup-emudeck-games-not-launching-gaming-mod-1794645845-1/). If the card is not listed at all, work through [Steam Deck SD card not detected](/guides/steam-deck-emudeck-setup-steam-deck-sd-card-not-detected-1794652242-1/) first, because a missing card and a read-only card have different causes.

![Steam ROM Manager parser preview on a Steam Deck](/images/service-detail-960.webp "Steam ROM Manager parser and shortcut check")

For environments with multiple cards, custom mount units, or shared libraries across devices, the [diagnostic kit](/diagnostic-kit/) covers the collection steps that make the difference between a guess and a fix. If you have already run the checks above and the card still remounts read-only, you can [request a review of your setup](/#consult) with the `lsblk`, `mount`, and `dmesg` output attached.

## FAQ

### Why does my Steam Deck SD card keep switching back to read-only?

A filesystem error triggers a protective remount. The kernel detects a bad write or an unclean removal and remounts read-only so the card is not damaged further. If it happens repeatedly after a clean unmount and a filesystem check, the card itself is failing.

### Can I force the SD card to mount read-write?

You can mount it manually with `sudo mount -o rw /dev/mmcblk0p1 /mnt/sdtest`, but forcing read-write on a filesystem with errors risks data loss. Run the filesystem check first, then mount read-write. If the card remounts read-only again on its own, stop and replace it.

### Does formatting the SD card fix the read-only problem?

Sometimes, if the cause was filesystem corruption. It does not fix a failing card, and it erases all data. Back up the card first, then reformat only after a filesystem check fails to resolve the issue.

### Will a read-only SD card lose my saves?

Existing files usually remain readable, so saves are not lost immediately. New saves and writes will fail, which can look like progress disappearing. Copy the card's contents to the internal drive before any repair so you have a rollback point.
