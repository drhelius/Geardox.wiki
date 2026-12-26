Geardox can be started from a terminal, with the files to open and options for that run. This page lists the options, and shows a few examples.

## Usage

`geardox --help` prints this:

```
Usage: geardox [options] [media_file] [symbol_file]

Arguments:
  media_file                Game descriptor (.gdox, or a folder or ZIP with
                            one), CD-ROM (.cue .chd .iso), floppy (.img .ima
                            .vfd .flp .dsk .d77 .d88 .hdm .xdf .mfm), .m3u
                            playlist, .zip, or hard disk (.hdd .h0-.h3, .img
                            and .hdm over 8 MB, fixed .vhd, hard disk .chd)
  symbol_file               Symbol file for debugging

Media:
      --cd FILE             CD-ROM image, .m3u playlist, or folder as a data CD
      --fd1 FILE            Floppy image in drive 1
      --fd2 FILE            Floppy image in drive 2
      --load-state SLOT     Load save state slot 1-5, or a state file, once the
                            media is loaded
      --target TARGET       What a game descriptor runs: game, voodoo (its 3dfx
                            program), setup, prompt or debug (its program
                            through GDXDBG)

Machine (for this run only, the saved settings stay):
      --model MODEL         386sx_20, 386dx_33, 486dx_33, 486sx_33, 486dx2_66,
                            486dx4_100, pentium_75, pentium_90, pentium_100,
                            pentium_133, pentium_166, pentium_200,
                            pentium_mmx_166, pentium_mmx_200, pentium_mmx_233,
                            pentium_ii_233, pentium_ii_266, pentium_ii_300
      --cpu-mhz MHZ         auto, 16, 20, 25, 33, 40, 50, 60, 66, 75, 90, 100,
                            120, 133, 166, 200, 233, 266, 300
      --ram MB              1, 2, 4, 8, 16, 32, 64, 128
      --fpu FPU             none, 80387
      --sound CARD          none, adlib, sb15, sb20, sbpro, sbpro2, sb16
      --gus STATE           off, on (Gravis UltraSound at 240h)
      --video CARD          auto, cga, ega, vga, gd5428, gd5428_vlb, gd5446
      --mouse MOUSE         none, ps2, serial
      --cdrom DRIVE         none, pm, ps, sm, ss (primary or secondary, master
                            or slave)
      --joystick DEVICE     none, standard, gamepad, flightstick

Network:
      --host [PORT]         Hosts a network session on PORT (default: the
                            Network menu's port)
      --host-address A      Address the hosted session listens on (default: the
                            Network menu's address)
      --join HOST[:PORT]    Joins the network session at HOST

Development (Debug turns on for this run only):
      --run COMMAND         Runs COMMAND in the game descriptor's folder
                            through GDXDBG, which reports it to the debugger
      --stop-at-entry       Stops in the debugger at the program's first
                            instruction
      --exit-on-exit        Quits when the program exits, with its exit code;
                            its console output goes to stdout
      --timeout SECONDS     Quits with exit code 124 when the program hasn't
                            exited after SECONDS
      --boot-speed SPEED    max runs unthrottled until the program starts,
                            normal (default) doesn't
      --speed SPEED         max runs unthrottled throughout, normal doesn't
                            (default normal, max for headless --run and
                            --target debug)
      --e9                  Port E9h prints the program's characters to the
                            program console
      --magic-break         XCHG BX,BX stops in the debugger
      --no-write-back       The program's writes stay in the save folder, not
                            the game's folder
      --gdb                 Starts the GDB remote server on 127.0.0.1
      --gdb-port N          Port of the GDB remote server (default: 1234)
      --gdb-wait            Starts the GDB server and holds its first reply
                            until the program starts

Options:
  -f, --fullscreen          Start in fullscreen mode
  -w, --windowed            Start in windowed mode with menu visible
      --mcp-stdio           Auto-start MCP server with stdio transport
      --mcp-http            Auto-start MCP server with HTTP transport
      --mcp-router          Enable compact MCP tool routing
      --mcp-pretty          Indent MCP tool results as readable JSON
      --mcp-http-address A  HTTP bind address (default: 127.0.0.1)
      --mcp-http-port N     HTTP port for MCP server (default: 7777)
      --headless            Run without GUI (requires MCP, --gdb, --run or
                            --target debug)
      --portable            Store configuration and user data beside the
                            application
  -v, --version             Display version information
  -h, --help                Display this help message
```

On macOS, the program is inside the app: `/Applications/Geardox.app/Contents/MacOS/geardox`.

## What to Open

The first argument is what Geardox opens, as if you dropped it on the window:

- A game descriptor, `.gdox`, or a game's folder or ZIP. See [Playing Games](Playing-Games).
- A DOS program, `.exe`, `.com` or `.bat`, which opens the game in its folder.
- A CD image, a floppy image, a hard disk image or an `.m3u` playlist. See [CD-ROM](CD-ROM), [Floppy Disks](Floppy-Disks) and [Hard Disks](Hard-Disks).

The second argument is an optional symbol file for the [debugger](Debugger#debug-symbols).

## Media

- `--cd`, `--fd1` and `--fd2` insert a CD image and floppy images, together with what you open. `--cd` also takes a folder, which goes in the drive as a data CD. See [CD-ROM](CD-ROM#a-folder-as-a-cd).
- `--load-state` loads a save state slot, from 1 to 5, or a state file, once the media is loaded. See [Save States, Rewind and Run-Ahead](Save-States-Rewind-and-Run-Ahead).
- `--target` chooses what a game descriptor runs: `game`, the default, `voodoo` for its 3dfx program, `setup`, `prompt` for the DOS prompt, or `debug`, which runs its program through GDXDBG, Geardox's DOS loader for debugging. See [Playing Games](Playing-Games#boot-to).

## Machine

These options set up the PC for this run only. Your saved settings stay as they are. They take the place of your settings, so a game's descriptor, or the changes you saved for a game, still win. See [Machine Settings](Machine-Settings).

| Option | Values |
| --- | --- |
| `--model` | `386sx_20`, `386dx_33`, `486dx_33`, `486sx_33`, `486dx2_66`, `486dx4_100`, `pentium_75`, `pentium_90`, `pentium_100`, `pentium_133`, `pentium_166`, `pentium_200`, `pentium_mmx_166`, `pentium_mmx_200`, `pentium_mmx_233`, `pentium_ii_233`, `pentium_ii_266`, `pentium_ii_300` |
| `--cpu-mhz` | `auto`, `16`, `20`, `25`, `33`, `40`, `50`, `60`, `66`, `75`, `90`, `100`, `120`, `133`, `166`, `200`, `233`, `266` or `300` |
| `--ram` | `1`, `2`, `4`, `8`, `16`, `32`, `64` or `128`, in MB |
| `--fpu` | `none`, `80387` |
| `--sound` | `none`, `adlib`, `sb15`, `sb20`, `sbpro`, `sbpro2`, `sb16` |
| `--gus` | `off`, `on` |
| `--video` | `auto`, `cga`, `ega`, `vga`, `gd5428`, `gd5428_vlb`, `gd5446` |
| `--mouse` | `none`, `ps2`, `serial` |
| `--cdrom` | `none`, `pm`, `ps`, `sm`, `ss`, for the primary or secondary master or slave |
| `--joystick` | `none`, `standard`, `gamepad`, `flightstick` |

## Network

- `--host` hosts a [network session](Network-Play) on a port, or on the port of the Network menu.
- `--host-address` sets the address the session listens on.
- `--join` joins the session at a host, with an optional port.

## Development

These options run a DOS program for development and testing. They turn the debugger on for this run. See [MS-DOS Development](MS-DOS-Development).

- `--run` runs a command in the game descriptor's folder, through GDXDBG, the DOS loader that reports the program's output and exit code to Geardox.
- `--stop-at-entry` stops in the debugger at the program's first instruction.
- `--exit-on-exit` quits Geardox when the program exits, with its exit code. The program's console output goes to the terminal.
- `--timeout` quits with exit code 124 when the program hasn't exited after a number of seconds.
- `--boot-speed max` runs at full speed until the program starts. `--speed max` runs at full speed throughout. Without a window, `--run` and `--target debug` use `--speed max` unless you say `--speed normal`.
- `--e9` prints the characters the program writes to port E9h.
- `--magic-break` stops in the debugger at `XCHG BX,BX`.
- `--no-write-back` keeps the changes to the game's own drive in the save folder, instead of the game's folder.
- `--gdb` starts the GDB remote server, on the port of the Debug menu, 1234 by default. `--gdb-port` chooses another port. `--gdb-wait` starts the server too, holds its first reply until the program starts, and stops at the program's first instruction. See [Debugger](Debugger#gdb-server).

## Other Options

- `-f` or `--fullscreen` starts in fullscreen, and `-w` or `--windowed` in a window with the menu.
- `--mcp-stdio` and `--mcp-http` start the MCP server. `--mcp-router`, `--mcp-pretty`, `--mcp-http-address` and `--mcp-http-port` set it up. See [MCP Server and Agent Skills](MCP-Server-and-Agent-Skills).
- `--headless` runs without a window. It needs an MCP server, `--run`, `--target debug` or `--gdb`.
- `--portable` keeps the settings and files next to the app. See [Files and Folders](Files-and-Folders#portable-mode).
- `-v` or `--version` prints the version, and `-h` or `--help` prints the usage.

## Examples

Open a game, or run its setup:

```sh
geardox "Master of Orion.gdox"
geardox --target setup "Master of Orion.gdox"
```

Open a game folder with a 386 as the PC, for this run only:

```sh
geardox --model 386dx_33 "Games/Orion"
```

Host a session, and join it from another computer:

```sh
geardox --host "Doom.gdox"
geardox --join 192.168.1.10 "Doom.gdox"
```

Boot a hard disk image with a CD in the drive:

```sh
geardox --cd "Discs/Game.cue" "Windows95.hdd"
```

Run a DOS program built on your computer as a test, and print its exit code:

```sh
geardox --headless --run "BUILD\TEST.EXE -v" --exit-on-exit --timeout 60 --no-write-back project.gdox
echo $?
```

See [MS-DOS Development](MS-DOS-Development) for more.
