DOS games are played with the keyboard, the mouse, or a joystick on the PC's game port. Geardox lets your gamepads stand in for any of them. This page explains how.

## Two Ways to Use a Gamepad

Each gamepad connected to your computer can work in one of two ways:

- **As the keyboard and mouse.** The buttons press PC keys or click the mouse, and a stick or the D-pad moves the mouse. This works with games played with the keyboard or the mouse, and it is the default.
- **As a joystick.** The gamepad drives a joystick on the PC's game port, for games that support one. Only the first gamepad can do this.

**Input → Host Gamepad 1 → Use As** chooses between **Keyboard and Mouse** and **Joystick**. **Host Gamepad 2** offers **Keyboard and Mouse** or **Off**.

## Connecting a Gamepad

A gamepad works as soon as you connect it. Geardox gives it the first free place, **Host Gamepad 1** or **Host Gamepad 2**, and tells you with a notification.

**Device**, in each **Host Gamepad** menu, shows the gamepad in use, and lets you pick another.

## Automatic Gamepad Mapping

Open the game's folder or ZIP. If the [game database](Game-Database) has a layout for the game, Geardox sets up the buttons and sticks for you. Some games still need the keyboard for names, menus or less common commands.

**Input → Automatic Gamepad Mapping** is on by default. It applies to gamepads set to **Keyboard and Mouse**. Turn it off to keep your own controls and still let the database set up the PC. Your changes for individual games still apply.

When you open a `.gdox` file, Geardox uses the controls in that file and skips the database. Buttons left out of either layout keep your general settings.

## Gamepad Layout

Press `Ctrl+F3` (`Cmd+F3` on macOS) or choose **Input → Gamepad Layout...**. Choose **Player 1** or **Player 2** and press a button to see it light up. Press the hotkey again to close the window.

In *Eye of the Beholder II*, D-pad Up shows **Forward** under **Action** and **Keypad 8** under **DOS input**. The right stick moves the mouse. Even when **Action** is blank, **DOS input** shows what the PC receives, including any changes from the [keyboard mapper](Keyboard-Mapper).

While a game is open, **Automatic mapping** tells you whether a database layout is in use for that player. The number beside each color tells you how many rows use that source.

| Color | Where the assignment comes from |
| --- | --- |
| Normal text | Your global settings |
| Blue | The game database |
| Violet | Your `.gdox` file |
| Orange | Changes you saved for this game |

Hover over a row for details. A [gamepad shortcut](#gamepad-shortcuts) takes priority over an automatic assignment.

## The Gamepad as Keyboard and Mouse

These are the default assignments for both gamepads. The table uses Xbox button names. **Gamepad Layout** shows the labels of your own gamepad when available.

| Button | Does |
| --- | --- |
| D-pad | The cursor keys |
| Left stick | Moves the mouse |
| A | Left click |
| B | Right click |
| X | `Space` |
| Y | Left `Ctrl` |
| L1 | Left `Alt` |
| R1 | Left `Shift` |
| Back | `Esc` |
| Start | `Enter` |

L2, R2, L3, R3 and the right stick do nothing until you give them a key.

### Changing the Buttons

1. Open [Gamepad Layout](#gamepad-layout) and choose the player, or open **Key Mapping** in either **Host Gamepad** menu.
2. Click the row you want to change.
3. Press a key on your keyboard, choose **Left Click**, **Right Click** or **Middle Click**, or choose **Clear** to leave the button unused.

**Reset to Defaults** undoes your button changes for the selected player. During a game it restores the game's assignments, with your general settings for the other buttons. With no game open it restores the buttons in the table above.

### Moving the Mouse

**Input → Host Gamepad 1 → Mouse** sets how the gamepad moves the mouse:

- **Move Mouse With** chooses **Left Stick**, **Right Stick**, **D-Pad**, or **Off**. To assign keys to its directions in **Gamepad Layout** or **Key Mapping**, first choose another control or **Off**.
- **Speed** sets how fast the mouse moves, from 1 to 15. The default is 5.
- **Dead Zone** sets how far the stick must move before the mouse moves, from 0% to 50%. The default is 15%.

### Two Players

**Host Gamepad 2** works the same way, for games where two players share the keyboard. Give each gamepad the keys of one player.

### Changes for One Game

While a game is open, changes to **Gamepad Layout**, **Use As**, **Key Mapping** and **Move Mouse With** are kept for that game only. With no game open, you change your general settings. The mouse **Speed** and **Dead Zone** apply to every game. See [Per-Game Settings](Per-Game-Settings).

A game's descriptor can set the buttons too, in `[pad1]` and `[pad2]`:

```ini
[pad1]
dpad_up = kp_8
dpad_down = kp_2
dpad_left = kp_4
dpad_right = kp_6
l1 = kp_7
r1 = kp_9
```

**Game → Game Files → Save Descriptor...** saves the current layout with the game. Use `[pad1_labels]` and `[pad2_labels]` to name the actions. See [Game Descriptor Reference](Game-Descriptor-Reference#pad1-and-pad2).

## The Gamepad as a Joystick

For a joystick game, set **Input → Host Gamepad 1 → Use As** to **Joystick**, and choose a joystick in **Input → Emulated Joystick**. The first gamepad then drives the PC's game port.

**Input → Emulated Joystick** chooses what the game sees on the port:

| Choice | What it is |
| --- | --- |
| **Joystick** | A joystick with an analog stick and two buttons. |
| **Gravis GamePad** | A gamepad with an 8-way D-pad and four buttons. The D-pad or the left stick drives it. |
| **CH FlightStick Pro** | A flight stick with four buttons, a throttle and a hat. The right stick is the throttle, and the D-pad is the hat. |
| **None** | Nothing on the game port. This is the default, because some games switch to the joystick when they find one and then ignore the keyboard. |

In the game's setup, choose the joystick and calibrate it if the game asks.

**Input → Host Gamepad 1** has two more submenus for the joystick:

- **Stick** inverts the X or Y axis, and sets the dead zone. The default dead zone is 10%.
- **Button Configuration** chooses which gamepad buttons are joystick buttons 1 to 4. The defaults are A, B, X and Y.

A descriptor sets the joystick with `joystick` under `[input]`, and turns the first gamepad into the joystick with `use = joystick` under `[pad1]`.

## Gamepad Shortcuts

Either gamepad can run Geardox hotkeys, such as save state or fast forward. Open **Input → Host Gamepad 1 → Shortcut Configuration** or the same menu for **Host Gamepad 2**. Click a hotkey, then press the gamepad button. No button has a shortcut until you give it one.

Choose **Virtual Keyboard** to open the [on-screen keyboard](Keyboard#using-a-gamepad) with that gamepad. Move with the D-pad or left stick, press a key with the bottom face button and close the keyboard with the right face button.

## The Mouse

The PC has a PS/2 mouse by default. **Emulator → Machine → Mouse** can change it to a serial mouse on COM1, or remove it. See [Machine Settings](Machine-Settings).

The PC's mouse follows your mouse while the pointer is over the picture. For games that need free movement, capture it with `Ctrl+F11`. See [Keyboard](Keyboard#capture-mouse).

**Input → Mouse → Sensitivity** sets how fast the PC's mouse moves, from 1 to 15. The default is 7.

## Controller Database

The `gamecontrollerdb.txt` file that comes with Geardox helps it identify the buttons and sticks on your gamepad. The [game database](Game-Database) decides what they do in each game. Geardox reads it from the folder of the app, or else from the folder it was started from. On macOS, it is inside `Geardox.app`.

The **About** menu opens the **About Geardox** window, which shows how many mappings were added and updated, or that the file wasn't found. If your gamepad's buttons are mixed up, a newer copy of the file from the [SDL_GameControllerDB](https://github.com/mdqinc/SDL_GameControllerDB) project may help.

## RetroArch

In **Quick Menu → Controls**, choose **Automatic Gamepad** for the port you want to use. **Keyboard and Mouse** remains the default. See [Controllers](Libretro-Core#controllers) for the other choices and how to save a remap for one game.
