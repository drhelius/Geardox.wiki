Geardox is also a tool for writing DOS programs. You write a program on your computer, build it with a modern toolchain, and run it in Geardox the moment it builds. Geardox tells you what the program printed and how it exited. It lets you debug the program in VS Code, in gdb, in its own [debugger](Debugger), or with an AI agent.

This page explains how to set up, how a project works, and every tool Geardox offers for it. For a step-by-step tour of debugging in VS Code, see [Debugging in VS Code](Debugging-in-VS-Code).

Development needs the desktop app. The RetroArch core doesn't have these tools.

## 1. Set Up, Once

You need Geardox, a DOS toolchain, and gdb, the GNU debugger, to debug at source level. The example projects also use a shell script and `make`. The commands below are for macOS. Linux and Windows have the same tools in their package managers.

1. **Geardox.** Get the desktop app, or build it from source, as [Installation](Installation) explains, and note where the `geardox` program is. On macOS, it is inside the app, in `Geardox.app/Contents/MacOS/geardox`. The examples on this page call `geardox`, so either put it on your `PATH`, or give its full path where asked.
2. **A toolchain.** Pick one to start with:
   - **DJGPP**, for C and C++ programs in 32-bit protected mode. Unpack a [release](https://github.com/andrewwutw/build-djgpp/releases), and add its `bin` folder to your `PATH`. DJGPP programs also need `CWSDPMI.EXE`, the DPMI host that runs them in protected mode, from `csdpmi7b.zip` in DJGPP's `v2misc` folder. Put it in your project folder before the first build, and the Makefile copies it next to the program. If you already built the project, run `make clean` and `make`.
   - **NASM**, for assembly: `brew install nasm i686-elf-binutils`.
3. **gdb**: `brew install gdb`. On Linux and Windows, install `gdb-multiarch`.
4. **VS Code**, with the **C/C++** extension (`ms-vscode.cpptools`), if you want to debug in VS Code.

## 2. Your First Program

The `dosdev` folder of the [repository](https://github.com/drhelius/Geardox) has a script that makes a new project from an example:

```sh
dosdev/new_project.sh djgpp ~/dos/hello     # or: dosdev/new_project.sh nasm ~/dos/hello
cd ~/dos/hello
make            # builds build/hello.exe, or build/hello.com for NASM
make run        # Geardox opens, boots DOS, runs the program and closes when it ends
make test       # the same without a window: it fails when the program's exit code isn't 0
```

`make run` shows a Geardox window with DOS booting, and then your program. What the program prints also appears in the terminal. When the program ends, Geardox closes.

`make test` does the same without a window, in about a second. Choose a project folder that doesn't exist yet.

If `geardox` isn't on your `PATH`, pass it to make: `make run GEARDOX=/path/to/geardox`.

## 3. How a Project Works

A project is a folder with a [game descriptor](Game-Descriptors), a `.gdox` file that tells Geardox how to run the program. The [Game Descriptor Reference](Game-Descriptor-Reference) lists every setting it can have.

```ini
[geardox]
version = 1

[game]
name = Hello DJGPP
folder = C:\HELLODJ

[run]
exe = BUILD\HELLO.EXE
```

- **The disk.** Geardox turns the whole folder into the C: drive of a PC with DOS. `folder` is where the project lands on C:, here `C:\HELLODJ`. `exe` is the program, from that folder. Names become DOS names, in upper case, with up to eight characters, a dot and three more. So `build/hello.exe` is `BUILD\HELLO.EXE`.
- **Rebuilds.** Geardox builds the disk again each time the program runs, from the files in the folder at that moment. So each run sees your latest build.
- **The program's own files.** Files that the program writes come back to the folder when Geardox closes, when the folder can be written to. See [Game Saves](Game-Saves).
- **GDXDBG.** Geardox runs the program through **GDXDBG.COM**, a small loader on its DOS disks. GDXDBG tells Geardox where DOS loaded the program, copies what it prints, and reports its exit code. `--run`, `--target debug` and the project's `make run` use it.

## 4. Printing From Your Program

What your program prints through DOS's console output, with `printf`, `puts` or the DOS character and string calls, goes to the **program console**. You see the program console in these places:

- The terminal.
- VS Code's **Debug Console**.
- **Debug → Program → Show Program** in Geardox. See [Debugger](Debugger#the-program-window).
- The MCP server. See [MCP Server and Agent Skills](MCP-Server-and-Agent-Skills).

Programs that draw on the screen directly don't reach it.

### The Helpers

To print to the console without touching the screen, for example from a game's main loop, use the helpers in `gdxdbg.h`:

```c
#include "gdxdbg.h"

gdx_printf("frame %d, player at %d,%d\n", frame, x, y);
```

- `gdx_printf` formats text like `printf`. Keep the text of each call to 511 characters or fewer.
- `gdx_puts(text)` prints a line, and adds a line break.
- `gdx_write(text, length)` prints a buffer as it is.
- `gdx_present()` tells you whether the program runs in Geardox. Outside Geardox, the other helpers do nothing.

In NASM, add `%include "gdxdbg.inc"`, and use `GDX_WRITE text, length`. The NASM macros don't check for Geardox. A program that also runs elsewhere should read port 520h first, which returns `'G'` in Geardox, with the debugger enabled. Split writes of more than 4096 characters into several calls.

`gdxdbg.h`, `gdxdbg.c` and `gdxdbg.inc` are under the MIT license, so they can go into any program.

### Port E9h

Port E9h also prints, one character at a time, when **Settings → E9h Console** is on in the Program window, or with `--e9` on the command line. `gdx_e9(c)` in C and `GDX_E9 char` in NASM write to it.

## 5. Tests and Scripts

A program can run as a test, without a window, and give its exit code to your script:

```sh
geardox --headless --run "BUILD\TEST.EXE -v" --exit-on-exit --timeout 60 --no-write-back project.gdox
echo $?
```

- **The exit code** is the program's. 124 means the time ran out, and 255 means GDXDBG couldn't load the program. A program can return these numbers too, so check the messages when you see them.
- **The standard output** holds only what the program printed. Geardox's own messages go to the standard error.
- **Settings:** a development run without a window leaves Geardox's settings as they were.
- **Speed:** a `--run` or `--target debug` run without a window goes at the full speed of your computer, unless `--speed normal` asks otherwise.
- **`--run`** chooses the program and its arguments, from the project's folder. Without it, `--target debug` runs the descriptor's `exe`.
- **`--no-write-back`** keeps the program's files out of the project folder, in Geardox's save folder.

## 6. Geardox's Debugger

Turn on **Debug → Enable**. Then:

- **Debug → Program → Show Program** shows the program, where DOS loaded it, its symbols, its exit code and what it printed. Its **Program** menu has **Run Again**, which builds the disk again and runs the program again, and **Run Again, Stop at Entry**. **Debug → Program → Run Program Again** does the same from the main menu.
- **Symbols load by themselves.** A map file next to the program, with the same name, such as `hello.map`, `hello.sym` or `hello.nm`, loads when the program starts. Geardox moves the symbols to where DOS loaded the program. Map files of NASM, GNU ld, `nm`, Borland TLINK `/m`, Microsoft LINK `/MAP` and Watcom `option map` load. So the disassembler, the breakpoints and the call stack show your function names. The symbols go away when the program exits.
- **A symbol file with another name** loads while the program runs, with **Program → Load Program Symbols...** in the same window, or `monitor symbols FILE` in gdb.
- **Stop at the first instruction** with `--stop-at-entry`, with **Run Again, Stop at Entry**, or with `GDXDBG /S PROGRAM.EXE` at a DOS prompt, with the debugger enabled. For a DJGPP program, the stop comes when `gdxdbg.c` reports where the program was loaded, just before `main`, so link `gdxdbg.c` into it. `GDXDBG /Q PROGRAM.EXE` runs a program without copying its DOS output to the program console.
- **Break from your code:**
  - `gdx_break()` in C and `GDX_STOP` in NASM stop the debugger.
  - With **Settings → Magic Breakpoint** on in the Program window, or `--magic-break`, `XCHG BX,BX` stops it too. `GDX_MAGIC_BREAK()` in C and `GDX_BREAK` in NASM write that instruction.

While a breakpoint of any kind, CPU tracing in the trace logger or the profiler is on, the PC runs one instruction at a time, which is slower. Without any of them, a program runs at full speed under the debugger. See [Debugger](Debugger).

## 7. gdb in a Terminal

Start Geardox with its gdb server, then connect gdb to it:

From the folder of the example project:

```sh
geardox --target debug --gdb-wait --exit-on-exit hello.gdox &
gdb -ex "set gnutarget coff-go32-exe" -ex "file build/hello.exe" -ex "target remote 127.0.0.1:1234"
```

- **The port** is 1234, unless you set another one in the Debug menu or with `--gdb-port`.
- **`--gdb-wait`** asks for a stop at the program's first instruction. Geardox holds gdb's first answer until the program stops there, exits, or two minutes pass. So gdb sees your program, and not DOS booting.
- **From the menu:** with **Debug → Enable** on, **Debug → GDB Server → Start Server** starts the same server in a running Geardox. Set the port in the same submenu first. See [Debugger](Debugger#gdb-server).
- **`set gnutarget coff-go32-exe`** is only for DJGPP programs. A NASM project's `build/hello.elf` loads without it.
- **Addresses:** gdb sees your program's own addresses, the ones in its symbol file. `monitor mode linear` switches to plain linear addresses, for code outside your program.

gdb can also ask Geardox itself, with `monitor` commands:

| Command | What it does |
| --- | --- |
| `monitor program` | Shows the program, its base address and its exit code. |
| `monitor screen` | Shows the DOS screen as text. |
| `monitor output` | Shows everything the program printed. |
| `monitor relaunch` | Builds the disk again and runs the program again, keeping the breakpoints. |
| `monitor reset` | Resets the PC, and leaves it paused. |
| `monitor mode linear`, `program` or `auto` | Chooses the address mode. |
| `monitor base ADDRESS` | Sets the program's base address by hand, in hex. `monitor base auto` follows the running program's base again. |
| `monitor symbols FILE` | Loads symbols into Geardox's debugger. |
| `monitor help` | Lists these commands. |

## 8. AI Agents

Geardox's [MCP server](MCP-Server-and-Agent-Skills) lets an AI agent use Geardox's tools. It gives the agent the same loop:

1. **Open:** `load_media` opens the project's `.gdox`.
2. **Run:** `run_program` builds the disk again and runs the program.
3. **Read:** `get_program_status` and `get_program_output` say what happened.
4. **Inspect:** `get_dos_status` reports the DOS version, whether DOS is busy, and its memory blocks. Every debugger tool is there for the rest.

The example projects come set up for each agent:

| Agent | File |
| --- | --- |
| GitHub Copilot in VS Code | `.vscode/mcp.json` |
| Claude Code | `.mcp.json`, which is `claude-mcp.json` in the repository's examples |
| Codex | `codex.toml`, to add to `~/.codex/config.toml` |

The **geardox-dosdev** [skill](MCP-Server-and-Agent-Skills#agent-skills) teaches an agent the whole loop:

```sh
npx skills add drhelius/geardox --skill geardox-dosdev
```

## 9. Command Line Reference

| Option | What it does |
| --- | --- |
| `--target debug` | Runs the descriptor's program through GDXDBG. |
| `--run "COMMAND"` | Runs COMMAND instead, from the project's folder. |
| `--exit-on-exit` | Quits when the program exits, with its exit code. |
| `--timeout SECONDS` | Quits with exit code 124 if the program is still running. |
| `--stop-at-entry` | Stops in the debugger at the program's first instruction. For DJGPP, when `gdxdbg.c` reports the program's base. |
| `--boot-speed max` or `normal` | `max` boots at the full speed of your computer, then runs the program at normal speed. `normal`, the default, doesn't. |
| `--speed max` or `normal` | Runs at full speed or at normal speed throughout. A program run without a window defaults to `max`. |
| `--no-write-back` | Keeps the program's files in Geardox's save folder. |
| `--e9` | Prints the characters written to port E9h on the program console. |
| `--magic-break` | Stops in the debugger at `XCHG BX,BX`. |
| `--gdb` | Starts the gdb server on 127.0.0.1. |
| `--gdb-port N` | Sets the port of the gdb server, 1234 by default. |
| `--gdb-wait` | Starts the gdb server, stops at the program's first instruction, and holds gdb until then. |
| `--headless` | Runs without a window. It needs `--run`, `--target debug`, `--gdb` or MCP. |

Every option but `--headless` turns the debugger on, for that run only. See [Command Line](Command-Line) for the other options.

## 10. Toolchains

| Toolchain | Debugging |
| --- | --- |
| DJGPP | Source level in gdb and VS Code, with `gdxdbg.c` linked |
| NASM | Source level in gdb and VS Code, through an ELF with debug information, as in the example |
| Open Watcom 2 | Map symbols in Geardox's debugger |
| gcc-ia16 | Tiny and small model code in gdb |
| Borland C++, Turbo Pascal and Watcom 10.x, running inside DOS | Map symbols in Geardox's debugger |

## 11. Limits

- **16-bit medium and large model programs:** gdb has no notion of real mode segments. These programs debug instruction by instruction in gdb, with their names in Geardox's debugger.
- **Small model data:** the data segment of a small model program is read in Geardox's debugger, or in gdb's linear mode.
- **LE and LX programs:** programs run by DOS/4GW, PMODE/W or DOS/32A get map symbols in Geardox's debugger, but no source level in gdb.
- **Programs started by your program:** GDXDBG follows the program it starts, not the programs that one runs.
- **Programs that draw directly:** their output reaches the screen, but not the program console.
