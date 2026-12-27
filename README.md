# DjangoHee

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="images/django-dark.png"><img src="images/django.png" alt="Django, the black cat in a red cap" width="360"></picture></p>

DjangoHee is an Android launcher for **Super Mario Party Jamboree** and **Mario Party Superstars** (Nintendo Switch).
It runs both games natively on ARM64 Android phones, from your own legally dumped copies.
Its mascot, a chubby black cat in a cap, guides you through the installation.

> DjangoHee ships no game file, no key and no Nintendo code. You need your own Switch, your own copy
> of the game and your own keys.

| Version | State |
|---|---|
| **Android** | available: the APK is in the [releases](../../releases) |
| **Windows** | in the works: nothing to download yet, no date |

Both versions live in this repository.

## How it works

DjangoHee makes a `DjangoHee` folder at the root of your phone (it asks for "All files access" once),
with `keys`, `dump`, `logs` and `saves` inside. Drop your files in `keys` and `dump`: DjangoHee finds
them by itself as soon as they are there. You can also pick the files by hand.

1. **Keys**: put your `prod.keys` file in `DjangoHee/keys`. DjangoHee checks that it opens the game.
2. **Base game**: put your dump of Super Mario Party Jamboree 1.0.0 or Mario Party Superstars 1.0.0 (NSP or XCI)
   in `DjangoHee/dump`, or both. DjangoHee checks the game and its version; the dump is read in place, never copied.
3. **Game update (optional)**: put the update next to it, 2.3.0 for Jamboree or 1.1.1 for Superstars. Your saves
   are kept. Other updates (Jamboree 2.4.0 included) are not supported yet.
4. **Preparation**: DjangoHee extracts and prepares the game on the phone (free space needed: about 6.5 GB for
   Jamboree, 3.5 GB for Superstars), then the **Play** button appears.

The home screen is split between the two games: tap one to choose it (or L and R on a
controller), tap it again to play. The title music of the chosen game plays in the background, read from your own copy, and
can be turned off. The settings are
shared by both games, or separate if you prefer.

The game's logs and crash reports land in `DjangoHee/logs`, and the save copies made from the in-game
menu in `DjangoHee/saves`.

After each game save, DjangoHee keeps a copy of your saves with a picture of the game, named after
the game and the turn ("Game of 12/15/26, turn 7"). The last 10 are listed under **Play** as save
copies (the oldest are replaced): tap one to go back to that save, even after a crash. The game starts
at its title screen, then continues from it. A copy can be shared as a zip and imported back.

A save exported from your Switch (a JKSV or Checkpoint zip, or the main file alone: `bqSaveData` for
Jamboree, `hs_save_data` for Superstars) can be imported the same way, to pick up your progress. Imported copies are never replaced.

Everything stays on your phone: nothing is uploaded.

## Playing with friends

Up to four players on the same phone, each with a controller. Both games show the buttons of the controller in hand,
Xbox, PlayStation or Switch; if one is taken for another, each player picks their own in the in-game menu, under
"Buttons shown in the game", and can choose to confirm with the bottom button. The choice stays with the controller.

Playing over the internet is **not
available**: Super Mario Party Jamboree has no local wireless mode, and its friend and worldwide play
go through Nintendo's online service. The **Online** button of 1.4.0 joined rooms compatible with
Eden's, but the game never used them; it is hidden from 1.5.0 until a real way to play together works.

## Cheats

The **Cheats** button of each game holds tricks for solo games only: one controller. Double or triple dice (every turn
in Jamboree, always one in the bag in Superstars) and coins at the maximum can be chosen before playing; one-off
boosts (coins, stars, dice items, the computers' coins) are in the in-game menu. While cheats are on, Django turns his
cap around to tease you.

**Unlock everything**, in the same bubble, writes the game's own unlocks into your save while the game is
closed: Ninji, Pauline, every board, the modes and the minigames in Jamboree, and all of Toad's Shop in Superstars,
where the rest is open from the start. They stay afterwards, with friends on the same phone too. Your save from before is
kept as a copy.

## Settings

Tap Django, at the bottom right, and the settings pop up as his chat bubbles: six colour palettes
(they also colour the in-game menu and the home screen icon), light, dark or automatic mode, your name in the
games, the language of the app and of the game, sounds (muted when the phone is on silent or vibrate) and vibrations, updates, reinstalling the game, changing
the keys and sharing the log.

**⚙ Settings**, next to **Cheats**, holds the graphics settings: presets (Saver, Balanced, Beauty),
internal resolution, FSR 1 or SGSR upscaling, SMAA, frame generation and texture filtering. Django
explains each setting and each choice. In the
game, the side menu holds them too, with the touch controls and the game's touchscreen.
The app and the menus are in French or English.

## Updates

DjangoHee checks this repository's releases and offers new versions of the app from its menu.
Android releases contain the APK only.

## Requirements

- Android phone with an ARM64 processor and Vulkan 1.3, or Vulkan 1.1/1.2 with dynamic rendering, synchronization2
  and extended dynamic state (Adreno 740 or later recommended). Older Mali chips (Vulkan 1.1 without those) can't run
  the game yet: DjangoHee tells you so after the first try.
- Free storage: about 6.5 GB for Jamboree, 3.5 GB for Superstars.

## The Windows version

It runs on our side but isn't ready to be shared: some boards still slow down and a few picture defects are being
fixed. It will need your own copy of the game and your own keys too, and will come out in this repository's releases,
under its own version numbers. It is built on [SuperstarsRecomp](https://github.com/Buguinha0202/SuperstarsRecomp)
(MIT licence).

## Legal

DjangoHee uses the Fredoka and Lilita One fonts, under the SIL Open Font License 1.1, and ZXing for
QR codes, under the Apache License 2.0 (licences shipped in the APK).

DjangoHee is not affiliated with or endorsed by Nintendo. Super Mario Party Jamboree and Mario Party
Superstars are trademarks of Nintendo. Do not ask for game files or keys: they will never be shared here.
