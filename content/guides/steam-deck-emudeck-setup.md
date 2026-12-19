---
title: "Steam ROM Manager Not Showing Games: Fix Missing Steam Shortcuts"
description: "Diagnose why Steam ROM Manager detects a game but adds no Steam shortcut: parser output, save path, Steam restart, and rollback steps."
seo_title: "Steam ROM Manager Not Showing Games: Shortcut Save Fix"
seo_description: "Diagnose why Steam ROM Manager detects a game but adds no Steam shortcut: parser output, save path, Steam restart, and rollback steps."
keywords:
  - "steam rom manager not showing games"
date: "2026-11-13"
publishDate: "2026-11-13"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Handheld Emulation"
category_slug: "handheld-emulation"
---

Steam ROM Manager can finish a scan, list your ROMs in the preview, and still leave Gaming Mode with nothing new. The most common root cause is that the parser output was never saved to Steam's shortcut file, or it was saved to a path Steam is not reading because the profile or library changed.

This guide treats **steam rom manager not showing games** as a save-and-verification problem first, not a scanning problem. You will confirm what the parser produced, where it wrote it, and whether Steam actually reloaded it.

## Quick triage: match the signal to the cause

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Preview lists games, but no shortcuts appear after Save | Output not saved, or Steam not restarted | Check `shortcuts.vdf` modification time |
| Shortcuts appear in Desktop Mode only | Steam client restarted in the wrong session or profile | Confirm the same Steam account and library |
| Only some systems are missing | Parser disabled or ROM path not matched | Enable the parser and check its glob pattern |
| Shortcuts vanish after an EmuDeck update | Steam reset or overwrote the shortcut file | Compare backup and current `shortcuts.vdf` |
| Games appear but launch to a black screen | Shortcut exists; launch arguments or emulator path wrong | Verify the shortcut's target and start directory |
| SD card games missing entirely | Card not mounted where the parser expects it | Check the mount path before rescanning |

## Confirm what the parser actually produced

Open Steam ROM Manager from Desktop Mode. Run the parser for one system only, then look at the preview pane before touching Save. If the preview is empty, the problem is upstream: the ROM directory is wrong, the parser is disabled, or the file extensions do not match. If the preview is populated, the problem is downstream: saving, Steam's shortcut file, or the Steam session.

Check the parser configuration directly. Steam ROM Manager stores its settings under your home directory:

```bash
ls -la ~/.config/steam-rom-manager/userData/
cat ~/.config/steam-rom-manager/userData/userConfigurations.json | head -60
```

Look for the ROM directory paths and the enabled flag for each parser. A parser with `"enabled": false` will never emit shortcuts, even if the preview looks correct for other systems.

Next, confirm the shortcut file Steam reads. On a standard Steam Deck install it lives here:

```bash
ls -la ~/.steam/steam/userdata/*/config/shortcuts.vdf
stat ~/.steam/steam/userdata/*/config/shortcuts.vdf
```

The modification timestamp should update within seconds of pressing Save in Steam ROM Manager. If it does not, the save step failed silently. If there are multiple numeric userdata folders, identify which one belongs to the account you actually use in Gaming Mode; writing to the wrong profile produces shortcuts that never appear.

## Check the Steam session and library state

Steam ROM Manager writes shortcuts, but Steam must reload them. A full restart of the Steam client is required; switching between Desktop and Gaming Mode is not always enough. Quit Steam completely from the tray or menu, then relaunch it. On a Deck, a reboot is the cleanest test because it restarts both the client and the Gaming Mode session.

Also confirm the library filter. In Gaming Mode, open the library and check that the filter is set to show all games, not just installed titles. Shortcuts created by Steam ROM Manager are non-Steam entries; a filter that hides non-Steam games will make a successful save look like a failure.

If the shortcuts exist in Desktop Mode but not Gaming Mode, the profile or library is the usual culprit. Sign out and back into the same account, and verify the library path has not moved to an SD card that is no longer mounted. A card that dropped out of its mount point will make the parser's saved paths invalid, and Steam may hide entries it cannot resolve. The guide on [Steam Deck SD card not detected](/guides/steam-deck-emudeck-setup-steam-deck-sd-card-not-detected-1794652242-1/) covers the mount checks in detail.

## Repair steps that preserve your existing setup

Work in this order and stop as soon as the verification pass condition is met.

1. Back up the shortcut file before changing anything:

```bash
cp ~/.steam/steam/userdata/*/config/shortcuts.vdf ~/shortcuts.vdf.bak
```

2. In Steam ROM Manager, enable only the parser you are testing, set its ROM directory to the exact mounted path, and run the preview.
3. Press Save once. Recheck the timestamp on `shortcuts.vdf`.
4. Fully quit and relaunch Steam, or reboot the Deck.
5. Open Gaming Mode, clear the library filter, and search for one known game title.

If the shortcut appears but the game fails to start, the parser and save path are fine and the problem has moved to launch arguments. Use the [EmuDeck games not launching in Gaming Mode](/guides/steam-deck-emudeck-setup-emudeck-games-not-launching-gaming-mod-1794645845-1/) guide for that stage.

Verification pass condition: after one Save and one full Steam restart, the test game appears in Gaming Mode under the expected system category, and its shortcut properties show a valid target path and start directory. If that condition is not met, do not keep rescanning; move to the rollback and isolation steps below.

## Rollback and isolation

If a save makes things worse, restore the backup and restart Steam:

```bash
cp ~/shortcuts.vdf.bak ~/.steam/steam/userdata/*/config/shortcuts.vdf
```

Then isolate the failure. Test one parser with one ROM directory. If that works, add parsers one at a time. If it fails, check whether the parser's output path points to a directory that no longer exists, and whether the Steam userdata folder changed after a profile switch. For environments with multiple libraries, external drives, or shared accounts, the [diagnostic kit](/diagnostic-kit/) provides a structured way to capture the state before making further changes.

Keep the backup until you have launched at least one game from a new shortcut. If you later need help interpreting the logs or the shortcut file, you can [request a review](/#consult) with the backup and the parser configuration attached.

## FAQ

### Why does Steam ROM Manager show games in the preview but add no shortcuts?

The preview is generated in memory; shortcuts only exist after a successful Save writes to `shortcuts.vdf`. If the file timestamp does not change, the save failed or wrote to a different Steam profile. Check the userdata folder and restart Steam fully.

### Where does Steam ROM Manager save shortcuts on a Steam Deck?

It writes to `~/.steam/steam/userdata/<account-id>/config/shortcuts.vdf`. If more than one numeric folder exists, confirm which account is active in Gaming Mode before saving.

### Do I need to restart Steam after adding shortcuts?

Yes. Steam reads the shortcut file at startup. Switching modes may not reload it reliably, so quit the client completely or reboot the Deck before checking Gaming Mode.

### Why do shortcuts appear in Desktop Mode but not Gaming Mode?

Usually a library filter hiding non-Steam games, a different Steam account, or a library path on a card that is no longer mounted. Clear the filter, confirm the account, and verify the mount path before rescanning.

![Steam ROM Manager parser preview on a Steam Deck](/images/service-detail-960.webp "Steam ROM Manager parser and shortcut check")

If the parser list itself is incomplete, see [Steam ROM Manager parsers missing](/guides/steam-deck-emudeck-setup-steam-rom-manager-parsers-missing-1794652253-4/) before changing shortcut settings.
