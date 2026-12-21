Geardox gives your keyboard to the PC. This page explains which keys Geardox keeps for itself, how to change them, how to give a game even those keys with Game Focus, and how the DOS keyboard layout works. To change what a key does in a game, see [Keyboard Mapper](Keyboard-Mapper).

## Keys Go to the PC

When the Geardox window has focus and no menu or dialog is open, Geardox sends the keys it receives to the PC, including combinations such as `Ctrl+C` that DOS programs use.

Geardox keeps only its **hotkeys**, its own shortcuts. They use `Ctrl+Shift`, `Ctrl` with a function key or a digit, and `Alt+Enter`.

On macOS, `Cmd` replaces `Ctrl` in the hotkeys, and `Option` replaces `Alt`. On a Mac keyboard, the function keys may need the `Fn` key.

## Hotkeys

These are the default hotkeys:

| Hotkey | What it does |
| --- | --- |
| `Ctrl+F11` | Capture Mouse on and off |
| `Ctrl+F10` | Game Focus on and off |
| `Alt+Enter` | Fullscreen |
| `Ctrl+F1` | Keyboard mapper |
| `Ctrl+F2` | Key changes on and off |
| `Ctrl+F3` | Show or hide [Gamepad Layout](Gamepads-Joysticks-and-Mouse#gamepad-layout) |
| `Ctrl+F4` | Show or hide the [virtual keyboard](#virtual-keyboard) |
| `Ctrl+Shift+N` | Power on |
| `Ctrl+Shift+K` | Power off |
| `Ctrl+Shift+R` | Reset |
| `Ctrl+Shift+P` | Pause |
| `Ctrl+Shift+F` | Fast forward |
| `Ctrl+Shift+B`, held | Rewind, once it is on |
| `Ctrl+Shift+T` | Turbo |
| `Ctrl+Shift+S` | Save state |
| `Ctrl+Shift+L` | Load state |
| `Ctrl+1` to `Ctrl+5` | Choose the save state slot |
| `Ctrl+Shift+X` | Screenshot |
| `Ctrl+Shift+V` | Paste as Keystrokes |
| `Ctrl+Shift+C` | Video recording |
| `Ctrl+Shift+U` | Mute all audio |
| `Ctrl+Shift+O` | Insert a CD-ROM image |
| `Ctrl+Shift+M` | Show the menu in fullscreen |
| `Ctrl+F9` | Quit. On macOS, it is `Cmd+Q`. |

The debugger has hotkeys of its own. See [Debugger](Debugger#debug-hotkeys).

## Changing the Hotkeys

**Emulator → Hotkeys** lists every hotkey. To change one:

1. Click the button next to its name.
2. Press the new combination. It must use `Ctrl`, `Alt` or `Cmd`, with `Shift` if you like.

If another hotkey had that combination, it loses it. The **X** button next to a hotkey removes it. **Reset to Defaults**, at the bottom of the list, brings back the defaults.

Your gamepad can also have shortcuts. See [Gamepads, Joysticks and Mouse](Gamepads-Joysticks-and-Mouse#gamepad-shortcuts).

## Capture Mouse

Some games need the mouse to move freely, without stopping at the edge of the window. **Input → Capture Mouse** (`Ctrl+F11`) locks the mouse inside the window. Every hotkey keeps working, so save states and rewind stay at hand. Press `Ctrl+F11` again to release the mouse.

Going fullscreen with `Alt+Enter` captures the mouse too, when the PC has a mouse.

## Game Focus

If a game uses a Geardox hotkey such as `Ctrl+F11`, turn on **Input → Game Focus** (`Ctrl+F10`, or `Cmd+F10` on macOS). Game Focus locks the mouse if the PC has one. Only these Geardox keyboard hotkeys stay active.

- `Ctrl+F10`, to leave Game Focus.
- `Alt+Enter`, for fullscreen.
- `Ctrl+F1` and `Ctrl+F2`, for the keyboard mapper.
- `Ctrl+F3`, for Gamepad Layout.
- `Ctrl+F4`, for the virtual keyboard.

If the game needs one of these combinations, change it in **Emulator → Hotkeys**. Gamepad shortcuts keep working.

Press `Ctrl+F10` again to leave Game Focus. In fullscreen, you go back to the captured mouse. The window title shows whether Game Focus or Capture Mouse is on.

Switching to another window, opening a menu or leaving fullscreen releases both.

### System Keyboard Shortcuts

Your operating system can intercept a key combination before it reaches Geardox, even with Game Focus on. For example, if you hold `Ctrl` to fire and press an arrow key to move, macOS may switch desktops instead.

On macOS, open **System Settings → Keyboard → Keyboard Shortcuts** and check these categories.

- **Keyboard** for `Ctrl+F1` and other function key shortcuts.
- **Mission Control** for `Ctrl` with the arrow keys.
- **Input Sources** for `Ctrl+Space`.

Disable or reassign any shortcut that conflicts with the game.

## Virtual Keyboard

Press `Ctrl+F4` (`Cmd+F4` on macOS) or choose **Input → Virtual Keyboard → Show Keyboard**. The game keeps running while you type. You can also open the keyboard with a [gamepad shortcut](Gamepads-Joysticks-and-Mouse#gamepad-shortcuts) or from [RetroArch](Libretro-Core#virtual-keyboard).

Click or tap a key to send it directly to the PC. The virtual keyboard bypasses your [key changes](Keyboard-Mapper). If you mapped `W` to the up arrow, for example, you can still type `W` in a save name.

### Pressing and Holding Keys

All keys, including `Ctrl`, `Alt` and `Shift`, stay down for as long as you press them. If a game uses `Ctrl` to fire, release it to stop firing.

To keep a key down while you press another, right-click it or choose **Hold** above the numeric keypad and then tap the key. It turns blue with a double border. Press it again to release it. For example, to send `Ctrl+C`, choose **Hold**, press `Ctrl`, press `C`, then press `Ctrl` again to release it.

Under **Input → Virtual Keyboard → Position**, choose **Bottom** (the default) or **Top**. You can also move the keyboard with the arrow above the numeric keypad or the right shoulder button on your gamepad. Geardox remembers the last position you used.

**Input → Virtual Keyboard → Opacity** offers 50%, 65%, 85% (the default) and 100%. Lower values let you see more of the game through the keys. At 100% the keyboard is opaque.

Click **X** above the numeric keypad or press the hotkey again to close the keyboard. Closing it releases all virtual keys. Switching to another window also releases them and leaves the keyboard open.

### Using a Gamepad

The gamepad that opened the keyboard controls it. If you opened it with the menu or hotkey, use gamepad 1. Your physical keyboard and the other gamepad still control the game.

| Control | Action |
| --- | --- |
| D-pad or left stick | Move the selection |
| Bottom face button | Press the selected key until you release the button |
| Left face button | Keep the selected key down or release it |
| Right face button | Close the keyboard |
| Top face button | Backspace |
| Left shoulder | Hold Shift |
| Right shoulder | Move the keyboard to the opposite edge |
| Start | Enter |
| Back or Select | Space |

These controls take priority while the keyboard is open. If you assigned the bottom face button to open the keyboard, pressing it again types the selected key. Use the right face button to close it.

## Paste as Keystrokes

**Input → Keyboard → Paste as Keystrokes** (`Ctrl+Shift+V`, or `Cmd+Shift+V` on macOS) types the text in your clipboard on the PC's keyboard, as if you typed it. It uses the keys of a United States keyboard, so with another DOS keyboard layout, some characters may come out differently. Characters that the PC keyboard can't type are skipped. Text longer than 4096 characters isn't pasted.

While it types, the item becomes **Stop Pasting**.

## Your Keyboard Layout

Geardox sends the position of each key to the PC, not the character printed on it. DOS expects a United States keyboard by default. On another keyboard, some symbols, such as `:`, `/` and `-`, are then on different keys.

To fix this, choose your layout in **DOS → Keyboard Layout**. Geardox then sets up DOS for that layout in the games you open, and in a built-in disk made after the change. See [Built-in DOS and MS-DOS](Built-in-DOS-and-MS-DOS#keyboard-layout).

Games that read the keys directly, such as most action games, use the same keys whatever the layout.

## RetroArch

In RetroArch, turn on RetroArch's own Game Focus, `Scroll Lock` by default, to send the keyboard to the PC. See [Libretro Core](Libretro-Core).
