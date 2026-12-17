---
title: "Steam ROM Manager Sees Games but Gaming Mode Does Not: Fix the Shortcut Gap"
description: "Steam ROM Manager parses your ROMs but no shortcuts appear in Gaming Mode. Follow these checks to fix the steam rom manager not showing games issue on Steam Deck."
seo_title: "Steam ROM Manager Not Showing Games in Gaming Mode: Shortcut Fix"
seo_description: "Steam ROM Manager parses your ROMs but no shortcuts appear in Gaming Mode. Follow these checks to fix the steam rom manager not showing games issue on Steam Deck."
keywords:
  - "steam rom manager not showing games"
date: 2026-12-17T09:08:08+08:00
publishDate: 2026-12-17T09:08:08+08:00
draft: false
categories:
  - "Handheld Emulation"
category_slug: "handheld-emulation"
---

You are in Gaming Mode on your Steam Deck, Steam ROM Manager (SRM) shows your parsed ROMs, but no shortcuts appear in your library. This is a common **steam rom manager not showing games** problem, and it usually means SRM saved the shortcuts but Steam did not refresh them.

## Check the Save and Steam Restart

Open SRM and click Save to Steam. Watch for a success message. If it says no changes, your parsers may be disabled. Then fully exit Steam: press the Steam button, choose Power, then Restart. A simple sleep or quick resume will not reload shortcuts. After reboot, check your library under the non-Steam tab.

## Verify Shortcut File and Parser Output

In Desktop Mode, open the file manager and go to /home/deck/.steam/steam/userdata/[your ID]/config. Look for shortcuts.vdf and check its modified time. If it is old, SRM did not write. Also, in SRM, confirm each parser has a green check and the ROM path is correct. A parser that sees games but has no enabled entries will produce zero shortcuts.

## Verification Test

After restart, open Gaming Mode and filter by the non-Steam category. If your ROMs appear, the fix worked. If not, run SRM again and note any error. As a rollback, delete the shortcuts you added in SRM and re-save, or restore a backup of shortcuts.vdf from before your last change.

![Steam ROM Manager parser preview on a Steam Deck](/images/service-detail-960.webp "Steam ROM Manager parser and shortcut check")

If shortcuts still do not appear, [Ask for help](/#consult) with your SRM log and shortcuts.vdf details.
