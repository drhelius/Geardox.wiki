Geardox keeps its settings, the built-in disks and what it saves in one folder. Games can also write back into their own folders, and you can choose other places for some kinds of files. This page explains where that folder is, what is inside it, and how to choose other places.

## The Geardox Folder

The Geardox folder depends on your system:

| System | Folder |
| --- | --- |
| Windows | `%APPDATA%\Geardome\Geardox` |
| macOS | `~/Library/Application Support/Geardome/Geardox` |
| Linux and BSD | `~/.local/share/Geardome/Geardox` |

The **About** menu opens the **About Geardox** window. Its **Build Info** tab shows the path of the settings file inside the folder.

## Portable Mode

In **portable mode**, Geardox keeps everything in the folder of the app instead, for example to carry it on a USB drive. To turn it on, do one of these:

- Create an empty file named `portable.ini` in the same folder as the Geardox program. On macOS, put it next to `Geardox.app`.
- Start Geardox with `--portable`.

## What Is in the Folder

```
Geardox/
├── config.ini            your settings
├── imgui.ini             the layout of the windows
├── System/               what every game runs with
├── Save Files/           what each game and disk changed, BIOS settings and key maps
├── Save States/
├── Screenshots/
├── Video Recordings/
├── Debug/                the debugger's settings and trace logs
└── tmp/                  the games Geardox unpacks from ZIPs while they run
```

### System

`System` holds the built-in disks, your imports, and the default places of the MIDI files:

- `FreeDOS.hdd` is the built-in FreeDOS disk.
- `MS-DOS.hdd` is the built-in MS-DOS disk, made from your imported MS-DOS the first time it is needed.
- `MS-DOS.zip` is your imported MS-DOS, `UltraSound.zip` your imported Gravis UltraSound software, and `GLIDE2X.OVL` your imported 3dfx Voodoo driver.
- `MT-32` and `SoundFonts` are where the built-in synths look for MT-32 ROMs and sound banks.

See [Built-in DOS and MS-DOS](Built-in-DOS-and-MS-DOS), [Gravis UltraSound](Gravis-UltraSound), [3dfx Voodoo](3dfx-Voodoo) and [Audio and MIDI](Audio-and-MIDI).

### Debug

`Debug` holds the debugger's settings for each disc and floppy. It also holds the trace logs, unless the trace logger's **Disk Output** chooses another place. See [Debugger](Debugger).

## The Save Files Folder

The **Save Files folder** holds what games and disks changed. It has four folders:

- `Games` has a folder for each game, named `<name>.<id>`, with what DOS changed, and the game's own settings and key changes. See [Game Saves](Game-Saves#the-games-folder-in-save-files).
- `Disks` holds the working copies of floppy and CHD images. It also has a `<name>.<id>` folder, like a game's, for each folder or ZIP attached as a hard disk, and a `.mark` file for each hard disk image. It records where the image was when the session ended, so that the save state made at that moment can load at the next launch, if the image hasn't changed. See [Hard Disks](Hard-Disks) and [Floppy Disks](Floppy-Disks).
- `CMOS` holds a `.cmos` file for each PC model, with its BIOS settings. See [Machine Settings](Machine-Settings#bios-settings).
- `Key Maps` holds the key changes made with no game open, in `.keys` files named after the disc, floppy or hard disk image, and `PC.keys` with the All Games changes. See [Keyboard Mapper](Keyboard-Mapper).

## Choosing Other Folders

**Emulator → Directories** chooses where each kind of file goes. Each one offers **Default Location**, a choice to keep the files with what you play, and **Custom Location**, a folder of your choosing. Files you already have stay where they are.

| Kind | Default | Keep with what you play |
| --- | --- | --- |
| **Save States** | `Save States` | **With the Game or Disk** keeps them in the game's folder in Save Files, or next to the disc or disk image in use. |
| **Save Files** | `Save Files` | **Next to Each Image** puts only the working copies next to their image. The rest stays in the default place. |
| **Screenshots** | `Screenshots` | **With the Game or Disk**, as for save states. |
| **Video Recordings** | `Video Recordings` | **With the Game or Disk**, as for save states. |

Hover over a choice to see the folder it uses.

## Loading Default Settings

**Geardox → Load Default Settings** puts every setting back to its default. It ejects the CD, turns the PC off and ends a network session. Close an open game first, so that its changes are written back. Your games, disks, saves, save states and per-game settings aren't touched.

## Single Instance

With **Emulator → Single Instance** on, files you open while Geardox is running go to the running Geardox, instead of starting a second one. This applies after a restart. A folder given to `--cd` can't go to the running Geardox, so Geardox prints an error and quits.

## The .gdox File Type

On Windows, **Emulator → Associate .gdox Files** makes Explorer open `.gdox` files with Geardox. Do it again if you move Geardox to another folder.

On macOS, `Geardox.app` registers the `.gdox` file type, and so do the Linux packages.

## RetroArch

In RetroArch, Geardox keeps its files in a `geardox` folder inside RetroArch's save directory, and looks for your MS-DOS, the UltraSound software, the 3dfx driver and the MIDI files in a `geardox` folder inside the system directory. See [Libretro Core](Libretro-Core#files).
