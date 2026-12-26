Geardox can save the whole PC at any moment, go back in time while you play, and run ahead to reduce input lag. This page explains these features, and how they work with the disks.

On macOS, use `Cmd` instead of `Ctrl` in every shortcut on this page.

## Save States

A **save state** is a snapshot of the whole PC at one moment: the CPU, the memory, the cards and the drives. You can load it later to continue from that exact point, whatever the game itself allows.

### Slots

Geardox has five slots for save states:

- **Geardox → Savestates → Save** (`Ctrl+Shift+S`) saves to the current slot.
- **Geardox → Savestates → Load** (`Ctrl+Shift+L`) loads from it.
- **Savestates → Slot** chooses the current slot. `Ctrl+1` to `Ctrl+5` choose it too.

You can save and load states while the PC is on. **Slot** shows the date and time of the saved moment, with a picture when there is one. Hover over **Load** to see the same.

The slots belong to what is open. Each game has five of its own, and so does each disc or disk image opened without a game. A game's files are named after its folder in Save Files, as in `<name>.<id>.state1` to `<name>.<id>.state5`. An image's are named after the image without its extension, as in `<name>.state1`. Images with the same name share their slots, when their states go to the same folder. With nothing open, the files are `PC.state1` to `PC.state5`.

### Automatic States

**Game → Auto Save State** saves a separate state when you close a running game. **Game → Auto Load State** resumes from that state the next time you open the game. Both are off by default. Loading an older state can overwrite newer in-game saves.

The automatic state uses `.state0`. It leaves the five manual slots free. Choosing a state on the command line takes priority. Setup, DOS prompt and debug launches skip automatic states.

To choose a folder or turn these options on or off for one game, set `save_states_dir`, `auto_save_state` and `auto_load_state` in [`[game]`](Game-Descriptor-Reference#game).

### Files

**Savestates → Save As...** writes a file of your choosing, with the `.state` extension. **Load From...** loads a `.state` file, or a slot file, `.state1` to `.state5`.

The slots go to the `Save States` folder. **Emulator → Directories → Save States** can move them. **With the Game or Disk** keeps them in the game's folder in Save Files, or next to the disc or disk image in use. See [Files and Folders](Files-and-Folders#choosing-other-folders).

### Save States and the Disks

A save state holds the PC and the floppies in its drives. What it does with the hard disks depends on the disk:

- **A game from a folder or ZIP, and a folder or ZIP attached as a disk**: the state carries what it needs of the drive. That is the writes DOS made, and the names, sizes and dates of the files it needs. So the state loads wherever the game is, on this computer or on another one, as long as those files are the same. When one of them isn't, Geardox names it, and doesn't load the state.
- **A hard disk image**: the state doesn't hold the image, which can be hundreds of megabytes. It records where the disk was in its writes. In the same session, loading the state undoes or redoes the writes made since, while Geardox still has them, up to about the last 32 MB on each disk. The state saved at the end of a session also loads at the next launch, if the image hasn't changed. Otherwise, Geardox loads the state with a warning, and the PC may then find its disk in an unexpected state.

Before the state of a game loads, Geardox writes back what the game saved since, to the place you chose for the game's saves. So a save the game made after the state is kept. See [Game Saves](Game-Saves#save-states-and-the-games-drive).

If the game's changes to its drive are too large for a state to carry, the state isn't saved, and Geardox tells you.

### States Made With Other Hardware

A state remembers the hardware of the PC: the model, the memory, the prefetch queue setting, the cards and the drives. The CPU speed may differ.

When you load a state made with other hardware, Geardox restarts the PC with that hardware, and then loads the state. Your hardware settings don't change. The PC keeps that hardware until the game closes, or until you open something else. The state also brings back its own Turbo setting.

The state must also find the same CD in the drive, the same hard disks attached, and no other floppy in the drives.

### From the Command Line

`--load-state` loads a slot, from 1 to 5, or a state file, once the media is loaded. See [Command Line](Command-Line).

## Rewind

**Rewind** takes you back in time while you hold `Ctrl+Shift+B`. It is off by default, because it keeps snapshots as you play, and that costs speed. Turn it on in **Geardox → Rewind → Enabled**.

**Geardox → Rewind** has three settings:

- **Speed**, from 1x to 8x, is how fast it goes back. At 2x, the default, each second you hold the hotkey goes back two seconds of play.
- **Rate** is how often it takes a snapshot, from every frame to every 60 frames. The default is every 4 frames. More snapshots make rewind smoother, and cost more speed.
- **Memory**, from 128 MB to 2048 MB, is how much memory the snapshots use. The default is 256 MB. When it is full, the oldest snapshots go.

The last line of the menu shows how many seconds are recorded, and the memory they use. It also says when rewind needs more memory than you allowed.

Going back also undoes the hard disk writes of the session, up to about the last 32 MB of writes on each disk. Inserting, ejecting or saving a floppy, changing the CD, or loading a state clears the rewind history.

With the debugger enabled, rewind takes a snapshot every frame and at every stop, with 1024 MB of memory. See [Debugger](Debugger#rewind-window).

## Run-Ahead

**Input lag** is the delay between pressing a key and seeing the result. **Run-ahead** can hide some of it. On each frame, Geardox runs the PC a few frames ahead with the same input, shows you the last of those frames, then goes back.

**Geardox → Run-Ahead** chooses **Disabled**, the default, or **1 Frame**, **2 Frames** or **3 Frames**. Each frame of run-ahead multiplies the work of the emulation, so use the lowest value that feels right.

If the computer can't keep full speed, Geardox lowers the number of frames by itself, down to none, and raises it again, up to your choice, when there is room. A **Run-Ahead reduced** notification tells you when it stays lowered. The setting in the menu doesn't change.

Run-ahead rolls back the hard disk writes of its extra frames, and keeps those of the frame you play. It pauses itself during fast forward, with the debugger enabled, and while a VGM recording runs.

## Fast Forward

**Geardox → Fast Forward → Enabled** (`Ctrl+Shift+F`) runs the PC faster, to skip long waits. **Speed** chooses **X 1.5**, **X 2**, the default, **X 2.5**, **X 3** or **Unlimited**.

The built-in MIDI synths are silent during fast forward. Turning on vertical sync turns fast forward off.

## Pause

**Geardox → Pause** (`Ctrl+Shift+P`) stops the PC where it is.

Geardox keeps running when you switch to another window. To pause it then, turn on **Emulator → Pause When Inactive**, off by default. It doesn't pause during a [network session](Network-Play), or while the [MCP server](MCP-Server-and-Agent-Skills) runs.

**Emulator → Start Paused** pauses the PC as soon as you power it on or reset it, and when a game opens. When Geardox turns the PC on as it starts, it only applies with the debugger enabled.

## RetroArch

RetroArch has its own save states, rewind and run-ahead. If rewind is on but you can't go back, the default 20 MB buffer may be too small for the PC you're emulating. See [how to increase the rewind buffer](Libretro-Core#rewind).

For run-ahead, use RetroArch's single instance mode or its preemptive frames. Second instance mode isn't supported. Both instances would use the same disks, and the game's files could be damaged.

See [Libretro Core](Libretro-Core).
