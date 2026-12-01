---
title: "EmuDeck Controller Not Working: Isolate the Emulator Detection Step"
description: "Troubleshoot EmuDeck controller not working in Gaming Mode: isolate whether Steam Input, the emulator, or the shortcut is blocking detection, then verify with a clean test."
seo_title: "EmuDeck Controller Not Working: Fix Emulator Detection on Steam Deck"
seo_description: "Troubleshoot EmuDeck controller not working in Gaming Mode: isolate whether Steam Input, the emulator, or the shortcut is blocking detection, then verify with a clean test."
keywords:
  - "emudeck controller not working"
date: 2026-12-01T09:07:43+08:00
publishDate: 2026-12-01T09:07:43+08:00
draft: false
categories:
  - "Handheld Emulation"
category_slug: "handheld-emulation"
---

You are in Gaming Mode on your Steam Deck, EmuDeck is installed, your ROMs are ready, but inside the emulator the Deck controls do nothing even though they work in Steam menus. This is the classic **emudeck controller not working** symptom, and it almost always comes down to how the emulator receives input from Steam Input.

## Check the shortcut's controller layout

Open the game's shortcut in Gaming Mode, press the options button, and go to Controller Settings. Confirm the layout is set to Gamepad with Right Trackpad or a standard gamepad template, not a keyboard/mouse template. If it shows a keyboard layout, the emulator will see no controller. Change it to a gamepad template and launch again.

## Test inside the emulator's own settings

Once the emulator is open, go to its input configuration menu. If the emulator lists no detected controller, close it and return to Gaming Mode. Open Steam Settings, then Controller, and verify Steam Input is enabled for the shortcut. Disable and re-enable Steam Input for that shortcut, then relaunch. If the emulator now shows a detected pad, the issue was the per-shortcut input handoff.

## Verification test

Launch a single known-good ROM and press a face button on the Deck. If the emulator's input menu registers the press, detection is restored. If not, try a different emulator to confirm whether the fault is emulator-specific or system-wide.

## Rollback note

If changing layouts makes things worse, revert the shortcut's controller layout to the default template and restart the Deck before further changes. For guided diagnosis,

![Steam ROM Manager parser preview on a Steam Deck](/images/service-detail-960.webp "Steam ROM Manager parser and shortcut check")

[Ask for help](/#consult).
