This page explains how Geardox opens a game, how it decides what to run, and what happens while the game is open and when it closes. For a short tour, see [Quick Start](Quick-Start).

## Opening a Game

A DOS game is usually a folder of files, or a ZIP with that folder inside. To open one, use one of these:

- Drag and drop the folder or ZIP on the Geardox window.
- Use **Game → Open Game Folder...** for a folder.
- Use **Game → Open Game...** for a ZIP, a game descriptor or a game's program.

**Game → Recent Games** lists the games you opened before.

When you open a game, Geardox prepares a PC for it. It makes a C: drive that holds DOS and the game's files, turns the PC on and starts the game. The game's files are read from your folder while the game runs, and a ZIP is unpacked to a temporary folder. When you quit the game, you are left at the DOS prompt.

A ZIP that holds floppy images, rather than a game's files, opens as floppies, when Geardox finds no game in it. See [Floppy Disks](Floppy-Disks).

You can also open a game's program, its `.EXE`, `.COM` or `.BAT` file. Geardox then opens the game in that folder. If it doesn't know the game, it runs the program you chose.

## How Geardox Knows What to Run

Geardox decides how to start a game in one of three ways:

1. **A game descriptor.** This is a small text file, with the `.gdox` extension, that says where the game is, what to run and what the PC needs. A descriptor at the top of the game's folder or ZIP is used when you open the folder or ZIP. It always wins over the game database. See [Game Descriptors](Game-Descriptors).
2. **The game database.** Geardox recognizes hundreds of games by their files, also in subfolders, and starts them with the settings they need. A notification says **Recognised from the game database**. **Game → Use Game Database** turns recognition off. See [Game Database](Game-Database).
3. **Neither.** A notification says **Game not recognised**, and the game opens at the **DOS prompt**, where you type commands, in the game's folder on C:. You can then run it yourself. See [DOS Basics](DOS-Basics).

When a folder holds more than one game, such as a collection, Geardox asks which one to play.

## Make a Game Start by Itself

For a game that opens at the DOS prompt, save a descriptor once:

1. Open the game's folder. The game opens at the DOS prompt.
2. Choose **Game → Game Files → Save Descriptor...**.
3. Pick the program that starts the game, such as `GAME.EXE` or `PLAY.BAT`.
4. Save the descriptor where Geardox suggests.

Geardox opens the game again from its new descriptor, with everything it had saved. From then on, open the descriptor, or pick the game in **Game → Recent Games**, to start the game.

Geardox suggests saving the descriptor at the top of the game's own folder. Then opening the folder finds it too. It suggests the game's folder inside the Save Files folder instead in these cases:

- The game is in a ZIP.
- The game's folder is read-only.
- **Game → Save Games To** is set to **The Save Files Folder**.

**Recent Games** brings back a descriptor saved there. See [Game Saves](Game-Saves) for the Save Files folder.

**Save Descriptor...** works for any open game, also a recognized one. The descriptor it writes holds the changes you made to the game's settings and its key map. See [Per-Game Settings](Per-Game-Settings).

## Boot To

Many games need their setup program run once, to choose a sound card. **Game → Boot To** restarts the PC into one of these. It works on the C: drive that Geardox builds for a game. A game that boots its own floppy or hard disk image runs its own startup files instead.

| Choice | What it does |
| --- | --- |
| **Game** | Starts the game. This is the normal choice. It is disabled for a game whose program Geardox doesn't know, which starts at the DOS prompt. |
| **3dfx Voodoo** | Starts the game's 3dfx program, with the 3dfx Voodoo card fitted, for a game that has one. It needs a Pentium model, and for some games the Glide driver. Geardox opens the game again and keeps this choice for it. See [3dfx Voodoo](3dfx-Voodoo). |
| **Setup** | Runs the game's setup program, when its descriptor names one. |
| **DOS Prompt** | Leaves you at the DOS prompt in the game's folder. |

When the setup program ends, you are back at the DOS prompt. Choose **Boot To → Game** to start the game with the choices you saved.

For Sound Blaster games, match the card, IRQ and DMA shown in **Emulator → Machine → Sound Card** while the game is open. The defaults are **Sound Blaster 16**, port `220`, IRQ `5`, DMA `1` and high DMA `5`. Some releases in the [game database](Game-Database) use IRQ `7`.

## When the Game Quits

By default, quitting the game leaves you at the DOS prompt. **Game → On Exit** can change that for every game that Geardox starts:

- **Auto** follows each game's descriptor.
- **DOS Prompt** returns to DOS.
- **Power Off** turns the PC off and closes the game.
- **Quit** also closes Geardox.

A change applies from the next time a game starts. A descriptor sets this for one game with `on_exit` under `[run]`. See [Game Descriptor Reference](Game-Descriptor-Reference#run).

This only applies to the program that Geardox starts. A program you run yourself at the DOS prompt returns to DOS as usual.

## While a Game Is Open

The game takes over the PC:

- It has its own C: drive, with its own DOS. This is your MS-DOS if you imported it, or FreeDOS, unless the game asks for one of them. A game that boots its own hard disk image uses the DOS on the image. See [Built-in DOS and MS-DOS](Built-in-DOS-and-MS-DOS).
- The built-in disks aren't used, so what you installed on them isn't available to the game.
- Your other hard disks are removed. They don't come back by themselves when the game closes. The next time the PC turns on with no disk attached, the default disk comes back. See [Hard Disks](Hard-Disks#the-built-in-disks).

The game's descriptor can bring its own floppies, CDs and extra hard disks. When it brings a CD, or when your CD-ROM drive uses a position that the game's hard disks need, the drive moves to the Secondary Master while the game is open.

## Closing a Game

The game closes in any of these cases:

- You choose **Game → Close**, followed by the game's name.
- You open another game.
- You quit Geardox.
- The game turns the PC off itself.

When the game closes, Geardox writes back what DOS changed. The game's saves go into its folder, so they are there next time. A game in a ZIP or a read-only folder keeps them in the Save Files folder. See [Game Saves](Game-Saves).

**Geardox → Power Off** only turns the PC off. The game stays open, and its changes wait until it closes. If Geardox stops without closing the game, it writes the changes back the next time you open that game.

**Game → Last Save Report...** lists the files the game saved, deleted or couldn't write, with the reason. If a file can't be written, Geardox keeps the change and tries again the next time the game opens. See [Game Saves](Game-Saves#when-something-goes-wrong).

## Settings for One Game

While a game is open, many changes you make in the menus are remembered for that game only, and Geardox tells you so. See [Per-Game Settings](Per-Game-Settings).

## RetroArch

In RetroArch, you load a descriptor, a game folder or a ZIP as content. Core options replace the Game menu. See [Libretro Core](Libretro-Core).
