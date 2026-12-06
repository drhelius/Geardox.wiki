This tutorial walks through building, running, testing and debugging the DJGPP example in VS Code. The NASM example works the same way, and the differences are at the end.

Before you start, set up Geardox, DJGPP, gdb and VS Code, as [MS-DOS Development](MS-DOS-Development#1-set-up-once) explains.

The shortcuts below are those of macOS. On Linux and Windows, use `Ctrl` where macOS uses `Cmd`.

## Step 1: Open the Project

Make a new project from the example, and open it in VS Code:

```sh
dosdev/new_project.sh djgpp ~/dos/hello
code ~/dos/hello
```

The project has these files:

| File | What it is |
| --- | --- |
| `src/hello.c` | The program |
| `include/gdxdbg.h`, `include/gdxdbg.c` | Geardox's helpers: printing to the debugger, and the report of DJGPP's base address that gdb needs |
| `hello.gdox` | Tells Geardox how to run the project. See [How a Project Works](MS-DOS-Development#3-how-a-project-works). |
| `Makefile` | `make`, `make run`, `make test` and `make clean` |
| `.vscode/` | The tasks, the debugger's launch settings, the paths, and the MCP server for GitHub Copilot |

## Step 2: Tell VS Code Where Geardox and gdb Are

Open `.vscode/settings.json`, and set the two paths. Plain names work when the programs are on your `PATH`:

```json
{
    "geardox.path": "/Users/you/geardox/platforms/macos/geardox",
    "geardox.gdb": "/opt/homebrew/bin/gdb"
}
```

## Step 3: Build

Press `Shift+Cmd+B`. That runs the **Build** task, which is `make`. Compiler errors appear in the **Problems** panel. Click one to jump to its line.

## Step 4: Run

Open the Command Palette with `Shift+Cmd+P`, choose **Tasks: Run Task**, then **Run**. A Geardox window opens, DOS boots, and the program runs. Its output shows in VS Code's terminal panel:

```
total 140
Hello from DJGPP, the squares add up to 140
```

Geardox closes by itself when the program ends.

## Step 5: Test

Choose **Tasks: Run Test Task** in the Command Palette. It runs the program without a window. The task succeeds when the program returns 0, and fails otherwise. The example returns 1 if its sum is wrong.

## Step 6: Debug

1. Open `src/hello.c`.
2. Click left of line 8, `return value * value;`, to set a breakpoint. A red dot appears.
3. Press `F5`. VS Code builds the program, starts Geardox in the background, and waits. The Geardox window boots DOS and loads the program. Then VS Code stops at your breakpoint, with the line highlighted.
4. Look around:
   - **Variables** shows `value`. Hover over a name in the editor to see its value.
   - In **Watch**, add `squares` or `squares[2]`.
   - **Call Stack** shows `square`, called from `main`.
5. Step through the code:

   | Key | Action |
   | --- | --- |
   | `F10` | Step over: run the next line |
   | `F11` | Step into a function |
   | `Shift+F11` | Step out of the function |
   | `F5` | Continue to the next breakpoint |
   | `Shift+F5` | Stop debugging |

6. Remove the breakpoint, and press `F5` again. The program runs to its end. Its output appears in the **Debug Console**, the session ends with the program's exit code, and Geardox closes.

The **Debug Console** also takes gdb commands after `-exec`. These ones ask Geardox itself, while the program is paused:

| Command | What it shows |
| --- | --- |
| `-exec monitor program` | The program, its base address, and its exit code once it ended |
| `-exec monitor screen` | The DOS screen as text, in a text mode |
| `-exec monitor output` | What the program printed |

The other commands are in [gdb in a Terminal](MS-DOS-Development#7-gdb-in-a-terminal).

## Step 7: Change, Build and Debug Again

Edit `src/hello.c`, then press `F5`. VS Code builds the program again, Geardox picks up the new build, and you debug the new version. Your breakpoints stay where you put them.

## The NASM Example

`dosdev/new_project.sh nasm ~/dos/hello` gives the same tasks and the same keys:

- You set breakpoints on the lines of `src/hello.asm`, and `F10` steps one source line.
- The registers are under **Variables → Registers**, and you can watch `$ax` or `$cx`.
- The debugger reads `build/hello.elf`, which the Makefile builds next to `build/hello.com`, and which holds the information about the lines.

## If Something Goes Wrong

| What you see | What to do |
| --- | --- |
| "Unable to start debugging", mentioning gdb | `geardox.gdb` in `.vscode/settings.json` doesn't point to gdb. |
| "file format is ambiguous", or no source lines | The gdb in use lacks DJGPP's COFF format. Use Homebrew's `gdb` or `gdb-multiarch`, not `x86_64-elf-gdb`. |
| VS Code waits and never stops | Look at the Geardox window, where DOS may show an error. Check `folder` and `exe` in `hello.gdox`. |
| "Load error: no DPMI" in the Geardox window | `CWSDPMI.EXE` is missing. Put it in the project folder, and build again. |
| The port is in use | Another Geardox is serving gdb. Close it, or change `--gdb-port` in the **Geardox: gdb** task and `miDebuggerServerAddress` in `.vscode/launch.json`. |
| Geardox stays open after `Shift+F5` | Stopping the debugger leaves the program running. Close the window, or let the program finish. |
