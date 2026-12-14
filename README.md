# DjangoHee

DjangoHee is an Android launcher dedicated to **Super Mario Party Jamboree** (Nintendo Switch).
It runs the game natively on ARM64 Android phones, from your own legally dumped copy.
Its mascot, a chubby black cat in a cap, guides you through the installation.

> DjangoHee ships no game file, no key and no Nintendo code. You need your own Switch, your own copy
> of the game and your own keys.

## How it works

1. **Keys**: DjangoHee asks for your `prod.keys` file and checks that it opens the game.
2. **Base game**: DjangoHee asks for your dump of Super Mario Party Jamboree 1.0.0 (NSP or XCI) and
   checks that it is the right game and version. The dump is read in place, never copied.
3. **Game update (optional)**: the update step will open when the engine supports it.
4. **Preparation**: DjangoHee extracts and prepares the game on the phone (about 6.5 GB of free space
   needed), then the **Play** button appears.

Everything stays on your phone: nothing is uploaded.

## Settings

The left menu holds six colour palettes (they also colour the in-game menu and the home screen icon),
light, dark or automatic mode, updates, reinstalling the game, changing the keys and sharing the log.

## Updates

DjangoHee checks this repository's releases and offers new versions of the app from its menu.
Releases contain the APK only.

## Requirements

- Android phone with an ARM64 processor and Vulkan support (Adreno 740 or later recommended).
- About 6.5 GB of free storage.

## Legal

DjangoHee is not affiliated with or endorsed by Nintendo. Super Mario Party Jamboree is a trademark
of Nintendo. Do not ask for game files or keys: they will never be shared here.
