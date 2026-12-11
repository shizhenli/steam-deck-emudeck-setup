---
title: "EmuDeck Controller Not Working: When the Emulator Can't See Your Steam Deck Controls"
description: "Steam Deck controls work in Steam but not inside the emulator? Follow these targeted checks to diagnose why your controller isn't detected in EmuDeck."
seo_title: "EmuDeck Controller Not Working: When the Emulator Can't See Your Steam Deck Controls"
seo_description: "Steam Deck controls work in Steam but not inside the emulator? Follow these targeted checks to diagnose why your controller isn't detected in EmuDeck."
keywords:
  - "emudeck controller not working"
date: 2026-12-11T09:08:10+08:00
publishDate: 2026-12-11T09:08:10+08:00
draft: false
categories:
  - "Handheld Emulation"
category_slug: "handheld-emulation"
---

You're in Gaming Mode on your Steam Deck, EmuDeck is set up, your ROMs are ready, but when you launch an emulator, the Deck's built-in controls don't respond—even though they work fine in Steam. This is a classic **emudeck controller not working** symptom, and it usually points to a controller profile or input mapping issue rather than broken hardware.

![Steam ROM Manager parser preview on a Steam Deck](/images/service-detail-960.webp "Steam ROM Manager parser and shortcut check")

## Check the Emulator's Controller Settings

First, confirm the emulator is actually receiving input. Launch the emulator directly from Game Mode (not through a Steam shortcut) and open its controller configuration menu. Look for a "Detected Controllers" or "Input Devices" list. If the list is empty or shows "Keyboard" only, the emulator isn't seeing the Deck's gamepad. If it shows "Steam Virtual Gamepad" or "Xbox 360 Controller," the emulator sees it but may have the wrong mapping—check button assignments next.

## Verify Steam Input Profile

In Gaming Mode, open the game's properties (gear icon) and go to Controller settings. Ensure Steam Input is enabled. If it's disabled, the Deck's controls are passed raw, which some emulators don't handle well. Enable Steam Input and choose the "Gamepad with Mouse Trackpad" template. Relaunch the emulator and test the D-pad and face buttons in the emulator's input test screen. If they register, the issue is resolved.

## Test with a Simple Emulator

As a verification, launch a lightweight emulator like RetroArch and open its input settings. Press buttons on the Deck and watch for the input indicators to light up. If they do, the problem is isolated to the original emulator's config—recheck its controller plugin or reset to defaults.

## Rollback and Recovery

If changes make things worse, revert the Steam Input profile to "Default" and restart the Deck. You can also delete the emulator's config file (back it up first) to restore default controller detection. For persistent issues, [ask for help](/#consult) with your emulator name and what you observed in the detection list.
