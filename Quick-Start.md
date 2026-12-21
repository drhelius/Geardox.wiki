This page takes you from a fresh install of the desktop app to playing your first game. For RetroArch, see [Libretro Core](Libretro-Core).

On macOS, use `Cmd` instead of `Ctrl`, and `Option` instead of `Alt`, in every shortcut on this page.

## 1. Install Geardox

See [Installation](Installation). Geardox doesn't need a BIOS or DOS. Both are built in.

## 2. Open a Game

A DOS game is usually a folder of installed files, or a ZIP with that folder inside. To open one, use either of these:

- Drag and drop the game's folder or ZIP on the Geardox window.
- Use **Game → Open Game Folder...** for a folder, or **Game → Open Game...** for a ZIP.

Geardox then prepares a PC for the game. It makes a C: drive with DOS and the game's files, turns the PC on and starts the game. The files of a folder are read where they are. A ZIP is unpacked to a temporary folder while the game runs.

To know what to start, Geardox looks for these, in this order:

1. **A game descriptor.** This is a small text file, with the `.gdox` extension, that says what to run and what the PC needs. Geardox looks for one at the top of the folder or ZIP. See [Game Descriptors](Game-Descriptors).
2. **The game database.** Geardox recognizes hundreds of games by their files, and starts them with the settings they need. See [Game Database](Game-Database).
3. **Neither.** The game opens at the **DOS prompt**, where you type commands, in the game's folder on C:. Type the name of the game's program and press Enter. See [DOS Basics](DOS-Basics).

For a game that opens at the DOS prompt, you can save a descriptor so that it starts by itself next time. See [Playing Games](Playing-Games#make-a-game-start-by-itself).

**Game → Recent Games** opens your games again later.

## 3. Run the Game's Setup Once

Many DOS games have a setup program where you choose the sound card. Run it once, before you play.

- If Geardox knows the setup program, use **Game → Boot To → Setup**.
- Otherwise, use **Game → Boot To → DOS Prompt**, and type the name of the setup program, often `SETUP` or `INSTALL`.

Some games that Geardox recognizes have their sound set up already. For the others, with the default settings, choose these in the game's setup:

| Setting | Value |
| --- | --- |
| Sound card | Sound Blaster 16 |
| Port | 220 |
| IRQ | 5 |
| DMA | 1 |
| High DMA | 5, if the setup asks |

Then use **Game → Boot To → Game** to start the game. If Geardox doesn't know the game's program, type it at the DOS prompt instead.

## 4. Play

- **Keyboard**: the keys go to the PC while the Geardox window has the focus. Geardox keeps only its own shortcuts, which use `Ctrl+Shift`, `Ctrl` with a function key or a digit, and `Alt+Enter`. See [Keyboard](Keyboard).
- **Mouse**: move your mouse over the picture to move the PC's mouse. Press `Ctrl+F11` to lock it inside the window, and again to release it.
- **Gamepad**: Geardox sets up the buttons automatically for many games. Press `Ctrl+F3` (`Cmd+F3` on macOS) to see or change the [gamepad layout](Gamepads-Joysticks-and-Mouse#gamepad-layout).

`Alt+Enter` switches to fullscreen.

If the game runs too fast, turn off **Emulator → Machine → Turbo**. `Ctrl+Shift+T` turns it on and off. See [Machine Settings](Machine-Settings#turbo).

## 5. Save Your Progress

- **Saves made by the game** are written back when the game closes, into the game's folder. A game in a ZIP keeps them in the Save Files folder instead. See [Game Saves](Game-Saves).
- **Save states** save the whole PC at any moment, so you can continue from that point later. `Ctrl+Shift+S` saves to the current slot and `Ctrl+Shift+L` loads it. See [Save States, Rewind and Run-Ahead](Save-States-Rewind-and-Run-Ahead).

## 6. Close the Game

Use **Game → Close**, followed by the name of the game. You can also open another game, or quit Geardox. Each of these closes the game and writes its saves back.

## Next Steps

- If a game needs MS-DOS, a different PC or more memory, see [Playing Games](Playing-Games) and [Per-Game Settings](Per-Game-Settings).
- For music on a Roland MT-32 or a General MIDI synth, see [Audio and MIDI](Audio-and-MIDI#midi-music).
- If something doesn't work, see [Troubleshooting and FAQ](Troubleshooting-and-FAQ).
