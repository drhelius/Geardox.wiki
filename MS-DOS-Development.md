Geardox is also a tool for writing DOS programs. You write a program on your computer, build it with a modern toolchain, and run it in Geardox the moment it builds. Geardox tells you what the program printed and how it exited, and lets you debug it in VS Code, in gdb, in its own [debugger](Debugger), or with an AI agent.

This page is an overview. The tutorial and the full reference are in the [MS-DOS development readme](https://github.com/drhelius/Geardox/blob/main/DEV_README.md).

## What You Need

- **Geardox**, the desktop app. See [Installation](Installation).
- **A DOS toolchain**, such as DJGPP for C and C++, or NASM for assembly.
- **gdb**, to debug at source level, and **VS Code**, if you want to debug there.

The readme explains how to install each one.

## How It Works

A project is a folder with a [game descriptor](Game-Descriptors), a `.gdox` file that names the program:

```ini
[geardox]
version = 1

[game]
name = Hello DJGPP
folder = C:\HELLODJ

[run]
exe = BUILD\HELLO.EXE
```

- **The disk.** Geardox turns the whole folder into the C: drive of a PC with DOS. It builds the disk again each time the program runs, so each run sees your latest build.
- **GDXDBG.** For development, Geardox runs the program through GDXDBG, a small loader on its DOS disks. GDXDBG tells Geardox where DOS loaded the program, copies what it prints, and reports its exit code. `--run`, `--target debug` and the project's `make run` use it.
- **The program's files.** Files the program writes come back to the folder when Geardox closes, as for any game. With `--no-write-back`, the changes to the game's own drive stay in Geardox's save folder instead.

## Your First Program

The `dosdev` folder of the repository has a script that makes a new project, with a Makefile and the files for VS Code:

```sh
dosdev/new_project.sh djgpp ~/dos/hello
cd ~/dos/hello
make            # builds build/hello.exe
make run        # Geardox opens, boots DOS, runs the program and closes when it ends
make test       # the same without a window: the result is the program's exit code
```

The program's output also appears in the terminal.

## Printing From Your Program

The text your program prints through DOS's console output goes to the **program console**. You see it in the terminal, in VS Code, in **Debug → Program → Show Program**, and through the MCP server. Text that a program draws straight on the screen, or sends to a file, doesn't reach it.

To print without touching the screen, for example from a game's main loop, the repository has small helpers for C and NASM, `gdxdbg.h` and `gdxdbg.inc`. They are under the MIT license, so they can go into any program.

## Tests and Scripts

A program can run as a test, without a window:

```sh
geardox --headless --run "BUILD\TEST.EXE -v" --exit-on-exit --timeout 60 --no-write-back project.gdox
echo $?
```

The exit code is the program's. 124 means the time ran out. Only what the program printed goes to the standard output. See [Command Line](Command-Line#development).

## Debugging

- **In Geardox's debugger**: **Debug → Program → Show Program** shows the program, where DOS loaded it, its symbols, its exit code and what it printed. A `.map`, `.sym` or `.nm` file next to the program, with the same name, loads its symbols by themselves, moved to where DOS loaded the program. See [Debugger](Debugger#the-program-window).
- **In gdb or VS Code**: Geardox serves gdb on port 1234. Start it with `--gdb` or `--gdb-wait`, or with **Debug → GDB Server**. See [Debugger](Debugger#gdb-server).
- **With an AI agent**: the MCP server can run the program, read its output and debug it. The **geardox-dosdev** skill teaches an agent the whole loop. See [MCP Server and Agent Skills](MCP-Server-and-Agent-Skills).

## Toolchains

| Toolchain | Debugging |
| --- | --- |
| DJGPP | Source level in gdb and VS Code, with `gdxdbg.c` linked |
| NASM | Source level in gdb and VS Code, through an ELF with debug information, as in the example |
| Open Watcom 2 | Map symbols in Geardox's debugger |
| gcc-ia16 | Tiny and small model code in gdb |
| Borland C++, Turbo Pascal and Watcom 10.x, inside DOS | Map symbols in Geardox's debugger |

The [readme](https://github.com/drhelius/Geardox/blob/main/DEV_README.md#11-limits) explains the limits, such as real mode segments in gdb.
