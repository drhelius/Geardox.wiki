Geardox is also a **libretro core**. Libretro is an interface that lets one emulator run inside many frontends, the best known being RetroArch. The core runs the same emulation as the desktop app, on many more platforms, such as Android, iOS, consoles and handhelds.

This guide explains how to install the core, load games, configure controls and use the core options. See also the [Libretro documentation for Geardox](https://docs.libretro.com/library/geardox/).

## Getting the Core

If your RetroArch offers **Online Updater → Core Downloader**, select **DOS (Geardox)** there. Otherwise, see the RetroArch instructions for your platform.

Also run **Online Updater → Update Core Info Files**. RetroArch uses these files to know which file types the core opens.

The core needs no BIOS or system files. The BIOS and FreeDOS are built in.

## Loading Content

The core opens these as content:

| Content | What happens |
| --- | --- |
| A game descriptor, `.gdox` | The game opens with its settings, on a C: drive that Geardox builds, or on the hard disk image the descriptor names. See [Game Descriptors](Game-Descriptors). |
| A game's folder or ZIP | The core looks for a descriptor at its top, then in the [game database](Game-Database). Without either, the game opens at the DOS prompt, in its folder on C:. |
| A DOS program, `.exe`, `.com` or `.bat` | The game in that folder opens. If the core doesn't know it, it runs that program. |
| A CD image, `.cue`, `.iso`, `.chd`, `.ins` or `.gog` | The disc goes into the CD-ROM drive, next to the [built-in disk](Built-in-DOS-and-MS-DOS). |
| A floppy image, or a ZIP of floppy images | The disk goes into drive A:, next to the built-in disk. The PC tries the floppy first when it boots. A ZIP boots from its boot disk. |
| A hard disk image | It becomes the PC's hard disk, instead of the built-in disk. See [Hard Disks](Hard-Disks). |
| An `.m3u` playlist | A list of CDs, floppies, ZIPs of floppies, hard disk images and folders. |

With no content, the core starts the built-in disk at the DOS prompt. **Boot Device (restart)** chooses what the PC tries to boot, and **Built-in DOS Disk (restart)** can leave the built-in disk out.

A ZIP is never a CD image. To play a CD game, load the descriptor, the folder, or the CD image itself.

### Playlists

An `.m3u` playlist is a text file with one file per line. The core accepts CDs, floppies, ZIPs of floppies, hard disk images and folders in it, but not games or other playlists:

- The CDs and floppies go into the Disc Control list, so you can change them while you play.
- The hard disk images and folders are attached when the content loads.
- A line written as `path|label` gives the entry a label.
- A line `#SAVEDISK:LABEL` adds a blank, formatted floppy for saving your games, named after `LABEL`.

## Changing Discs and Floppies

RetroArch's **Disc Control** menu swaps CDs and floppies. Each drive keeps its own disk, so a CD game keeps its disc while you change floppies.

- CDs go into the CD-ROM drive.
- Floppies go into drive A:, or B: when the **Disk Control Floppy Drive** option says so.
- With **Floppy MultiDrive (restart)** on, the next floppy of the list goes into drive B: when disk content loads.
- With **Save Disk (restart)** on, the list of disk content has a blank, formatted 1.44 MB floppy for your saves.

A game opened from a descriptor uses the floppies its descriptor lists.

Hard disks are attached when the content loads. You can't swap them later.

## Games

Games work as on the desktop app. The core reads a game's folder where it is, and unpacks a game's ZIP to a temporary folder. A few core options take the place of the **Game** menu:

- **Game Descriptors (restart)** turns descriptors and game folders off. A folder or a game's ZIP then becomes a data disk, next to the built-in disk.
- **Game Database (restart)** turns recognition on and off.
- **Game In Folder (restart)** picks the game, from 1 to 8, when a folder has several. Without it, the first one by name opens.
- **Game Runs (restart)** chooses what starts: **Game**, **3dfx Voodoo**, **Setup** or **DOS Prompt**. See [Playing Games](Playing-Games#boot-to).
- **Game Saves (restart)** chooses where a game's changed files go. **Save Directory**, the default, keeps them in RetroArch's save directory. **Game Folder** writes them back into the game's folder. A ZIP or a read-only folder always uses the save directory. See [Game Saves](Game-Saves).

The core hides the machine options that the game's descriptor sets, and shows them again when the game ends.

In a descriptor, `on_exit = poweroff` and `on_exit = quit` both close the content. The core uses `write_back`, `aspect_ratio`, `native_resolution`, `mouse_sensitivity` and each gamepad's `mouse_speed` and `mouse_dead_zone`. RetroArch handles save states, captures, scaling and shaders. Choose [Automatic Gamepad](#automatic-gamepad) to use the descriptor's button assignments and mouse control. The gamepad `use` setting and the volume and mute keys apply to the desktop app only.

## DOS

- **Game DOS (restart)** is **MS-DOS When Found** by default: games run on your imported MS-DOS when there is one, unless their descriptor chooses FreeDOS. Set it to **FreeDOS** to run every game on FreeDOS. Save it as a game option to switch only one game. A game that boots its own hard disk image uses the DOS on the image.
- **Built-in DOS Disk (restart)** chooses which built-in disk boots when the content has no hard disk.
- **DOS Keyboard Layout (restart)** sets up DOS for your keyboard. See [Built-in DOS and MS-DOS](Built-in-DOS-and-MS-DOS#keyboard-layout).

To use your own MS-DOS, put its setup disk images, or a ZIP of them, in `geardox/msdos` inside RetroArch's system directory. The core imports them when content loads, and checks them again on later loads. Remove them to go back to FreeDOS.

## Files

The core keeps its files in a `geardox` folder inside RetroArch's **save** directory:

| Folder | What it holds |
| --- | --- |
| `System` | The built-in disks `FreeDOS.hdd` and `MS-DOS.hdd`, and your imports |
| `Games` | A folder for each game, with what DOS changed. See [Game Saves](Game-Saves). |
| `Disks` | The working copies of floppies and hard disk images, the save disks, and the changes to folders and ZIPs used as data disks |
| `CMOS` | The BIOS settings of each PC model |
| `Key Maps` | The key changes. See [Keyboard Mapper](Keyboard-Mapper). |
| `Temp` | The ZIPs the core unpacks while a game runs |

It looks for the files you supply in a `geardox` folder inside RetroArch's **system** directory:

| Folder | What to put there |
| --- | --- |
| `msdos` | The MS-DOS setup disk images, or a ZIP of them |
| `ultrasnd` | The Gravis UltraSound install disks, or a ZIP of them. See [Gravis UltraSound](Gravis-UltraSound). |
| `3dfx` | The 3dfx Voodoo driver's ZIP, or `GLIDE2X.OVL`. See [3dfx Voodoo](3dfx-Voodoo). |
| `mt32` | Your MT-32 or CM-32L ROMs. The system directory itself works too. |
| `soundfonts` | A General MIDI sound bank, `.sf2` or `.sf3` |

### Floppies and Hard Disk Images

The core keeps your original images as they are, in most cases:

- A floppy gets a working copy in `geardox/Disks` at its first write. The copy is used again the next time you insert the same disk. Delete it to start over from the original.
- A hard disk image loaded as content gets a working copy in `geardox/Disks` at its first write too, named `<name>.save.<ext>`, or `<name>.save.hdd` for a `.chd`.
- A hard disk image that a descriptor attaches as an extra disk is written directly, when you can write to it. An extra `.chd` image is read-only.
- The image of a game that boots its own image is written directly too, when **Game Saves (restart)** is **Game Folder**. A `.chd` image always gets a working copy.

### BIOS Settings

**CMOS (restart)** chooses where the BIOS settings are kept. **Shared**, the default, keeps one set for each PC model, in `geardox/CMOS`. **Per Game** keeps them in RetroArch's save file of each content.

## Save States

Save states in the core hold the PC, but not the contents of its disks. Unlike the desktop app, they don't carry a game's drive.

- A state from the same session, or from the end of the last one, finds the disks as they were. Loading it undoes or redoes the hard disk writes made since.
- When a hard disk can't go back, the state loads with a warning. For a drive made from a folder or ZIP, Geardox then writes back only the files that DOS saved, until the game closes.
- If the state used other discs or floppies, the core ejects the current ones, or finds the right ones in the Disc Control list. If one is missing from the list, add it and try again. The contents of a floppy don't go back.
- A state must come from the same PC: the same model, memory, cards and drives. Only the CPU speed may differ, and the state brings back its Turbo setting.
- States of the desktop app don't load in the core, and states of the core don't load in the desktop app.

### Rewind

RetroArch needs enough room in its rewind buffer for a whole save state, even though it stores only the differences between states. The more RAM you give the PC, the larger its states get. With 32 MB of RAM and 3dfx Voodoo enabled, a state takes about 39 MB. RetroArch's default 20 MB buffer is too small to record any rewind history for that PC.

1. With a game running, open **Quick Menu → Rewind** and turn on **Rewind Support**.
2. Set **Rewind Buffer Size (MB)** to **250** to start with. Increase it if you want to go back further.
3. Turn **Rewind Support** off and back on to apply the new size.
4. To keep these settings for Geardox, choose **Quick Menu → Overrides → Save Core Overrides**.

### Run-Ahead

Use RetroArch's single instance mode, or its preemptive frames. Second instance mode isn't supported. Both instances would use the same disks, and the game's files could be damaged.

## Core Options

Options whose name ends with **(restart)** need the content to start again. Some apply at a reset of the content. If a change doesn't apply, close the content and load it again. The other options apply at once.

### Video

| Option | Choices | Default |
| --- | --- | --- |
| **Aspect Ratio** | 1:1 PAR, 4:3 DAR, 16:9 DAR, 16:10 DAR | 4:3 DAR |
| **Native Resolution** | Enabled, Disabled. See [Video and Shaders](Video-and-Shaders#native-resolution). | Enabled |
| **CGA Output** | Auto, RGB Monitor, Composite Monitor. See [Video and Shaders](Video-and-Shaders#cga-output). | Auto |
| **Frameskip** | Disabled, Auto, Manual. Auto skips frames when the sound is about to break up. | Disabled |
| **Frameskip Threshold (%)** | 15 to 60, in steps of 3. It appears with Frameskip on Manual. | 33 |

### Audio

**FM Volume**, **PCM Volume**, **CD-DA Volume**, **Buzzer Volume**, **GUS Volume**, **Built-in MT-32 Volume** and **Built-in General MIDI Volume** each go from 0 to 200, in percent, with 100 as the default. PCM is the digital sound of the Sound Blaster, Buzzer is the PC speaker, and GUS is the Gravis UltraSound.

### Input

| Option | Choices | Default |
| --- | --- | --- |
| **Joystick** | None, Joystick, Gravis GamePad, CH FlightStick Pro. See [Gamepads, Joysticks and Mouse](Gamepads-Joysticks-and-Mouse#the-gamepad-as-a-joystick). | None |
| **Mouse Sensitivity** | 1 to 15 | 7 |
| **Virtual Keyboard Button** | Auto, L3, R3 or Off. See [Virtual Keyboard](#virtual-keyboard). | Auto |
| **Virtual Keyboard Position** | Bottom or Top. Choose which edge of the picture the keyboard covers. | Bottom |
| **Virtual Keyboard Opacity** | 50%, 65%, 85% or 100%. Higher values hide more of the game behind the keys. | 85% |
| **Gamepad 1 Moves Mouse With** | Left Stick, Right Stick, D-Pad, Off | Left Stick |
| **Gamepad 1 Mouse Buttons** | B and A, Y and X, L and R, L2 and R2, Off. The first button is the left click. | B and A |
| **Gamepad 2 Moves Mouse With** | As for gamepad 1 | Left Stick |
| **Gamepad 2 Mouse Buttons** | As for gamepad 1 | B and A |
| **Gamepad Mouse Speed** | 1 to 15 | 5 |

### CD-ROM and Floppy

| Option | Choices | Default |
| --- | --- | --- |
| **Preload CD-ROM (restart)** | Disabled, Enabled. Loads the whole CD into memory. | Disabled |
| **Disk Control Floppy Drive** | Floppy 1, Floppy 2 | Floppy 1 |
| **Floppy MultiDrive (restart)** | Disabled, Enabled | Disabled |
| **Save Disk (restart)** | Disabled, Enabled | Disabled |

### System

These options set up the PC, as **Emulator → Machine** does on the desktop app. See [Machine Settings](Machine-Settings).

| Option | Choices | Default |
| --- | --- | --- |
| **Model (restart)** | 386SX-20, 386DX-33, 486DX-33, 486SX-33, 486DX2-66, 486DX4-100, Pentium 75, 90, 100, 133, 166 and 200 | 486DX2-66 |
| **CPU Speed (restart)** | Model Default, or 16, 20, 25, 33, 40, 50, 60, 66, 75, 90, 100, 120, 133, 166 or 200 MHz | Model Default |
| **Main RAM (restart)** | 1, 2, 4, 8, 16, 32, 64 or 128 MB. A size the model doesn't have uses the next one up, or its largest. | 8 MB |
| **FPU (restart)** | 80387, None | 80387 |
| **Floppy A Drive (restart)**, **Floppy B Drive (restart)** | Auto, 360 KB 5.25, 1.2 MB 5.25, 720 KB 3.5, 1.44 MB 3.5, 2.88 MB 3.5 | Auto |
| **Video Card (restart)** | Model Default, IBM CGA, IBM EGA, VGA, and the Cirrus Logic GD5428 ISA, GD5428 VL-Bus and GD5446 PCI | Model Default |
| **3dfx Voodoo Graphics (restart)** | Off, On. Pentium models only. | Off |
| **Mouse (restart)** | None, PS/2, Serial (COM1) | PS/2 |
| **CD-ROM Drive (restart)** | None, Primary Master, Primary Slave, Secondary Master, Secondary Slave | Secondary Master |
| **CD-ROM Speed (restart)** | 1x, 2x, 4x, 8x | 4x |
| **Drive Timing (restart)** | Auto, Real, Fast | Auto |
| **Sound Card (restart)** | None, AdLib, Sound Blaster 1.5, 2.0, Pro, Pro 2 and 16 | Sound Blaster 16 |
| **Sound Card IRQ (restart)** | 5, 7 | 5 |
| **Sound Card DMA (restart)** | 1, 3 | 1 |
| **MPU-401 (restart)** | Intelligent, UART Only, Off | Intelligent |
| **Gravis UltraSound (restart)** | Off, On | Off |
| **MIDI Out** | Built-in Synth, External Port | Built-in Synth |
| **Built-in MT-32 Model** | Auto, MT-32 (old), MT-32 (new), CM-32L | Auto |
| **Serial Link (restart)** | None, Null Modem, Modem. It appears during a netplay session. | None |
| **Turbo** | On, Off. Off runs the CPU at a third of its speed. | On |
| **Boot Device (restart)** | Auto, Floppy 1, Floppy 2, Hard Disk, CD-ROM. Games choose their own. | Auto |
| **BIOS Boot Menu (restart)** | Disabled, Enabled | Disabled |
| **CMOS (restart)** | Shared, Per Game | Shared |
| **Clock Start (restart)** | Host time, or Fixed date, which starts on January 1, 1990 | Host time |
| **CPU Dynarec** | Enabled, Disabled. Some platforms don't have it. | Enabled |
| **3dfx Voodoo Render Thread** | On, Off. Some platforms don't have it. | On |

The game and DOS options, described in [Games](#games) and [DOS](#dos), are in the same category:

| Option | Choices | Default |
| --- | --- | --- |
| **Game Descriptors (restart)** | Enabled, Disabled | Enabled |
| **Game Database (restart)** | Enabled, Disabled | Enabled |
| **Game In Folder (restart)** | 1 to 8 | 1 |
| **Game Runs (restart)** | Game, 3dfx Voodoo, Setup, DOS Prompt | Game |
| **Game Saves (restart)** | Save Directory, Game Folder | Save Directory |
| **Game DOS (restart)** | MS-DOS When Found, FreeDOS | MS-DOS When Found |
| **DOS Keyboard Layout (restart)** | United States and 13 other layouts | United States |
| **Built-in DOS Disk (restart)** | MS-DOS When Found, FreeDOS, disabled | MS-DOS When Found |

## Controllers

Choose the device for each port in **Quick Menu → Controls**. Both ports offer **Keyboard and Mouse** (the default), **Automatic Gamepad** and **None**. Port 1 also offers **PC Joystick**.

### Automatic Gamepad

Choose **Automatic Gamepad** to use the game's layout from the [game database](Game-Database) or a [descriptor](Game-Descriptor-Reference#pad1-and-pad2). RetroArch shows the action names when the layout supplies them. The keys go through the descriptor's `[keys]` changes.

The core uses the [default assignments](Gamepads-Joysticks-and-Mouse#the-gamepad-as-keyboard-and-mouse) for any buttons the layout leaves out, or for the whole gamepad if there is no layout. Match the face buttons by position. The descriptor's `a`, `b`, `x` and `y` are B, A, Y and X on the RetroPad.

To use the **Moves Mouse With** and **Mouse Buttons** core options instead, choose **Keyboard and Mouse**.

### Keyboard and Mouse

A gamepad on a **Keyboard and Mouse** port moves the PC's mouse with its left stick, and clicks with B and A. For port 1, the **Gamepad 1 Moves Mouse With** and **Gamepad 1 Mouse Buttons** options change this. Port 2 has the same options for gamepad 2.

L3 on port 1 opens the [virtual keyboard](#virtual-keyboard) by default. The other buttons press no keys until you give them one. Assign keyboard keys to them in RetroArch's controls, and save a game remap file. The keys also go through the descriptor's `[keys]` changes.

### PC Joystick

A gamepad on **PC Joystick** drives the PC's game port, as the joystick chosen with the **Joystick** option. That option is **None** by default, so choose a joystick first:

| Button | Joystick |
| --- | --- |
| D-pad and left stick | The stick. On the CH FlightStick Pro, the D-pad is the hat. |
| B | Button 1 |
| A | Button 2 |
| Y | Button 3 |
| X | Button 4 |
| Right stick, up and down | The throttle of the CH FlightStick Pro |

### The Mouse

Your own mouse drives the PC's mouse whatever the ports are set to. **Mouse Sensitivity** sets the speed of the PC's mouse. While the virtual keyboard is open, the mouse operates the keyboard.

## Virtual Keyboard

The default shortcut on port 1 is **L3**. It shows or hides the [virtual keyboard](Keyboard#virtual-keyboard) while the game runs. With RetroArch's Game Focus on, you can also press `Ctrl+F4` (`Cmd+F4` on Apple systems).

In **Quick Menu → Core Options → Input**, **Virtual Keyboard Button** defaults to **Auto**, which prefers L3. With **Automatic Gamepad**, if the game uses L3, **Auto** tries R3. If both are in use, it leaves both to the game. Choose **L3** or **R3** to use a specific stick button, or **Off** to disable the gamepad shortcut. The keyboard hotkey still works.

**Virtual Keyboard Position** sets the keyboard at the bottom or top of the picture. Moving it with the arrow above the numeric keypad or the right shoulder button also updates this option in frontends that support changes from the core.

Move with the D-pad or left stick. On the RetroPad, **B** presses the selected key, **Y** holds or releases it, **A** closes the keyboard and **R** moves it to the other edge of the screen. See [Using a Gamepad](Keyboard#using-a-gamepad) for the full controls. You can also click or tap the keys.

In low-resolution games, the core temporarily increases the output resolution to keep the labels readable. RetroArch screenshots taken while the keyboard is open can include it.

## Keyboard

The keyboard always reaches the PC. RetroArch uses many keys for its own hotkeys, so turn on RetroArch's **Game Focus**, `Scroll Lock` by default, to play. The core reminds you of this when content loads.

The [keyboard mapper](Keyboard-Mapper) works in the core too, with `Ctrl+F1` to open it and `Ctrl+F2` to turn the game's changes off and on. On Apple systems, use `Cmd` instead of `Ctrl`. These hotkeys need Game Focus on. Use the mouse, or a touch screen, to click the keys of the mapper.

The core keeps the key changes in `geardox/Key Maps`, in the save directory:

- The game's changes are in a `.keys` file named after the content.
- The **All Games** changes are in `geardox.keys`.

## MIDI

**MIDI Out** chooses where MIDI music plays:

- **Built-in Synth**, the default, plays it inside the core. MT-32 music needs MT-32 ROMs in `geardox/mt32` in the system directory, or in the system directory itself. General MIDI music needs a sound bank in `geardox/soundfonts`. When only one of them is there, it plays both kinds of music. When neither is, the core tells you what to add.
- **External Port** sends the music to RetroArch's MIDI output. Turn it on, and choose the port, in RetroArch's **Settings → Audio → MIDI**.

To choose a different ROM folder or SoundFont for one game, set `mt32_rom_dir` or `gm_soundfont_file` in its descriptor. See [Synth Files for One Game](Game-Descriptor-Reference#synth-files-for-one-game) and [Audio and MIDI](Audio-and-MIDI#midi-music).

## Netplay

RetroArch's netplay connects the machines of the players, as a [network session](Network-Play) does on the desktop app. Each machine runs on its own, and netplay carries their network and serial traffic. Up to 8 machines can join.

- Starting a session fits the NE2000 network card, when the machine has no network card and no serial link.
- **Serial Link (restart)** appears during a session. It connects COM1 as a null modem or a modem, or COM2 when a serial mouse uses COM1. A descriptor's own setting wins.
- When the network devices change, a game that has just started restarts by itself. For one that has run longer, the core asks you to restart the content.

## What the Core Doesn't Have

These features are only in the desktop app:

- The [debugger](Debugger), the [MCP server](MCP-Server-and-Agent-Skills) and the [development tools](MS-DOS-Development).
- **Save Descriptor**, **Save Hard Disk Image** and the other menus of the game.
- The import menus. Put the files in the system directory instead.
- Changing hard disks while the content runs.
- The network sessions of the desktop app. Use RetroArch's netplay instead.
- The VGM recorder.
- The master volume and the mutes.

RetroArch provides its own screenshots, recording, save states, rewind, shaders and scaling.
