Geardox remembers settings for each game. When you change a setting while a game is open, the change is kept for that game only, and your general settings stay as they were. This page explains which settings work this way, where they come from, and how to undo them.

## Your Settings and Game Settings

With no game open, the menus show your general settings. They apply to the built-in disk, to the disk images you attach, and to every game that doesn't ask for something else.

While a game is open, some menus change for that game only. Geardox confirms each change with a notification, such as **Saved for Doom only**. When you undo the last change, it says that the game uses its defaults again.

## Which Settings Are Kept per Game

- **Emulator → Machine**, except **BIOS Boot Menu** and **CPU Dynarec**, which apply to everything. **CD-ROM Drive** can't change while a game is open. See [Machine Settings](Machine-Settings).
- **Video → CGA Output**.
- **Input → Emulated Joystick**.
- Gamepad button assignments, whether you change them in [Gamepad Layout](Gamepads-Joysticks-and-Mouse#gamepad-layout) or **Key Mapping**. The **Host Gamepad** menus also keep **Use As** and **Mouse → Move Mouse With** per game. **Automatic Gamepad Mapping**, joystick buttons and shortcuts apply to every game.
- **Audio → MIDI Out → Game Music**, and **Audio → Built-in Synths → MT-32 → Model**.
- The volume and mute of each source in **Audio**. **Mute All Audio** applies to every game.
- The DOS chosen in **DOS → Game**.

The game's key changes are kept per game too, in a file of their own. See [Keyboard Mapper](Keyboard-Mapper).

A [descriptor](Game-Descriptor-Reference) can also set the mouse sensitivity, gamepad mouse speed and dead zone, video options, output folders, automatic states and where game saves go. These choices apply while the game is open. To change one that is grayed out, edit or remove that key in the descriptor and reopen the game.

## Where a Setting Comes From

For each setting, Geardox uses the first of these that has a value:

1. The change you saved for this game in the menus.
2. The game's descriptor, or its entry in the [game database](Game-Database).
3. Your general settings.
4. The built-in defaults.

The defaults are a 486DX2 at 66 MHz with 8 MB of RAM, Cirrus Logic VL-Bus graphics, a Sound Blaster 16 at IRQ 5 and DMA 1, a PS/2 mouse and a 4x CD-ROM drive.

## Colors in the Menus

While a game is open, the menus show where its settings come from:

- **Orange** is a change you saved for the game.
- **Violet** is a setting from the game's descriptor.
- **Blue** is a setting from the game database.

Hover over a setting to see its source.

## Undoing Changes

**Reset to Defaults** in **Input → Gamepad Layout...** restores the selected player's button assignments. It leaves **Use As** and **Move Mouse With** alone.

- **Game Default**, the first choice of the lists that have it, undoes your change to that setting. The setting goes back to the descriptor, the database or your general settings.
- **Game → Game Files → Forget This Game's Changes** undoes all your changes for the game. The next time the game opens, it also drops your edits to the game's `AUTOEXEC.BAT` and `CONFIG.SYS`. The key changes stay, because they are kept apart. See [Keyboard Mapper](Keyboard-Mapper) to reset them.

## Saving Your Changes in a Descriptor

**Game → Game Files → Save Descriptor...** writes the game's settings into a descriptor, with your saved changes and the game's key changes. Use it to keep your setup with the game, or to share it. See [Playing Games](Playing-Games#make-a-game-start-by-itself).

If you later edit a setting in the descriptor that a menu change of yours hides, Geardox tells you the next time the game opens. Choose **Game Default** on that setting to let the descriptor's value through.

## Where They Are Kept

Your changes for a game are kept in `Settings.ini`, in the game's folder in Save Files. See [Game Saves](Game-Saves#the-games-folder-in-save-files).

## RetroArch

In RetroArch, settings come from the descriptor, the game database and the core options. To change a core option for one game only, use RetroArch's game options. The core hides the machine options that a descriptor sets. See [Libretro Core](Libretro-Core).
