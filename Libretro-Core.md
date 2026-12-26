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

With no content, the core starts the built-in disk at the DOS prompt. **Boot Device (Restart)** chooses what the PC tries to boot, and **Built-in DOS Disk (Close and Reopen)** can leave the built-in disk out.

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
- With **Floppy MultiDrive (Close and Reopen)** on, the next floppy of the list goes into drive B: when disk content loads.
- With **Save Disk (Close and Reopen)** on, the list of disk content has a blank, formatted 1.44 MB floppy for your saves.

A game opened from a descriptor uses the floppies its descriptor lists.

Hard disks are attached when the content loads. You can't swap them later.

## Games

Games work as on the desktop app. The core reads a game's folder where it is, and unpacks a game's ZIP to a temporary folder. A few core options take the place of the **Game** menu:

- Set **Game Descriptors (Close and Reopen)** to **Disabled** to open a game folder or ZIP as a data disk alongside the built-in disk.
- **Game Database (Close and Reopen)** turns recognition on and off.
- **Game In Folder (Close and Reopen)** picks the game, from 1 to 8, when a folder has several. The default is the first game by name.
- **Game Runs (Restart)** lets you choose **Game**, **3dfx Voodoo**, **Setup** or **DOS Prompt**. See [Playing Games](Playing-Games#boot-to).
- **Game Saves (Close and Reopen)** chooses where a game's changed files go. **Save Directory**, the default, keeps them in RetroArch's save directory. **Game Folder** writes them back into the game's folder. A ZIP or a read-only folder always uses the save directory. See [Game Saves](Game-Saves).

In a descriptor, `on_exit = poweroff` and `on_exit = quit` both close the content. The core uses `write_back`, `aspect_ratio`, `native_resolution`, `mouse_sensitivity` and each gamepad's `mouse_speed` and `mouse_dead_zone`. RetroArch handles save states, captures, scaling and shaders. Choose [Automatic Gamepad](#automatic-gamepad) to use the descriptor's button assignments and mouse control. The gamepad `use` setting and the volume and mute keys apply to the desktop app only.

## DOS

- **Game DOS (Close and Reopen)** defaults to **MS-DOS When Found**. To use FreeDOS for just one game, select **FreeDOS** and save the setting as a game option. A game that boots its own hard disk image uses the DOS on the image.
- **Built-in DOS Disk (Close and Reopen)** chooses which built-in disk boots when the content has no hard disk.
- **DOS Keyboard Layout (Close and Reopen)** sets up DOS for your keyboard. See [Built-in DOS and MS-DOS](Built-in-DOS-and-MS-DOS#keyboard-layout).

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
- The image of a game that boots its own image is written directly too, when **Game Saves (Close and Reopen)** is **Game Folder**. A `.chd` image always gets a working copy.

### BIOS Settings

**CMOS (Close and Reopen)** chooses where the BIOS settings are kept. **Shared**, the default, keeps one set for each PC model, in `geardox/CMOS`. **Per Game** keeps them in RetroArch's save file of each content.

## Save States

Save states in the core hold the PC, but not the contents of its disks. Unlike the desktop app, they don't carry a game's drive.

- A state from the same session, or from the end of the last one, finds the disks as they were. Loading it undoes or redoes the hard disk writes made since.
- When a hard disk can't go back, the state loads with a warning. For a drive made from a folder or ZIP, Geardox then writes back only the files that DOS saved, until the game closes.
- If the state used other discs or floppies, the core ejects the current ones, or finds the right ones in the Disc Control list. If one is missing from the list, add it and try again. The contents of a floppy don't go back.
- A state must come from the same PC: the same model, memory, cards, drives and CPU Prefetch Queue setting. Only the CPU speed may differ, and the state brings back its Turbo setting.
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

Open **Quick Menu → Core Options**. The end of each option's name tells you when a change takes effect. To keep a setting for one game, use **Save Game Options**.

| In the menu | How to apply the change |
| --- | --- |
| No suffix | Resume the game. |
| **(Restart)** | Choose **Quick Menu → Restart**. |
| **(Close and Reopen)** | Choose **Quick Menu → Close Content**, then load the content again. If you started without content, choose **Start Core** again. |
| **(Next Disc)** | Insert a CD. For the current CD, resume the game, then eject and reinsert it in **Disc Control**. |
| **(Next Netplay Session)** | Start a new netplay session. |

A [game descriptor](Game-Descriptors) can set options for a game. While the game runs, Geardox hides the machine settings it takes from the descriptor.

### Video

| Option | Choices and effects | Default |
| --- | --- | --- |
| **Aspect Ratio** | **1:1 PAR** uses square pixels at monitor resolution. **4:3 DAR**, **16:9 DAR** and **16:10 DAR** set the shape of the whole picture. | 4:3 DAR |
| **Native Resolution** | **Enabled** outputs one pixel per game pixel, useful for shaders. **Disabled** outputs zoomed modes at monitor resolution. See [Video and Shaders](Video-and-Shaders#native-resolution). | Enabled |
| **CGA Output** | **RGB Monitor** shows the 16 CGA colors. **Composite Monitor** blends neighboring pixels into new colors. **Auto** uses composite for 640×200 with color burst and RGB otherwise. See [CGA Output](Video-and-Shaders#cga-output). | Auto |
| **Frameskip** | **Disabled** draws every frame. **Auto** skips frames when RetroArch reports that the audio buffer is about to run out. **Manual** uses the threshold below. | Disabled |
| **Frameskip Threshold (%)** | 15 to 60 in steps of 3. Appears only with **Manual** frameskip. The core skips frames when the audio buffer falls below this percentage. Higher values can reduce crackling at the cost of more skipped frames. | 33 |

### Audio

Each volume goes from **0** to **200** in steps of **10**. The default is **100** (normal volume). Set a source to **0** to mute it. The two built-in synth volumes have no effect on an external MIDI port. See [Audio and MIDI](Audio-and-MIDI#sound-sources).

| Option | Sound source |
| --- | --- |
| **FM Volume** | AdLib or Sound Blaster FM music |
| **PCM Volume** | Sound Blaster digital audio |
| **CD-DA Volume** | Audio tracks on a CD |
| **Buzzer Volume** | PC speaker |
| **GUS Volume** | Gravis UltraSound |
| **Built-in MT-32 Volume** | The built-in MT-32 or CM-32L |
| **Built-in General MIDI Volume** | The built-in General MIDI synth |

### Input

| Option | Choices and effects | Default |
| --- | --- | --- |
| **Virtual Keyboard Button** | **Auto** tries L3, then R3, leaving both to the game if it uses both. **L3** or **R3** picks a fixed button on port 1. **Off** disables the gamepad shortcut. See [Virtual Keyboard](#virtual-keyboard). | Auto |
| **Virtual Keyboard Position** | **Bottom** or **Top** places the keyboard along that edge of the screen. You can also move it with **R** while it's open. | Bottom |
| **Virtual Keyboard Opacity** | 50%, 65%, 85% or 100%. Lower values show more of the game behind the keys. The labels stay opaque. | 85% |
| **Joystick** | **None** leaves the game port empty. **Joystick**, **Gravis GamePad** and **CH FlightStick Pro** select the device emulated when port 1 is set to [PC Joystick](#pc-joystick). | None |
| **Mouse Sensitivity** | 1 to 15. Higher values move the pointer farther for the same mouse movement. | 7 |
| **Gamepad 1 Moves Mouse With** | **Left Stick**, **Right Stick** or **D-Pad** moves the mouse. **Off** disables movement from this gamepad. | Left Stick |
| **Gamepad 1 Mouse Buttons** | **B and A**, **Y and X**, **L and R** or **L2 and R2**. The first button clicks left and the second clicks right. **Off** disables both clicks. | B and A |
| **Gamepad 2 Moves Mouse With** | **Left Stick**, **Right Stick**, **D-Pad** or **Off**, as for gamepad 1. | Left Stick |
| **Gamepad 2 Mouse Buttons** | **B and A**, **Y and X**, **L and R**, **L2 and R2** or **Off**, as for gamepad 1. | B and A |
| **Gamepad Mouse Speed** | 1 to 15. Higher values move the pointer faster with a stick or the D-pad. A descriptor can set a speed for each gamepad. | 5 |

The movement and button choices apply to [Keyboard and Mouse](#keyboard-and-mouse) ports. Leave the click buttons free of keyboard assignments. [Automatic Gamepad](#automatic-gamepad) uses the game's layout instead.

### CD-ROM and Floppy

In **Core Options**, open **CD-ROM** for preloading or **Floppy** for the three disk options below.

| Option | Choices and effects | Default |
| --- | --- | --- |
| **Preload CD-ROM (Next Disc)** | **Enabled** loads all tracks into RAM when you insert a disc. This can help with slow storage. **Disabled** reads from the image as needed. | Disabled |
| **Disk Control Floppy Drive** | **Floppy 1** selects drive A: and **Floppy 2** selects B: for [Disc Control](#changing-discs-and-floppies). | Floppy 1 |
| **Floppy MultiDrive (Close and Reopen)** | **Enabled** puts the next floppy in the list in drive B at startup. **Disabled** leaves the second drive empty. | Disabled |
| **Save Disk (Close and Reopen)** | **Enabled** adds a writable 1.44 MB floppy to the disk list for saves. **Disabled** skips this extra disk. | Disabled |

### System

These options set up the PC. See [Machine Settings](Machine-Settings) for details about the hardware.

| Option | Choices and effects | Default |
| --- | --- | --- |
| **Model (Close and Reopen)** | **386SX-20**, **386DX-33**, **486DX-33**, **486SX-33**, **486DX2-66**, **486DX4-100**, **Pentium 75**, **Pentium 90**, **Pentium 100**, **Pentium 133**, **Pentium 166**, **Pentium 200**, **Pentium MMX 166**, **Pentium MMX 200**, **Pentium MMX 233**, **Pentium II 233**, **Pentium II 266** or **Pentium II 300**. The model determines the CPU and the available hardware. | 486DX2-66 |
| **CPU Speed (Close and Reopen)** | **Model Default** uses the model's original clock. Override it with 16, 20, 25, 33, 40, 50, 60, 66, 75, 90, 100, 120, 133, 166, 200, 233, 266 or 300 MHz. Other devices keep their timing. | Model Default |
| **Main RAM (Close and Reopen)** | 1, 2, 4, 8, 16, 32, 64 or 128 MB. If the model doesn't offer the selected size, it uses the next larger size or its maximum. | 8 MB |
| **FPU (Close and Reopen)** | **80387** fits an 80387 on a 386 or a 487SX on a 486SX. **None** leaves the socket empty. Other 486s and Pentiums have a built-in FPU. | 80387 |
| **CPU Prefetch Queue (Close and Reopen)** | **On** runs the instructions a game has just overwritten from the CPU's prefetch queue, as real 386s and 486s do. A few old games [need it](Machine-Settings#prefetch-queue). **Off** is faster. Pentium models don't use it. | Off |
| **Floppy A Drive (Close and Reopen)** | **Auto** picks the smallest drive that can read the disk at startup. Choose **360 KB 5.25**, **1.2 MB 5.25**, **720 KB 3.5**, **1.44 MB 3.5** or **2.88 MB 3.5** to fix the drive type. | Auto |
| **Floppy B Drive (Close and Reopen)** | **Auto** picks the drive for the disk in B. The fixed types are **360 KB 5.25**, **1.2 MB 5.25**, **720 KB 3.5**, **1.44 MB 3.5** and **2.88 MB 3.5**. | Auto |
| **Video Card (Close and Reopen)** | **Model Default** uses the GD5428 ISA on a 386, the GD5428 VL-Bus on a 486 and the GD5446 PCI on a Pentium. Choose **IBM CGA**, **IBM EGA**, **VGA**, **SVGA Cirrus GD5428 ISA**, **SVGA Cirrus GD5428 VL-Bus** or **SVGA Cirrus GD5446 PCI** to select a card. If the model lacks the required VL-Bus or PCI slot, Geardox uses the ISA card. | Model Default |
| **3dfx Voodoo Graphics (Close and Reopen)** | **On** adds a 4 MB [Voodoo](3dfx-Voodoo) as a second video card on Pentium models. **Off** leaves it out. | Off |
| **Mouse (Close and Reopen)** | **PS/2** connects a PS/2 mouse. **Serial (COM1)** connects a Microsoft serial mouse on COM1. **None** disconnects the mouse. | PS/2 |
| **CD-ROM Drive (Close and Reopen)** | **None** removes the drive. **Primary Master**, **Primary Slave**, **Secondary Master** or **Secondary Slave** assigns it an IDE position that a hard disk can no longer use. | Secondary Master |
| **CD-ROM Speed (Close and Reopen)** | **1x**, **2x**, **4x** or **8x** sets the drive speed. Games that stream from CD may need 4x or faster. | 4x |
| **Drive Timing (Close and Reopen)** | **Real** emulates seek, rotation and spin-up delays. **Fast** shortens them without changing transfer rates. **Auto** uses Fast for games and Real otherwise. | Auto |
| **Turbo** | **On** runs the CPU at the selected speed. **Off** slows it to a third of that speed for older games. | On |

#### Sound and networking

| Option | Choices and effects | Default |
| --- | --- | --- |
| **Sound Card (Close and Reopen)** | **None** leaves the sound card out. **AdLib** provides FM music. **Sound Blaster 1.5**, **Sound Blaster 2.0**, **Sound Blaster Pro**, **Sound Blaster Pro 2** and **Sound Blaster 16** also play digital samples. | Sound Blaster 16 |
| **Sound Card IRQ (Close and Reopen)** | **5** or **7** selects the Sound Blaster interrupt. Match it in the game's setup. | 5 |
| **Sound Card DMA (Close and Reopen)** | **1** or **3** selects the 8-bit DMA channel for digital audio. Match it in the game's setup. | 1 |
| **MPU-401 (Close and Reopen)** | **Intelligent** includes the sequencer some older MT-32 games need. **UART Only** provides a simple MIDI port. **Off** disables the port. | Intelligent |
| **MIDI Out** | **Built-in Synth** plays music with the core's MT-32 or General MIDI synth. **External Port** sends it to RetroArch's [MIDI output](#midi). | Built-in Synth |
| **Built-in MT-32 Model** | **Auto** prefers a CM-32L, then an MT-32. Choose **MT-32 (old)**, **MT-32 (new)** or **CM-32L** to request a specific model. You need its ROMs. | Auto |
| **Gravis UltraSound (Close and Reopen)** | **On** adds a [Gravis UltraSound](Gravis-UltraSound) at address `240h` alongside the sound card. **Off** leaves it out. | Off |
| **Serial Link (Next Netplay Session)** | **None** leaves the link off. **Null Modem** connects two PCs directly. **Modem** lets you dial another PC by number. Appears only during [netplay](#netplay). | None |

#### Games and DOS

| Option | Choices and effects | Default |
| --- | --- | --- |
| **Game Descriptors (Close and Reopen)** | **Enabled** opens [games](#games) with their settings. **Disabled** treats a game folder or ZIP as a data disk. | Enabled |
| **Game Database (Close and Reopen)** | **Enabled** looks up games without a descriptor in the [game database](Game-Database). **Disabled** skips the lookup. A local `.gdox` takes priority. | Enabled |
| **Game In Folder (Close and Reopen)** | 1 to 8. Selects a game by its position in alphabetical order in a folder or ZIP. | 1 |
| **Game Runs (Restart)** | **Game** launches the game. **3dfx Voodoo** runs its separate 3dfx program. **Setup** runs its configuration program. **DOS Prompt** opens a prompt on the game's drive. | Game |
| **Game Saves (Close and Reopen)** | **Save Directory** keeps changes in RetroArch's save directory. **Game Folder** writes back to a writable game folder. ZIPs and read-only folders always use the save directory. See [Game Saves](Game-Saves). | Save Directory |
| **Game DOS (Close and Reopen)** | **MS-DOS When Found** uses your imported MS-DOS if available, unless the descriptor requests FreeDOS. **FreeDOS** forces FreeDOS. Games that boot their own disk image use the DOS on it. | MS-DOS When Found |
| **DOS Keyboard Layout (Close and Reopen)** | United States, Belgium, Brazil, Finland, France, Germany, Italy, Latin America, Netherlands, Spain, Sweden, Switzerland (French), Switzerland (German) or United Kingdom. Sets the layout for games and new built-in disks. A descriptor can override it. | United States |
| **Built-in DOS Disk (Close and Reopen)** | When content has no hard disk, **MS-DOS When Found** attaches your MS-DOS disk or falls back to FreeDOS. **FreeDOS** always attaches the FreeDOS disk. **Disabled** leaves the built-in disk out. | MS-DOS When Found |

#### Boot and performance

| Option | Choices and effects | Default |
| --- | --- | --- |
| **Boot Device (Restart)** | **Auto** follows the BIOS boot order. **Floppy 1**, **Floppy 2**, **Hard Disk** or **CD-ROM** selects a boot device. Games launched by Geardox choose their own. | Auto |
| **BIOS Boot Menu (Restart)** | **Enabled** gives you 2.5 seconds to press `Esc` and open the boot menu. **Disabled** skips the prompt. | Disabled |
| **CMOS (Close and Reopen)** | **Shared** keeps one set of [BIOS settings](#bios-settings) per model. **Per Game** keeps them in each game's save file. | Shared |
| **Clock Start (Restart)** | **Host time** uses your computer's clock. **Fixed date** starts on January 1, 1990, so players can start with the same clock. | Host time |
| **CPU Dynarec** | **Enabled** recompiles CPU instructions for faster emulation in most games. **Disabled** uses the interpreter. Only available in builds with the recompiler. | Enabled |
| **3dfx Voodoo Render Thread** | **On** draws Voodoo graphics on separate threads. **Off** draws them on the emulation thread. Only available in builds with threaded Voodoo rendering. | On |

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

Set port 1 to **PC Joystick** and choose a [joystick type](Gamepads-Joysticks-and-Mouse#the-gamepad-as-a-joystick) with the **Joystick** core option. Its default is **None**. The gamepad controls depend on the joystick you choose.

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

With the default **Auto** setting, the shortcut on port 1 is usually **L3**. It shows or hides the [virtual keyboard](Keyboard#virtual-keyboard) while the game runs. With RetroArch's Game Focus on, you can also press `Ctrl+F4` (`Cmd+F4` on Apple systems).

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
- **Serial Link (Next Netplay Session)** appears during a session. Changes take effect when you start a new session. It connects COM1 as a null modem or a modem, or COM2 when a serial mouse uses COM1. A descriptor's own setting wins.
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
