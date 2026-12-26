This page describes the PC that Geardox emulates: the models, the cards, the drives and the other devices. To choose them, see [Machine Settings](Machine-Settings).

## The Models

Geardox emulates eighteen PC models, from the late 1980s to 1997:

| Model | CPU | Clock | Bus | RAM choices | FPU |
| --- | --- | --- | --- | --- | --- |
| 386SX-20 | 80386SX | 20 MHz | ISA | 1, 2, 4, 8, 16 MB | Optional 80387 |
| 386DX-33 | 80386DX | 33 MHz | ISA | 1, 2, 4, 8, 16 MB | Optional 80387 |
| 486DX-33 | 80486DX | 33 MHz | ISA and VL-Bus | 4, 8, 16, 32, 64 MB | Built in |
| 486SX-33 | 80486SX | 33 MHz | ISA and VL-Bus | 4, 8, 16, 32, 64 MB | Optional 487SX |
| **486DX2-66** | 80486DX2 | 66 MHz | ISA and VL-Bus | 4, 8, 16, 32, 64 MB | Built in |
| 486DX4-100 | 80486DX4 | 100 MHz | ISA and VL-Bus | 4, 8, 16, 32, 64 MB | Built in |
| Pentium 75 | Pentium | 75 MHz | ISA and PCI | 8, 16, 32, 64, 128 MB | Built in |
| Pentium 90 | Pentium | 90 MHz | ISA and PCI | 8, 16, 32, 64, 128 MB | Built in |
| Pentium 100 | Pentium | 100 MHz | ISA and PCI | 8, 16, 32, 64, 128 MB | Built in |
| Pentium 133 | Pentium | 133 MHz | ISA and PCI | 8, 16, 32, 64, 128 MB | Built in |
| Pentium 166 | Pentium | 166 MHz | ISA and PCI | 8, 16, 32, 64, 128 MB | Built in |
| Pentium 200 | Pentium | 200 MHz | ISA and PCI | 8, 16, 32, 64, 128 MB | Built in |
| Pentium MMX 166 | Pentium MMX | 166 MHz | ISA and PCI | 8, 16, 32, 64, 128 MB | Built in |
| Pentium MMX 200 | Pentium MMX | 200 MHz | ISA and PCI | 8, 16, 32, 64, 128 MB | Built in |
| Pentium MMX 233 | Pentium MMX | 233 MHz | ISA and PCI | 8, 16, 32, 64, 128 MB | Built in |
| Pentium II 233 | Pentium II | 233 MHz | ISA and PCI | 8, 16, 32, 64, 128 MB | Built in |
| Pentium II 266 | Pentium II | 266 MHz | ISA and PCI | 8, 16, 32, 64, 128 MB | Built in |
| Pentium II 300 | Pentium II | 300 MHz | ISA and PCI | 8, 16, 32, 64, 128 MB | Built in |

The 486DX2-66 is the default. It suits most games from 1990 to 1995.

A few notes about the models:

- The 386SX has a 16-bit data bus and reaches only 16 MB of memory. The 386DX is a full 32-bit 386.
- The VL-Bus of the 486 models and the PCI bus of the Pentiums are used by the graphics cards. The Pentium and Pentium MMX models have an Intel 430FX board, and the Pentium II models an Intel 440FX board.
- The CPU clock can be set to any of the supported speeds, from 16 to 300 MHz, on any model. See [Machine Settings](Machine-Settings#cpu-speed).
- The 486 models emulate the timing of their internal cache. The Pentium models use an average cost for theirs.
- Only the 486DX4 and the Pentiums have the CPUID instruction.
- The Pentium 75 to 200 are the original Pentium, without MMX. The Pentium MMX and the Pentium II have the MMX instructions, which some games for Windows 95 and Windows 98 use. The Pentium II also has conditional moves and the new floating-point comparisons.
- The timing of the Pentium II is approximate: each instruction has an average cost.
- The FPU uses the 80-bit format of the real x87, and follows the precision that programs set.

The CPU core passes the [test386](https://github.com/barotto/test386.asm) suite and the [SingleStepTests/80386](https://github.com/singlesteptests/80386) tests. Four of the many tests in the second need the [prefetch queue](Machine-Settings#prefetch-queue), which is off by default.

## BIOS

Geardox has its BIOS built in, so you don't need a BIOS file. It uses SeaBIOS for the main board and SeaVGABIOS for the graphics cards. The Pentium models have their own version, with PCI support.

The BIOS has no setup screen. Geardox sets the memory, the drives and the boot order itself at each power on. The rest of the BIOS settings, the CMOS, are kept for each model. See [Machine Settings](Machine-Settings#bios-settings).

## Graphics Cards

The PC has one main graphics card:

| Card | Bus | Video memory | Notes |
| --- | --- | --- | --- |
| IBM CGA | ISA | 16 KB | For early games. Shown as an RGB or a composite monitor. See [Video and Shaders](Video-and-Shaders#cga-output). |
| IBM EGA | ISA | 256 KB | For EGA games, with the 64 colors of the Enhanced Color Display. |
| VGA | ISA | 256 KB | A standard VGA card. |
| Cirrus Logic GD5428 | ISA | 2 MB | SVGA, with VESA modes up to 1280×1024 and acceleration for Windows. |
| Cirrus Logic GD5428 | VL-Bus | 2 MB | The same card on the 486's fast VL-Bus. |
| Cirrus Logic GD5446 | PCI | 2 MB | The PCI card of the Pentiums, with more acceleration. |

By default, each model gets the Cirrus Logic card of its bus: the GD5428 on ISA for the 386s, the GD5428 on VL-Bus for the 486s, and the GD5446 for the Pentiums.

Windows 95 and Windows 98 have their own accelerated drivers for the Cirrus Logic cards. Windows 3.11 uses Cirrus Logic's Windows 3.1 driver, which you install yourself. See [Windows 3.11 and Windows 95](Windows-3.11-and-Windows-95).

### 3dfx Voodoo Graphics

The Pentium models can also have a **3dfx Voodoo Graphics**, a 3D card with 4 MB of memory, as a second PCI card. See [3dfx Voodoo](3dfx-Voodoo).

## Sound

The PC speaker is always there. The main sound card is one of these:

| Card | FM music | Digital sound |
| --- | --- | --- |
| AdLib | OPL2 | None |
| Sound Blaster 1.5 | OPL2 | 8-bit mono |
| Sound Blaster 2.0 | OPL2 | 8-bit mono, with faster rates |
| Sound Blaster Pro | Two OPL2, for stereo | 8-bit stereo |
| Sound Blaster Pro 2 | OPL3 | 8-bit stereo |
| **Sound Blaster 16** | OPL3 | 8-bit or 16-bit, mono or stereo |

The Sound Blaster 16 is the default. The FM chips are emulated from scratch.

Next to the main card, the PC can have:

- A **Gravis UltraSound**, with 1 MB of memory. See [Gravis UltraSound](Gravis-UltraSound).
- An **MPU-401** MIDI port, for General MIDI and MT-32 music. The Sound Blaster 16 has it built in. With the other cards, it is a card of its own. Its music plays on Geardox's built-in synths or on a synth outside Geardox. See [Audio and MIDI](Audio-and-MIDI#midi-music).

CD audio from the CD-ROM drive plays through the mix too.

## Drives

- **Two floppy drives**, A: and B:. Each one can be a 360 KB or 1.2 MB 5.25-inch drive, or a 720 KB, 1.44 MB or 2.88 MB 3.5-inch drive. See [Floppy Disks](Floppy-Disks).
- **Two IDE channels**, with four positions for hard disks. On the 386 and 486 models, the hard disks have the speed of a 1992 drive, the Western Digital Caviar AC2120. On the Pentium, Pentium MMX and Pentium II models, they have the speed of a 1996 drive with a write cache, the Quantum Fireball TM. See [Hard Disks](Hard-Disks).
- **An ATAPI CD-ROM drive**, at 1x, 2x, 4x or 8x, in one of the four IDE positions. It plays CD audio. See [CD-ROM](CD-ROM).

The CD-ROM drive takes one IDE position, so there is room for three hard disks next to it.

## Input

- **The keyboard**, a standard PC keyboard. See [Keyboard](Keyboard).
- **The mouse**: a PS/2 mouse, the default, or a Microsoft serial mouse on COM1. Both have two buttons.
- **The game port**, empty by default, or with one of three joysticks: a joystick with two buttons, a Gravis GamePad, or a CH FlightStick Pro. See [Gamepads, Joysticks and Mouse](Gamepads-Joysticks-and-Mouse).

## Communication

- **Two serial ports**, COM1 and COM2. Each one can have a null modem cable or a Hayes modem, linked to another machine of a network session. See [Network Play](Network-Play).
- **A parallel port**, LPT1, with nothing attached to it.
- **An NE2000 network card**, optional. See [Network Play](Network-Play).

## Resources

Some games ask for the port, IRQ and DMA of their cards. These are the values Geardox uses. Ports are hexadecimal. When a cell has two values, the first one is the default, and the second one is the alternative, set as the text says:

| Device | Port | IRQ | DMA |
| --- | --- | --- | --- |
| Sound Blaster | 220 | 5, or 7 | 1, or 3. High DMA 5 on the Sound Blaster 16. |
| FM music (AdLib) | 388 | None | None |
| MPU-401 | 330 | The Sound Blaster 16's IRQ, or 2 (9) | None |
| Gravis UltraSound | 240 | 7, or 5 when the Sound Blaster doesn't use 5 | 3, or 1 when the Sound Blaster uses 3 |
| NE2000 | 300 | 10 | None |
| Game port | 201 | None | None |
| COM1 | 3F8 | 4 | None |
| COM2 | 2F8 | 3 | None |
| LPT1 | 378 | None | None |
| Floppy drives | 3F0 | 6 | 2 |
| Primary IDE | 1F0 | 14 | None |
| Secondary IDE | 170 | 15 | None |
| PS/2 mouse | | 12 | None |
| Graphics card | | 2 (9) | None |

On an AT, a card wired to IRQ 2 reaches the processor as IRQ 9, so setup programs may name it either way.

Which IRQs are free depends on the cards fitted. With the default PC, IRQ 7, 10 and 11 are free.

## What Isn't Emulated

Some hardware that DOS games supported isn't emulated, for example:

- Graphics: MDA, Hercules, Tandy and PCjr graphics, and graphics cards other than those listed. The Voodoo 2 and later 3D cards.
- Sound: Tandy and PCjr sound, the Game Blaster, the Covox and the Disney Sound Source, the Pro Audio Spectrum, Ensoniq cards, the Sound Blaster AWE32, ESS cards and the Windows Sound System. The Roland LAPC-I card and the MT-32 module aren't emulated as hardware. Games set up for them send their music through the MPU-401 to Geardox's built-in MT-32 synth.
- Drives: SCSI, CD-ROM drives with their own interfaces, ZIP drives and tape drives.
- Other devices: a second joystick, a printer, COM3 and COM4, and real serial ports or modems of your computer.
- Processors: the Pentium Pro, the Pentium III and later processors, processors of other makers, and processors older than the 386.
