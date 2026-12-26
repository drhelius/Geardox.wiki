This page lists every setting of a [game descriptor](Game-Descriptors), the `.gdox` file that tells Geardox how to run a game. To learn how descriptors work, start with [Game Descriptors](Game-Descriptors).

## Required Settings

A descriptor needs `version = 1` under `[geardox]`. For a game in a folder or ZIP, it also needs `folder` under `[game]`. A descriptor that boots a hard disk image needs `source` instead of `folder`.

Every other setting is optional.

## Defaults

The **Default** column of each table shows what happens when you leave a setting out.

**Your setting** means that Geardox uses your current choice in the menus. In RetroArch, it uses the matching core option, when there is one. The value in parentheses is the factory default.

On the desktop app, the changes you save for a game in the menus win over the descriptor. See [Per-Game Settings](Per-Game-Settings).

## Sections

| Section | What it sets |
| --- | --- |
| [`[geardox]`](#geardox) | The format of the file |
| [`[game]`](#game) | The game's files, saves and recording folders |
| [`[run]`](#run) | The program that starts, the setup program and what happens on exit |
| [`[drives]`](#drives) | CDs, floppies and extra hard disks |
| [`[machine]`](#machine) | The PC model, processor, memory, drives and video |
| [`[video]`](#video) | Picture shape, resolution, scale and shader |
| [`[sound]`](#sound) | Sound cards, MIDI and volumes |
| [`[network]`](#network) | The network card and the serial ports |
| [`[input]`](#input) | The emulated mouse and joystick |
| [`[keys]`](#keys) | Key changes |
| [`[pad1]` and `[pad2]`](#pad1-and-pad2) | Gamepad buttons |
| [`[pad1_labels]` and `[pad2_labels]`](#pad1_labels-and-pad2_labels) | Names of gamepad actions |
| [`[dos]`](#dos) | The DOS, memory, keyboard layout and disk cache |
| [`[env]`](#env) | DOS environment variables |
| [`[config_sys]` and `[autoexec]`](#config_sys-and-autoexec) | Lines for the DOS startup files |

## Writing a Descriptor

- A descriptor is made of `[section]` headings, each followed by `key = value` lines. Sections can be in any order.
- Letter case doesn't matter in section names, keys and choices such as `on` or `sb16`.
- Write paths without quotes. See [Game Descriptors](Game-Descriptors#where-the-game-is-and-where-it-goes) for how paths are read.
- Spaces at the ends of a value are removed. Spaces inside it are kept. Use commas to list disk images.
- Leave a setting out to use its default.
- A comment is a line of its own that starts with `;` or `#`. Text after a value on the same line becomes part of the value. In `[config_sys]` and `[autoexec]`, use `REM` for comments.
- Save the file as plain UTF-8 text, with Windows or Unix line endings. The largest file allowed is 64 KB.

Geardox warns about sections and keys it doesn't know, and skips them. It refuses the descriptor when it finds any of these:

- the same setting twice
- a value that isn't allowed
- a missing required setting
- a format version it doesn't support
- a `key = value` line outside a section
- a line without `=`, except in the two DOS startup sections

Invalid key and gamepad changes are handled differently. See [`[keys]`](#keys) and [`[pad1]` and `[pad2]`](#pad1-and-pad2).

## `[geardox]`

| Key | Values and effects | Default |
| --- | --- | --- |
| `version` | `1` is the version of the descriptor format. | Required |

## `[game]`

| Key | Values and effects | Default |
| --- | --- | --- |
| `name` | A title, such as `Master of Orion`. It shows in the window title, and it names the C: volume label, the save states and the save folder. | The descriptor's file name without `.gdox` |
| `source` | A folder, a ZIP, or a folder inside a ZIP such as `Collection.zip/ORION`, holds the game's files. A [hard disk image](Game-Descriptors#a-hard-disk-image-as-c) becomes the whole C: drive. | The folder or ZIP that holds the descriptor |
| `folder` | `C:\` puts the game's files at the top of C:. A path such as `C:\GAMES\ORION` puts them in a DOS folder of their own. | Required for a folder or ZIP |
| `free_mb` | `16` to `1024` is the free space, in MB, left on the C: drive that Geardox builds. | `64` |
| `write_back` | `folder` writes the game's changes back to its folder when possible.<br>`saves` keeps them in the game's folder in Save Files. | Your setting (`folder` on desktop, `saves` in RetroArch) |
| `save_states_dir` | The folder for the five manual slots and the automatic state. | Your Save States folder |
| `screenshots_dir` | The folder for automatically named screenshots. | Your Screenshots folder |
| `video_recording_dir` | The folder for automatically named video recordings. | Your Video Recordings folder |
| `auto_save_state` | `on` saves a separate state when you close a running game.<br>`off` leaves the previous automatic state alone. | Your setting (`off`) |
| `auto_load_state` | `on` resumes from a compatible automatic state when you open the game.<br>`off` starts the game normally. | Your setting (`off`) |

The three output folders and the two automatic state settings apply to the desktop app. You can use full paths or paths relative to the descriptor. For a descriptor inside a ZIP, paths start beside the ZIP. Choosing a new folder leaves existing files where they are. When you choose a file yourself, Geardox uses that location.

`write_back = folder` still uses Save Files for ZIPs, read-only folders and games that keep files off C: or use their own folder as a CD. See [Game Saves](Game-Saves).

Rules for `folder`:

- Use DOS names, of up to eight characters with an optional extension of up to three.
- Use letters, digits and these characters: ``$ % ' - _ @ ~ ` ! ( ) { } ^ # &``.
- The part after `C:\` can be up to 48 characters long, separators included.
- The first folder can't be one of the names Geardox uses for itself: `FREEDOS`, `DOS`, `GEARDOX` and `TEMP`.

See [Files on the C: Drive](DOS-Memory-and-Startup-Files#files-on-the-c-drive).

Geardox finds the game's save folder by the game's name and the place of its files. Changing `name`, or moving the game's files, makes Geardox look for another folder. See [Game Saves](Game-Saves).

## `[run]`

Program paths start from `folder`, unless they name another drive. For example, `exe = D:\WC3.EXE` runs from the CD when it is drive D:. You can also write arguments after the program, as long as you leave out its `args` setting.

| Key | Values and effects | Default |
| --- | --- | --- |
| `exe` | A DOS program, such as `ORION.EXE`, starts the game. | The DOS prompt |
| `args` | Command-line arguments for `exe`, such as `-nosound`. | No arguments |
| `cwd` | A folder inside `folder`, such as `DATA`, where `exe` and `voodoo_exe` run, even from another drive, such as `D:\GAME.EXE` run from `C:\GAME\DATA`. `setup_exe` always runs from its own folder. | The program's folder |
| `voodoo_exe` | A DOS program, such as `GTAFX.EXE`, is the game's 3dfx version. | No 3dfx program |
| `voodoo_args` | Command-line arguments for `voodoo_exe`. | No arguments |
| `program` | `game` runs `exe`.<br>`voodoo` runs `voodoo_exe`, with the 3dfx Voodoo fitted. | `game` |
| `setup_exe` | A DOS program, such as `INSTALL.EXE`, is the game's setup program. | No setup program |
| `setup_args` | Command-line arguments for `setup_exe`. | No arguments |
| `on_exit` | `prompt` returns to DOS.<br>`poweroff` turns the PC off and closes the game.<br>`quit` also closes Geardox, on the desktop app. | `prompt` |
| `boot` | `c` boots the game's hard disk.<br>`a` boots the floppy in A:. | `c` |

In RetroArch, `poweroff` and `quit` both ask RetroArch to close the content.

When DOS boots from a floppy or a [hard disk image](Game-Descriptors#a-hard-disk-image-as-c), the disk's own startup files decide what runs and what happens on exit.

See [3dfx Voodoo](3dfx-Voodoo) for what `program = voodoo` needs. If the 3dfx program can't run, Geardox tells you why and runs `exe` instead.

## `[drives]`

The game's C: drive is the Primary Master IDE disk. Extra hard disks take the next free letters, and the CD drive takes the letter after them. When the descriptor lists a CD, or a hard disk needs the position of the CD-ROM drive, Geardox puts the CD-ROM drive at the Secondary Master for that game.

CD and floppy paths can also point to files inside the game's ZIP.

| Key | Values and effects | Default |
| --- | --- | --- |
| `floppy_a`, `floppy_b` | A floppy image, a list of images separated by commas, or an `.m3u` playlist, for A: or B:. Geardox inserts the first disk, and you can swap in the others. | Empty drive |
| `hdd_primary_slave` | A folder, ZIP or hard disk image attached as an extra hard disk, D:. | No extra disk |
| `hdd_secondary_slave` | A folder, ZIP or hard disk image attached as an extra hard disk, E:, or D: if it is the only extra disk. | No extra disk |
| `cdrom` | A disc image, or a list of them separated by commas, for the CD-ROM drive. A folder becomes a data CD, and `.` is the game's own folder. In RetroArch, an `.m3u` playlist also works. | No disc |
| `cdrom_label` | The volume label of a folder used as the game's first CD, on the desktop app. | The folder's name |
| `leave_out` | Folders or files in the game's folder, separated by commas, that stay off C:. For a game whose folder also holds its CD's data, with `cdrom = .`: the data stays on the CD. | Nothing left out |

The floppy formats are `.img`, `.ima`, `.vfd`, `.flp`, `.dsk`, `.xdf`, `.mfm`, `.d77`, `.d88` and `.hdm`, a raw `.bin` of a floppy's size, and a ZIP of floppy images. For the CD formats, see [CD-ROM](CD-ROM#image-formats).

Geardox turns the volume label into upper case and keeps letters, digits and underscores. Other characters become `_`. The label can be up to 32 characters long.

For where the changes to extra hard disks go, see [Game Saves](Game-Saves#extra-hard-disks).

## `[machine]`

On the desktop app, most of these settings are also in **Emulator → Machine**. **Video → CGA Output** sets the CGA monitor. See [Machine Settings](Machine-Settings).

| Key | Values and effects | Default |
| --- | --- | --- |
| `model` | The PC model and its usual CPU clock.<br>386: `386sx_20`, `386dx_33`.<br>486: `486dx_33`, `486sx_33`, `486dx2_66`, `486dx4_100`.<br>Pentium with PCI: `pentium_75`, `pentium_90`, `pentium_100`, `pentium_133`, `pentium_166`, `pentium_200`, `pentium_mmx_166`, `pentium_mmx_200`, `pentium_mmx_233`, `pentium_ii_233`, `pentium_ii_266`, `pentium_ii_300`. | Your setting (`486dx2_66`) |
| `cpu_mhz` | `16`, `20`, `25`, `33`, `40`, `50`, `60`, `66`, `75`, `90`, `100`, `120`, `133`, `166`, `200`, `233`, `266` or `300` sets the CPU clock in MHz, on any model. | Your setting (the model's usual clock) |
| `turbo` | `on` runs the CPU at its full clock.<br>`off` runs it at a third of that. | Your setting (`on`) |
| `ram_mb` | The RAM in MB.<br>386: `1`, `2`, `4`, `8`, `16`.<br>486: `4`, `8`, `16`, `32`, `64`.<br>Pentium: `8`, `16`, `32`, `64`, `128`. | Your setting (8 MB), raised when needed for EMS |
| `fpu` | `none` leaves the coprocessor socket empty.<br>`80387` adds a 387 to a 386, or a 487SX to a 486SX. | Your setting (`80387`) |
| `prefetch` | `on` emulates the prefetch queue of the 386 and the 486, which a few old games need.<br>`off` leaves it out. | Your setting (`off`) |
| `floppy_a_type`, `floppy_b_type` | `360k`, `720k`, `1200k`, `1440k` or `2880k` is the capacity of the floppy drive. | Your setting (Auto fits the disk, or a 1.44 MB drive when the drive is empty) |
| `cdrom_speed` | `1x`, `2x`, `4x` or `8x` is the speed of the CD-ROM drive. | Your setting (`4x`) |
| `drive_timing` | `real` keeps the full mechanical delays of the drives.<br>`fast` cuts seeks, rotation delays and the CD's spin-up to a sixteenth. | Your setting (Auto, which is `fast` for games) |
| `video` | `cga` is the IBM CGA.<br>`ega` is the IBM EGA.<br>`vga` is VGA.<br>`gd5428` is the Cirrus Logic GD5428 SVGA on ISA.<br>`gd5428_vlb` is the GD5428 on VL-Bus, on a 486.<br>`gd5446` is the Cirrus Logic GD5446 SVGA on PCI, on a Pentium. | Your setting (`gd5428` on a 386, `gd5428_vlb` on a 486, `gd5446` on a Pentium) |
| `cga_output` | `auto` shows composite colors for 640×200 with the color burst on, and RGB otherwise.<br>`rgb` is an RGB monitor.<br>`composite` is a composite monitor. | Your setting (`auto`) |
| `voodoo` | `on` adds a 3dfx Voodoo Graphics card, on a Pentium.<br>`off` leaves it out. | Your setting (`off`) |
| `glide_driver_file` | A `GLIDE2X.OVL` file to supply when the Voodoo card is on and the game needs a driver. | Your imported [3dfx driver](3dfx-Voodoo) |

Notes:

- If a model can't have the RAM you ask for, Geardox uses the next larger size, or the model's largest.
- The 486DX2, the 486DX4 and the Pentiums have the FPU built in.
- `prefetch` has no effect on a Pentium. See [Prefetch Queue](Machine-Settings#prefetch-queue).
- `drive_timing` doesn't change the transfer rate, which stays at the drive's normal speed.
- If the model lacks the bus of the video card you ask for, Geardox uses `gd5428`.

## `[video]`

| Key | Values and effects | Default |
| --- | --- | --- |
| `aspect_ratio` | `1:1` uses square pixels.<br>`4:3`, `16:9` or `16:10` sets the shape of the picture. | Your setting (`4:3`) |
| `native_resolution` | `on` outputs one pixel per game pixel.<br>`off` keeps the repeated pixels and lines of zoomed modes. | Your setting (`on`) |
| `scale` | `auto` uses the largest whole multiple that fits the window, at least 1×.<br>`1` to `20` sets a fixed multiple.<br>`height` fills the window height and keeps the aspect ratio.<br>`stretch` fills the window in both directions and ignores the aspect ratio. | Your setting (`auto`) |
| `shader` | `off` selects Pixel Perfect.<br>A preset file name such as `crt_lottes.gshader` selects that preset from the app's `shaders` folder. | Your shader (Pixel Perfect) |

`scale` and `shader` apply to the desktop app. Scaling changes the picture inside the window. Shader variants and parameters stay with the preset. If the preset can't load, Geardox warns you and keeps your current shader. See [Video and Shaders](Video-and-Shaders).

## `[sound]`

| Key | Values and effects | Default |
| --- | --- | --- |
| `card` | `none` leaves out the main sound card.<br>`adlib` is an AdLib.<br>`sb15` is a Sound Blaster 1.5.<br>`sb20` is a Sound Blaster 2.0.<br>`sbpro` is a Sound Blaster Pro.<br>`sbpro2` is a Sound Blaster Pro 2.<br>`sb16` is a Sound Blaster 16. | Your setting (`sb16`) |
| `irq` | `5` or `7` is the Sound Blaster's IRQ. | Your setting (`5`) |
| `dma` | `1` or `3` is the Sound Blaster's 8-bit DMA channel. | Your setting (`1`) |
| `gus` | `on` adds a Gravis UltraSound at port 240.<br>`off` leaves it out. | Your setting (`off`) |
| `gus_software_file` | An `UltraSound.zip` created by Geardox's importer, used when the UltraSound is on. | Your imported [UltraSound software](Gravis-UltraSound) |
| `mpu` | `on` turns on the MPU-401 with its intelligent mode, which some MT-32 games need.<br>`uart` turns on the MPU-401 in UART mode only.<br>`off` leaves out the MIDI port. | Your setting (`on`) |
| `midi` | `gm` uses the General MIDI output, also for GS and XG music.<br>`mt32` uses the Roland MT-32 output. | Your setting (Auto) on the desktop app, automatic detection in RetroArch |
| `midi_out` | `builtin` plays the music on Geardox's built-in MT-32 or General MIDI synth.<br>`external` sends it to the external MIDI port you set up. | Your output setting, or `external` when `midi_port` is set |
| `midi_port` | The name of a MIDI port on your computer, such as `SC-55`, on the desktop app. | The port set up for the chosen synth |
| `mt32_model` | `auto` prefers CM-32L ROMs when you have them, and then MT-32 ROMs.<br>`mt32_old` uses the ROMs of the first MT-32 (1.0x).<br>`mt32_new` uses the ROMs of the later MT-32 (2.0x).<br>`cm32l` uses the CM-32L ROMs, which add sound effects. | Your setting (`auto`) |
| `mt32_rom_dir` | A folder containing the control and PCM ROMs for the built-in MT-32 synth. `mt32_model` selects a model from that folder. | Your MT-32 ROM location |
| `gm_soundfont_file` | A SoundFont file (`.sf2` or `.sf3`) for the built-in General MIDI synth. | Your General MIDI sound bank |

`gus_software_file` and `glide_driver_file` apply when Geardox builds C: from a folder or ZIP. If a file can't be used, Geardox warns you and tries the corresponding system import. The two keys leave the card settings unchanged.

The Sound Blaster uses port 220. The Sound Blaster 16 also uses high DMA 5. The MPU-401 uses port 330. With the Sound Blaster 16, it shares the card's IRQ. With the other sound cards, it uses IRQ 2 (9).

Geardox sets the `BLASTER` variable to match the Sound Blaster, and sets `ULTRASND` and `ULTRADIR` when the UltraSound is on. See [Gravis UltraSound](Gravis-UltraSound).

Automatic MIDI detection starts on General MIDI, and switches to the MT-32 when the game sends something only an MT-32 understands. A few more rules:

- If the chosen synth has no output, Geardox can use the other synth's output.
- If the MT-32 ROMs you ask for are missing, Geardox uses the ROMs that **Auto** would choose.
- On the desktop app, **Audio → MIDI Out → Game Music** can save a MIDI port for one game.
- To share a descriptor between computers, use `midi_out` without `midi_port`.

In RetroArch, a descriptor with `midi_port` and no `midi_out` still selects the external output, and RetroArch always uses its own MIDI port. See [Audio and MIDI](Audio-and-MIDI).

### Synth Files for One Game

On the desktop and in RetroArch, you can choose either or both locations for one game.

```ini
[sound]
mt32_rom_dir = ../ROMs/MT-32
gm_soundfont_file = ../SoundFonts/GeneralUser GS.sf2
```

Use a full path or a [path relative to the descriptor](Game-Descriptors#paths-on-your-computer). If Geardox can't use a folder or file, it warns you and tries the usual location for that synth. These settings leave MIDI detection and external ports unchanged.

### Volumes

On the desktop app, each source of sound has a volume key. All but the master also have a mute key:

- A volume takes `0` to `200`, in percent. `0` silences the source, `100` keeps its normal level, and `200` doubles it.
- A mute takes `on`, to silence the source, or `off`, to play it at its volume.

Keys you leave out follow your settings, which start at 100 percent with no mute.

| Source | Volume key | Mute key |
| --- | --- | --- |
| Master | `master_volume` | None |
| FM synthesis | `fm_volume` | `fm_mute` |
| Digital audio | `pcm_volume` | `pcm_mute` |
| CD audio | `cdda_volume` | `cdda_mute` |
| PC speaker | `buzzer_volume` | `buzzer_mute` |
| Gravis UltraSound | `gus_volume` | `gus_mute` |
| Built-in MT-32 | `mt32_volume` | `mt32_mute` |
| Built-in General MIDI | `gm_volume` | `gm_mute` |

RetroArch ignores these keys. Its core options set the volumes of FM synthesis, digital audio, CD audio, the PC speaker, the built-in MT-32 and the built-in General MIDI synth. The volume of an external MIDI synth is set on the synth itself.

## `[network]`

See [Network Play](Network-Play) for how to connect the machines.

| Key | Values and effects | Default |
| --- | --- | --- |
| `card` | `none` leaves out the network card.<br>`ne2000` adds an NE2000, and loads its packet driver and Geardox's IPX driver on the C: drive Geardox builds. | Your setting (`none`) |
| `port` | `300`, `320`, `340` or `360` is the NE2000's I/O port, in hexadecimal. | Your setting (`300`) |
| `irq` | `3`, `4`, `5`, `9`, `10`, `11`, `12` or `15` is the NE2000's IRQ. | Your setting (`10`) |
| `com1`, `com2` | `none` leaves the serial port unconnected.<br>`null_modem` links it to the same port of the other machine, in a session of two.<br>`modem` connects a Hayes modem that dials the other machines of the session. | Your setting (`none`) |

Some choices clash with other devices:

- Port `320` overlaps the MPU-401 at 330h.
- Port `360` overlaps IDE at 376h and LPT1 at 378h.
- IRQ `3` is used by COM2, `4` by COM1, `12` by the PS/2 mouse and `15` by the secondary IDE.
- The Sound Blaster uses IRQ `5` or `7`, as set, and the Gravis UltraSound the other one.
- IRQ `9` is used by the video card, and by the MPU-401 when it isn't part of a Sound Blaster 16.
- A serial mouse uses COM1.

## `[input]`

| Key | Values and effects | Default |
| --- | --- | --- |
| `mouse` | `none` leaves out the mouse, and its DOS driver.<br>`ps2` is a PS/2 mouse.<br>`serial` is a serial mouse on COM1. | Your setting (`ps2`) |
| `mouse_sensitivity` | `1` to `15` controls how far the PC mouse moves for each movement of your mouse. Higher values move it farther. | Your setting (`7`) |
| `joystick` | `none` leaves out the joystick.<br>`standard` is a joystick with two buttons.<br>`gamepad` is a Gravis GamePad.<br>`flightstick` is a CH FlightStick Pro. | Your setting (`none`) |

To drive the joystick with your first gamepad, set `use = joystick` under `[pad1]`. See [Gamepads, Joysticks and Mouse](Gamepads-Joysticks-and-Mouse).

## `[keys]`

Each line changes one key. The key on the left is a key of your keyboard. The value is what the PC receives. See [Keyboard Mapper](Keyboard-Mapper).

| Value | Effect |
| --- | --- |
| One PC key, such as `kp_8` | Presses that key. |
| Two to four different PC keys joined by `+` | Presses them in order, and releases them in reverse order. |
| `none` | The key does nothing. |

For example, this makes the arrow keys act as the keypad's arrows, for a game that moves with the numeric keypad. It also makes `F13` send `Ctrl+Alt+Del`:

```ini
[keys]
up = kp_8
down = kp_2
left = kp_4
right = kp_6
f13 = left_ctrl + left_alt + delete
```

Keys you leave out keep their usual job, from your All Games changes or the built-in mapping. Geardox skips an invalid change with a warning. It refuses two changes for the same key of yours.

### Key Names of Your Keyboard

Use these names on the left side of a `[keys]` line:

- Letters and digits: `a` to `z`, `0` to `9`.
- Function keys: `f1` to `f24`.
- Typing keys: `return`, `escape`, `backspace`, `tab`, `space`, `minus`, `equals`, `left_bracket`, `right_bracket`, `backslash`, `non_us_hash`, `semicolon`, `apostrophe`, `grave`, `comma`, `period`, `slash`, `non_us_backslash`, `caps_lock`.
- Control keys: `print_screen`, `scroll_lock`, `pause`, `insert`, `home`, `page_up`, `delete`, `end`, `page_down`, `menu`, `help`, `sysreq`.
- Cursor keys: `up`, `down`, `left`, `right`.
- Keypad: `num_lock`, `kp_0` to `kp_9`, `kp_divide`, `kp_multiply`, `kp_minus`, `kp_plus`, `kp_enter`, `kp_period`, `kp_equals`, `kp_comma`, `kp_00`, `kp_000`.
- Modifiers: `left_ctrl`, `right_ctrl`, `left_shift`, `right_shift`, `left_alt`, `right_alt`, `left_gui`, `right_gui`. The last two are the Windows or Command keys.
- International keys: `international1` to `international5`, `lang1` to `lang5`.

### Key Names of the PC

The PC's keys use the same names, including `left_gui`, `right_gui` and `menu`. Two things differ:

- By default, both host keys `backslash` and `non_us_hash` drive the PC's `backslash` key.
- `sysrq` is the PC's System Request key, which is `Alt+Print Screen`.

These names exist only on your keyboard, not on the PC: `f13` to `f24`, `kp_equals`, `kp_comma`, `kp_00`, `kp_000`, `help`, `sysreq`, `non_us_hash`, and the `international` and `lang` keys.

## `[pad1]` and `[pad2]`

These sections set the controls of the first and second gamepads. On the desktop, settings you leave out follow **Input → Host Gamepad 1** or **Host Gamepad 2**. Opening a `.gdox` file skips the database layout. Geardox skips unknown button and key names with a warning. An invalid value of `use` or `mouse` stops the descriptor from opening. See [Gamepads, Joysticks and Mouse](Gamepads-Joysticks-and-Mouse).

| Key | Values and effects | Default |
| --- | --- | --- |
| `use` | `keys` drives the PC's keyboard and mouse.<br>`joystick` drives the PC's joystick, in `[pad1]` only.<br>`off` turns off the second gamepad, in `[pad2]` only. | Your setting (`keys`) |
| `mouse` | `off` doesn't move the mouse.<br>`left_stick`, `right_stick` or `dpad` moves the mouse with that control, which then presses no keys. | Your setting (`left_stick`) |
| `mouse_speed` | `1` to `15` sets how fast the gamepad moves the mouse. Higher values move it faster. | Your setting (`5`) |
| `mouse_dead_zone` | `0` to `50` sets the percentage of stick travel around the center that the mouse ignores. | Your setting (`15`) |
| A button name | A PC key name presses that key.<br>`mouse_left`, `mouse_right` or `mouse_middle` presses that mouse button.<br>`none` leaves the button unused. | Your setting for that button |

In RetroArch, [Automatic Gamepad](Libretro-Core#automatic-gamepad) uses the button assignments and `mouse`. Both **Automatic Gamepad** and **Keyboard and Mouse** use `mouse_speed` and `mouse_dead_zone`. Choose the device for each port in RetroArch. The `use` setting applies only to the desktop app.

Button names follow the Xbox controller:

- Face buttons: `a`, `b`, `x`, `y`.
- D-pad: `dpad_up`, `dpad_down`, `dpad_left`, `dpad_right`.
- Shoulder buttons and triggers: `l1`, `r1`, `l2`, `r2`.
- Stick buttons: `l3`, `r3`.
- Stick directions: `left_stick_up`, `left_stick_down`, `left_stick_left`, `left_stick_right`, `right_stick_up`, `right_stick_down`, `right_stick_left`, `right_stick_right`.
- Other buttons: `back`, `start`.

## `[pad1_labels]` and `[pad2_labels]`

Use the same button names as in `[pad1]` and `[pad2]`. The value is the name of the action shown in [Gamepad Layout](Gamepads-Joysticks-and-Mouse#gamepad-layout) and in RetroArch's controls for **Automatic Gamepad**.

For example, in a game where `Space` jumps and `Ctrl` fires, you can write:

```ini
[pad1]
a = space
x = left_ctrl

[pad1_labels]
a = Jump
x = Fire
```

The labels are optional. Changing a label leaves the key assignment alone.

## `[dos]`

These settings apply when Geardox builds the game's C: drive. See [Built-in DOS and MS-DOS](Built-in-DOS-and-MS-DOS) and [DOS Memory and Startup Files](DOS-Memory-and-Startup-Files).

| Key | Values and effects | Default |
| --- | --- | --- |
| `memory` | `xms` turns on extended memory (XMS).<br>`ems` turns on expanded memory (EMS), XMS and upper memory.<br>`umb` turns on XMS and upper memory, without EMS.<br>`none` loads no memory manager. | `xms`, or `ems` when `ems_kb` is set |
| `ems_kb` | `16` to `32768` asks for that much EMS, in KB. Without `memory`, it selects the `ems` mode. Without `ram_mb`, it can raise the RAM. | No size asked for |
| `ems_frame` | `auto` lets the memory manager place the EMS page frame.<br>`none` turns the page frame off.<br>A segment in hexadecimal, from `C000` to `E000` in steps of `0400`, places it there. | `auto` |
| `files` | `8` to `255` is the number of files DOS can keep open (`FILES=`). | `40` |
| `buffers` | `1` to `99` is the number of DOS disk buffers (`BUFFERS=`). | `20` |
| `system` | `freedos` uses the included FreeDOS.<br>`msdos` uses your imported MS-DOS.<br>In RetroArch, **Game DOS (Close and Reopen)** set to **FreeDOS** overrides it. | MS-DOS if you imported it, FreeDOS otherwise |
| `version` | A version from `1.00` to `9.99`, with two digits after the dot, is the version FreeDOS reports to programs. | The DOS's own version |
| `system_files` | `visible` leaves the system files as they are.<br>`hidden` hides the system files and folders at the top of C: from a normal `DIR`. | `visible` |
| `keyboard` | The DOS keyboard layout.<br>`us` United States, `uk` United Kingdom.<br>`be` Belgium, `br` Brazil, `su` Finland, `fr` France, `gr` Germany, `it` Italy, `la` Latin America.<br>`nl` Netherlands, `sp` Spain, `sv` Sweden, `sf` Swiss French, `sg` Swiss German. | Your setting (`us`) |
| `cache` | `off` loads no disk cache.<br>`on` loads a read-only disk cache, LBACACHE on FreeDOS or SMARTDRV on MS-DOS. | `off` |

On MS-DOS, use its `SETVER` program to report another version.

The disk cache uses 1 to 2 MB of extended memory. It needs a memory manager, and on MS-DOS, an installation with `SMARTDRV.EXE`.

## `[env]`

Each line sets a DOS environment variable. For example, `DOS4G = QUIET` adds `SET DOS4G=QUIET` to `AUTOEXEC.BAT`.

Geardox turns the names into upper case. Names can't have spaces or `=`. These variables are set after Geardox's own, so they can replace one such as `BLASTER`.

## `[config_sys]` and `[autoexec]`

These sections hold lines for the DOS startup files. Geardox removes the spaces at both ends of each line, and skips empty lines. Use `REM` for comments. Lines that start with `;` or `#` go to DOS as they are.

| Section | Where the lines go | Example |
| --- | --- | --- |
| `[config_sys]` | Into `C:\CONFIG.SYS`, before `SHELL=`. | `STACKS=9,128` |
| `[autoexec]` | Into `C:\AUTOEXEC.BAT`. They run from the game's folder, before the game starts. | `LH MYDRIVER.COM` |

See [DOS Memory and Startup Files](DOS-Memory-and-Startup-Files#startup-files).
