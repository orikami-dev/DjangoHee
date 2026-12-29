<p align="center">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="images/hero.png">
    <img src="images/hero.webp" alt="DjangoHee: Django, the black cat in a red cap. Superstars and Jamboree, on your phone and on your PC" width="820">
  </picture>
</p>

<p align="center">
  <a href="https://github.com/orikami-dev/DjangoHee/releases/latest"><img src="images/get-android.png" alt="Android: get the APK" width="268"></a>
  <a href="https://github.com/orikami-dev/DjangoHee/releases/tag/djangohee-pc-v1.0.1"><img src="images/get-windows.png" alt="Windows: get the ZIP" width="268"></a>
</p>

DjangoHee plays **Super Mario Party Jamboree** and **Mario Party Superstars** on your phone and on your PC. Both are rebuilt on your own
device from your own copy: real programs, not a console being emulated. Django, a chubby black cat in a cap, walks you through it.

> [!IMPORTANT]
> DjangoHee ships no game file, no key and no Nintendo code. You need your own Switch, your own copy of the game and your own keys.

<p align="center"><img src="images/devices.png" alt="The home of DjangoHee in a window on a PC and on a phone: the two games in one golden frame" width="820"></p>

## What you get

| | |
|:-:|---|
| <img src="images/tile-games.png" width="52" alt=""> | **Two games, one home.** Pick a side, press play. Each game shows its own picture and plays its own title music, read from your copy. |
| <img src="images/tile-players.png" width="52" alt=""> | **Up to four players**, a controller each. The games show the buttons of the controller in each player's hands: Xbox, PlayStation or Switch. |
| <img src="images/tile-saves.png" width="52" alt=""> | **Go back in time.** Every save is kept with a picture of the game. The last ten are one press away, and a save from your Switch can come in. |
| <img src="images/tile-picture.png" width="52" alt=""> | **Your picture.** Resolution, upscaling, smoother edges: presets for every device, up to 4K on a PC. |
| <img src="images/tile-speed.png" width="52" alt=""> | **Double speed** when the computers take their time: L3 and R3 together. |
| <img src="images/tile-cheats.png" width="52" alt=""> | **Cheats for solo games**, and everything unlocked at once if you like. |

## What you need

| | Android | Windows |
|---|---|---|
| **System** | Android 11 or later, 64-bit | Windows 10 or 11, 64-bit |
| **Chip** | see the table below | a graphics card with Vulkan 1.3 and an up-to-date driver |
| **Memory** | 8 GB | 16 GB |
| **Free space** | Jamboree 6.5 GB, Superstars 3.5 GB | about 15 GB for both |
| **Jamboree** | your dump of 1.0.0 (NSP or XCI), and its 2.3.0 update if you have it | the same |
| **Superstars** | your dump of 1.0.0, and its 1.1.1 update if you have it | the same |
| **Keys** | your own `prod.keys` | the same |

Jamboree 2.4.0 isn't supported yet.

**Which phones?**

| Graphics chip | State |
|---|---|
| Adreno 740 and newer (Snapdragon 8 Gen 2 and up) | played at length on two chips, smooth |
| Mali-G77 (2020), Android 12 or later | both games run; choose the Performance preset (Saver before 1.6.1; Jamboree's busiest board: about 28 pictures a second) |
| Adreno 650 to 730 (2020 to 2022), other Mali chips of 2020 and later | should run with the free driver DjangoHee brings along; not tried yet, tell us |

**Which PCs?** Tried on one so far: Ryzen 5 5600XT, GeForce RTX 3060 Ti, 32 GB, both games at about 60 pictures a second. AMD and Intel graphics
cards haven't been tried yet: tell us how it goes.

## Install

<details open>
<summary><b>On Android</b></summary>

<br>
<p align="center"><img src="images/android-steps.png" alt="Three pages on a phone: the home, the steps for Jamboree, Django's menu" width="780"></p>

1. Install the APK and open DjangoHee. It asks once for access to your files and makes a `DjangoHee` folder on your phone.
2. Tap a game. Put `prod.keys` in `DjangoHee/keys`, your dump and its update in `DjangoHee/dump`: Django finds them by himself. Picking the files by hand works too.
3. Wait for the preparation, once for each game. **Play**.

Later, a shortcut on your phone's home screen can open a game directly (in the game's **Settings**).
</details>

<details>
<summary><b>On Windows</b></summary>

<br>
<p align="center"><img src="images/pc-install.png" alt="The three steps of the installation on a PC: your keys, your game, the preparation" width="780"></p>

1. Unpack the ZIP where you keep your games, not in `Program Files`: DjangoHee writes beside itself.
2. Open `DjangoHee.exe`. Windows may say it doesn't know the program, which isn't signed: **More info**, then **Run anyway**.
3. Choose a game, then **Install**. Drop `prod.keys` on the window, then your game with its update, and press **Prepare**: about ten minutes, once.
4. **Play**. F1 opens the menu while you play; a desktop shortcut can open a game directly.
</details>

## Good to know

<details>
<summary><b>Saves</b></summary>

After each save of the game, DjangoHee keeps a copy with a picture and the turn. The last ten are behind the game's **Saves** button: choose one to go back to
it, even after a crash. On Android, a copy can be shared as a ZIP and brought back.

To bring your progress from a Switch, import a JKSV or Checkpoint ZIP, or the main file alone: `bqSaveData` for Jamboree, `hs_save_data` for Superstars.
</details>

<details>
<summary><b>Controllers and friends</b></summary>

<p align="center"><img src="images/pc-settings.png" alt="The settings on a PC: the picture on one side, each player's controller on the other" width="780"></p>

Buttons are recognised by themselves. If one is taken for another, each player picks their own in the in-game menu, and can choose to confirm
with the bottom button; the choice stays with the controller. On Windows, F1 also shows your controller, drawn and
live, to try its buttons. Android also has touch controls; on Windows the keyboard can be a player.
Jamboree's motion minigames need a controller with motion sensors on Windows (Joy-Con, Switch Pro Controller, DualShock 4, DualSense).

There is no online play: both games go through Nintendo's own service for it.
</details>

<details>
<summary><b>Make it yours</b></summary>

<p align="center"><img src="images/pc-menu.png" alt="Django's menu on a PC, in blue: colours, your name, the language, sounds, Django in 3D or in 2D, updates and help" width="780"></p>

Tap Django: his menu holds six colours (his cap follows), a dark or a light page, the name the games give you, and the language, English,
French, Spanish, German or Italian. The games have their own language, in their settings.
</details>

<details>
<summary><b>Cheats</b></summary>

For solo games only: more dice, coins at the maximum, and one-off boosts from the in-game menu. **Unlock everything** writes the game's own unlocks
into your save while the game is closed; your save from before is kept as a copy.
</details>

<details>
<summary><b>Something is wrong?</b></summary>

- **Slow?** In the game's settings, on Android choose the **Performance** preset (Saver before 1.6.1), or try the other **Graphics driver**;
  on Windows lower **Picture detail**.
- **It closed by itself?** Open DjangoHee again: Django offers to share the log. Logs hold no key and no game file.
- Windows: entering a board can stop the picture for about a third of a second, while the game loads it.
- Windows: the processor's temperature only shows while MSI Afterburner is running. Some phones hide theirs from apps.
</details>

Everything stays on your device: nothing is uploaded. DjangoHee only looks here for its own updates.

## Made with

- Windows: [SuperstarsRecomp](https://github.com/Buguinha0202/SuperstarsRecomp) (MIT), AMD FidelityFX Super Resolution 3.1 (MIT), Ryubing's shader translator (MIT), SDL3 (zlib).
- Android: Mesa's Turnip and PanVK drivers (MIT), libadrenotools (BSD 2-Clause), ZXing (Apache 2.0).
- Both: the Fredoka and Lilita One fonts (SIL Open Font License 1.1). Django's voice is in the public domain (CC0).

The licences are in the app and in the ZIP.

DjangoHee is not affiliated with or endorsed by Nintendo. Super Mario Party Jamboree and Mario Party Superstars are trademarks of Nintendo.
Do not ask for game files or keys: they will never be shared here.
