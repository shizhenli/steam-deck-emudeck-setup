---
title: "Steam ROM Manager Not Showing Games: When SRM Parses but Gaming Mode Stays Empty"
description: "SRM parses your ROMs but no shortcuts appear in Gaming Mode? Follow this controlled diagnosis to fix steam rom manager not showing games on Steam Deck."
seo_title: "Steam ROM Manager Not Showing Games: When SRM Parses but Gaming Mode Stays Empty"
seo_description: "SRM parses your ROMs but no shortcuts appear in Gaming Mode? Follow this controlled diagnosis to fix steam rom manager not showing games on Steam Deck."
keywords:
  - "steam rom manager not showing games"
date: 2026-11-30T09:07:27+08:00
publishDate: 2026-11-30T09:07:27+08:00
draft: false
categories:
  - "Handheld Emulation"
category_slug: "handheld-emulation"
---

You are in Gaming Mode with EmuDeck, SRM lists your ROMs, but no shortcuts appear in your library.  

## Check the SRM save step
Open Steam ROM Manager and click Preview. Confirm your games appear under the correct parser. Then click Save to Steam. Watch for a green success message. If it says "0 shortcuts added" or shows an error, the problem is in SRM's write step, not Gaming Mode. This is the most common cause of **steam rom manager not showing games** after a successful parse.

## Verify Steam's shortcut file
In Desktop Mode, open the file manager and go to `/home/deck/.local/share/Steam/userdata/<your ID>/config/`. Check that `shortcuts.vdf` exists and its modified time matches your last Save. If it is missing or old, SRM did not write it. Restart SRM, re-run the parser, and Save again.

## Check Gaming Mode refresh
Return to Gaming Mode. If shortcuts still do not appear, restart the Deck once. Steam rebuilds its library on boot. After restart, open the Library and filter by All or Non-Steam. If your ROMs now appear, the issue was a stale library cache.

## Verification test
Launch one shortcut. If it opens the emulator with the correct ROM, the fix is complete. If it fails, note the exact error before changing anything else.

## Rollback note
If you edited `shortcuts.vdf` manually, restore the backup you made before testing. If you did not make one, remove the broken shortcuts in SRM and re-save from a clean parser state.

If these checks do not restore your shortcuts, [ask for help](/#consult) with your SRM save log and the modified time of `shortcuts.vdf`.

![Steam ROM Manager parser preview on a Steam Deck](/images/service-detail-960.webp "Steam ROM Manager parser and shortcut check")
