The **Keyboard Mapper** changes which of your keys drive which keys of the PC. Use it to move a game's controls to keys that suit you, or to fix a key that your keyboard can't type.

Before you read this page, it helps to know how keys normally reach the PC. See [Keyboard](Keyboard).

## Opening the Mapper

Press `Ctrl+F1` (`Cmd+F1` on macOS), or use **Input → Keyboard → Keyboard Mapper...**.

The PC stops while the mapper is open, and the mapper shows a picture of the PC's keyboard. To press keys while the game runs, use the [virtual keyboard](Keyboard#virtual-keyboard).

To go back to the game, press the same hotkey again or click **Close**.

## Binding Keys

On this page, a **host key** is a key of your own keyboard, and a **PC key** is a key of the emulated PC's keyboard.

1. Click a PC key on the picture. It stays selected.
2. Press and release the host key that should drive it, on its own.
3. Press more host keys if you want several of them to drive the same PC key.
4. Click the PC key again to deselect it.

Each PC key lists the host keys that drive it, with the built-in ones first.

## Removing Bindings

Click the **x** next to a host key to remove it from a PC key.

- Removing the last binding you gave a host key gives it back the binding underneath: the one of the game's descriptor, its **All Games** binding, or its built-in one. See [This Game and All Games](#this-game-and-all-games).
- Removing a built-in binding leaves that host key doing nothing.

Right click a PC key to remove all its bindings except the built-in ones.

## Checking a Key

With no PC key selected, press any host key. The mapper shows which PC key it drives right now.

The colors of the picture tell you more. Keys shown in red are PC keys that no host key reaches. Bind a host key to them to use them.

## This Game and All Games

Your changes can apply to one game or to all of them. **This Game** and **All Games**, at the bottom of the mapper, choose which set of changes you are editing:

- **This Game**: the changes apply only to what you are running. A game keeps them with its other files. A disc, floppy or hard disk image opened without a game keeps them for that image. The mapper opens on this side.
- **All Games**: the changes apply to everything you run. Use this side for fixes to your own keyboard. When a game has its own change for the same key, the game's change wins.

With nothing loaded, only **All Games** is available.

**Reset All**, clicked twice, drops every change on the side that is shown.

## Turning a Game's Changes Off

Press `Ctrl+F2` (`Cmd+F2` on macOS), or use **Input → Keyboard → Key Mapping**, to turn the game's changes off and on. This is useful when you need to type a name in a game whose letter keys you moved.

The **All Games** changes stay on. Every game starts with its changes on.

Both hotkeys keep working during [Game Focus](Keyboard#game-focus), and you can change them in **Emulator → Hotkeys**.

## Where the Changes Are Kept

Geardox writes your changes to small text files:

| Changes | File |
| --- | --- |
| A game's changes | `Keys.ini`, in the game's folder in Save Files. See [Game Saves](Game-Saves#the-games-folder-in-save-files). |
| An image opened without a game | A `.keys` file named after the disc, floppy or hard disk image, without its extension, in `Key Maps` in Save Files. Images with the same name share it. |
| All Games | `PC.keys`, in `Key Maps` in Save Files |

See [Files and Folders](Files-and-Folders#the-save-files-folder) for the Save Files folder.

## Key Changes in a Descriptor

A game's descriptor can change keys too, in its `[keys]` section. Each line has a host key on the left, and what the PC receives on the right:

```ini
[keys]
up = kp_8
down = kp_2
left = kp_4
right = kp_6
f13 = left_ctrl + left_alt + delete
grave = none
```

- One PC key presses that key.
- Two to four PC keys joined with `+` press them in order, so one host key can send `Ctrl+Alt+Del`.
- `none` makes the host key do nothing.

Keys without a line keep their usual job. The changes you make in the mapper win over the descriptor. **Game → Game Files → Save Descriptor...** writes the combined changes to `[keys]`.

The [Game Descriptor Reference](Game-Descriptor-Reference#keys) lists every key name.

## RetroArch

The mapper hotkeys work in the RetroArch core too. RetroArch keeps `F1` and `F2` for itself, so turn on RetroArch's **Game Focus** first (`Scroll Lock` by default).

The `.keys` files go to `geardox/Key Maps` in RetroArch's save directory. The **All Games** changes are `geardox.keys` there. See [Libretro Core](Libretro-Core).
