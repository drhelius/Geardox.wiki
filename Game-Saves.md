When you play a game from a folder or a ZIP, DOS writes to the game's C: drive: the game's saves, its configuration, and sometimes other files. This page explains where Geardox keeps those changes, and how they get back to your game's folder.

## When the Saves Are Written

While the game runs, DOS writes to the C: drive that Geardox built for the game. Geardox writes those changes back when the game closes, and also when you save a state on the desktop app. The game closes in any of these cases:

- You choose **Game → Close**, followed by the game's name.
- You open another game.
- You quit Geardox.
- The game turns the PC off itself.

**Geardox → Power Off** only turns the PC off. The game stays open, and its changes wait until it closes.

If Geardox stops without closing the game, for example after a crash, it keeps the writes that DOS made so far. The next time you open that game, Geardox tries to write them back. The very last writes before a crash may be lost.

**Game → Last Save Report...** lists the files the game saved or deleted the last time it closed or opened, and the ones that couldn't be written, with the reason. With a game open, it shows that game's report. With none open, the last game's. **Show Folder** opens the place where the game's saves go.

A game that boots its own [hard disk image](Game-Descriptors#a-hard-disk-image-as-c) works differently. Its writes go into the image, or its working copy, as the game runs.

## Where the Changes Go

The game's own files, such as its saves, go to one of two places:

| How you play | Where the game's changed files go |
| --- | --- |
| Desktop app, a game in a folder you can write to | Back into that folder |
| Desktop app, a game in a ZIP or a read-only folder | The `Saves` folder of the game, in Save Files |
| Desktop app, a game whose descriptor keeps files off C: with `leave_out`, or plays its own folder as its CD | The `Saves` folder of the game, in Save Files |
| RetroArch | The `Saves` folder of the game, in RetroArch's save directory, by default |

On the desktop app, **Game → Save Games To → The Save Files Folder** keeps the changes in `Saves` also for folders you can write to. In RetroArch, the **Game Saves (Close and Reopen)** core option chooses between **Save Directory**, the default, and **Game Folder**, which writes back into a game folder you can write to. These settings apply the next time you open a game.

A ZIP is never changed. Its game's saves always go to the `Saves` folder.

The rest of what DOS changed on C:, such as `AUTOEXEC.BAT` and `CONFIG.SYS`, never goes into your game's folder. Geardox keeps it in the game's folder in Save Files, and puts it back the next time the game opens.

## The Save Files Folder

The **Save Files folder** is where Geardox keeps what games and disks change. On the desktop app, it is the `Save Files` folder inside Geardox's settings folder. **Emulator → Directories → Save Files** shows it, and can choose another place. Files already saved stay where they are. See [Files and Folders](Files-and-Folders).

**Game → Game Files → Show Saves Folder** opens the game's folder in Save Files, described below. **Show Game Folder** opens the place of the game's files: its folder, its ZIP, or the folder of its hard disk image.

## The Game's Folder in Save Files

Each game has a folder of its own in `Games`, inside the Save Files folder. Its name is the game's name followed by a short code, as in `<name>.<id>`. In RetroArch, it is in `geardox/Games` inside RetroArch's save directory.

| In `<name>.<id>` | What it holds |
| --- | --- |
| `Saves` | The game's changed files, when they don't go into the game's folder |
| `C` | Files the game wrote elsewhere on C: |
| `C.hdd` | A working copy of the game's [hard disk image](Game-Descriptors#a-hard-disk-image-as-c), when the image itself isn't written |
| `FreeDOS`, `MS-DOS` | Changes to the DOS files, each DOS apart, including the [startup files](DOS-Memory-and-Startup-Files#startup-files) |
| `Disk` | Geardox's record of the game's drive, and the writes that are still waiting to go back |
| `Settings.ini` | The game's own settings, on the desktop app. See [Per-Game Settings](Per-Game-Settings). |
| `Keys.ini` | The game's key changes, on the desktop app. See [Keyboard Mapper](Keyboard-Mapper). |
| `<name>.gdox` | The descriptor that **Save Descriptor...** suggests, when it can't go in the game's folder |

In RetroArch, a game's settings are RetroArch's game options, and its key changes go to `geardox/Key Maps`. See [Libretro Core](Libretro-Core).

Geardox finds this folder by the game's name and the place of its files. If you change `name` in the descriptor, or move the game's files, Geardox looks for another folder.

## Deleted Files

In `Saves`, `FreeDOS` and `MS-DOS`, a `.deleted` list records the files the game removed. They then stay removed the next time the game opens.

New files keep their DOS names. Changed files keep the names they have on your computer.

## Changing the Game's Files

Geardox reads the game's files from your folder while the game runs. Edit that folder only while the game is closed, so that Geardox sees your changes the next time it opens. If a file can't be read during play, DOS gets a disk error.

## When Something Goes Wrong

The `Disk` folder holds the writes that are waiting to go back. If Geardox stops unexpectedly, or a file can't be written or deleted when the game closes, Geardox keeps them, and names the file and the reason, such as "in use by another program" or "the disk is full". It tries again the next time you open the game.

Until the waiting writes go back, the game doesn't open, and Geardox says which file is in the way. Close the program that has it open, such as an antivirus or a sync app, and open the game again. To give up those saves instead, use **Discard Waiting Saves** in **Game → Last Save Report...**. In RetroArch, delete the `Changes` file in the game's `Disk` folder.

If some of the files were written and others weren't, Geardox can't keep the rest for the next time. It tells you which files weren't saved.

If DOS left its file system in an unfinished state, for example because you closed the game while it was saving, Geardox keeps the whole drive, with its waiting writes, and tells you. The next time, the game goes on from that drive as it was left, when Geardox can rebuild it.

If Geardox can't rebuild that drive, for example because the game's files changed in the meantime, it moves the waiting writes to `Disk/Changes.refused`, and starts from your current files.

## Extra Hard Disks

A descriptor can attach extra hard disks to the game. See [Game Descriptor Reference](Game-Descriptor-Reference#drives).

- A disk made from a folder you can write to writes its changes back into that folder.
- A disk made from a ZIP or a read-only folder keeps its changes in a save folder of its own.
- A disk image keeps its changes in the image, or in its working copy. In RetroArch, an extra `.chd` image is read-only.

## Save States and the Game's Drive

On the desktop app, a save state of a game carries what it needs of the game's drive: the writes DOS made, and the names, sizes and dates of the files it needs. So it loads on another computer with the same game too. When you load it, the game's drive comes back as it was in the state.

Before the state loads, Geardox writes back what the game saved since, to the place you chose for the game's saves. So a save the game made after the state is kept. If the game is still writing to its drive at that moment, Geardox asks you to try again.

When one of the files the state needs is different, Geardox names it, and doesn't load the state. See [Save States, Rewind and Run-Ahead](Save-States-Rewind-and-Run-Ahead#save-states-and-the-disks).

## Two Copies of a Game

During a [network session](Network-Play), you can run the same game in several Geardox windows on one computer. The second machine keeps its changes in `Machine 2`, inside the game's save folder. The files of the first player stay with the first machine.
