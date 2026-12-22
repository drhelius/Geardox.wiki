The PC has two floppy drives, A: and B:. This page explains the disk images Geardox reads, how to insert and swap disks, and where the changes to them go.

On macOS, use `Cmd` instead of `Ctrl` in the shortcuts on this page.

## Drives and Disk Types

Each drive can be a 360 KB or 1.2 MB 5.25-inch drive, or a 720 KB, 1.44 MB or 2.88 MB 3.5-inch drive. Choose the drives in **Emulator → Machine → Floppy A** and **Floppy B**. See [Machine Settings](Machine-Settings#drives).

With **Auto**, the default, Geardox picks a drive for the disk in it at each power on and reset. A 720 KB disk, or an empty drive, gets a 1.44 MB drive, which reads both. A disk with more sectors on each track than a 1.44 MB disk, such as an extended format disk, gets a 2.88 MB drive.

## Image Formats

| Format | Notes |
| --- | --- |
| `.img`, `.ima`, `.vfd`, `.flp`, `.dsk`, `.xdf`, `.hdm` | Raw images, a copy of every sector of the disk. An `.img` or `.hdm` larger than 8 MB is a hard disk image instead. |
| `.bin` | A raw image, when its size is the size of a floppy. |
| `.d77`, `.d88` | Images that describe each track, and can hold several disks in one file. |
| `.mfm` | HxC images of the magnetic tracks, which can hold copy-protected disks. |
| `.zip` | A ZIP of floppy images, such as a game's install disks. |
| `.m3u` | A playlist, a text file with one image per line. |

## Inserting a Disk

The quickest way is to drop the image on the Geardox window. It goes into drive A: right away, with no restart, as on a real PC. A disk that was in the drive comes out first. When you drop a single image, the disk in drive B: comes out too.

To choose the drive, use **Drives → Floppies → Drive 1** or **Drive 2**:

| Item | What it does |
| --- | --- |
| **Insert...** | Inserts an image. |
| **New Blank Disk...** | Creates a new disk and inserts it. See [New Blank Disks](#new-blank-disks). |
| **Eject** | Takes the disk out. |
| **Disk in Image** | Chooses the disk of an image or ZIP that holds several. |
| **Write Protected** | Protects the disk from writes, like the tab of a real floppy. |
| **Save Changes** | Writes the changes now. See [Saving Disk Changes](#saving-disk-changes). |
| **Save As...** | Saves the disk to a new file. |
| **Discard Changes...** | Takes the disk back to its last saved contents. |
| **Recent** | Inserts one of the last 10 images. |

**Drives → Floppies → Swap Floppy 1 and 2** swaps the disks of the two drives.

### Disks With Several Disks Inside

A ZIP of floppy images, a `.d77` file with several disks, or an `.m3u` playlist holds a set of disks:

- When you drop one on the window, the first disk goes into drive A:, and the next one into drive B:.
- When you insert one with **Drive 1 → Insert...**, Geardox asks whether to put the next disk into drive B: too.
- **Disk in Image**, in the menu of each drive, chooses another disk of the set. A disk that is already in the other drive is grayed out.
- When you drop a ZIP, its boot disk goes into drive A:, if it has one.

This is how you change disks when an installer asks for the next one. See [DOS Basics](DOS-Basics#installing-a-game-from-floppies).

## Saving Disk Changes

When DOS writes to a floppy, the changes are held in Geardox first. They are saved about 3 seconds after the PC stops writing, when you eject the disk, and when Geardox quits. The drive's menu shows **Unsaved changes** while they wait.

**Drives → Floppies → Remember Changes** chooses where they go:

| Choice | Where the writes go |
| --- | --- |
| **Working Copy** | The default. The image is never written. The changes go to a copy of the disk, in `Disks` in the Save Files folder. The next time you insert the same image, Geardox uses the copy. |
| **Original Image** | The changes go straight into the image file. ZIPs, `.mfm` images, images with several disks and read-only files use a working copy anyway. So do a game's floppies, when the game's saves go to the Save Files folder. |
| **Off** | Disks go in write-protected, and Geardox never saves them by itself. **Save As...** still writes a disk to a new file. |

The choice applies from the next disk you insert.

To start over from the original image, delete its working copy from the `Disks` folder. Its name is the image's name followed by a code and `.geardox.d77`. With **Emulator → Directories → Save Files → Next to Each Image**, working copies go next to their image. See [Files and Folders](Files-and-Folders#choosing-other-folders).

### Save As

**Save As...** writes the disk to a new file, with its changes. The new file then becomes the disk, and later changes go there.

- A `.d77` file can hold any disk.
- A raw file, such as `.img`, needs a disk whose tracks have a regular layout of sectors. Use `.d77` for the others.

## New Blank Disks

**New Blank Disk...**, in the menu of a drive, creates a new disk and inserts it:

1. Choose the **Disk type**: 360 KB 5.25, 720 KB 3.5, 1.2 MB 5.25, 1.44 MB 3.5, the default, or 2.88 MB 3.5.
2. Leave **Formatted** on for an empty data disk, ready to use. Turn it off for a disk that needs formatting in DOS first.
3. Click **Create...** and choose where to save it. An unformatted disk can only be saved as `.d77`.

A formatted blank disk holds data only. It doesn't boot.

## Booting From a Floppy

At a reset, the PC tries drive A: first. A disk left in drive A: boots before the hard disk. To boot the hard disk anyway, eject the floppy, or use **Geardox → Reset and Boot From → Hard Disk**. See [Machine Settings](Machine-Settings#boot-order).

For a game that boots from its own floppy, a descriptor can insert it and boot from it. See [Game Descriptors](Game-Descriptors#a-game-that-needs-floppies).

## Save States

Save states hold the floppies in the drives, with their contents. If you load a state whose disk Geardox can't match to a file, the disk comes back write-protected, as a **Saved-state image**. Use **Save As...** to write it to a file.

## Drive Activity

A small icon in the corner of the picture lights up when a drive works. **Emulator → Notifications → Drive Activity** turns these icons on and off for each kind of drive.

## RetroArch

In RetroArch, use **Disc Control** to change floppies. Floppies use a working copy in `geardox/Disks` in RetroArch's save directory. The save disk of the **Save Disk (Close and Reopen)** option is written directly. See [Libretro Core](Libretro-Core#changing-discs-and-floppies).
