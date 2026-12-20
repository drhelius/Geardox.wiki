DOS games are played with the keyboard, the mouse, or a joystick on the PC's game port. Geardox lets your gamepads stand in for any of them. This page explains how.

## Two Ways to Use a Gamepad

Each gamepad connected to your computer can work in one of two ways:

- **As the keyboard and mouse.** The buttons press PC keys or click the mouse, and a stick or the D-pad moves the mouse. This works with games played with the keyboard or the mouse, and it is the default.
- **As a joystick.** The gamepad drives a joystick on the PC's game port, for games that support one. Only the first gamepad can do this.

**Input → Host Gamepad 1 → Use As** chooses between **Keyboard and Mouse** and **Joystick**. **Host Gamepad 2** offers **Keyboard and Mouse** or **Off**.

## Connecting a Gamepad

A gamepad works as soon as you connect it. Geardox gives it the first free place, **Host Gamepad 1** or **Host Gamepad 2**, and tells you with a notification.

**Device**, in each **Host Gamepad** menu, shows the gamepad in use, and lets you pick another.

## The Gamepad as Keyboard and Mouse

Out of the box, both gamepads use these buttons:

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

1. Open **Input → Host Gamepad 1 → Key Mapping**.
2. Click the row of a button.
3. Press the PC key it should press, or choose **Left Click**, **Right Click** or **Middle Click**.

The **X** next to a button removes its key. **Reset to Defaults** brings back the defaults. During a game, it brings back the game's own defaults.

### Moving the Mouse

**Input → Host Gamepad 1 → Mouse** sets how the gamepad moves the mouse:

- **Move Mouse With** chooses **Left Stick**, **Right Stick**, **D-Pad**, or **Off**. The control you choose moves the mouse, and its rows in **Key Mapping** press no keys.
- **Speed** sets how fast the mouse moves, from 1 to 15. The default is 5.
- **Dead Zone** sets how far the stick must move before the mouse moves, from 0% to 50%. The default is 15%.

### Two Players

**Host Gamepad 2** works the same way, for games where two players share the keyboard. Give each gamepad the keys of one player.

### Changes for One Game

While a game is open, your changes to **Use As**, **Key Mapping** and **Move Mouse With** are kept for that game only. The mouse **Speed** and **Dead Zone** apply to every game. See [Per-Game Settings](Per-Game-Settings).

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

Buttons you leave out keep your own settings. **Game → Game Files → Save Descriptor...** can write your changes into `[pad1]` and `[pad2]`. See [Game Descriptor Reference](Game-Descriptor-Reference#pad1-and-pad2).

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

Geardox knows many gamepads through `gamecontrollerdb.txt`, a file of gamepad mappings that comes with Geardox. Geardox reads it from the folder of the app, or else from the folder it was started from. On macOS, it is inside `Geardox.app`.

The **About** menu opens the **About Geardox** window, which shows how many mappings were added and updated, or that the file wasn't found. If your gamepad's buttons are mixed up, a newer copy of the file from the [SDL_GameControllerDB](https://github.com/mdqinc/SDL_GameControllerDB) project may help.

## RetroArch

In RetroArch, choose the device of each port in **Quick Menu → Controls**:

- Port 1 is **Keyboard and Mouse**, the default, **PC Joystick** or **None**.
- Port 2 is **Keyboard and Mouse** or **None**.

To change the buttons, assign keys to them in RetroArch's controls and save a game remap file. The keys also go through the descriptor's `[keys]` changes. The core options **Gamepad 1 Moves Mouse With** and **Gamepad 1 Mouse Buttons** set up the mouse of the first gamepad, and the **Gamepad 2** ones that of the second. See [Libretro Core](Libretro-Core#controllers).
