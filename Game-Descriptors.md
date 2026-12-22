A **game descriptor** is a small text file, with the `.gdox` extension, that tells Geardox how to run a game. It says where the game's files are, which program starts it, and which settings the PC needs.

Most players never need one. Geardox recognizes many games by itself, and it can save a descriptor for you. See [Playing Games](Playing-Games#make-a-game-start-by-itself). This page is for when you want to write or edit one by hand. Every setting is listed in the [Game Descriptor Reference](Game-Descriptor-Reference).

## What a Descriptor Does

For a game in a folder or ZIP, Geardox builds a C: drive for the game. The drive holds DOS, which is the included FreeDOS or your [imported MS-DOS](Built-in-DOS-and-MS-DOS#importing-ms-dos), and the game's files in a folder of their own. The descriptor says where those files come from, where they go on C:, and what to run.

A descriptor can also [boot a hard disk image](#a-hard-disk-image-as-c) that already has DOS and the game installed.

## Your First Descriptor

Save this text as `Master of Orion.gdox`, in the game's folder, next to `ORION.EXE`:

```ini
[geardox]
version = 1

[game]
name = Master of Orion
folder = C:\ORION

[run]
exe = ORION.EXE
```

Open the descriptor with **Game → Open Game...**, or drop it on the Geardox window. You can also open the game's folder, because Geardox finds the descriptor there.

Geardox shows **Master of Orion** as the name of the game. It puts the game's files in `C:\ORION` and runs `C:\ORION\ORION.EXE`. Without the `exe` line, Geardox stops at the DOS prompt instead.

The file has sections, such as `[game]`, and settings under them, written as `key = value`. Every descriptor needs `version = 1` under `[geardox]`.

## Where the Game Is and Where It Goes

Two settings under `[game]` place the game's files:

| Setting | Meaning | Example |
| --- | --- | --- |
| `source` | Where the game's files are on your computer. | `source = ../Games/Master of Orion` |
| `folder` | Where the game's files go on the PC's C: drive. | `folder = C:\ORION` |

Without `source`, Geardox uses the folder or ZIP that holds the descriptor. Set `source` to keep the descriptor somewhere else, or to point to a [hard disk image](#a-hard-disk-image-as-c).

Geardox creates the DOS folder for you. Use a short DOS name such as `C:\ORION`, or a path such as `C:\GAMES\ORION`. To put the game's files at the top of C:, use `folder = C:\`. The [reference](Game-Descriptor-Reference#game) lists the rules for folder names.

### Paths on Your Computer

Relative paths for the game source, drives, output folders, sound files and Glide driver start from the descriptor's folder. For example, `source = Orion` in `Games/Orion.gdox` points to `Games/Orion`.

If the descriptor is inside a ZIP, these paths start from the folder that holds the ZIP. For floppy and CD images, MT-32 ROM folders, SoundFonts, UltraSound imports and Glide drivers, Geardox also looks inside the game's ZIP if it can't find them outside it. Use `mt32_rom_dir = .` for ROMs at the top of the game's ZIP.

Write paths with spaces as they are, without quotes.

### Save States and Captures

To keep a game's states and captures together, add these lines to `[game]` on the desktop app. This example puts them in a folder beside the game's folder.

```ini
save_states_dir = ../Orion Saves/States
screenshots_dir = ../Orion Saves/Screenshots
video_recording_dir = ../Orion Saves/Videos
auto_save_state = on
auto_load_state = on
```

Keep output folders outside the files you give to DOS, especially for large recordings. The game's own saves follow `write_back`. See the [game settings](Game-Descriptor-Reference#game).

### Paths on the PC

The programs in `exe`, `voodoo_exe` and `setup_exe`, and the folder in `cwd`, start from the game's DOS folder. For example, with `folder = C:\ORION`, `exe = GAME\ORION.EXE` runs `C:\ORION\GAME\ORION.EXE`.

To run a program from another drive, include its letter, as in `exe = D:\WC3.EXE`.

## A Game in a ZIP

Keep the descriptor next to the ZIP, and point `source` to it:

```text
Games/
    Master of Orion.gdox
    Orion.zip
```

```ini
[geardox]
version = 1

[game]
name = Master of Orion
source = Orion.zip
folder = C:\ORION

[run]
exe = ORION.EXE
```

Here, `ORION.EXE` is at the top level of the ZIP. Geardox keeps the folders of the ZIP as they are. If the program is stored as `ORION/ORION.EXE` in the ZIP, use `exe = ORION\ORION.EXE`.

You can also put the descriptor at the top level of the ZIP, leave out `source`, and open the ZIP. Geardox unpacks the ZIP to a temporary folder while the game runs. The ZIP is never changed, and the game's saves are kept in the Save Files folder. See [Game Saves](Game-Saves).

## A Game That Needs a CD

Add `cdrom` under `[drives]`:

```text
Games/
    Warcraft II.gdox
    WAR2.zip
    Discs/
        WAR2.cue
        WAR2.bin
```

```ini
[geardox]
version = 1

[game]
name = Warcraft II
source = WAR2.zip
folder = C:\WAR2

[drives]
cdrom = Discs/WAR2.cue

[run]
exe = WAR2.EXE
```

This example uses an installed copy of Warcraft II in `WAR2.zip`, with the CD image next to it.

A few things to know about CDs in descriptors:

- The image can be a `.cue`, `.iso` or `.chd` file. Geardox also recognizes CUE sheets and disc images by their contents, so names such as `.ins` or `.gog` work too. See [CD-ROM](CD-ROM#image-formats).
- A CUE sheet needs all the track files it lists, such as `WAR2.bin` here. Backslashes and differences in letter case in the CUE sheet are fine.
- If the image is inside the game's ZIP, use the same path, such as `cdrom = Discs/WAR2.cue`.
- For a game with several discs, list their paths separated by commas. Geardox inserts the first one, and you can change discs while you play.
- A folder works as a data CD, for example `cdrom = DATA/`. If the game checks the volume label of its CD, set it with `cdrom_label`.

The C: drive that Geardox builds loads the CD driver by itself. DOS sees the CD as D:, or as the next free letter if the descriptor adds more hard disks.

## A Game That Needs Floppies

Use `floppy_a` and `floppy_b` under `[drives]`. Each takes one image, a list of images separated by commas, or an `.m3u` playlist. Geardox inserts the first disk, and you can swap in the others while you play. See [Floppy Disks](Floppy-Disks).

For a game that boots from its own floppy, add these sections to the game's descriptor, next to `[geardox]` and `[game]`:

```ini
[drives]
floppy_a = disk.img

[run]
boot = a
```

Geardox still builds the C: drive, and the floppy's own startup files decide what runs.

## A Hard Disk Image as C:

A descriptor can boot a hard disk image that already has DOS and the game installed. Set `source` to the image, and leave out `folder`:

```ini
[geardox]
version = 1

[game]
name = Master of Orion
source = Orion.hdd

[machine]
model = 386dx_33
```

The image can be a `.hdd`, a fixed-size `.vhd`, a hard disk `.chd`, or a raw image with a hard disk extension: `.h0` to `.h3`, or an `.img` or `.hdm` larger than 8 MB. It can't be inside a ZIP.

With an image, the descriptor sets up the PC: its hardware, its input and the other drives. The image brings its own DOS and startup files. Geardox leaves them as they are, so the image's `AUTOEXEC.BAT` decides what runs. The settings that build DOS, under `[dos]`, `[env]`, `[config_sys]` and `[autoexec]`, aren't used. You can still choose the boot drive with `boot` under `[run]`.

Where the game's changes go depends on the image:

- Normally, they are written into the image as the game runs.
- A `.chd` image always uses a working copy, `C.hdd`, in the game's folder in Save Files.
- Other images also use a working copy when the game's saves go to the Save Files folder. On the desktop app, that is when **Game → Save Games To** is **The Save Files Folder**. In RetroArch, it is the default.

To start over from the original image, close the game and delete the working copy. The changes made to the copy are lost.

### Saving a Game as an Image

**Game → Game Files → Save Hard Disk Image...** saves the C: drive of the open game as an image, with DOS, the game and its saves. It also saves a descriptor next to the image, with the game's settings, unless one is already there or the game's CDs or floppies are inside its ZIP.

The saved image keeps Geardox's startup commands. **Boot To → Setup** works when the game has a setup program, and so does **Boot To → DOS Prompt**. If you change the hardware in that descriptor later, update the drivers and startup files inside the image to match.

## The Setup Program

Name the game's setup program with `setup_exe` under `[run]`. Add `setup_args` if it needs command-line arguments:

```ini
[run]
exe = ORION.EXE
setup_exe = INSTALL.EXE
setup_args = -S
```

Common names are `SETUP.EXE`, `INSTALL.EXE` and `SETSOUND.EXE`. **Game → Boot To → Setup** runs it. See [Playing Games](Playing-Games#boot-to).

## When the Game Quits

By default, quitting the game returns to DOS. Under `[run]`:

- `on_exit = poweroff` turns the PC off and closes the game.
- `on_exit = quit` also closes Geardox, on the desktop app.

**Game → On Exit** can override this for every game.

## Settings for the PC

A descriptor can set up the PC for the game. For example, an older game that runs too fast on the default PC can use a 386:

```ini
[machine]
model = 386dx_33
```

These are the most common ones:

| Need | Setting |
| --- | --- |
| A slower or faster PC | `model` or `turbo` under `[machine]` |
| More memory | `ram_mb` under `[machine]` |
| Expanded memory (EMS) | `ems_kb` under `[dos]` |
| A sound card set to IRQ 7 | `irq = 7` under `[sound]` |
| MT-32 or General MIDI music | `midi` under `[sound]` |
| A Gravis UltraSound | `gus = on` under `[sound]` |
| The network card | `card = ne2000` under `[network]` |
| Your MS-DOS | `system = msdos` under `[dos]` |
| Different keyboard keys | `[keys]` |
| Gamepad controls and action names | [`[pad1]` and `[pad2]`](Game-Descriptor-Reference#pad1-and-pad2), [`[pad1_labels]` and `[pad2_labels]`](Game-Descriptor-Reference#pad1_labels-and-pad2_labels) |

The [Game Descriptor Reference](Game-Descriptor-Reference) has every setting.

Your changes in the menus win over the descriptor. If you edit a setting in the descriptor that a menu change hides, Geardox tells you the next time the game opens. See [Per-Game Settings](Per-Game-Settings).

A `.gdox` file takes the place of the database entry, including its gamepad layout. To keep the automatic layout, open the game through the database first, then choose **Game → Game Files → Save Descriptor...**.

## Sharing a Descriptor

A descriptor works on any computer, as long as the game's files are where `source` says. A few tips:

- Use relative paths in `source` and `[drives]`, and keep the disk images where those paths point.
- On the other computer, set up what the game needs that Geardox doesn't include, such as your MS-DOS or the files of the MIDI synths.
- To send MIDI music to an external synth, use `midi_out = external` without `midi_port`, so that each computer uses its own port.

## Opening a Descriptor From the Command Line

```sh
geardox "Master of Orion.gdox"
geardox --target setup "Master of Orion.gdox"
geardox --target prompt "Master of Orion.gdox"
```

The second line needs `setup_exe` in the descriptor. See [The Setup Program](#the-setup-program).

`--target` chooses what runs: `game`, which is the default, `voodoo`, `setup` or `prompt`. The last choice, `debug`, runs the game's program through GDXDBG, Geardox's DOS loader for debugging. See [Command Line](Command-Line) and [MS-DOS Development](MS-DOS-Development).

## RetroArch

In RetroArch, you load the descriptor, or the game's folder or ZIP, as content. Some core options take the place of the menus:

- **Game Runs (Restart)** starts the game, its 3dfx program, its setup program or the DOS prompt.
- **Game Database (Close and Reopen)** turns recognition on and off.
- Set **Game Descriptors (Close and Reopen)** to **Disabled** to skip descriptors. The core then attaches the folder, or a game's ZIP, as a data disk, next to the built-in disk if that is on. A ZIP of floppy images opens as floppies. Changes go back into a writable folder. A ZIP or a read-only folder keeps its changes in `geardox/Disks` inside RetroArch's save directory.
- **Game In Folder (Close and Reopen)** picks the game when a folder has several. The default is the first game by name.

For **Game Runs**, choose **Quick Menu → Restart**. For the other three options, choose **Quick Menu → Close Content** and load the game again. The core hides the machine options that the descriptor sets. See [Libretro Core](Libretro-Core).
