---
title: "Steam ROM Manager Not Showing Games: When Parsed ROMs Never Reach Gaming Mode"
description: "Parsed ROMs in Steam ROM Manager but no shortcuts in Gaming Mode? Follow these checks to diagnose the missing handoff and restore your library."
seo_title: "Steam ROM Manager Not Showing Games: When Parsed ROMs Never Reach Gaming Mode"
seo_description: "Parsed ROMs in Steam ROM Manager but no shortcuts in Gaming Mode? Follow these checks to diagnose the missing handoff and restore your library."
keywords:
  - "steam rom manager not showing games"
date: 2026-12-05T11:07:30+08:00
publishDate: 2026-12-05T11:07:30+08:00
draft: false
categories:
  - "Handheld Emulation"
category_slug: "handheld-emulation"
---

You are in Gaming Mode on your Steam Deck, EmuDeck has parsed your self-owned ROMs in Steam ROM Manager, but no game shortcuts appear in your library. This is a handoff failure between SRM and Steam, not a parsing problem.

## Check the SRM Save Step

Open Steam ROM Manager and click Preview. If games appear, click Save to Steam. Watch for a confirmation or error toast. If no toast appears, the save did not complete. Close SRM fully, reopen it, and repeat. A successful save usually shows a brief success message and may restart Steam.

## Verify the Shortcut File

In Desktop Mode, open the file manager and go to `/home/deck/.steam/steam/userdata/<your_user_id>/config/`. Look for `shortcuts.vdf`. Check its modified time: it should match your last save attempt. If the file is missing or its timestamp is old, SRM never wrote the shortcuts. Ensure SRM is running with the correct user permissions and that no antivirus or sync tool is locking the file.

## Confirm Steam Restart

After saving, Steam must reload the shortcuts file. In Gaming Mode, fully shut down and restart the Deck. Then check your library again. If shortcuts still do not appear, the issue is likely a stale Steam cache. In Desktop Mode, exit Steam, rename `shortcuts.vdf` to `shortcuts.vdf.bak`, restart Steam, and re-save from SRM. This is your rollback point: restore the backup if needed.

## Verification Test

Add a single known ROM through SRM, save, restart Steam, and look for it in Gaming Mode. If it appears, repeat for the full set. If not, the problem is systemic—likely permissions or a corrupted Steam config.

![Steam ROM Manager parser preview on a Steam Deck](/images/service-detail-960.webp "Steam ROM Manager parser and shortcut check")

If these steps do not resolve **steam rom manager not showing games**, [ask for help](/#consult) with your logs for a controlled diagnosis.
