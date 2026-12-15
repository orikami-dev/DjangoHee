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

Everything stays on your phone: nothing is uploaded.

## Resume points

After each save the game makes, DjangoHee keeps a copy of your saves with a picture of the game at
that moment (at most one every 2 minutes, the 10 most recent). They are listed under **Play**: tap one
to continue from there. Your current saves are kept aside first.

## Settings

The left menu holds six colour palettes (they also colour the in-game menu and the home screen icon),
light, dark or automatic mode, the app language (French or English) and the game language, updates,
reinstalling the game, changing the keys and sharing the log.

The in-game menu has graphics settings, saved at once: internal resolution (100, 75 or 50 % or
dynamic), upscaler (FSR 1, SGSR or smooth), SMAA, frame generation (30 to 60 fps, from the next
launch) and forced texture filtering. A finger placed outside the touch controls touches the game's
own touchscreen.

## Updates

DjangoHee checks this repository's releases and offers new versions of the app from its menu.
Releases contain the APK only.

## Requirements

- Android phone with an ARM64 processor and Vulkan support (Adreno 740 or later recommended).
- About 6.5 GB of free storage.

## Legal

DjangoHee is not affiliated with or endorsed by Nintendo. Super Mario Party Jamboree is a trademark
of Nintendo. Do not ask for game files or keys: they will never be shared here.
