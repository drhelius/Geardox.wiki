This page explains the sound of the PC: its sources and their volumes, the sound buffer, and MIDI music, which Geardox plays on its own built-in synths or on a synth outside it.

## Sound Sources

The PC's sound comes from several sources, each with its own volume in the **Audio** menu:

| Source | Volume | What it is |
| --- | --- | --- |
| FM synthesis | **FM Volume** | The FM music of the AdLib and Sound Blaster cards |
| Digital audio | **PCM Volume** | The digital sound of the Sound Blaster, such as speech and effects |
| CD audio | **CD-DA Volume** | The audio tracks of the CD |
| PC speaker | **Buzzer Volume** | The PC's own speaker |
| Gravis UltraSound | **GUS Volume** | The [Gravis UltraSound](Gravis-UltraSound) |
| Built-in MT-32 | **Built-in MT-32 Volume** | Geardox's MT-32 synth. See [MIDI Music](#midi-music). |
| Built-in General MIDI | **Built-in General MIDI Volume** | Geardox's General MIDI synth |

To choose the sound card itself, see [Machine Settings](Machine-Settings#sound-card).

## Volume

Each volume goes from 0% to 200%, with 100% as the default. Above 100%, the sound may clip. Each source also has a **Mute**. **Master Volume** sets the volume of the whole mix.

**Mute All Audio** (`Ctrl+Shift+U`) silences Geardox's mix, and stops the notes of an external MIDI synth. It applies to every game.

While a game is open, the volume and the mute of each source are kept for that game. A descriptor can set them too. See [Per-Game Settings](Per-Game-Settings) and [Game Descriptor Reference](Game-Descriptor-Reference#volumes).

## Buffer Size

**Audio → Buffer Size** sets how much sound Geardox prepares ahead, from 2 to 5 buffers. The default is 3. The menu shows the latency, the delay before you hear a sound.

- Lower values reduce the delay.
- Higher values avoid crackles, when your computer can't keep up.

Vertical sync may need more buffers.

## MIDI Music

Many games from the 1990s play their music on a **MIDI synth**, a separate device that holds the sounds of the instruments. The game sends notes to it, through the PC's MIDI port, the **MPU-401** at port 330. Two kinds of synths were common:

- **General MIDI** synths, such as the Roland Sound Canvas, with a standard set of instruments. The GS and XG extensions belong here too.
- The **Roland MT-32**, and its sibling the CM-32L, whose own sounds many earlier games were written for.

Geardox plays this music on its own **built-in synths**, or sends it to a synth outside Geardox: a software synth that offers a MIDI port, the General MIDI synth that Windows includes, or a real module on a USB MIDI interface.

In the game's setup, choose **General MIDI** or **Roland MT-32** for the music, at port 330.

### The Built-in Synths

The built-in synths need files that Geardox doesn't include. Set them up in **Audio → Built-in Synths**. The last line of each synth's menu shows what it found.

### The MT-32 Synth

The MT-32 synth needs the control ROM and the PCM ROM of an MT-32 or CM-32L, which you have to dump from your own unit.

Put them in the `System/MT-32` folder inside the Geardox folder, or choose any folder with **Custom Location** in **Audio → Built-in Synths → MT-32 → ROMs**. Geardox knows the files by their contents, so their names don't matter. ROMs split in two halves are joined.

**MT-32 → Model** chooses the unit:

- **Auto**, the default, plays a CM-32L when its ROMs are there, and an MT-32 otherwise. The CM-32L plays everything an MT-32 does, plus the sound effects of later Sierra games.
- **MT-32 (old)** uses the ROMs of the first MT-32, versions 1.0x.
- **MT-32 (new)** uses the ROMs of the later MT-32, versions 2.0x.
- **CM-32L** uses the CM-32L ROMs.

A model without its ROMs plays as **Auto**.

### The General MIDI Synth

The General MIDI synth needs a **sound bank**, a SoundFont file, `.sf2` or `.sf3`. Free ones include GeneralUser GS and FluidR3_GM.

Put it in one of these places, or choose a file with **Custom Location** in **Audio → Built-in Synths → General MIDI → Sound Bank**:

- The `System/SoundFonts` folder inside the Geardox folder.
- On macOS, `~/Library/Audio/Sounds/Banks`.
- On Linux, `/usr/share/soundfonts`, `/usr/share/sounds/sf2` or `/usr/local/share/soundfonts`.
- On Windows, a `soundfonts` folder next to `Geardox.exe`.

Geardox looks in these places in order, and uses the first sound bank by name in the first place that has one.

To use a different ROM folder or sound bank for one game, set `mt32_rom_dir` or `gm_soundfont_file` under `[sound]` in its descriptor. See [Synth Files for One Game](Game-Descriptor-Reference#synth-files-for-one-game).

### How the Built-in Synths Play

With the files in place, MT-32 and General MIDI games play with no setup.

The built-in synths play inside the time of the PC. They stop when it pauses, and go on where they were. They are part of Geardox's mix, so their volumes, their mutes and the recordings include them. They are silent during fast forward.

Loading a save state brings back the game's instruments, including custom MT-32 sounds, and the music goes on from the next note.

### MIDI Out

**Audio → MIDI Out** chooses where the music goes:

1. **General MIDI** and **MT-32** set the output of each kind of music: the built-in synth, **External Port** or **None**. With **External Port**, **Port** lists the MIDI ports of your computer. The list is read each time it opens, so a synth started after Geardox shows up.
2. **Game Music** is the kind of music the game plays. **Auto**, the default, starts on General MIDI and switches to MT-32 when the game sends something only an MT-32 understands, as MT-32 games do when their music starts. Choose **General MIDI** or **MT-32** for a game that Auto gets wrong.

When a built-in synth can't play, for example because its files are missing, or an output is **None**, the music plays on the other output. When an external port disappears, Geardox keeps trying that port.

With no game open, **Game Music** is the default for all games: **Auto**, **General MIDI** or **MT-32**. With a game open, the choice is kept for that game. The list then has **Game Default**, to undo the choice, **General MIDI**, **MT-32**, and the MIDI ports of your computer. Choose a port to send that game's music there, whatever its kind.

The last line of the menu shows where the music plays, or that nothing can play it. If a game plays MIDI and nothing can play it, Geardox tells you.

A descriptor sets these with `midi`, `midi_out`, `midi_port` and `mt32_model` under `[sound]`. See [Game Descriptor Reference](Game-Descriptor-Reference#sound).

### External Synths

An external synth plays in its own audio. Geardox's volumes, mutes and recordings don't include it, and **Mute All Audio** stops its notes. Set its volume on the synth itself.

If an external synth closes, Geardox tries its port again about every two seconds while the PC runs. When the synth is back, Geardox sends the game's instruments again. Pausing, fast forward, rewind and loading states stop its hanging notes.

## Recording

Geardox can record videos with their sound, and the FM music as VGM files. See [Screenshots and Recording](Screenshots-and-Recording).

## RetroArch

In RetroArch, the core options set the volumes, except the master volume. **MIDI Out** chooses the built-in synths or RetroArch's MIDI output. The built-in synths look for their files in the system directory. See [Libretro Core](Libretro-Core#midi).
