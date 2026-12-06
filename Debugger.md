Geardox has a full debugger for DOS and Windows software. It is meant for developers, ROM hackers, translators and anyone curious about how a game works. You can stop the CPU at any point, step through the code, inspect and change memory, and look inside the hardware of the PC.

The debugger is only in the desktop app.

## First Steps

1. Turn the debugger on with **Debug → Enable**. The Disassembler, the CPU status and the Output windows open.
2. Press `F7` to stop the CPU, and `F11` to run one instruction at a time.
3. Press `F5` to let it run again.

The rest of this page describes each part of the debugger.

## Enabling the Debugger

Turn the debugger on with **Debug → Enable**. Every other item in the **Debug** menu needs it.

While the debugger is enabled:

- The PC's picture moves into a window named **Output**, and the debugger windows can be arranged around it.
- The menu bar is always visible.
- Shader presets and Monitor Controls are off, so you see the raw picture.
- Run-ahead is off.
- When rewind is enabled, it takes a snapshot on every frame and at every stop.
- The CPU normally runs with the [dynarec](Machine-Settings#cpu-dynarec), which translates the PC's code into code for your computer. While you step, the CPU runs one instruction at a time instead, so that each one can be checked. It also does so while a breakpoint is enabled, while the trace logger records instructions, and while the profiler runs. The sections below describe these.

To use the interpreter all the time, turn off **Emulator → Machine → CPU Dynarec**.

**Emulator → Start Paused** decides what happens at power on and reset. With it on, the debugger stops before the first instruction. With it off, the PC runs.

## Arranging the Windows

The debugger windows can be docked together. Hold `Shift` while you drag a window onto another one.

On Windows and macOS, **Debug → Multi-Viewport** lets you drag windows outside the main window, for example to a second monitor. It needs a restart.

**Debug → Debug Output Screen** sets the size and aspect ratio of the Output window, and shows or hides it. **Debug → Font** chooses the font and its size.

## Debug Hotkeys

These keys work while the debugger is enabled. They can be changed in **Emulator → Debug Hotkeys**.

| Key | Action |
| --- | --- |
| `F5` | Continue |
| `F7` | Break |
| `F10` | Step Over |
| `F11` | Step Into |
| `Shift+F11` | Step Out |
| `F6` | Step Frame |
| `F8` | Run to Cursor |
| `F9` | Toggle Breakpoint |
| `Ctrl+Backspace` | Go Back |

**Run to Cursor** and **Toggle Breakpoint** act on the line selected in the Disassembler. Click a line to select it.

When the Output window has the focus, the keyboard goes to the PC, and the debug hotkeys don't work. The window title then says *Keyboard Captured*. Click another window to use the hotkeys again.

## Addresses

The CPU of a PC starts in **real mode**, and many programs switch it to **protected mode**. In both modes, a program reaches memory through a **segment** and an **offset** inside it.

In protected mode, the CPU keeps a list of segments in memory, in tables called the **descriptor tables**. A **selector** chooses one of their entries, which gives the segment's start, size and rights.

The CPU adds the offset to the start of the segment, which gives a **linear address**. When **paging** is on, a second lookup, in the page tables, turns the linear address into a **physical address**, the place in the real memory.

The debugger accepts addresses in these forms:

- **Linear**: a hex address, such as `0010F000`.
- **Segment register and offset**: such as `DS:1234`.
- **Segment or selector and offset**: such as `000C:1234`. It is a segment in real mode, and a selector in protected mode.

Physical memory and the I/O ports, through which the CPU talks to the hardware, have their own address spaces in the windows that use them.

## Disassembler

The **Disassembler** shows the code the CPU runs, in Intel syntax. It is a *just-in-time* disassembler: it shows the instructions the CPU actually ran, plus a preview of the instructions ahead. This avoids decoding data as code. When the memory under a recorded instruction changes, the line is marked as stale.

The toolbar has buttons to start, stop, step over, step into, step out, step a frame, run to the cursor and reset.

Its menus also let you:

- Go to an address, go to the current instruction, and go back.
- Run to a given address.
- Skip interrupts while stepping, with **Skip IRQs on Step Into**.
- Set breakpoints, including breakpoints on each IRQ line.
- Add bookmarks, to come back to an address later.
- Add, load and clear symbols. See [Debug Symbols](#debug-symbols).
- Show the names of I/O ports and interrupt vectors, with **Hardware Labels**.
- Save the disassembled code to a text file.

Right click a line to set a breakpoint, run to it, follow a jump, add a bookmark or add a symbol. Double click a jump to follow it.

When there is no symbol for a jump or a call, the disassembler names its target with an **automatic label**, such as `LOC_0010F000` for a jump target or `SUB_0010F000` for a call target.

## CPU Windows

The **Debug** menu has a submenu named after the CPU of the model, such as **Intel 80486DX2**. Its **Show** items open these windows:

- **Status**: the general registers, the flags, `CS:EIP` and `SS:ESP`, the control registers, the CPU mode and privilege level, and the last exception. Click a value to edit it.
- **System Registers**: the segment registers with their hidden base, limit and access rights, the descriptor table registers, and the debug and test registers. On the Pentium, it also lists the model-specific registers, which are read only.
- **Descriptor Tables**: the GDT, LDT and IDT, one tab each. In real mode, the IDT tab shows the interrupt vector table.
- **Paging**: the page directory and page tables, and a translator that turns any address into its physical address.
- **Call Stack**: the chain of calls, interrupts and exceptions that led to the current instruction. Click a line to see its code.
- **Breakpoints**: every breakpoint. See [Breakpoints](#breakpoints).
- **Symbols**: every symbol, with a filter. Click a symbol to see its code.

Another submenu, named after the FPU, such as **Intel 80387**, has a **Show Status** item. Its window shows the FPU stack, its control and status registers and its last instruction.

## Breakpoints

A breakpoint stops the CPU when something happens. The debugger has these kinds:

- **Memory breakpoints**: they stop on a read, a write or an execution, at a single address or in a range, such as `8000-8FFF`. They work on linear or physical addresses. Read and write breakpoints stop after the access. Physical ones also catch DMA transfers, and so do linear ones while paging is off.
- **I/O breakpoints**: they stop on a read or a write of an I/O port, or a range of ports.
- **Interrupt breakpoints**: they stop before the handler of an interrupt vector runs. You can limit them to exceptions, hardware interrupts or software interrupts.
- **IRQ breakpoints**: an IRQ is an interrupt request, the signal a device sends to get the attention of the CPU. These breakpoints stop when one of the IRQ lines 0 to 15 fires, whatever vector it uses.

Each breakpoint can be disabled or removed. The window also shows which breakpoint was hit last.

You can add breakpoints from the Disassembler, the Breakpoints window, the Memory Workspace and the Profiler.

## Memory Workspace

The **Memory Workspace** is a hex editor for the memories of the PC. It has up to eight tabs, each with its own view.

Each tab has a list of sources on the left:

- **Address spaces**: logical, linear, physical, and the I/O ports.
- **Memory**: the main RAM, the CMOS, the VGA planes, the CGA memory, and the memory of the Gravis UltraSound and the 3dfx Voodoo, when the PC has them.
- **ROMs**: the system BIOS.
- **Media**: the loaded media image, the floppy disk images and the IDE sector buffers.
- **CPU windows**: the views of video memory, the BIOS and the upper memory as the CPU sees them.

Hover over a source to see what it is, where the CPU sees it, and whether it can be written. Reading the I/O ports here has no side effects, so it doesn't disturb the PC.

The editor can follow an address or a register expression as it changes, such as `DS:SI` or `ESI+10`. Its menus also have:

- **Export Selection...** and **Import Binary at Selection...**, to save or load raw data.
- Undo, redo, copy, paste and fill.
- **Bookmarks**, to mark addresses.
- **Watches**, a list of values to follow, in hex, decimal, binary or text. A watch can also freeze a value.
- **Search Values...**, which narrows down where a game keeps a value, such as the number of lives, by comparing values between searches.
- **Find Bytes or Text...**, which finds byte patterns with wildcards, or ASCII text.
- Memory breakpoints for the selection.

The data inspector on the right shows the value under the cursor in several formats, and its segment, linear and physical address.

## Trace Logger

The **Trace Logger** records the instructions the CPU runs, together with the hardware events around them. Each entry shows the address of the CPU when it was recorded.

It can record into memory, up to five million entries, or stream to a text file on disk, with a size limit you choose. The text files go to the `Debug` folder, unless **Settings → Disk Output** chooses another place. See [Files and Folders](Files-and-Folders#debug).

**Filters** choose what to record. The sources are the CPU, the I/O ports, the interrupt controller, the timers, DMA, the video, the FM chips, the Sound Blaster, the sound mixer, MIDI, the Gravis UltraSound, the 3dfx Voodoo, the CD-ROM, the floppy controller, IDE, the keyboard, the mouse and joystick, the serial ports, the parallel port, the network card and the system. Each source has its own list of events.

**Capture** limits the recording to code ranges, I/O ports or software interrupts, such as the DOS calls of `INT 21h`.

Only the instruction trace makes the CPU run without the dynarec. The other sources can record with the dynarec running.

**File → Save Log As...** saves a trace from memory to a text file.

## Profiler

The **Profiler** counts how often each function and each interrupt handler runs, and how many CPU cycles it takes. It shows the cycles spent inside each function alone, and including the functions it calls. Click a row to see its code. It only collects data while its window is open, the PC runs and the profiler isn't paused.

## Rewind Window

The **Rewind** window moves through the snapshots that rewind took, one at a time, while the PC is paused. With the debugger enabled, they include every frame and every stop. Rewind must be on in **Geardox → Rewind → Enabled**. See [Save States, Rewind and Run-Ahead](Save-States-Rewind-and-Run-Ahead#rewind).

## Hardware Windows

The other submenus of **Debug** show the state of each part of the PC. Each item is named **Show** followed by the window:

**System**:

- **Interrupts**: the two interrupt controllers.
- **Timers**: the 8254 timer and the speaker port.
- **DMA**: the DMA channels.
- **System Control**: the board registers, with the PCI devices on the Pentiums.
- **RTC**: the real time clock and the CMOS, which can be edited.
- **BIOS Log**: see [BIOS Log](#bios-log).

**Video**:

- **CGA** and **CGA Registers**, **VGA** and **VGA Registers**: the state of each card.
- **Cirrus Logic** and **Cirrus Registers**: the SVGA card, with its BitBLT engine and hardware cursor.
- **Palettes**: the colors.
- **VRAM Viewer**: the video memory, shown as pictures.
- **Voodoo**, **Voodoo Pipeline** and **Voodoo Buffers**: the 3dfx card.

**Audio**:

- **OPL**: the FM chips, with mute and solo for each channel.
- **Sound Blaster**, **Gravis UltraSound** and **MIDI**: the state of each one.
- **Sound Control**: mutes each sound source.

**Input**: **Keyboard**, and **Mouse and Joystick**.

**Communications**: **Serial Ports**, **Parallel Port** and **Network Card**.

**Floppy**:

- **Drives**: the drives and the floppy controller.
- **Disk Viewer**: each track and sector of a disk.

**IDE**: **Controller** and **Disks**.

**CD-ROM**: **TOC**, the track list of the disc, **CD Audio** and **Drive**.

A window whose hardware the PC doesn't have keeps its layout, grayed out.

## BIOS Log

The built-in BIOS writes messages about what it finds and does, such as the drives at boot, to I/O port 402h. **Debug → System → Show BIOS Log** shows them.

Its **Settings** menu has three options:

- **Follow Output** scrolls to the newest messages.
- **BIOS Debug Console**, on by default, connects port 402h, where the BIOS writes its messages.
- **Log BIOS Messages** copies each line to Geardox's own log, which a terminal shows.

## Debug Symbols

A **symbol** gives a name to an address, such as the start of a function. The disassembler, the call stack and the profiler show symbols instead of bare addresses.

### Symbol Files

A symbol file is a text file with one symbol on each line. Each line can use one of these forms:

```
0010F000 MyFunction
MyFunction = 0010F000
MyFunction EQU 0010F000
0010F000 T MyFunction
```

- Addresses are in hex. They can be linear, or `selector:offset`. A `selector:offset` symbol follows the descriptor tables as they change.
- The last form is the output of GNU `nm`. For example, `nm -n program.elf > program.sym`.
- Comments start with `;` or `#`.

Map files of GNU ld and NASM can be loaded too. Geardox reads their symbol lines and skips the rest.

### Loading Symbols

Geardox loads a symbol file by itself when you open a CD-ROM image, or open a floppy image as the main media, for example by dropping it on the window. For `Game.cue`, it looks for `Game.sym`.

For a program run through GDXDBG, Geardox loads the program's map file by itself, moved to where DOS loaded the program. See [The Program Window](#the-program-window).

You can also load symbols with **Symbols → Load Symbols...** in the Disassembler, or give the file on the [command line](Command-Line) after the media file.

## Debug Settings

**Debug → Save Debug Settings...** saves your breakpoints, bookmarks, memory views, watches and symbols to a `.gdoxdebug` file. **Load Debug Settings...** loads them back. Symbols that came from a symbol file aren't saved, because the file loads them again.

With **Debug → Auto Save/Load Debug Settings** on, Geardox saves the debug settings when you change the media or close the app, and loads them when you open the same media again. They go to the `Debug` folder, named after the CD in the drive, or after the main floppy image when there is no CD. Games and hard disks have no automatic debug settings of their own.

## The Program Window

Geardox can run a DOS program you are building, through **GDXDBG**, a small loader on its DOS disks. See [MS-DOS Development](MS-DOS-Development).

**Debug → Program → Show Program** opens the **Program** window. It shows the program that runs, where DOS loaded it, its entry point, its symbols, its exit code, and everything it printed. Its menus can run the program again, also stopping at its first instruction, and load its symbols.

Its **Settings** menu has two options for your own programs:

- **E9h Console** prints the characters the program writes to port E9h.
- **Magic Breakpoint** stops the debugger when the program runs `XCHG BX,BX`.

**Debug → Program → Run Program Again** rebuilds the game's disk from its folder, and runs its program again.

## GDB Server

Geardox can serve **gdb**, the GNU debugger, and editors that use it, such as VS Code. **Debug → GDB Server → Start Server** starts it on port 1234, or the one you set. It only listens on your own computer, at `127.0.0.1`. The menu bar shows when gdb is connected.

From the command line, use `--gdb`, `--gdb-port` and `--gdb-wait`. See [MS-DOS Development](MS-DOS-Development#7-gdb-in-a-terminal).

## MCP Server

The debugger can also be driven by AI agents, through the MCP server. **Debug → MCP Server** starts and stops its HTTP server. See [MCP Server and Agent Skills](MCP-Server-and-Agent-Skills).
