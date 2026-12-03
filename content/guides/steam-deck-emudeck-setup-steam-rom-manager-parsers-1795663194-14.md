---
title: "Steam ROM Manager Parsers Not Creating Gaming Mode Shortcuts"
description: "Steam Deck Gaming Mode shows no shortcuts after Steam ROM Manager parses games. Follow these checks to fix parser output and restore shortcuts."
seo_title: "Steam ROM Manager Parsers: Fix Missing Gaming Mode Shortcuts"
seo_description: "Steam Deck Gaming Mode shows no shortcuts after Steam ROM Manager parses games. Follow these checks to fix parser output and restore shortcuts."
keywords:
  - "steam rom manager parsers"
date: 2026-12-03T09:07:48+08:00
publishDate: 2026-12-03T09:07:48+08:00
draft: false
categories:
  - "Handheld Emulation"
category_slug: "handheld-emulation"
---

You are in Gaming Mode on your Steam Deck, EmuDeck is set up, and Steam ROM Manager shows your ROMs, but no shortcuts appear in your library.

## Check parser output and save

Open Steam ROM Manager and click the Parsers tab. Confirm the parsers you need are enabled and that each points to the correct ROM folder. Click Preview; if games appear, the parsers are reading files. Then click Save to Steam. If the Save button is greyed out or no confirmation appears, the parsers are not producing shortcuts. Return to the Parsers tab, toggle the failing parser off and on, then Preview and Save again. This forces the **steam rom manager parsers** to rebuild their output.

## Verify shortcut creation

After saving, switch to Desktop Mode and open Steam. Check the library for a new category or the non-Steam section. If shortcuts exist there but not in Gaming Mode, the issue is display, not parsing. Restart the Steam client from the Steam menu, then return to Gaming Mode. If shortcuts still do not appear, open Steam ROM Manager and confirm the parser's executable and ROM directory paths are not empty.

## Verification test

Add one ROM manually through Steam's Add a Non-Steam Game option. If it appears in Gaming Mode, your parser output is the problem. Remove the manual entry afterward.

## Rollback and recovery

Before changing parser settings, note your current configuration. If shortcuts disappear entirely after a change, disable the edited parser, save, and re-enable it to restore the previous state. For guided diagnosis,

![Steam ROM Manager parser preview on a Steam Deck](/images/service-detail-960.webp "Steam ROM Manager parser and shortcut check")

[Ask for help](/#consult).
