---
title: "EmuDeck Migrate Saves Leaves Empty Slots: Fix the Source Path"
description: "Diagnose why EmuDeck migrate saves leaves empty slots, verify the real save path, and repair or roll back without losing existing save data."
seo_title: "EmuDeck Migrate Saves Empty Slot: Fix Source Path and Permissions"
seo_description: "Diagnose why EmuDeck migrate saves leaves empty slots, verify the real save path, and repair or roll back without losing existing save data."
keywords:
  - "emudeck migrate saves"
date: "2026-11-15T18:57:30+08:00"
publishDate: "2026-11-15T18:57:30+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Handheld Emulation"
category_slug: "handheld-emulation"
---

An EmuDeck migration that finishes without errors but leaves every slot empty almost always means the tool copied from a folder that held no save files, or copied into a destination the emulator never reads. The migration itself rarely fails loudly; it reports success while moving nothing, which is why the empty slot looks like data loss when it is usually a path mismatch.

If you are trying to make **emudeck migrate saves** work on a Steam Deck, treat this as a path and permission problem first, and a data recovery problem second. Confirm where the saves actually live before you run anything else.

## Quick triage: match the symptom to the cause

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Migration completes, all slots empty | Source folder is the new empty location, not the old one | Compare file counts in both save folders before migrating |
| Some systems migrate, others stay empty | Per-emulator save path differs (RetroArch vs standalone) | Check each emulator's own save directory setting |
| Slots fill, but games still start fresh | Files copied with wrong names or extensions | List destination files and compare against the emulator's expected naming |
| Migration errors on write or silently skips | Destination on SD card mounted read-only or full | Check free space and mount flags for the card |
| Saves appear in Desktop Mode only | Flatpak sandbox sees a different home path than the tool | Verify the Flatpak-visible path, not just `~/` |

## Where EmuDeck actually keeps saves

EmuDeck stores emulator data under `~/Emulation` on internal storage by default, or under `/run/media/mmcblk0p1/Emulation` when you chose the SD card during setup. Inside that tree, the important folders are:

- `~/Emulation/saves/` — RetroArch and most libretro cores, organized per system.
- `~/Emulation/storage/<emulator>/` — standalone emulators such as Dolphin, PCSX2, RPCS3, Cemu, and yuzu/Ryujinx forks, each with its own save subfolder.
- `~/Emulation/roms/` — game files only. Saves should not be here, but misplaced saves are common after a manual copy.

RetroArch is the usual culprit. Its save directory is set inside `~/.var/app/org.libretro.RetroArch/config/retroarch/retroarch.cfg` on the Flatpak build, or `~/.config/retroarch/retroarch.cfg` on a native install. Look for these two keys:

```
savefile_directory = "~/Emulation/saves/"
savestate_directory = "~/Emulation/saves/"
```

If those point at a stale path from an older install, the migration tool copies into the new folder while the emulator keeps reading the old one. That produces exactly the empty-slot symptom.

## Reproduce the problem before you change anything

Run these checks in Desktop Mode with Konsole. They are read-only and safe.

```bash
# 1. Count save files in both candidate locations
find ~/Emulation/saves -type f | wc -l
find /run/media/mmcblk0p1/Emulation/saves -type f 2>/dev/null | wc -l

# 2. Show the ten most recently modified save files
find ~/Emulation -path '*saves*' -type f -printf '%T@ %p\n' | sort -nr | head -10

# 3. Confirm what RetroArch is configured to read
grep -E 'savefile_directory|savestate_directory' \
  ~/.var/app/org.libretro.RetroArch/config/retroarch/retroarch.cfg

# 4. Check the SD card is writable, not read-only
mount | grep mmcblk0p1
```

If step 1 shows zero files in the source and a healthy count in the other location, you have found the root cause: the migration was pointed at the wrong side. If both counts are zero, the saves were never in either place and you need to search more broadly:

```bash
find ~ /run/media -iname '*.srm' -o -iname '*.sav' -o -iname '*.state' 2>/dev/null | head -40
```

A read-only SD card will also break migration silently. If `mount` shows `ro` where you expect `rw`, fix the card first — see [Steam Deck SD Card Not Detected: Diagnose Gaming Mode Mount Issues](/guides/steam-deck-emudeck-setup-steam-deck-sd-card-not-detected-1794652242-1/) for the mount repair sequence.

## Safe repair sequence

1. **Back up both save trees first.** Copy, do not move:

```bash
mkdir -p ~/save-backup-$(date +%F)
cp -a ~/Emulation/saves ~/save-backup-$(date +%F)/internal-saves
cp -a /run/media/mmcblk0p1/Emulation/saves ~/save-backup-$(date +%F)/sd-saves 2>/dev/null
```

2. **Point RetroArch at the folder that actually holds files.** Edit `retroarch.cfg` so `savefile_directory` and `savestate_directory` match the populated location, then save.

3. **Re-run the migration from the populated source to the empty destination.** In EmuDeck, use the save migration option and select the source that contains the files, not the one you want them to end up in.

4. **Fix ownership if files were copied as root.** Files owned by root in a user folder will not be readable by the emulator:

```bash
sudo chown -R deck:deck ~/Emulation/saves
```

5. **Restart the emulator fully.** Close it from the Steam overlay, not just the window, so the config reloads.

### Verification pass condition

The repair is complete only when all three of these are true: the destination folder file count matches the source count from your backup; launching a game that previously had progress shows the save in the emulator's load menu; and a new in-game save survives a full emulator restart. If any of the three fails, do not delete the backup.

### Rollback

If the migration made things worse, restore from the backup folder you created in step 1:

```bash
rm -rf ~/Emulation/saves
cp -a ~/save-backup-YYYY-MM-DD/internal-saves ~/Emulation/saves
```

Then revert the `retroarch.cfg` keys to their previous values. Keep the backup until you have confirmed at least one save loads correctly in each affected system.

## When the slot is empty because sync never ran

Migration and cloud sync are separate steps. If your saves were supposed to arrive from another device and the slot is empty, the migration tool has nothing to copy. Work through [EmuDeck Saves Not Syncing: Fix the Empty Slot Before Migration](/guides/steam-deck-emudeck-setup-emudeck-saves-not-syncing-1794660289-3/) first, then return here. Likewise, if the emulator itself will not start after the move, check [EmuDeck Games Not Launching in Gaming Mode: Black Screen or Instant Return](/guides/steam-deck-emudeck-setup-emudeck-games-not-launching-gaming-mod-1794645845-1/) before assuming the saves are at fault.

![Steam ROM Manager parser preview on a Steam Deck](/images/service-detail-960.webp "Steam ROM Manager parser and shortcut check")

## FAQ

### Why does EmuDeck say migration succeeded but the slots are empty?

Because the tool copies whatever is in the source folder. If the source is the new, empty location, a successful copy of zero files still reports success. Always count files in both folders before running the migration.

### Do I need to migrate saves for standalone emulators separately?

Yes. RetroArch cores share `~/Emulation/saves/`, but Dolphin, PCSX2, RPCS3, and similar standalone emulators keep saves under `~/Emulation/storage/<emulator>/`. A migration that only covers RetroArch will leave those slots empty.

### Can I just copy the save files manually instead?

You can, and it is often the fastest fix. Copy with `cp -a` so permissions and timestamps carry over, place files in the exact folder the emulator reads, and confirm the file extension matches what that emulator expects.

### The saves show in Desktop Mode but not in Gaming Mode. Why?

Gaming Mode launches emulators through Flatpak, which can see a different home path than a terminal session. Confirm the path inside the Flatpak sandbox and make sure the SD card is mounted before the emulator starts. For multi-device or unusual setups, the [diagnostic kit](/diagnostic-kit/) walks through the sandbox path check, and you can [book a short consult](/#consult) if the path mapping still does not line up.
