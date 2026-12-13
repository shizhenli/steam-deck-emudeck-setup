---
title: "Steam ROM Manager Sees Games but Gaming Mode Doesn't: Fix the Shortcut Sync Gap"
description: "Steam ROM Manager parses your ROMs but no shortcuts appear in Gaming Mode. Diagnose the shortcut sync failure with a saved parser, a verification test, and a safe rollback."
seo_title: "Steam ROM Manager Sees Games but Gaming Mode Doesn't: Fix the Shortcut Sync Gap"
seo_description: "Steam ROM Manager parses your ROMs but no shortcuts appear in Gaming Mode. Diagnose the shortcut sync failure with a saved parser, a verification test, and a safe rollback."
keywords:
  - "steam rom manager not showing games"
date: 2026-12-13T11:07:37+08:00
publishDate: 2026-12-13T11:07:37+08:00
draft: false
categories:
  - "Handheld Emulation"
category_slug: "handheld-emulation"
---

You are in Gaming Mode on your Steam Deck, Steam ROM Manager shows your parsed ROMs, but no shortcuts appear in your library.

![Steam ROM Manager parser preview on a Steam Deck](/images/service-detail-960.webp "Steam ROM Manager parser and shortcut check")

## Confirm the parser actually saved
Open Steam ROM Manager and check that your saved parser configuration is the one selected, not a default or unsaved draft. Click Save to Steam if you have not done so after the last parser change. Then look at the preview list: if it is populated but the save button was never pressed, Gaming Mode will stay empty. Exact result to expect: after saving, SRM reports shortcuts added or updated. If it reports zero changes, the parser is not targeting your ROM folder correctly.

## Check the shortcut handoff
Fully close SRM, then restart Steam from the power menu. In Desktop Mode, open Steam and look under the non-Steam tab for your emulator entries. If they are present there but absent in Gaming Mode, the issue is the shortcut sync, not the parser. This is the common **steam rom manager not showing games** gap between parsing and library display.

## Verification test
Return to Gaming Mode and open your library with the non-Steam filter enabled. Launch one shortcut. If it appears and starts, the sync is restored. If the library is still empty, note whether the non-Steam tab in Desktop Mode also lost the entries, which points to a save failure rather than a display filter.

## Rollback note
Before changing parser settings, export or note your current SRM configuration. If a parser edit makes things worse, restore the previous parser and re-save, then restart Steam again.

If the shortcuts still do not appear after a restart, [Ask for help](/#consult) with your parser name and the exact save message.
