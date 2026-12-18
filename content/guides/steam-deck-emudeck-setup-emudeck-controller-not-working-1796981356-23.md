---
title: "EmuDeck Controller Not Working: Fix the Emulator Detection Step When Deck Controls Work in Steam"
description: "Steam Deck controls work in Steam but not inside the emulator? Follow these checks to fix the EmuDeck controller detection step in Gaming Mode."
seo_title: "EmuDeck Controller Not Working: Fix Emulator Detection in Gaming Mode"
seo_description: "Steam Deck controls work in Steam but not inside the emulator? Follow these checks to fix the EmuDeck controller detection step in Gaming Mode."
keywords:
  - "emudeck controller not working"
date: 2026-12-18T09:08:10+08:00
publishDate: 2026-12-18T09:08:10+08:00
draft: false
categories:
  - "Handheld Emulation"
category_slug: "handheld-emulation"
---

## Troubleshooting

You are in Gaming Mode on your Steam Deck, EmuDeck is installed, your own ROMs are ready, but at the emulator detection step the controller is not detected even though the Deck controls work in Steam. Start by confirming which input layer the emulator expects. In Gaming Mode, open the emulator directly from its Steam shortcut, not from Desktop Mode. Once the emulator window is focused, press a face button and check the emulator's controller settings page. If no device appears, the emulator is likely reading raw input while Steam Input is translating the Deck controls into a virtual gamepad. Open the Steam overlay with the Quick Access button, go to Controller settings, and check the layout assigned to that shortcut. If it shows a keyboard and mouse template, switch it to a gamepad template and relaunch the emulator. Next, verify the emulator's own input API: in RetroArch, open Settings, Input, and confirm the port is set to the correct pad; in Dolphin or PCSX2, check that the controller profile is not empty. A useful verification test is to launch a game and press Start; if the emulator menu responds but gameplay does not, the mapping is partial and needs the gamepad template reapplied. If changes make things worse, roll back by resetting the shortcut's controller layout to default in Steam and relaunching, which restores the previous working state. If the emulator still reports no controller after these checks, [Ask for help](/#consult) with your emulator name and the exact settings screen. This targeted fix resolves the common **emudeck controller not working** case where Steam sees input but the emulator does not.

![Steam ROM Manager parser preview on a Steam Deck](/images/service-detail-960.webp "Steam ROM Manager parser and shortcut check")
