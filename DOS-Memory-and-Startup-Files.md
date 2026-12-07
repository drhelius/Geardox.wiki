DOS games are picky about memory. This page explains the kinds of memory a DOS PC has, the memory modes Geardox offers, and the files Geardox puts on a game's C: drive. You only need it when a game asks for something, such as expanded memory.

## Kinds of Memory

A DOS PC has several kinds of memory, and games ask for them by name:

- **Conventional memory** is the first 640 KB. Every DOS program starts there, and many games need most of it free.
- **Upper memory** is the area just above 640 KB. A memory manager can load drivers there, so that they don't take conventional memory.
- **Extended memory** is the memory above the first megabyte. An **XMS** memory manager lets DOS programs use it. Many later games reach it through a DOS extender, such as DOS/4GW, which runs them in the processor's protected mode.
- **Expanded memory (EMS)** is an older way to reach more memory, through a window called the **page frame**. Some games need it.

## Memory Modes

The memory mode decides which memory manager DOS loads, and so which kinds of memory a game gets. A [game descriptor](Game-Descriptors), the `.gdox` file that tells Geardox how to run a game, sets it with `memory` under `[dos]`:

| Value | Memory made available | FreeDOS driver | MS-DOS driver |
| --- | --- | --- | --- |
| `xms` | Extended memory (XMS). It suits the many games that use DOS/4GW. | HIMEMX | HIMEM |
| `ems` | Expanded memory (EMS), XMS and upper memory | JEMMEX | HIMEM and EMM386 `RAM` |
| `umb` | XMS and upper memory, without EMS | JEMMEX `NOEMS` | HIMEM and EMM386 `NOEMS` |
| `none` | Conventional memory only | None | None |

The default is `xms`, or `ems` when the descriptor asks for EMS with `ems_kb`.

In the `umb` and `ems` modes, the memory manager runs DOS in the processor's virtual 8086 mode, under its own control. DOS extenders then work with the memory manager through an interface called VCPI. If a game fails in these modes, try `xms` or `none`.

### Free Conventional Memory

These are examples of free conventional memory, with the mouse and CD-ROM drivers loaded:

| `memory` | FreeDOS | MS-DOS 6.22 | MS-DOS 5.0 |
| --- | --- | --- | --- |
| `none` | 497 KB | 567 KB | 568 KB |
| `xms` | 598 KB | 576 KB | 598 KB |
| `umb` | 607 KB | 608 KB | 608 KB |
| `ems` | 607 KB | 608 KB | 608 KB |

When DOS loads high, GDXPAD, a small tool of Geardox, keeps the memory below 32 KB in use, so that DOS extenders load above that address.

Some games from the late 1980s were packed with an early version of EXEPACK. When DOS loads high and such a game lands in the first 64 KB, it stops with "Packed file is corrupt". MS-DOS, and GDXTSR on FreeDOS, take care of this when DOS loads the game's programs. A game that loads its packed program by itself still needs `memory = none`, as it needed `LOADFIX` on a real PC.

## Expanded Memory

For a game that needs expanded memory, ask for the amount in KB with `ems_kb` under `[dos]`. This example asks for 1 MB:

```ini
[dos]
ems_kb = 1024
```

- Without `memory`, this turns on the `ems` mode.
- Without `ram_mb` under `[machine]`, Geardox can add RAM to meet the request.
- An explicit `memory` always chooses the mode, and an explicit `ram_mb` stops the automatic RAM increase.

Ask for the minimum the game needs. MS-DOS 5.0 reserves that amount, rounded up to a multiple of 16 KB. The other DOS versions can offer more.

`ems_frame` places the page frame. `auto` lets the memory manager choose, `none` turns it off, and a segment such as `D000` places it there. See [Game Descriptor Reference](Game-Descriptor-Reference#dos).

### How Much EMS There Is

The EMS available is usually the RAM minus about 1.5 MB, with some limits:

- With 16 MB of RAM or more, the ISA and VL-Bus Cirrus Logic cards reserve memory just below 16 MB: 2 MB on a 386 or 486, and 1 MB on a Pentium. MS-DOS stops its extended memory there. This leaves up to about 12.5 MB of EMS, or 13.5 MB on a Pentium.
- The PCI Cirrus Logic card has no such reservation.
- MS-DOS 5.0 stops below 16 MB of extended memory on any model.
- FreeDOS offers at most 32 MB of EMS.

## Files on the C: Drive

When Geardox builds the C: drive of a game, with `folder = C:\ORION` for example, it puts the game in `C:\ORION` and creates `C:\TEMP`. It also writes the [startup files](#startup-files), `C:\CONFIG.SYS` and `C:\AUTOEXEC.BAT`, from the descriptor and the game's settings.

The rest depends on the DOS:

| DOS | Files and folders |
| --- | --- |
| FreeDOS | `C:\KERNEL.SYS`, and `C:\FREEDOS\BIN` with the DOS commands, the drivers and Geardox's tools |
| MS-DOS | The imported system files, such as `IO.SYS`, `MSDOS.SYS`, `COMMAND.COM`, and `WINA20.386` when your MS-DOS has it, the installed programs in `C:\DOS`, and Geardox's tools in `C:\GEARDOX` |
| Either, with the UltraSound software imported | `C:\ULTRASND`, when the card is on |

### Geardox's Tools

Geardox puts its DOS tools in `C:\GEARDOX` on MS-DOS and in `C:\FREEDOS\BIN` on FreeDOS. On MS-DOS, `C:\GEARDOX` also contains the mouse, CD-ROM, and network drivers.

Both DOS versions include these tools.

- **GDXPAD** keeps the first 32 KB of memory occupied when DOS loads high, so DOS extenders load above that address.
- **GDXGUS** initializes the Gravis UltraSound card. See [Gravis UltraSound](Gravis-UltraSound).
- **GDXIPX** provides IPX networking for DOS games. See [Network Play](Network-Play).
- **GDXDBG** runs DOS programs with Geardox's debugging tools. See [MS-DOS Development](MS-DOS-Development).

For MS-DOS, **GDXIDLE** lets the emulated CPU idle while DOS waits for keyboard input, and **Enhanced DOSKEY** lets you recall and edit previous commands at the DOS prompt. FreeDOS handles both itself.

On FreeDOS, **GDXTSR** helps older games that expect MS-DOS behavior. It lets programs packed with early versions of EXEPACK run when DOS loads them below 64 KB. It also adds a trailing period when reporting a CD volume label that is exactly eight characters long. Some games look for that period when checking for their CD. Programs started from the prompt also get the old CP/M field in their PSP filled in as MS-DOS does. Some games read it as the memory size and stop with a "not enough memory" message when they find the FreeDOS value. Finally, it returns CD directory entries in the form MSCDEX gives them, which FreeDOS's CD extension lacks. F-15 Strike Eagle III needs that form to find its CD.

### Hiding the System Files

`system_files = hidden` under `[dos]` hides the system files and folders from a normal `DIR`. Use `DIR /A` to see them.

### Games at the Top of C:

With `folder = C:\`, the game's files share the top of C: with DOS. When names clash, the DOS files win, including the game's own `CONFIG.SYS` or `AUTOEXEC.BAT`. To avoid clashes, use a folder of its own.

Geardox uses these top-level folders itself: `FREEDOS` on FreeDOS, `DOS` and `GEARDOX` on MS-DOS, and `TEMP` on both. A descriptor's `folder` can't start with any of these names. Geardox also uses `C:\ULTRASND` for the UltraSound software, when the card is on.

## Startup Files

DOS reads two **startup files** when it boots. `CONFIG.SYS` loads the drivers and sets up memory. `AUTOEXEC.BAT` runs commands, such as setting variables and loading programs.

A descriptor can add lines to both, in `[config_sys]` and `[autoexec]`, and set variables in `[env]`. See [Game Descriptor Reference](Game-Descriptor-Reference#config_sys-and-autoexec).

### When You Edit Them

You can edit the startup files of a game at the DOS prompt, for example with `EDIT C:\AUTOEXEC.BAT`. Game installers sometimes edit them too.

Geardox keeps the edited file in the game's `FreeDOS` or `MS-DOS` save folder. It also keeps the version it was edited from, in `.base`.

If the descriptor or the game's settings later change the file Geardox writes, for example after a change to the sound card's IRQ, Geardox joins both versions and tells you:

- Your additions and removals are kept.
- Where both changed the same line, your edit wins.
- A line that both added appears once.

**Game → Game Files → Forget This Game's Changes** brings back the startup files that Geardox writes, the next time the game opens. It also undoes the game's other settings. See [Per-Game Settings](Per-Game-Settings).
