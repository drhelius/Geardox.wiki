This page is for people who have never used DOS. It explains the DOS prompt, the few commands you need, and how to install a game the way you would on a real PC.

On macOS, use `Cmd` instead of `Ctrl` in the Geardox shortcuts on this page.

## The DOS Prompt

DOS is the operating system of the PCs that Geardox emulates. It has no windows or icons. You work with it by typing commands at the **DOS prompt**, which looks like this:

```
C:\>
```

The prompt shows the current drive and folder. Here it is the top folder of drive C:, the hard disk.

You see the prompt in these situations:

- With no game open, Geardox starts the PC from its **built-in disk**, a hard disk that comes with DOS. See [Built-in DOS and MS-DOS](Built-in-DOS-and-MS-DOS).
- When you open a game that Geardox doesn't know how to start, it stops at the prompt, in the game's folder. See [Playing Games](Playing-Games).
- With a game open, **Game → Boot To → DOS Prompt** restarts the PC at the prompt, in the game's folder.

## Drives

DOS names each drive with a letter:

- `A:` and `B:` are the floppy drives.
- `C:` is the first hard disk.
- The CD-ROM drive takes the next free letter, usually `D:`.

## Commands You Need

Type a command and press Enter. Letter case doesn't matter.

| Type | What it does |
| --- | --- |
| `D:` | Switches to drive D:. Use `A:` for the floppy drive and `C:` for the hard disk. |
| `DIR` | Lists the files in the current folder. `DIR /P` stops after each screen. |
| `CD GAMES` | Enters the `GAMES` folder. |
| `CD \` | Goes back to the top folder of the drive. |
| `GAME` | Runs the program `GAME.EXE`, `GAME.COM` or `GAME.BAT` in the current folder. |
| `MD GAMES` | Makes a folder named `GAMES`. |
| `XCOPY A:\*.* C:\GAMES\NAME /S /I` | Copies the files of a floppy disk, with its folders, to a new folder on the hard disk. |
| `EDIT FILE.TXT` | Opens a text editor. |
| `MEM` | Shows how much memory programs can use. |

The built-in disks also remember what you type. Press the Up and Down keys to bring back earlier commands, and Tab to complete a file name.

## File Names

DOS names are short. A name has up to eight characters, then a dot and up to three more, such as `SETUP.EXE`. Spaces aren't allowed.

When Geardox makes a drive from a folder on your computer, it shortens the longer names so that DOS can use them.

## Installing a Game From Floppies

Most games are easier to play from a folder, as described in [Quick Start](Quick-Start). You can also install a game on the built-in disk, as on a real PC. The game then stays on that disk, ready the next time you start Geardox.

1. Start Geardox with no game open and no other hard disk attached, so that the built-in disk boots, and wait for `C:\>`.
2. Choose **Drives → Floppies → Drive 1 → Insert...**, and pick the image of the first install floppy, or a ZIP with all of them. If Geardox offers to put the next disk into drive B:, answer **No**. The first disk is now in drive A:.
3. Type `A:`, press Enter, then type the name of the installer, usually `INSTALL` or `SETUP`.
4. When the installer asks for the next disk, choose it in **Drives → Floppies → Drive 1 → Disk in Image**, or insert the next image the same way.
5. When the installer is done, go to the folder where it installed the game. For example, type `C:`, then `CD \GAMES\NAME`.
6. Type the name of the game's program to play.

See [Floppy Disks](Floppy-Disks) for the image formats.

## Installing a Game From a CD

1. Start Geardox with no game open.
2. Drop the CD image on the window. It goes into the CD-ROM drive.
3. Switch to the CD drive. With only the built-in disk, it is `D:`.
4. Run the installer, usually `INSTALL` or `SETUP`.

Many CD games read from the CD while you play, so keep the image in the drive. See [CD-ROM](CD-ROM).

## Two Rules That Explain Most Surprises

**Hard disks only change at a reset.** When you attach or remove a hard disk while the PC is running, the change waits until the next reset, and Geardox tells you so. Use **Drives → Hard Disks → Reset to Apply Changes**, or **Geardox → Reset** (`Ctrl+Shift+R`). Floppies and CDs can change at any time, as on a real PC.

**The PC tries the floppy drive first.** At a reset, a disk left in drive A: boots before the hard disk. If it isn't a boot disk, the PC usually stops with a message. To start from another drive, use **Geardox → Reset and Boot From**. Games that Geardox opens boot from their hard disk, unless their descriptor says otherwise. See [Machine Settings](Machine-Settings#power-reset-and-boot).
