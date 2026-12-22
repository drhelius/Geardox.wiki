A PC needs DOS to run games. Geardox comes with **FreeDOS**, a free DOS, built in, so you never have to install DOS yourself. If you own MS-DOS, you can import it once, and games will run on it by default.

This page explains the built-in disks, how to use your own MS-DOS, and how to set DOS up for your keyboard.

## The Built-in Disks

With the default settings, no game open and no hard disk attached, Geardox starts the PC from a **built-in disk**, and you get the DOS prompt, `C:\>`. See [DOS Basics](DOS-Basics).

A built-in disk is a hard disk of about 500 MB. It is a file in the `System` folder of the Geardox folder, which Geardox makes the first time it is needed. See [Files and Folders](Files-and-Folders#system).

After that, the disk is yours. Anything you copy or install on it stays there, session after session. Updating Geardox never touches it, and neither does importing or removing MS-DOS.

There are two built-in disks, and both can live side by side:

- **The FreeDOS disk**, `FreeDOS.hdd`.
- **The MS-DOS disk**, `MS-DOS.hdd`, once you have [imported MS-DOS](#importing-ms-dos). With the default choice of disk, it then becomes the one that boots.

### Ready for Games

When DOS boots, it reads two **startup files**: `CONFIG.SYS`, which loads drivers and sets up memory, and `AUTOEXEC.BAT`, which runs commands and sets variables. Both disks come with startup files set up for games:

- The mouse driver and the CD-ROM driver load at every boot.
- The `BLASTER` variable is set for the default Sound Blaster 16, as `A220 I5 D1 H5 P330`.
- Extended, expanded and upper memory are on, and the drivers load high, so they take little of the memory that games need. About 607 KB of conventional memory is free on FreeDOS and MS-DOS 5.0, and 608 KB on MS-DOS 6.22. See [DOS Memory and Startup Files](DOS-Memory-and-Startup-Files).
- The keyboard driver loads your layout from **DOS → Keyboard Layout**, when it isn't United States. A disk takes the layout chosen when it is made.
- The Up and Down keys bring back what you typed, and Tab completes file names. On MS-DOS, this is Enhanced DOSKEY, which also completes program names, lists your commands with F7 and keeps macros. To leave it out, remove its line from `AUTOEXEC.BAT`.
- The PC rests while DOS waits for a key, so an idle prompt doesn't keep your computer busy.

### Choosing the Disk That Boots

**Drives → Hard Disks → Default Disk** chooses the disk that Geardox attaches at power on, when no hard disk is attached:

- **Built-in MS-DOS**, followed by the version you imported, when you have one.
- **Built-in FreeDOS**.
- **Custom**, followed by the name of your own hard disk image, picked with **Choose Custom Image...**.
- **None**, which attaches nothing, so the PC boots only floppies and CDs. A disk that is already attached stays until you detach it.

If the old default is the only hard disk attached, the new one takes its place at the next reset. If your own image can't be opened, FreeDOS boots instead, and Geardox tells you.

### Attaching Both Disks

Each position in **Drives → Hard Disks** has **Attach Built-in MS-DOS** and **Attach Built-in FreeDOS**. Use them to put a built-in disk next to a disk of your own, or to attach both and copy games from one to the other. See [Hard Disks](Hard-Disks).

### Starting Over

**DOS → Recreate Built-in MS-DOS Disk...** and **DOS → Recreate Built-in FreeDOS Disk...** make a clean disk. This erases everything on the old one. A new MS-DOS disk uses the MS-DOS you imported last.

### After Changing the Sound Card

Many games read the settings of the sound card from variables that `AUTOEXEC.BAT` sets, such as `BLASTER`. On the C: drive it builds for a game, Geardox writes the right `BLASTER` and `ULTRASND` variables by itself. The built-in disks don't follow a change to the sound card's IRQ or DMA. Edit the `SET BLASTER` line yourself, with `EDIT C:\AUTOEXEC.BAT`.

When the Gravis UltraSound is on, the built-in disks set it up at IRQ 7 and DMA 3, which suits the Sound Blaster's defaults. The lines to edit are `GDXGUS` and `SET ULTRASND`. See [Gravis UltraSound](Gravis-UltraSound).

## Importing MS-DOS

Geardox can import the setup disks of MS-DOS 5.0, 6.0, 6.2, 6.21 or 6.22, in any language.

1. Choose **DOS → MS-DOS → Import Setup Disks...**.
2. Select a ZIP of the setup disks, or one of the disk images. If you select an image, Geardox finds the other images in the same folder, in any order. The images can be `.img`, `.ima`, `.vfd`, `.flp`, `.dsk`, `.xdf`, `.d77`, `.d88`, `.hdm` or `.mfm`.

Geardox unpacks the same files that MS-DOS Setup installs, and keeps them as `MS-DOS.zip` in its `System` folder. Your disk images stay as they are.

The **DOS → MS-DOS** menu shows which version you imported. If the import fails, Geardox tells you what is wrong, and which disk it expects when it can tell.

### What Changes

Once imported, MS-DOS becomes the DOS of the games you open, and of the [built-in disk](#the-built-in-disks). A game whose [descriptor](Game-Descriptors) chooses FreeDOS keeps it, and a game that boots its own hard disk image uses the DOS on the image.

Geardox writes the startup files for the DOS each game uses. A game's saves are shared between the two DOS. Its changes to the DOS files are kept apart, in `FreeDOS` or `MS-DOS` in the game's save folder. See [Game Saves](Game-Saves#the-games-folder-in-save-files).

### Choosing the DOS of One Game

- To switch an open game to FreeDOS, choose **DOS → Game → FreeDOS**. Geardox saves the game's changes and opens it again. Choose your MS-DOS to switch back, or **Game Default** to undo the choice.
- A descriptor sets the DOS with `system = freedos` or `system = msdos` under `[dos]`.

A few games need MS-DOS, and Geardox tells you when you open one without it. Import MS-DOS before you play them. The [Game Database](Game-Database) lists them.

### Removing MS-DOS

**DOS → MS-DOS → Remove MS-DOS** removes the import, and FreeDOS becomes the default again. Geardox keeps `MS-DOS.hdd`, and the files you installed on it.

### MS-DOS 5.0

MS-DOS 5.0 has no CD-ROM extensions of its own, so Geardox uses FreeDOS's SHSUCDX with it. When a game uses expanded memory, its EMM386 reserves all the extended memory for it, unless you ask for less with `ems_kb`.

The disk cache of descriptors, `cache = on`, uses `SMARTDRV.EXE` on MS-DOS, which comes with MS-DOS 6. See [DOS Memory and Startup Files](DOS-Memory-and-Startup-Files).

## Keyboard Layout

Geardox sends the position of each key to the PC. DOS expects a United States keyboard by default. On another keyboard, some symbols, such as `:`, `/` and `-`, are then on different keys, until you tell DOS which layout you use.

Choose your layout in **DOS → Keyboard Layout**. A descriptor can set another one for its game, with `keyboard` under `[dos]`. The layouts use code page 437, the character set built into the VGA card.

The layout matters at the DOS prompt and in games where you type text. Games that read the keys directly use the same keys whatever the layout.

### How It Works

When the layout isn't United States, Geardox adds the keyboard driver to the game's `AUTOEXEC.BAT` the next time it opens:

- KEYB loads into upper memory, when there is upper memory.
- On FreeDOS without upper memory, which is the `memory = none` and `memory = xms` modes, Geardox uses MKEYB instead. It takes about 1 KB of conventional memory, where KEYB would take about 40 KB.

MKEYB handles letters, numbers and accents. It lacks some `AltGr` symbols, such as `~` in Spanish and Italian, or `|` and `@` in Swedish and Finnish. It may also type other characters for some accented capitals, and for symbols such as `€`. If a game or its setup needs those characters, use `memory = umb`, so that KEYB loads into upper memory. See [DOS Memory and Startup Files](DOS-Memory-and-Startup-Files#memory-modes).

A built-in disk takes its layout when Geardox makes it. To change it later, edit the KEYB line in that disk's `AUTOEXEC.BAT`. A disk made with the United States layout has no KEYB line, so add one.

## RetroArch

In RetroArch:

- Put the MS-DOS setup disk images, or a ZIP of them, in `geardox/msdos` inside RetroArch's system directory. Geardox imports them when content loads, and checks for changes on later loads. Remove the images to go back to FreeDOS.
- Set **Game DOS (Close and Reopen)** to **FreeDOS** to use FreeDOS even when you have imported MS-DOS. Save the setting as a game option to switch only one game. Games that boot their own disk image use the DOS on it.
- **Built-in DOS Disk (Close and Reopen)** chooses which built-in disk boots when the content has no hard disk.
- **DOS Keyboard Layout (Close and Reopen)** sets the layout for games and newly created built-in disks. Existing disks keep their layout.
- `MS-DOS.hdd` and `FreeDOS.hdd` are in `geardox/System` inside RetroArch's save directory.

See [Libretro Core](Libretro-Core).
