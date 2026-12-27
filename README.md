# VI Trainer

Single-player trainer for Grand Theft Auto VI running through VODKA (`vodka.exe`). Story mode only.

![The trainer window, shown with sample data](screenshot.png)

## Download

Get the zip from the [latest release](https://github.com/seeseal/vi-trainer-releases/releases/latest), unzip it anywhere
and run `VITrainer.exe`. Nothing to install on Windows 10 or 11.

- Back up your save first.
- Windows may warn about an unknown publisher, because the program is not signed.
- It was made on one version of the game. On another version some features may not be found and stay grey.

## Features

**Player**
- **Unlimited health** - keeps Jason and Lucia topped up to full. Not true invincibility: several heavy hits at once can still kill.
- **Never wanted** - crimes give no stars. Turn it off for missions that need a police chase (untested there).

**Weapons**
- **No reload** - the magazine stays full.
- **Unlimited ammo** - spare rounds do not run down.

**Teleport** (new in 1.14.0)
- **Teleport to marker** - set a destination on the game's map, then press the button: you are moved there, once.
  The tab shows the marker and how far away it is.
- **Go back** returns you to where you stood before the last jump.
- Works on foot; vehicles and mission cutscenes are untested, and jumping in the middle of a mission can skip its steps.
  A marker on water, a rooftop or a steep hill can drop you: turn on Unlimited health first.

**Money**
- See, set, add to or lock the cash in Jason's wallet, Lucia's wallet, Buckme and Family Savings.
- **Fill all** (Ctrl+Alt+F, or the tray menu) tops up every place at once.
- Amounts stay inside the game's own limits, because the game refuses purchases and ATM use when a place holds too much:
  $20,000 per wallet, and up to $500,000 each in Buckme and savings, depending on how far the story is.

## Planned

These are marked **Soon** in the window until they are built, one at a time.

- **Player:** God mode, Unlimited stamina, Unlimited breath, Unlimited focus, Super speed, Super jump
- **Stats:** Max strength, Max cardio, Max focus, No stat decay, Body fat, Muscle
- **Vehicles:** Vehicle god mode, Repair vehicle
- **Teleport:** Key locations

## Use

1. Start the game and load your save.
2. Run `VITrainer.exe`. It finds the running game by itself within about 10 seconds. If the game was started as
   administrator, start the trainer the same way.
3. Pick a tab at the top and turn on the switches you want. They all start off each time the trainer opens.
4. For money, type an amount and press **Set**, use the **+** buttons, or switch **Lock** on.

| Hotkey | Does |
|---|---|
| Ctrl+Alt+F | Fill all |
| Ctrl+Alt+W | Fill wallets |
| Ctrl+Alt+B | Fill Buckme and savings |
| Ctrl+Alt+T | Show or hide the window |

Hotkeys work while the game has the keyboard. Minimising sends the trainer to the tray.

## Updates

When it opens, the trainer asks GitHub whether there is a newer release. If so the version box at the bottom left offers
the update; pressing it downloads the new version and reopens the trainer, with every switch back to off. Nothing is installed
without that press, and nothing about you or your game is sent.

## Good to know

- The in-game number updates the next time your money changes (buy, pick up, deposit).
- A place needs at least $1 in game to appear: the game deletes the cash item at $0.
- A new Buckme slot only opens once an ATM deposit reaches it. After that the trainer can fill it.
- Turn Lock off on Buckme before an ATM deposit, or the trainer puts the old balance back.

## Sharing

Free to use and to share as it is. Please do not edit it or upload it under another name.

The window uses the Poppins typeface, under the [SIL Open Font License](https://openfontlicense.org).

<sub>Made by SeeSeal</sub>
