FluJado 0.9.0-beta.18.26.40
Release date: 2026-12-30

We tried everything under New features, Improvements and Bug fixes ourselves, without hitting balls. The phone functions were tried with a simulated tablet.

### New features

- Smart Controls on your phone: open Full-screen Play in FluJado Remote and see GSPro live, tap in the image and type in its text fields, such as the course search.
- Choose a club from your own GSPro bag on your phone, or open Hole map, tap to aim and use Reset aim.
- Typing from your phone in GSPro, Pureplay, manydivots and ShotForge Classic.
- Live view and tapping also in Muni, ShotForge 2, Awesome Golf, Drills, Drills Web, GSV Island, Big Splash Golf and MaxBogey.
- Choosing a club on your phone in GSPro, Pureplay, manydivots, Muni, ShotForge 2, Drills, GSV Island, Big Splash Golf and MaxBogey. Hole map in the same simulators, except ShotForge 2 and Drills.
- Organise your dashboard with tile folders and add your own tiles for programs, websites and Windows functions.
- New simulator tiles: manydivots, GSV Island and Par By Design. In manydivots and GSV Island we checked starting and connecting with ProTee VX and Square Omni, in Par By Design with ProTee VX. We have not played a full round yet.
- Par By Design: one click on the tile opens the launcher, starts the game and connects ProTee VX through rela. Close all apps also closes the game.

### Improvements

- New look for FluJado Remote. Smart Controls opens in full screen, with Play, Club, Hole map and More around the live image.
- The live image is sharper on a tablet.
- GSPro comes to the front when you open or touch Full-screen Play.
- ShotForge 2.2 changed almost all of its keyboard shortcuts. FluJado now uses the new ones, and keeps the old ones for earlier ShotForge 2 versions. In ShotForge 2.2.1 we tried aim, reset aim, club up and down, putter, scorecard, flyover, hide HUD and concede.
- Every simulator tile now has its own picture and logo, on the dashboard and in Guided Setup. Pictures you chose yourself stay in place.
- When ProTee Labs asks about an update while it connects through rela, FluJado waits. After you choose Cancel, it continues by itself. We tried this in manydivots, Drills, MaxBogey and Par By Design.
- Menu and settings are grouped by purpose, with a search box.
- FluJado keeps one recovery copy after an update instead of collecting them.

### Bug fixes

- Guided Setup could refuse to save and say that your settings had changed. That is fixed.
- ProTee Labs could stop unexpectedly when you switched simulators or closed a tile while it was connected through rela. FluJado now closes ProTee Labs first. After closing a tile, it opens ProTee Labs again.

### Prepared, not yet tested by us

Please try these and tell us what you find.

- Typing in the other simulators, and tapping and typing in programs you added as your own tile.
- Simulator shortcuts from your phone. We tried some of them in most simulators, not all. In Pureplay we tried all eight.
- ProTee VX in GSV Island through ProTee Link, with ProTee Labs 1.11.24, 1.12.24 or newer. This does not need GSPro or rela. Not yet tested with real shots.
- All other launch monitor routes for manydivots, GSV Island and Big Splash Golf. FluJado shows the status of each route.
- Mulligan, map zoom, shot replay, green heat map, green grid and camera to ball in ShotForge 2.2. A mulligan needs a real shot, so we could not check it yet.
- Live image on a slow connection. Designed to switch to a smaller image when your PC or Wi-Fi is slow, and to try the sharp image again later.
- Par By Design in Smart Controls. FluJado selects the game window, but we have not seen it on a phone or tablet yet.
- Choosing Update instead of Cancel when ProTee Labs asks about an update.
- Remote Buttons: add, hide, edit and reorder the buttons on your phone.

### In development

- Marty Voice. It is not part of this version.

### Known limitations

- While Remote is on, FluJado keeps using part of your processor, even without a connected phone. On our test PC that was about half of one processor core or more. Turn Remote off when you do not use it.
- The trackpad on your phone can move the mouse in small jumps while FluJado is busy checking which programs are open.
- When you hold an aim button, your phone can briefly show "Shortcut blocked" although the aim is moving.
- When you start a simulator, FluJado can briefly say that it is closing another simulator that was not open.
- Club choice and Hole map are not available in every simulator. Some simulators show a standard bag because FluJado cannot read your own bag there.
- Club choice and Hole map expect the simulator's standard screen layout.
- Par By Design has no ready-made shortcut buttons, club choice or Hole map on your phone. In that game, ProTee VX needs rela. Launch monitors other than ProTee VX do not have a ready-made route yet.
- For other games, and when ProTee Link is not available, ProTee VX can go through rela. With ProTee Labs 1.12.24 or 1.12.25 that needs GSPro installed on the PC. FluJado starts the GSPro connector so that ProTee Labs opens its connection. Leave the connector open. We have not tested this route without GSPro.
- The standalone Uneekor connector may no longer be available to new users. FluJado does not include the connector itself. The routes for it stay in FluJado for anyone who already has it.
- Right after pairing, your phone can show "Controls paused" for a few seconds. It continues by itself.
- If ProTee Labs asks whether you want to update, a FluJado workflow waits for your answer. Your phone may only show that it is waiting. Look on the PC, bring ProTee Labs to the front and choose Update or Cancel.
- The ProTee Labs 1.12.25 beta sometimes does not accept the connection for ProTee VX. On rela routes FluJado then restarts Labs, up to two times. In our last tests Muni through rela connected in three of four starts, and one direct start of ShotForge 2 failed. If it fails, start the tile again.
- After you choose Cancel when ProTee Labs asks about an update, Awesome Golf with ProTee VX can stop with "ProTee Labs requires an update before connecting". Select Retry. That worked in our test.
- In manydivots, aiming to the right works, but your phone may not confirm it.
- In manydivots, Big Splash Golf and MaxBogey, Reset aim on the hole map does nothing. Tap the map again to aim somewhere else.
- In manydivots, FluJado sometimes cannot read the current club against a bright background, for example after you aim to the side. Your phone then says so and the club stays the same. Press Club up or Club down and try again.
- Your phone needs to pair again after FluJado or Remote restarts.
- Backup & Restore does not include your own Remote Buttons yet. A normal FluJado update keeps them.
- An update download that takes longer than two minutes stops. On a slow connection, download the installer from the release page and run it over your existing installation.
- If you uninstall FluJado and also delete all local data, the recovery copy of the last update can stay in %LOCALAPPDATA%, in a folder that starts with GolfSimHub-msi-recovery. You can delete that folder yourself after uninstalling.
- Guided Setup places new tiles at the front of your dashboard. You can change the order in Settings.

Windows Installer 0.9.2640
MSI size 67,551,232 bytes
SHA-256 2d9133636aa31d1f99acd88d709704fc0c0f202c49589b0d6a15aeb7607cd81c

[Download Windows MSI](https://raw.githubusercontent.com/simply3dprints/flujado-releases/v0.9.0-beta.18.26.40/downloads/FluJado-Golf-Sim-Hub-0.9.0-beta.18.26.40.msi)
