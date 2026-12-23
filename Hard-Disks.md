The PC has four IDE positions for hard disks. A hard disk can be a disk image, a folder of your computer, a ZIP, or one of Geardox's built-in disks. This page explains how to attach them, and where their changes go.

Games opened from a folder or ZIP get a hard disk of their own, made by Geardox. See [Playing Games](Playing-Games). This page is about the disks you attach yourself.

On macOS, use `Cmd` instead of `Ctrl` in the shortcuts on this page.

## IDE Positions

The PC has two IDE channels, primary and secondary. Each channel takes two drives, a master and a slave. So there are four positions:

- **Primary Master**, which DOS sees as C:
- **Primary Slave**
- **Secondary Master**
- **Secondary Slave**

The CD-ROM drive uses one of these positions too, by default the Secondary Master. That position isn't available for hard disks. **Emulator → Machine → CD-ROM Drive** can move the CD-ROM drive. See [Machine Settings](Machine-Settings#drives).

DOS gives letters to the hard disks in order, starting with C:. The CD-ROM drive takes the next free letter.

## Image Formats

Geardox reads these hard disk images:

| Format | Notes |
| --- | --- |
| `.hdd` | A raw image of the whole disk. This is the format Geardox creates. |
| `.img`, `.hdm` | A raw image. When you drop one, a file larger than 8 MB is a hard disk image, and a smaller one a floppy image. **Attach...** takes a smaller one as a hard disk too. |
| `.vhd` | A fixed-size VHD image. Dynamic VHD images aren't supported. |
| `.chd` | A compressed hard disk image. Geardox never writes to it. See [Where the Changes Go](#where-the-changes-go). |
| `.h0` to `.h3` | A raw image that goes to a fixed position: `.h0` to the Primary Master, `.h1` to the Primary Slave, `.h2` to the Secondary Master, and `.h3` to the Secondary Slave. |

## The Built-in Disks

With no hard disk attached, the PC boots Geardox's built-in disk, with FreeDOS or your imported MS-DOS. See [Built-in DOS and MS-DOS](Built-in-DOS-and-MS-DOS).

**Drives → Hard Disks → Default Disk** chooses the disk that Geardox attaches when no hard disk is attached: **Built-in MS-DOS**, **Built-in FreeDOS**, a **Custom** image of your own, or **None**. See [Built-in DOS and MS-DOS](Built-in-DOS-and-MS-DOS#choosing-the-disk-that-boots).

## Attaching a Disk

The quickest way is to drop an image on the Geardox window:

- It takes the place of the built-in or default disk, usually as C:. This is for a DOS PC that you have already set up in an image.
- If C: is already one of your own disks, the image takes the next free position.
- An image named `.h0` to `.h3` goes to its own position.
- If the PC is off, it turns on and boots from the disks. If the PC is running, the change waits for the next reset. See [Changes Wait for a Reset](#changes-wait-for-a-reset).

To choose the position yourself, use the menu of each position in **Drives → Hard Disks**:

| Item | What it does |
| --- | --- |
| **Attach...** | Attaches an image, or a ZIP as a folder disk. |
| **Attach Folder...** | Attaches a folder of your computer as a disk. See [Folders and ZIPs as Disks](#folders-and-zips-as-disks). |
| **Attach Built-in MS-DOS**, **Attach Built-in FreeDOS** | Attaches a built-in disk at this position, for example next to a disk of your own. |
| **New Blank Disk...** | Creates a new disk image and attaches it. See [New Blank Disks](#new-blank-disks). |
| **Save Image As...** | Saves a copy of the disk. See [Saving a Disk as an Image](#saving-a-disk-as-an-image). |
| **Detach** | Removes the disk. |
| **Write Protected** | Protects the image from writes. Folder disks ignore it. |
| **Recent** | Attaches one of the last 10 images. |

The menu of each position shows the name and the size of its disk.

### Changes Wait for a Reset

As on a real PC, hard disks only change while the PC is off. When you attach or detach a disk while the PC is running, the change waits until the next reset, and Geardox tells you so. The position's menu shows **Attaches at the next reset**, or the disk that detaches at the next reset.

Use **Drives → Hard Disks → Reset to Apply Changes**, or **Geardox → Reset** (`Ctrl+Shift+R`).

If you detach or replace the C: disk of an open game, that reset also closes the game. Its saves are kept.

## Folders and ZIPs as Disks

**Attach Folder...** turns a folder of your computer into a FAT16 hard disk. A ZIP attached with **Attach...** works the same way. This is the easy way to copy files to and from the PC.

- The disk holds up to 2015 MB.
- DOS can't reach files buried too deep in folders. Geardox leaves them out, and tells you.
- Geardox shortens long names to DOS names.

To open a folder as a game rather than as a disk, use **Game → Open Game Folder...** instead. See [Playing Games](Playing-Games).

## Where the Changes Go

| Disk | Where DOS's writes go |
| --- | --- |
| The built-in disks, and your `.hdd`, `.img`, `.hdm`, `.vhd` and `.h0` to `.h3` images | Into the image itself. An image you can't write to, such as a read-only file, is write-protected. |
| `.chd` images | Into a working copy, a raw `.hdd` that Geardox makes at the first write, in `Disks` in the Save Files folder. The original file stays as it was. |
| A folder you can write to | Back into the folder, when the disk is detached or Geardox quits. |
| A ZIP, or a folder Geardox can't write to | Into a folder of its own, in `Disks` in the Save Files folder. The ZIP or folder stays as it was. |

Geardox writes the changes of an image about 2 seconds after the PC stops writing, and also when the PC turns off, when the disk is detached, and when Geardox quits. If it can't write them, it keeps them and tries again.

With **Emulator → Directories → Save Files → Next to Each Image**, the working copy of a `.chd` image goes next to the image. The changes of folders and ZIPs stay in `Disks`. See [Files and Folders](Files-and-Folders#choosing-other-folders).

## New Blank Disks

**New Blank Disk...**, in the menu of a position, creates a new hard disk image:

1. Choose the **Size**: 40, 100, 250, 500 or 2000 MB, or **Custom**, from 33 to 2047 MB, or from 1 MB for an unformatted disk.
2. Leave **Formatted** on to get a disk ready to use, with an empty FAT16 partition. Turn it off for a blank disk, which then needs FDISK and FORMAT in DOS.
3. Click **Create...** and choose where to save the file, as `.hdd`, or `.h0` to `.h3` to give it a fixed position.

Geardox attaches the new disk to the position. It never replaces an existing file.

A formatted blank disk has no DOS on it, so it doesn't boot by itself. To install DOS on it, see [Windows 3.11 and Windows 95](Windows-3.11-and-Windows-95), which starts by making a bootable disk.

## Saving a Disk as an Image

**Save Image As...**, in the menu of a position, copies the disk as it is now to a new `.hdd` or `.img` file. It works for any disk, including folders, ZIPs and a game's C: drive. The disk in use stays the same.

Geardox must be able to read all the files of the disk. The image can't go inside a folder that is a disk.

For the open game, **Game → Game Files → Save Hard Disk Image...** also saves a descriptor that plays the image with the game's settings. See [Game Descriptors](Game-Descriptors#saving-a-game-as-an-image).

## Booting From a Hard Disk

At a reset, the PC tries the floppy drive first, then the hard disk, then the CD-ROM. A floppy left in drive A: boots first. To boot the hard disk anyway, use **Geardox → Reset and Boot From → Hard Disk**. See [Machine Settings](Machine-Settings#power-reset-and-boot).

## Save States

Save states don't hold the contents of hard disk images. Instead, they record where each disk was in its writes. In the same session, loading a state undoes or redoes the writes made since, while Geardox still has them. The state saved at the end of a session also loads at the next launch, if the image hasn't changed. Geardox warns you when it can't put a disk back.

A folder or ZIP attached as a disk works like a game's drive: the state carries what DOS wrote on it. See [Save States, Rewind and Run-Ahead](Save-States-Rewind-and-Run-Ahead#save-states-and-the-disks).

## RetroArch

In RetroArch, hard disk images and folders are attached when the content loads, and can't be swapped later. An image loaded as content gets a working copy in `geardox/Disks` in RetroArch's save directory, so the original file stays as it was. See [Libretro Core](Libretro-Core#floppies-and-hard-disk-images).
