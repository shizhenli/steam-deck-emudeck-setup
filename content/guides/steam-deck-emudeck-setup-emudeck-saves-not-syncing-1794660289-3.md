---
title: "EmuDeck Saves Not Syncing: Why Cloud Sync Leaves an Empty Slot"
description: "Trace why EmuDeck saves are not syncing, confirm the real save path, repair the sync chain, and verify with a backup before you migrate."
seo_title: "EmuDeck Saves Not Syncing: Diagnose Cloud Sync and Empty Slots"
seo_description: "Trace why EmuDeck saves are not syncing, confirm the real save path, repair the sync chain, and verify with a backup before you migrate."
keywords:
  - "emudeck saves not syncing"
date: "2026-11-16T08:05:49+08:00"
publishDate: "2026-11-16T08:05:49+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Handheld Emulation"
category_slug: "handheld-emulation"
---

When **emudeck saves not syncing** shows up, the usual picture is a cloud folder that stays empty, a save that exists on the Deck but never appears on the other machine, or a sync client that reports success while the emulator writes somewhere else entirely. The most common root cause is a path mismatch: the emulator is writing to a folder EmuDeck does not sync, so the sync client has nothing to upload.

## Quick triage: match the signal to the cause

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Cloud folder has folders but no save files | Emulator writes to a different directory than the synced one | Compare the emulator's save path with the EmuDeck save folder |
| Save exists on Deck, missing on PC | Sync client not running, or folder excluded from sync | Check the sync client's status and exclusion list |
| Save appears, then reverts to an older state | Two devices writing the same file, last-writer-wins conflict | Check file modification times on both devices |
| Sync client shows an error or a stuck queue | Permission problem, full SD card, or a locked file | Check free space and file ownership on the save folder |
| Save works in standalone emulator, not in Gaming Mode | Shortcut launches a different emulator or profile | Check the shortcut's launch options and emulator config |

## Confirm where the emulator actually writes

Before touching sync settings, prove the path. EmuDeck stores emulator configuration under `~/Emulation/` and, depending on the emulator, keeps saves either in a per-system folder or in the emulator's own config directory. Open a terminal on the Deck (Desktop Mode, then Konsole) and list the save trees:

```bash
ls -la ~/Emulation/saves/
find ~/Emulation/saves -maxdepth 2 -type d | sort
```

Then check the emulator's own configuration for a save directory override. For RetroArch, the relevant file is `~/.var/app/org.libretro.RetroArch/config/retroarch/retroarch.cfg`. Look for these keys:

```bash
grep -E "savefile_directory|savestate_directory|sort_savefiles" \
  ~/.var/app/org.libretro.RetroArch/config/retroarch/retroarch.cfg
```

If `savefile_directory` points somewhere other than the EmuDeck save folder, that is your mismatch. Standalone emulators such as Dolphin, PCSX2, and PPSSPP keep their own config under `~/.var/app/` or `~/.config/`, and each has its own save path setting. Check the one you are actually launching.

A second check: confirm which emulator the Steam shortcut uses. In Desktop Mode, open Steam, right-click the game, choose Properties, and read the launch options. If the shortcut calls a standalone emulator while you have been syncing RetroArch's save folder, the files will never meet. This is the same class of problem covered in [EmuDeck Games Not Launching in Gaming Mode: Black Screen or Instant Return](/guides/steam-deck-emudeck-setup-emudeck-games-not-launching-gaming-mod-1794645845-1/), where the shortcut and the emulator disagree.

## Reproduce the failure on purpose

A controlled test beats guessing. Create a save you can identify, then watch whether it moves.

1. Launch one game, save to a new slot, and exit the emulator cleanly.
2. In Konsole, find the newest save file:

```bash
find ~/Emulation/saves -type f -mmin -10 -printf '%TY-%Tm-%Td %TH:%TM  %p\n' | sort
```

3. Note the exact path and timestamp.
4. Wait for the sync client to finish a cycle, then check the same relative path in the cloud folder on the other device.
5. If the file never appears, the sync client is not watching that directory. If it appears but with an older timestamp, you have a conflict, not a missing path.

For sync clients that keep logs, read the tail of the log after the test. The exact log location depends on the client, but the pattern to look for is a skipped or excluded path, or a permission error on the save file.

## Repair the sync chain in order

Fix one layer at a time and re-test after each change.

**1. Align the save path.** Point the emulator's save directory at the folder EmuDeck syncs, or point the sync client at the folder the emulator actually uses. Do not do both at once; pick one source of truth. If you are migrating an existing library, the empty-slot problem is covered in [EmuDeck Saves Not Migrating: Fix the Empty Slot](/guides/steam-deck-emudeck-setup-emudeck-migrate-saves-1794652246-2/).

**2. Fix permissions and space.** Save files must be readable and writable by your user. Check free space on the SD card and internal storage; a full card silently blocks writes. If the card itself is misbehaving, see [Steam Deck SD Card Not Detected: Diagnose Gaming Mode Mount Issues](/guides/steam-deck-emudeck-setup-steam-deck-sd-card-not-detected-1794652242-1/).

**3. Remove exclusions.** Open the sync client's settings and confirm the EmuDeck save folder is not excluded, and that no rule ignores `*.sav`, `*.srm`, or the emulator's save extension.

**4. Resolve conflicts deliberately.** If both devices have a save, compare timestamps and keep the newer one. Do not let the client merge blindly; copy the winner into place, then let it sync.

**5. Restart the sync client and the emulator.** Close the emulator fully before syncing. A running emulator can hold a save file open, and the client will skip a locked file.

## Verification pass condition

You are done when a save created on the Deck appears on the second device at the same relative path within one sync cycle, and a save created on the second device appears on the Deck. Check the timestamp and file size on both ends, not just the filename. If the file appears but the game does not load it, the emulator is reading a different path; return to the path check.

## Backup and rollback

Before any repair, copy the save tree:

```bash
mkdir -p ~/Emulation/saves-backup-$(date +%Y%m%d)
cp -a ~/Emulation/saves/. ~/Emulation/saves-backup-$(date +%Y%m%d)/
```

Keep that copy until the verification pass succeeds on both devices. If a repair makes things worse, restore the backup over the save folder, restart the sync client, and re-check the path settings. Do not delete the cloud copy until the local restore is confirmed.

![Steam ROM Manager parser preview on a Steam Deck](/images/service-detail-960.webp "Steam ROM Manager parser and shortcut check")

## FAQ

### Why does my cloud folder stay empty even though I saved in the game?

The emulator is writing to a directory the sync client does not watch. Check the emulator's save path setting and compare it with the synced folder. One of them is wrong, and the fix is to make them match.

### Why does the save appear on one device but not the other?

Either the sync client is not running on the second device, the folder is excluded there, or the second device has a conflicting file the client refuses to overwrite. Check the client status and the exclusion list first, then compare timestamps.

### Can I sync saves while the emulator is open?

Not reliably. A running emulator can lock the save file, and the client will skip it. Exit the emulator cleanly, let the sync finish, then relaunch.

### Does this affect save states as well as battery saves?

Yes, if save states are stored in a different folder. Check both the save file directory and the save state directory in the emulator config; they are often separate settings.

If your setup spans multiple devices, network shares, or a sync client you do not control, the [diagnostic kit](/diagnostic-kit/) walks through the path and permission checks in more depth. For a hands-on review of your configuration, you can [book a session](/#consult).
