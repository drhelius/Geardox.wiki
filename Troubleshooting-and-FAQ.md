This page collects solutions to common problems. If yours isn't here, see [Reporting Bugs](Reporting-Bugs).

On macOS, use `Cmd` instead of `Ctrl` in every shortcut on this page.

## Starting

### Geardox doesn't open on Windows

Install the [Visual C++ Redistributable](https://go.microsoft.com/fwlink/?LinkId=746572). If your graphics driver has no OpenGL support, the [OpenGL Compatibility Pack](https://apps.microsoft.com/detail/9nqpsl29bfff) may help.

### Geardox doesn't open on Linux

The desktop zips need the SDL3 library. Install `libsdl3` from your distribution, or use the PPA or the RPM repository. See [Installation](Installation#linux).

### Homebrew asks me to trust the tap

Run `brew trust --tap drhelius/geardome`, and install again.

## Games

### The game opens at the DOS prompt

Geardox doesn't recognize the game, and says **Game not recognised**, or its descriptor names no program. Type the name of the game's program, or save a descriptor with **Game → Game Files → Save Descriptor...** so that it starts by itself next time. See [Playing Games](Playing-Games#make-a-game-start-by-itself).

### DOS says "Bad command or filename"

The program isn't in the current folder, or its name is different. Type `DIR` to list the files. In a descriptor, check the `exe` path under `[run]`, including any folder inside the game's folder.

### The game has no sound, or freezes when it plays sound

Check the Sound Blaster IRQ and DMA, even if music plays. A mismatch can leave speech and sound effects silent. With the game open, look under **Emulator → Machine → Sound Card**. The defaults are IRQ 5 and DMA 1. The [game database](Game-Database) selects IRQ 7 for some releases.

Choose **Game → Boot To → Setup**, or run the game's setup program from the DOS prompt. Select the same card, IRQ and DMA you saw in Geardox. Use port 220 and, for a Sound Blaster 16, high DMA 5 if asked. See [Playing Games](Playing-Games#boot-to).

You can also keep the game's saved setup and change the IRQ or DMA in Geardox to match. Reset the emulator after changing these settings. Geardox remembers them for this game. In a [game descriptor](Game-Descriptors), use `irq = 7` under `[sound]` for a game set up for IRQ 7.

### There is no MIDI music

The built-in synths need files that Geardox doesn't include. Add MT-32 ROMs or a sound bank in **Audio → Built-in Synths**, or start a synth outside Geardox and choose its port in **Audio → MIDI Out**. The last line of each menu shows what is missing. See [Audio and MIDI](Audio-and-MIDI#midi-music).

### The game runs too fast

Turn off **Turbo** with `Ctrl+Shift+T`, or choose a 386 in **Emulator → Machine → Model**, and reset. See [Machine Settings](Machine-Settings#turbo).

### The game reports "Runtime error 200" or "Divide error", or hangs at startup

Many games written in Turbo Pascal, and some others, crash on fast PCs. Choose a 386 in **Emulator → Machine → Model**, or turn off **Turbo**. In a descriptor, use `model = 386dx_33` or `turbo = off` under `[machine]`.

### An old game hangs, or stops with "Invalid Opcode"

A few games from the late 1980s and early 1990s need the CPU's prefetch queue, usually for their copy protection. The game database turns it on for the ones it knows. For another game, choose a 386 or a 486 in **Emulator → Machine → Model**, turn on **Prefetch Queue** in the same menu and reset, or set `prefetch = on` under `[machine]` in its descriptor. See [Prefetch Queue](Machine-Settings#prefetch-queue).

### The game asks for more memory

Raise **Emulator → Machine → Main RAM**, or set `ram_mb` under `[machine]` in its descriptor.

### The game asks for expanded memory (EMS)

Save a descriptor for the game with **Game → Game Files → Save Descriptor...**, and add `ems_kb` under `[dos]` with the amount it needs, in KB. See [DOS Memory and Startup Files](DOS-Memory-and-Startup-Files#expanded-memory).

### DOS says "Packed file is corrupt"

The game was packed with an early version of EXEPACK, and it loaded its packed program into the first 64 KB by itself. Save a descriptor for the game with **Game → Game Files → Save Descriptor...**, and add `memory = none` under `[dos]`. See [DOS Memory and Startup Files](DOS-Memory-and-Startup-Files#free-conventional-memory).

### The game asks for its CD

Insert the CD image with **Drives → CD-ROM → Insert Image...**, or add it to the game's descriptor with `cdrom` under `[drives]`. A CUE sheet needs all its track files. See [CD-ROM](CD-ROM).

### Geardox says the game needs MS-DOS

Import your MS-DOS with **DOS → MS-DOS → Import Setup Disks...**. See [Built-in DOS and MS-DOS](Built-in-DOS-and-MS-DOS#importing-ms-dos).

### The game runs on one DOS and fails on the other

Switch the game's DOS in **DOS → Game**. FreeDOS and MS-DOS leave different amounts of conventional memory. See [DOS Memory and Startup Files](DOS-Memory-and-Startup-Files#free-conventional-memory). A game that boots its own hard disk image always uses the DOS on the image.

### The game misbehaves after its setup edited the startup files

Edit them at the DOS prompt, for example with `EDIT C:\AUTOEXEC.BAT`. To go back to the startup files Geardox writes, use **Game → Game Files → Forget This Game's Changes**, and open the game again. This also undoes the game's other settings. See [Per-Game Settings](Per-Game-Settings#undoing-changes).

### The settings in the menus override the descriptor

Choose **Game Default** on the orange setting, or use **Game → Game Files → Forget This Game's Changes**, and open the game again. See [Per-Game Settings](Per-Game-Settings).

### The game database doesn't suit my copy

Change the settings in the menus, or save a descriptor with **Save Descriptor...** and edit it. A descriptor always wins over the database. See [Game Database](Game-Database).

## Saves

### My saves aren't in the game's folder

The saves of a game in a ZIP, a read-only folder, or with **Game → Save Games To → The Save Files Folder**, go to the game's folder in Save Files. **Game → Game Files → Show Saves Folder** opens it. **Game → Last Save Report...** shows what was saved when the game closed. See [Game Saves](Game-Saves).

### A game won't open because its saves are waiting

The last time the game closed, a file couldn't be written, and Geardox kept the change. It writes it back before the game opens, and the message names the file that is still in the way. Close the program that has that file open, such as an antivirus or a sync app, and open the game again. To give up those saves, use **Discard Waiting Saves** in **Game → Last Save Report...**. See [Game Saves](Game-Saves#when-something-goes-wrong).

### The games I installed are missing

A game opened from a folder has its own C: drive, so the built-in disk isn't there. Close the game, and use **Geardox → Power On**. With no hard disk attached, the default disk comes back.

Games installed on the FreeDOS disk aren't on the MS-DOS disk. Choose the disk in **Drives → Hard Disks → Default Disk**. If the other built-in disk is the only one attached, the change applies at the next reset. You can also attach both disks to copy games from one to the other. See [Built-in DOS and MS-DOS](Built-in-DOS-and-MS-DOS#choosing-the-disk-that-boots).

### A built-in disk is broken

Use **DOS → Recreate Built-in MS-DOS Disk...** or **Recreate Built-in FreeDOS Disk...**. This erases everything on the old disk.

## Disks

### A hard disk I attached isn't there

While the PC is running, hard disks only change at a reset. Use **Drives → Hard Disks → Reset to Apply Changes**, or **Geardox → Reset**. See [Hard Disks](Hard-Disks#changes-wait-for-a-reset).

### The PC boots from a floppy I forgot

At a reset, the PC tries drive A: first. Eject the floppy from **Drives → Floppies**, or use **Geardox → Reset and Boot From → Hard Disk**.

### A save state doesn't load

A state needs the same CD and hard disks it was saved with. If you inserted another floppy since then, insert the original one, or eject it. For a game, Geardox names the game's file that changed since the state was saved. The log of Geardox, which a terminal shows, tells you when the CD or a floppy differs.

A state made with other hardware restarts the PC with that hardware first. In RetroArch, the core options must match the state's hardware.

A state saved by an older version of Geardox may not load. Continue from the game's own save instead. See [Save States, Rewind and Run-Ahead](Save-States-Rewind-and-Run-Ahead#save-states-and-the-disks).

## Keyboard, Mouse and Gamepads

### The hotkeys don't work

If the window title shows Game Focus, press `Ctrl+F10` (`Cmd+F10` on macOS) to leave it. If only one shortcut fails, check for a [system keyboard shortcut](Keyboard#system-keyboard-shortcuts) that uses the same keys.

### The keyboard types the wrong characters

DOS expects a United States keyboard. Choose your layout in **DOS → Keyboard Layout**. See [Keyboard](Keyboard#your-keyboard-layout).

### A game needs keys that Geardox uses as hotkeys

Turn on **Input → Game Focus** with `Ctrl+F10` (`Cmd+F10` on macOS). If the game needs one of the [hotkeys that stay active](Keyboard#game-focus), change it in **Emulator → Hotkeys**.

If a key works on its own but fails while you hold `Ctrl`, check for [system keyboard shortcuts](Keyboard#system-keyboard-shortcuts).

### The mouse stops at the edge of the window

Press `Ctrl+F11` to capture the mouse. It then moves freely, and stays in the window. See [Keyboard](Keyboard#capture-mouse).

### My gamepad still uses the same buttons in every game

Open **Input → Gamepad Layout...** and choose the player. Check **Automatic mapping**. A game can be recognized without having a layout for that player.

Check that **Input → Automatic Gamepad Mapping** is on and the gamepad's **Use As** is set to **Keyboard and Mouse**. If you customized the controls before upgrading, Geardox may have left automatic mapping off to keep them.

If you see **Skipped for .gdox files**, Geardox opened a descriptor. To use the database layout, open the game's folder or ZIP without a `.gdox` file at the top level. See [Automatic Gamepad Mapping](Gamepads-Joysticks-and-Mouse#automatic-gamepad-mapping).

### The game doesn't see my joystick

The game port is empty by default. Choose a joystick in **Input → Emulated Joystick**, usually **Gravis GamePad**, and set **Input → Host Gamepad 1 → Use As** to **Joystick**. Then choose the joystick in the game's setup. See [Gamepads, Joysticks and Mouse](Gamepads-Joysticks-and-Mouse#the-gamepad-as-a-joystick).

## Network

### A network game runs slowly for everyone

Most DOS network games wait for the slowest machine at each turn. **Network → Machines** shows the delay to each machine. See [Network Play](Network-Play#speed-and-delay).

### The others can't join over the internet

Forward the host's port, 28183 by default, for TCP and UDP, in the host's router. The others need the router's public address. See [Network Play](Network-Play#playing-over-the-internet).

## Video and Audio

### The picture tears or stutters

Turn on **Video → Vertical Sync**. See [Video and Shaders](Video-and-Shaders#vertical-sync).

### The sound crackles

Raise **Audio → Buffer Size**. See [Audio and MIDI](Audio-and-MIDI#buffer-size).

## Save States and Rewind

### Rewind does nothing

In the desktop app, rewind is off by default. Turn it on in **Geardox → Rewind → Enabled**, then hold `Ctrl+Shift+B`.

In RetroArch, turn on **Rewind Support** in **Quick Menu → Rewind**. If it's already on, try a [larger rewind buffer](Libretro-Core#rewind).

## RetroArch

### RetroArch doesn't offer Geardox for some files

Run **Online Updater → Update Core Info Files**. Check that the [core supports the file type](Libretro-Core#loading-content).

### The keyboard doesn't reach the game

Turn on RetroArch's Game Focus, `Scroll Lock` by default. See [Libretro Core](Libretro-Core#keyboard).

### Run-ahead damages the game's files

Use RetroArch's single instance mode or preemptive frames for run-ahead. The second instance mode isn't supported. See [Libretro Core](Libretro-Core#run-ahead).
