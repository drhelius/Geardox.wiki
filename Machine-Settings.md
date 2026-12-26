**Emulator → Machine** chooses the PC: its model, CPU speed, memory, cards and drives. This page explains each setting, when changes apply, and how to power on, reset and choose the boot drive. To learn what each piece of hardware is, see [Emulated Hardware](Emulated-Hardware).

The defaults suit most games: a 486DX2 at 66 MHz with 8 MB of RAM, Cirrus Logic SVGA graphics, a Sound Blaster 16, a PS/2 mouse and a 4x CD-ROM drive.

On macOS, use `Cmd` instead of `Ctrl` in the shortcuts on this page.

## The Machine Menu

The top of the menu shows a short summary of the PC, such as `486DX2 66 MHz · 8 MB`. Below it:

- If you changed the CPU or the memory, and the change waits for a reset, the menu also shows the PC you get **After reset**.
- With a game open, it says that your changes apply to that game only. See [Per-Game Settings](Per-Game-Settings).
- Warnings, for example about a card that clashes with another, appear in a warning color.

Hover over any setting to see a short explanation.

## When Changes Apply

As on a real PC, most changes need the machine to restart. They wait until the next reset or power on. While the PC is running and a change is waiting, **Reset to Apply Changes** appears at the bottom of the menu. It resets the PC.

**Turbo** and **CPU Dynarec** apply at once.

## Model

The PC model, from a 386SX at 20 MHz to a Pentium II at 300 MHz. Hover over a model to see its CPU, its year and its memory choices. See [Emulated Hardware](Emulated-Hardware#the-models).

- The 486DX2-66, the default, suits most games from 1990 to 1995.
- The 386 models help with early games that run too fast, or crash, on a 486.
- The Pentiums are for later games, such as Quake, that need more speed.
- The Pentium MMX and the Pentium II are for games for Windows 95 and Windows 98. They need a faster computer to run at full speed.

## CPU Speed

**Model Default** uses the model's own clock. You can also choose any of the speeds from 16 to 300 MHz, on any model. The rest of the board keeps its real timing, whatever the CPU speed.

## Main RAM

The memory of the PC, from 1 MB to 128 MB. The default is 8 MB, which runs nearly every DOS game. Some later games want 16 MB or more.

Each model has its own memory sizes. If you choose a size the model doesn't have, it uses the next one up, or its largest. Save states and rewind grow with the memory.

## FPU

The math coprocessor. The 386 models can have an 80387 and the 486SX a 487SX, which are fitted by default. **None** leaves the socket empty. The 486DX, the 486DX2, the 486DX4 and the Pentiums have the FPU built in.

A few games need an FPU, and a few behave differently with one.

## Prefetch Queue

A 386 or a 486 reads the next instructions of a program ahead of time, into its **prefetch queue**. When a program overwrites one of those instructions, the CPU still runs the old one.

A few old games rely on this, usually in their copy protection, and hang or crash without it. **Prefetch Queue** emulates it. It is off by default, because it makes most games a little slower to emulate and a few much slower. The [game database](Game-Database) turns it on for the games known to need it.

The Pentiums don't use this setting, because they notice when a program changes its own code.

## Video Card

**Model Default** gives each model the Cirrus Logic SVGA card of its bus. You can also choose an IBM CGA, an IBM EGA, a VGA, or another Cirrus Logic card. A card whose bus the model doesn't have falls back to the ISA GD5428. See [Emulated Hardware](Emulated-Hardware#graphics-cards).

Below the card, **3dfx Voodoo Graphics** adds the 3D card, on the Pentiums only. See [3dfx Voodoo](3dfx-Voodoo).

## Sound Card

The **Sound Card** submenu has the main card and the other sound devices:

- The card: **None**, **AdLib**, or a Sound Blaster from the 1.5 to the 16. The Sound Blaster 16 suits nearly every game.
- **IRQ**, 5 or 7, and **DMA**, 1 or 3, of the Sound Blaster. They are for older games that need a fixed IRQ or DMA. Match them in the game's setup.
- **MPU-401**, the MIDI port at 330. **Intelligent**, the default, has the MPU-401's own sequencer, which older MT-32 games need. **UART Only** is the plain MIDI port, for a game that misbehaves with Intelligent. **Off** removes it.
- **Gravis UltraSound**, a second sound card at 240. See [Gravis UltraSound](Gravis-UltraSound).

On the C: drive it builds for a game, Geardox sets the `BLASTER` variable of DOS to match the card. The built-in disks don't follow a change to the IRQ or DMA. See [Built-in DOS and MS-DOS](Built-in-DOS-and-MS-DOS#after-changing-the-sound-card).

## Mouse

**PS/2**, the default, **Serial (COM1)**, or **None**. DOS mouse drivers find either one. A serial mouse uses COM1, so that port can't have a link.

## Network Card and Serial Ports

- **Network Card** adds an NE2000 for network games. Its **Port** and **IRQ** default to 300 and 10. The menu tells you which other choices clash with other devices.
- **Serial Ports** connects COM1 and COM2 to another machine, as a **Null Modem** cable or a **Modem**.

See [Network Play](Network-Play).

## Drives

- **Floppy A** and **Floppy B** choose the floppy drives. **Auto**, the default, fits the smallest drive for the disk at power on, and a 1.44 MB drive when the drive is empty. A 720 KB disk gets a 1.44 MB drive, which reads both.
- **CD-ROM Drive** chooses the IDE position of the CD-ROM drive: **Primary Master**, **Primary Slave**, **Secondary Master**, the default, **Secondary Slave**, or **None**. Hard disks can't use that position. While a game is open, it can't change.
- **CD-ROM Speed** is 1x, 2x, 4x, the default, or 8x. It sets how fast the drive reads, and how long it waits for the disc to turn. Games that stream from the CD may need 4x or more.
- **Drive Timing** chooses how long the drives take to seek, to wait for a sector and to spin up. **Real** keeps the times of real drives. **Fast** takes a sixteenth of them. **Auto**, the default, is Fast for games and Real otherwise. The transfer rate doesn't change.

## Summary

**Summary** shows the whole PC as text: the model, CPU, FPU, memory, buses, cards, drives and their settings. It shows the PC you get at the next reset. It is useful when you [report a bug](Reporting-Bugs).

## Turbo

PCs of the time had a **Turbo** button, to slow the CPU down for older games. **Turbo** off runs the CPU at a third of its speed. Use it for games that run too fast.

`Ctrl+Shift+T` turns it on and off, and it applies at once. A notification tells you when it changes, and when the PC starts with **Turbo** off.

## BIOS Boot Menu

With **BIOS Boot Menu** on, pressing `Esc` in the first seconds of a boot shows the BIOS boot menu, to choose the boot drive. The prompt waits 2.5 seconds.

## CPU Dynarec

The **dynarec**, or dynamic recompiler, translates the PC's programs into code for your computer, which makes most games run much faster. A few run slower. It is on by default, on the systems that have it. Without it, the Pentium models run at a fraction of their speed.

Breakpoints, CPU traces and the profiler of the [debugger](Debugger) use the slower interpreter.

## Power, Reset and Boot

The **Geardox** menu turns the PC on and off:

| Item | Hotkey | What it does |
| --- | --- | --- |
| **Power On** | `Ctrl+Shift+N` | Turns the PC on. |
| **Power Off** | `Ctrl+Shift+K` | Turns the PC off. An open game stays open. |
| **Reset** | `Ctrl+Shift+R` | Restarts the PC. Changes that wait for a reset apply. |
| **Reset and Boot From** | | Restarts the PC from a drive of your choice. |

By default, Geardox turns the PC on when it starts. **Emulator → Power On at Startup** turns this off.

### Boot Order

At a reset, the PC tries the floppy drive first, then the hard disk, then the CD-ROM. **Reset and Boot From** changes this for one reset:

- **Floppy 1** and **Floppy 2** boot the floppy first. To boot the disk in drive B:, swap the drives first with **Drives → Floppies → Swap Floppy 1 and 2**.
- **Hard Disk** boots the hard disk first, even with a floppy in drive A:.
- **CD-ROM** boots a bootable CD first.

## BIOS Settings

The BIOS keeps its settings in the CMOS memory of the PC, as a real one does. Geardox keeps a CMOS file for each model, in `CMOS` in the Save Files folder. See [Files and Folders](Files-and-Folders#the-save-files-folder).

Geardox sets the memory, the drives and the boot order itself at each power on. Other settings, such as those an operating system writes, stay in the file. To start over with a fresh CMOS, close Geardox and delete the model's `.cmos` file.

## From the Command Line

The command line can choose the model, CPU speed, memory and cards for one run, without changing your settings. See [Command Line](Command-Line#machine).

## RetroArch

In RetroArch, the core options of the **System** category set up the PC. See [Libretro Core](Libretro-Core#system).
