# DjangoHee

<p align="center"><img src="images/django.svg" alt="Django, the black cat in a red cap" width="360"></p>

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

After each game save, DjangoHee keeps a copy of your saves with a picture of the game, named after
the game and the turn ("Game of 12/15/26, turn 7"). The last 10 are listed under **Play** as save
copies (the oldest are replaced): tap one to go back to that save, even after a crash. The game starts
at its title screen, then continues from it. A copy can be shared as a zip and imported back.

A save exported from your Switch (a JKSV or Checkpoint zip, or the `bqSaveData` file alone) can be
imported the same way, to pick up your progress. Imported copies are never replaced.

Everything stays on your phone: nothing is uploaded, except what you send to a multiplayer room (1.4.0).

## Playing with friends

Up to four players on the same phone, each with a controller. Playing over the internet is **not
available**: Super Mario Party Jamboree has no local wireless mode, and its friend and worldwide play
go through Nintendo's online service. The **Online** button of 1.4.0 joined rooms compatible with
Eden's, but the game never used them; it is hidden from 1.5.0 until a real way to play together works.

## Cheats

The **Cheats** button holds tricks for solo games only: one controller. Double dice or
triple dice every turn and coins at the maximum can be chosen before playing; one-off boosts (coins,
stars, dice items, the computers' coins) are in the in-game menu. While cheats are on, Django turns his
cap around to tease you.

**Unlock everything**, in the same bubble, writes the game's own unlocks into your save while the game is
closed: Ninji, Pauline, every board, the modes and the minigames. They stay afterwards, with friends on
the same phone too. Your save from before is kept as a copy.

## Settings

Tap Django, at the bottom right, and the settings pop up as his chat bubbles: six colour palettes
(they also colour the in-game menu and the home screen icon), light, dark or automatic mode, the
language of the app and of the game, sounds (muted when the phone is on silent or vibrate) and vibrations, updates, reinstalling the game, changing
the keys and sharing the log.

**⚙ Settings**, next to **Cheats**, holds the graphics settings: presets (Saver, Balanced, Beauty),
internal resolution, FSR 1 or SGSR upscaling, SMAA, frame generation and texture filtering. Django
explains each setting and each choice. In the
game, the side menu holds them too, with the touch controls and the game's touchscreen.
The app and the menus are in French or English.

## Updates

DjangoHee checks this repository's releases and offers new versions of the app from its menu.
Releases contain the APK only.

## Requirements

- Android phone with an ARM64 processor and Vulkan support (Adreno 740 or later recommended).
- About 6.5 GB of free storage.

## Legal

DjangoHee uses the Fredoka and Lilita One fonts, under the SIL Open Font License 1.1 (licences
shipped in the APK).

DjangoHee is not affiliated with or endorsed by Nintendo. Super Mario Party Jamboree is a trademark
of Nintendo. Do not ask for game files or keys: they will never be shared here.
