The PC has an ATAPI CD-ROM drive, on one of its IDE positions. This page explains the disc images Geardox reads, how to insert discs, real CD drives, and the settings of the drive.

On macOS, use `Cmd` instead of `Ctrl` in the shortcuts on this page.

## Image Formats

| Format | Notes |
| --- | --- |
| `.cue` with its tracks | A CUE sheet is a text file that lists the tracks of the disc and their files. The data tracks are raw files, usually `.bin`. Audio tracks can be raw `.bin` too, or WAV, FLAC or Ogg Vorbis files. |
| `.iso` | A data disc. |
| `.chd` | A compressed image of the whole disc. |
| `.ins`, `.gog` | CUE sheets and disc images that some digital stores use, recognized by their contents. |
| `.m3u` | A playlist, a text file with one disc per line, for games with several discs. A line can name a folder, which is then a data CD. |
| `.zip` | A ZIP that holds a CUE sheet and its tracks, when a game descriptor or an `.m3u` playlist names it as a CD. |

A CUE sheet needs all the track files it lists, at the paths it names. Backslashes in those paths are fine. For a relative path, Geardox also finds a file whose name differs only in letter case. Audio tracks must be 44100 Hz and stereo, and WAV and FLAC tracks must also be 16-bit.

## Inserting a Disc

The quickest way is to drop the image on the Geardox window. It goes into the drive right away, as on a real PC. A disc that was in the drive comes out first.

The **Drives → CD-ROM** menu has more:

| Item | What it does |
| --- | --- |
| **Insert Image...** | Inserts a disc image. The hotkey is `Ctrl+Shift+O`. |
| **Insert Folder...** | Inserts a folder of your computer as a data CD. See [A Folder as a CD](#a-folder-as-a-cd). |
| **Insert Physical Disc...** | Uses a real CD in a drive of your computer. See [Real Discs](#real-discs). |
| **Eject** | Takes the disc out. |
| **Disc in Playlist** | Chooses the disc of a playlist. |
| **Preload CD-ROM in RAM** | Loads the whole disc image into memory. It applies from the next disc image you insert. |
| **Recent** | Inserts one of the last 10 discs. |

Inserting a disc doesn't reset the PC. To boot a bootable CD, use **Geardox → Reset and Boot From → CD-ROM**.

## The Drive Letter

On the built-in disk, the CD-ROM driver loads at every boot, and the CD is usually D:. With more hard disks, it takes the next free letter.

For a game, its [game descriptor](Game-Descriptors), the `.gdox` file that tells Geardox how to run it, can name the CD. DOS then sees the CD after the game's hard disks. See [Game Descriptors](Game-Descriptors#a-game-that-needs-a-cd).

## Several Discs

For a game with several discs, use an `.m3u` playlist, or list the discs in the game's descriptor. **Drives → CD-ROM → Disc in Playlist** changes the disc while you play.

## Real Discs

On Windows, macOS and Linux, **Insert Physical Disc...** uses a CD in a real drive of your computer. A window lists the drives, and whether they have a disc. Choose one and click **Open**.

## A Folder as a CD

A folder of your computer can go in the drive as a data CD. Use **Drives → CD-ROM → Insert Folder...**, or give the folder to `--cd` on the [command line](Command-Line). The PC reads the files in the folder, and nothing is copied to your disk. The volume label of the CD comes from the folder's name, in capital letters.

A game's descriptor can use a folder as a data CD too, with `cdrom = DATA/` under `[drives]`. If the game checks the volume label of its CD, set it with `cdrom_label`. See [Game Descriptor Reference](Game-Descriptor-Reference#drives).

A folder dropped on the window, or opened with **Game → Open Game Folder...**, opens as a game, not as a CD. See [Playing Games](Playing-Games).

## Drive Settings

**Emulator → Machine** has the settings of the drive. See [Machine Settings](Machine-Settings#drives).

- **CD-ROM Drive** chooses its IDE position. The default is the Secondary Master, which keeps the primary channel for hard disks.
- **CD-ROM Speed** is 1x, 2x, 4x, the default, or 8x. It sets how fast the drive reads, and how long it waits for the disc to turn. Games that stream from the disc may need 4x or more.
- **Drive Timing** on **Fast** makes the seeks and the spin-up sixteen times shorter.

## CD Audio

Many games play their music from the audio tracks of the CD. The drive plays them through the PC's mix. **Audio → CD-DA Volume** sets their volume. See [Audio and MIDI](Audio-and-MIDI#volume).

## RetroArch

In RetroArch, use **Disc Control** to change discs. **Preload CD-ROM (Next Disc)** loads the whole image into memory when you insert a disc. To apply it to the current disc, resume the game, then eject and reinsert the disc. See [Libretro Core](Libretro-Core).
