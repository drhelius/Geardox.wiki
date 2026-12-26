Geardox is a cross-platform emulator of the MS-DOS PCs of the 1990s, made for playing games. It emulates 386, 486 and Pentium PCs, with their sound cards, graphics cards, floppy drives, hard disks and CD-ROM drive. It runs on Windows, macOS, Linux and BSD, and as a [RetroArch core](Libretro-Core) on many more platforms.

You don't need to find a BIOS or install DOS. Geardox comes with a BIOS and with FreeDOS built in, so you can open a game and play. If you own MS-DOS, you can import it once, and games will run on it by default. Geardox also runs Windows 3.1, Windows for Workgroups 3.11, Windows 95 and Windows 98.

For developers, Geardox has a full [debugger](Debugger), tools to [build and test your own DOS programs](MS-DOS-Development), and an [MCP server](MCP-Server-and-Agent-Skills) that lets AI agents debug DOS software.

<img src="https://github.com/user-attachments/assets/7d225d80-7c81-493a-818d-5665b74e8123" />

## Start Here

1. [Installation](Installation): get Geardox for your system.
2. [Quick Start](Quick-Start): open a game and play.
3. [Playing Games](Playing-Games): everything about opening, setting up and closing games.

If you have never used DOS, [DOS Basics](DOS-Basics) explains the few commands you need.

## What Geardox Emulates

- Eighteen PC models, from a 386SX at 20 MHz to a Pentium II at 300 MHz. See [Emulated Hardware](Emulated-Hardware) and [Machine Settings](Machine-Settings).
- CGA, EGA and VGA graphics, Cirrus Logic SVGA cards, and the 3dfx Voodoo Graphics. See [Video and Shaders](Video-and-Shaders) and [3dfx Voodoo](3dfx-Voodoo).
- The PC speaker, AdLib, the Sound Blaster family, the Gravis UltraSound and MIDI music, with built-in MT-32 and General MIDI synths that use ROMs or a sound bank of your own. See [Audio and MIDI](Audio-and-MIDI) and [Gravis UltraSound](Gravis-UltraSound).
- Two floppy drives, and four IDE positions for the hard disks and the CD-ROM drive. They use disk images, your own folders, and on most desktop systems, real CDs. See [Hard Disks](Hard-Disks), [Floppy Disks](Floppy-Disks) and [CD-ROM](CD-ROM).
- The keyboard, the mouse and game port joysticks. Your gamepads can also act as the keyboard and the mouse. See [Keyboard](Keyboard) and [Gamepads, Joysticks and Mouse](Gamepads-Joysticks-and-Mouse).
- A network card, null modem cables and modems, to play together on one computer or over the internet. See [Network Play](Network-Play).

## Games

- [Game Descriptors](Game-Descriptors): small text files that tell Geardox how to run a game.
- [Game Descriptor Reference](Game-Descriptor-Reference): every setting a descriptor can use.
- [Game Database](Game-Database): the games Geardox recognizes and sets up by itself.
- [Per-Game Settings](Per-Game-Settings) and [Game Saves](Game-Saves): what Geardox remembers for each game, and where your saves go.
- [Windows 3.11, 95 and 98](Windows-3.11-and-Windows-95): install Windows and play Windows games.

## The PC

- [Built-in DOS and MS-DOS](Built-in-DOS-and-MS-DOS): the built-in disks, FreeDOS and your own MS-DOS.
- [DOS Memory and Startup Files](DOS-Memory-and-Startup-Files): memory managers, expanded memory and the startup files.

## Using Geardox

- [Keyboard Mapper](Keyboard-Mapper): change what each key does.
- [Save States, Rewind and Run-Ahead](Save-States-Rewind-and-Run-Ahead): save anywhere, go back in time and reduce input lag.
- [Screenshots and Recording](Screenshots-and-Recording): screenshots, videos and the music of the FM chips.
- [Command Line](Command-Line) and [Files and Folders](Files-and-Folders).

## RetroArch

- [Libretro Core](Libretro-Core): how the core differs from the desktop app, its options and its controls.

## PC Hardware Guide

[The 386, 486 and Pentium PC Hardware Guide](PC-Hardware-Guide) follows a PC from power-on to the clock signals behind memory, graphics, sound and disk transfers. Its 29 chapters include illustrated circuit diagrams, timing charts and worked examples.

[Read online](PC-Hardware-Guide) · [Subject index](PC-Hardware-Guide-Index) · [Download the PDF](https://raw.githubusercontent.com/wiki/drhelius/Geardox/pc-hardware/PC-Hardware-Guide.pdf)

## For Developers

- [Debugger](Debugger): breakpoints, memory, tracing, profiling and hardware inspection.
- [MS-DOS Development](MS-DOS-Development): build DOS programs on your computer, then run, test and debug them in Geardox.
- [Debugging in VS Code](Debugging-in-VS-Code): a step-by-step tour of building, testing and debugging a DOS program in VS Code.
- [MCP Server and Agent Skills](MCP-Server-and-Agent-Skills): let AI agents drive and debug Geardox.

## Help and Support

- [Troubleshooting and FAQ](Troubleshooting-and-FAQ): solutions to common problems.
- Found a problem? See [Reporting Bugs](Reporting-Bugs), or open an issue in the [issue tracker](https://github.com/drhelius/Geardox/issues).
- Geardox is open source. If you find it useful, please consider [sponsoring](https://github.com/sponsors/drhelius) its development. See [Credits and Licenses](Credits-and-Licenses).
