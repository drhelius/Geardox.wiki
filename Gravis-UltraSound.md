The **Gravis UltraSound** was a sound card with its own memory for instrument samples, loved by trackers, demos and the games made for it. Geardox emulates it as a second sound card, next to the Sound Blaster.

## Turning It On

The UltraSound is off by default. Turn it on in one of these ways:

- For all games, use **Emulator → Machine → Sound Card → Gravis UltraSound**, and reset.
- For one game, use the same menu while the game is open. The change is kept for that game. See [Per-Game Settings](Per-Game-Settings).
- In a [game descriptor](Game-Descriptors), the `.gdox` file that tells Geardox how to run a game, set `gus = on` under `[sound]`.

The card has 1 MB of memory and uses port 240. Its IRQ and DMA avoid the Sound Blaster's:

- With the default Sound Blaster, at IRQ 5 and DMA 1, the UltraSound uses IRQ 7 and DMA 3.
- When the Sound Blaster doesn't use IRQ 5, the UltraSound uses IRQ 5.
- When the Sound Blaster uses DMA 3, the UltraSound uses DMA 1.

UltraSound games find the card through the `ULTRASND` and `ULTRADIR` variables of DOS. For the games it opens, Geardox sets them and initializes the card before the game starts. If a game's setup asks for the card's settings, enter the values above.

## The UltraSound Software

Trackers, demos and games that load their own sounds can use the card right away.

Other games play their music with Gravis's instrument patches, the sound files that came with the card. Some of them play it through ULTRAMID, Gravis's MIDI driver. These games need the UltraSound software, which Geardox doesn't include. Import it once:

1. Choose **Audio → Gravis UltraSound → Import Software...**.
2. Select a ZIP of the Gravis UltraSound 4.11 install disks, or any file on those disks. To import an installed copy, select any file in the folder that has `ULTRASND.INI`, and a `MIDI` folder with the instrument patches.

Geardox checks the files, and keeps the import as `UltraSound.zip` in its `System` folder. Your disks aren't touched. The **Audio → Gravis UltraSound** menu shows the import, and how many patches it has.

Games with the card on then find the software in `C:\ULTRASND`.

**Remove Software** deletes Geardox's copy of the software.

## On the Built-in Disks

When the card is on, the built-in disks set it up at IRQ 7 and DMA 3, which suits the Sound Blaster's defaults. If you change the Sound Blaster, edit the `GDXGUS` and `SET ULTRASND` lines of the disk's `AUTOEXEC.BAT` to match. See [Built-in DOS and MS-DOS](Built-in-DOS-and-MS-DOS#after-changing-the-sound-card).

## Volume

**Audio → GUS Volume** sets the volume of the UltraSound, and mutes it. A descriptor sets it with `gus_volume` and `gus_mute`. See [Audio and MIDI](Audio-and-MIDI#volume).

## RetroArch

In RetroArch, turn the card on with the **Gravis UltraSound (Close and Reopen)** core option. Put the install disks, a ZIP of them, or an installed UltraSound folder, in `geardox/ultrasnd` inside RetroArch's system directory. Geardox imports the software the next time content loads. The **GUS Volume** core option sets its volume. See [Libretro Core](Libretro-Core).
