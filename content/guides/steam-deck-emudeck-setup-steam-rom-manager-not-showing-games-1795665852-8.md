---
title: "Steam ROM Manager Sees Games But Gaming Mode Does Not: Fix the Missing Shortcuts"
description: "Steam ROM Manager parses your ROMs but no shortcuts appear in Gaming Mode? Follow these targeted checks to restore your shortcuts without losing your setup."
seo_title: "Steam ROM Manager Sees Games But Gaming Mode Does Not: Fix the Missing Shortcuts"
seo_description: "Steam ROM Manager parses your ROMs but no shortcuts appear in Gaming Mode? Follow these targeted checks to restore your shortcuts without losing your setup."
keywords:
  - "steam rom manager not showing games"
date: 2026-12-10T09:05:27+08:00
publishDate: 2026-12-10T09:05:27+08:00
draft: false
categories:
  - "Handheld Emulation"
category_slug: "handheld-emulation"
---

You are in Gaming Mode on your Steam Deck, EmuDeck has parsed your self-owned ROMs in Steam ROM Manager (SRM), but no game shortcuts appear in your library. This is a common **steam rom manager not showing games** symptom that usually points to a mismatch between SRM's output and Steam's shortcut database. Work through these checks in order.

![Steam ROM Manager parser preview on a Steam Deck](/images/service-detail-960.webp "Steam ROM Manager parser and shortcut check")

## Check 1: Confirm SRM Actually Saved Shortcuts

Open SRM and click the Save to Steam button. Watch for a confirmation message. If you see an error about Steam not running or a permissions issue, that is your failure point. Also verify that the correct Steam user account is active—SRM writes to the logged-in user's shortcuts file.

## Check 2: Verify the Shortcuts File Location

In Desktop Mode, navigate to ~/.steam/steam/userdata/[your SteamID]/config/shortcuts.vdf. Check the file's modified timestamp. If it has not changed after saving in SRM, SRM is not writing to the right profile. Compare the SteamID folder with the one Steam is currently using.

## Check 3: Restart Steam Completely

Fully exit Steam (Steam menu > Exit) and relaunch it. Then switch back to Gaming Mode. Shortcuts often appear only after a full Steam restart, not just a mode switch.

## Verification Test

After restarting, open your Steam library and filter by the emulator category or search for one ROM's title. If the shortcut appears, launch it once to confirm it works. If it still does not appear, return to Desktop Mode and re-check the shortcuts.vdf timestamp.

## Rollback and Recovery

Before making further changes, back up shortcuts.vdf. If you accidentally clear your shortcuts, restore the backup file and restart Steam. If the issue persists after these steps, [ask for help](/#consult) with your SRM log and SteamID folder details.
