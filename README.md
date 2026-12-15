# DjangoHee

DjangoHee is an Android launcher dedicated to **Super Mario Party Jamboree** (Nintendo Switch).
It runs the game natively on ARM64 Android phones, from your own legally dumped copy.
Its mascot, a chubby black cat in a cap, guides you through the installation.

> DjangoHee ships no game file, no key and no Nintendo code. You need your own Switch, your own copy
> of the game and your own keys.

## How it works

DjangoHee makes a `DjangoHee` folder at the root of your phone (it asks for "All files access" once),
with `keys`, `dump`, `logs` and `saves` inside. Drop your files in `keys` and `dump`: DjangoHee finds
them by itself as soon as they are there. You can also pick the files by hand.

1. **Keys**: put your `prod.keys` file in `DjangoHee/keys`. DjangoHee checks that it opens the game.
2. **Base game**: put your dump of Super Mario Party Jamboree 1.0.0 (NSP or XCI) in `DjangoHee/dump`.
   DjangoHee checks that it is the right game and version; the dump is read in place, never copied.
3. **Game update (optional)**: put the 2.3.0 update next to it. DjangoHee installs the game as 2.3.0;
   your saves are kept.
4. **Preparation**: DjangoHee extracts and prepares the game on the phone (about 6.5 GB of free space
   needed), then the **Play** button appears.

The game's logs and crash reports land in `DjangoHee/logs`, and the save copies made from the in-game
menu in `DjangoHee/saves`.

After each game save, DjangoHee keeps a copy of your saves with a picture of the game. The last 10
are listed under **Play** as save copies (the oldest are replaced): tap one to go back to that save,
even after a crash. The game starts at its title screen, then continues from it.

Everything stays on your phone: nothing is uploaded.

## Settings

The left menu holds six colour palettes (they also colour the in-game menu and the home screen icon),
light, dark or automatic mode, the language of the app and of the game, updates, reinstalling the game,
changing the keys and sharing the log.

In the game, the side menu also holds the graphics settings (internal resolution, FSR 1 or SGSR
upscaling, SMAA, frame generation, texture filtering), the touch controls and the game's touchscreen.
The app and the menus are in French or English.

## Updates

DjangoHee checks this repository's releases and offers new versions of the app from its menu.
Releases contain the APK only.

## Requirements

- Android phone with an ARM64 processor and Vulkan support (Adreno 740 or later recommended).
- About 6.5 GB of free storage.

## Legal

DjangoHee is not affiliated with or endorsed by Nintendo. Super Mario Party Jamboree is a trademark
of Nintendo. Do not ask for game files or keys: they will never be shared here.
