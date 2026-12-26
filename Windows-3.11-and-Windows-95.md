Geardox runs Windows for Workgroups 3.11, Windows 95 and Windows 98, with the accelerated drivers of the Cirrus Logic cards. This page explains how to install each one on a hard disk image of its own, and how to set up its display, sound, network and 3D card.

You need your own copies of Windows and its drivers, and for Windows for Workgroups 3.11, of MS-DOS 6.22 too. Geardox doesn't include them.

On macOS, use `Cmd` instead of `Ctrl` in the shortcuts on this page.

## Before You Start

### A Hard Disk for Windows

Give Windows a hard disk image of its own, attached as the Primary Master, C:. It is an ordinary hard disk: Windows writes into the image, and everything you install stays there. Keep it apart from Geardox's [built-in disks](Built-in-DOS-and-MS-DOS).

Windows writes to its disk all the time. Before big changes, shut Windows down, then copy the image, to keep a working copy you can go back to.

### Machine Settings

Set the PC up in **Emulator → Machine** before you start. See [Machine Settings](Machine-Settings).

| Windows | Model | Main RAM | Video Card |
| --- | --- | --- | --- |
| Windows for Workgroups 3.11 | 486DX2-66 | 16 MB | Model Default, the GD5428 VL-Bus |
| Windows 95 | A Pentium, such as the Pentium 133 | 64 MB | VGA during Setup, then Model Default, the GD5446 PCI |
| Windows 98 | A Pentium MMX, or the Pentium II 266 for later games | 64 MB | Model Default, the GD5446 PCI |

Keep the default sound card, the Sound Blaster 16, and the default PS/2 mouse.

### Getting Files Into the PC

Install disks and drivers reach the PC in three ways:

- **Floppy images**: insert them with **Drives → Floppies → Drive 1 → Insert...**. A ZIP of all the disks of a set lets you change disks with **Drive 1 → Disk in Image**. When Geardox offers to put the next disk into drive B:, answer **No**, so that every disk stays available for drive A:. See [Floppy Disks](Floppy-Disks).
- **CD images**: drop them on the window, or use **Drives → CD-ROM → Insert Image...**. See [CD-ROM](CD-ROM).
- **A folder of your computer**: use **Drives → Hard Disks → Primary Slave → Attach Folder...**, and reset. It becomes a hard disk, usually D:. See [Hard Disks](Hard-Disks#folders-and-zips-as-disks).

### Setup Takes a While

Windows Setup copies many files. Use fast forward, `Ctrl+Shift+F`, while it copies. Turn it off when Setup asks something.

To make the disk itself faster, set **Emulator → Machine → Drive Timing** to **Fast** during Setup. A Windows disk uses the real timing of its drive otherwise.

## Windows for Workgroups 3.11

Windows for Workgroups 3.11 runs on top of DOS, so you install MS-DOS first.

### Step 1: Create the Hard Disk

1. Set up the machine as in [Machine Settings](#machine-settings): a 486DX2-66 with 16 MB.
2. Open **Drives → Hard Disks → Primary Master → New Blank Disk...**.
3. Choose **500 MB**, turn **Formatted** off, click **Create...**, and choose where to save the image. MS-DOS Setup will prepare the disk.

The new disk takes the place of the built-in disk.

### Step 2: Install MS-DOS 6.22

1. Insert a ZIP of the three MS-DOS 6.22 setup disks with **Drives → Floppies → Drive 1 → Insert...**, and answer **No** to drive B:. The first disk goes into drive A:.
2. Use **Geardox → Reset**. The PC boots from the floppy, and MS-DOS Setup starts.
3. Let Setup prepare the hard disk. It restarts the PC on its own.
4. When Setup asks for the next disk, choose it in **Drives → Floppies → Drive 1 → Disk in Image**.
5. When Setup is done, eject the floppy with **Drives → Floppies → Drive 1 → Eject**, and reset. The PC now boots MS-DOS from the hard disk.

MS-DOS 6.22 doesn't include a CD-ROM driver. To use the CD-ROM in DOS, add an ATAPI CD-ROM driver to `CONFIG.SYS`, and MSCDEX, which comes with MS-DOS, to `AUTOEXEC.BAT`. Add a DOS mouse driver too, for DOS programs. Windows has its own mouse driver.

### Step 3: Install Windows for Workgroups 3.11

1. Insert a ZIP of the eight Windows for Workgroups 3.11 setup disks with **Drives → Floppies → Drive 1 → Insert...**, and answer **No** to drive B:.
2. At the DOS prompt, type `A:` and then `SETUP`.
3. Follow Setup. Keep the standard VGA display for now. You can leave out the network, the printer and other parts you don't need.
4. When Setup asks for the next disk, choose it in **Drive 1 → Disk in Image**.
5. When Setup ends, eject the floppy.

To start Windows, type `WIN` at the DOS prompt. **File → Exit Windows** in the Program Manager returns to DOS.

### Step 4: Install the Cirrus Logic Driver

Windows 3.11 needs Cirrus Logic's own Windows 3.1 driver for the GD5426 and GD5428. Version 1.50 works.

1. Copy the driver files to the hard disk, for example to `C:\DRIVERS\CIRRUS`, through a folder attached as D:.
2. In Windows, open **Main → Windows Setup**, then **Options → Change System Settings**.
3. In the **Display** list, choose **Other display**, and type the folder with the driver files.
4. Choose a mode from the **GD5426/28** entries, such as 640×480 with 256 colors.
5. Restart Windows when Setup asks.

To change the resolution and colors later, use Windows Setup the same way, or Cirrus's SETRES utility. SETRES lists every mode the card's 2 MB can show, up to 1280×1024.

### Sound in Windows 3.11

Windows 3.11 needs a Windows driver for the Sound Blaster 16, such as Creative's. In its setup, use port 220, IRQ 5, DMA 1 and high DMA 5, and port 330 for MIDI.

## Windows 95

Windows 95 brings its own DOS, so you don't install MS-DOS first. You need a Windows 95 CD image, and a boot floppy with a CD-ROM driver, such as the startup disk of Windows 95.

### Step 1: Create the Hard Disk

1. Choose a Pentium and set **Main RAM** to **64 MB** in [Machine Settings](#machine-settings). Set **Video Card** to **VGA** for now, so that Setup installs the standard VGA driver.
2. Open **Drives → Hard Disks → Primary Master → New Blank Disk...**.
3. Choose **2000 MB**, turn **Formatted** off, click **Create...**, and choose where to save the image.

### Step 2: Prepare the Disk

1. Drop the boot floppy on the window, and the Windows 95 CD image too.
2. Use **Geardox → Reset**. The PC boots from the floppy, which gives the CD-ROM drive a letter.
3. Run `FDISK`, and create a primary DOS partition on the whole disk, so that it is the active one. If FDISK asks whether to enable large disk support, answer **No**, to use FAT16, which is how this was tested.
4. Reset, so that the PC boots the floppy again.
5. Run `FORMAT C:`.

### Step 3: Install Windows 95

1. Switch to the CD-ROM drive, and run `SETUP` from the CD.
2. Choose the **Typical** setup, and type your product key.
3. Let Setup detect the hardware. It finds the PC's board, the IDE drives, the CD-ROM, the PS/2 mouse and the Sound Blaster 16.
4. When Setup restarts the PC, eject the floppy, so that the PC boots from the hard disk.

After Setup, copy the CD's `WIN95` folder to `C:\WIN95`. When Windows asks for its CD to install a driver, point it to `C:\WIN95`.

**Shut Down** in the Start menu turns the PC off. Use **Geardox → Power On** to start Windows again.

### Step 4: Switch to the Cirrus Logic Card

1. Shut Windows down.
2. Set **Emulator → Machine → Video Card** to **Model Default**, which is the GD5446 PCI on a Pentium.
3. Use **Geardox → Power On**. Windows finds the new card and installs its own **Cirrus Logic 5446 PCI** driver.
4. Windows starts in 16 colors. Choose the resolution and colors in the desktop's **Properties → Settings**.

A change of colors needs the restart Windows offers. Restart when it asks.

Windows 95 also runs on the GD5428 cards of the 486 models, with its own Cirrus Logic driver.

### Sound in Windows 95

Windows 95 finds the Sound Blaster 16 during Setup, and installs its own driver.

### DirectX Games

Games for Windows 95 that use DirectX install it from their own CD. DirectX 5's setup offers a newer Cirrus Logic 5446 display driver. Accept it, and restart. If Windows then starts in Safe Mode, restart once more from the Start menu.

### Network

Windows 95 can play network games with other machines of a [network session](Network-Play):

1. Fit the network card with **Emulator → Machine → Network Card → NE2000 (ISA)**, and reset.
2. **Control Panel → Add New Hardware** finds an **NE2000 Compatible**. In its **Properties → Resources**, set the **Interrupt** to 10.
3. In **Control Panel → Network**, add **TCP/IP** from Microsoft, with the Windows CD files at hand.
4. Restart. Windows gets its address from the session's network.

For IPX games with DOS machines, set **IPX/SPX-compatible Protocol → Properties → Advanced → Frame Type** to **Ethernet II**, the framing that Geardox's DOS IPX driver uses.

The session's network is local, without access to the internet.

If two machines boot copies of the same Windows 95 disk, give each one its own computer name in **Control Panel → Network → Identification**.

### 3dfx Voodoo

Windows 95 can also use the [3dfx Voodoo](3dfx-Voodoo), with 3dfx's own driver kit for Windows 95. Version 3.01.00 works.

1. Turn on **Emulator → Machine → Video Card → 3dfx Voodoo Graphics**, and reset.
2. Windows finds a **PCI Early non-VGA Device**, and asks for its driver.
3. Unpack the driver kit to a folder the PC can reach, such as a CD image. Choose **Other Locations...**, and type that folder.
4. When Windows asks for the **Voodoo Graphics Drivers** disk, type the same folder again.

After the restart, the desktop's **Properties** has a **3dfx Voodoo Graphics** tab.

Some 3D games, such as GLQuake, need a desktop with more than 256 colors. If a game reports that it finds no display mode, set the colors to High Color, 16 bit, and restart.

## Windows 98

Windows 98 also brings its own DOS. You need a bootable Windows 98 CD image, such as the one of Windows 98 Second Edition, which is the version we tested. You don't need a boot floppy.

### Step 1: Create the Hard Disk

1. Choose a Pentium MMX or a Pentium II, and set **Main RAM** to **64 MB**. Leave **Video Card** at **Model Default**. If you want the 3dfx Voodoo, turn it on now.
2. Open **Drives → Hard Disks → Primary Master → New Blank Disk...**.
3. Choose **2000 MB**, turn **Formatted** off, click **Create...**, and choose where to save the image.

### Step 2: Prepare the Disk

1. Insert the Windows 98 CD image, and use **Geardox → Reset and Boot From → CD-ROM**.
2. In the CD's first menu, choose **Boot from CD-ROM** before the time runs out. In the next one, choose **Start Windows 98 Setup from CD-ROM**.
3. Let Setup configure the unallocated disk space. When it asks about large disk support, answer **No**, to use FAT16, which is how this was tested.
4. When Setup restarts the PC, the hard disk is still empty and can't boot. Use **Reset and Boot From → CD-ROM** again, and choose the same two options. Setup formats the disk and goes on.

### Step 3: Install Windows 98

1. Follow Setup, and type your product key when it asks. Setup restarts the PC several times, now from the hard disk.
2. Wait at **Updating System Settings**. It is the slowest part, because Windows writes its registry to the disk many times.

Windows 98 Second Edition includes drivers for the Cirrus Logic GD5446, the Sound Blaster 16, the joystick, the 3dfx Voodoo and the NE2000 network card. **Shut Down** turns the PC off.

After Setup, copy the CD's `WIN98` folder to `C:\WIN98`. When Windows asks for its CD to install a driver, point it to `C:\WIN98`.

### Games in Windows 98

- **DirectX**: Windows 98 Second Edition includes DirectX 6.1. DirectX 7.0a also works. Games that support the Voodoo can use it through Direct3D.
- **Speed**: We tested Quake II and Half-Life on the Pentium II 266. If your computer can't keep up, try a slower model.
- **Network**: Fit the **NE2000 (ISA)** card. In Windows, its **Interrupt** and port must match the card's, which are 10 and 300 unless you change them. For a [network session](Network-Play), set up TCP/IP or IPX as in [Windows 95](#network).

## RetroArch

In RetroArch, load the Windows hard disk image as content. The core writes its changes to a working copy in `geardox/Disks`, so your image stays as it was. See [Libretro Core](Libretro-Core).
