Geardox includes an **MCP server**. MCP, the [Model Context Protocol](https://modelcontextprotocol.io/introduction), is a standard way for AI agents such as Claude Code and Codex to use outside tools. Through it, an agent can open games, run and stop the emulation, read memory, set breakpoints, look at the hardware and take screenshots, while you watch in the Geardox window.

This page is an overview. The full setup instructions and the list of tools are in the [MCP readme](https://github.com/drhelius/Geardox/blob/main/MCP_README.md).

## What an Agent Can Do

Once the server is set up, you ask the agent in plain words. For example:

- "Open the game descriptor at /path/to/game.gdox and take a screenshot."
- "Show me the CPU registers and whether the CPU is in protected mode."
- "Set a breakpoint on writes to port 388h and tell me what the game sends to the FM chip."
- "Find where this game keeps the player's lives in memory, then freeze it."
- "Run my DOS program, and tell me what it printed and its exit code."
- "Run 600 frames and list the functions that used the most CPU cycles."

The tools cover execution control, the CPU and its descriptor tables, memory, [breakpoints](Debugger#breakpoints), disassembly, symbols, the trace logger, the profiler, the emulated hardware, the drives, the keyboard, the mouse, the joystick, game descriptors, screenshots, video recording, save states and rewind. The server also gives the agent documentation about the PC's hardware and about DOS.

The server runs alongside the normal app. You can keep playing and debugging in the window, and both see the same machine.

## Setting It Up

Install Geardox first. See [Installation](Installation). It needs no firmware or other files.

The quickest way is the **Geardox plugin**. It sets up the server, and installs the agent skills, instructions that help the agent use Geardox, described [below](#agent-skills). It finds Geardox on its own. See the [plugin requirements](https://github.com/drhelius/agent-plugins#requirements).

In Claude Code:

```bash
claude plugin marketplace add drhelius/agent-plugins
claude plugin install geardox@drhelius
```

In Codex:

```bash
codex plugin marketplace add drhelius/agent-plugins
codex plugin add geardox@drhelius
```

In GitHub Copilot CLI:

```bash
copilot plugin marketplace add drhelius/agent-plugins
copilot plugin install geardox@drhelius
```

You can also add the server by hand. The agent then starts Geardox with `--mcp-stdio`. For example, in Claude Code:

```bash
claude mcp add --transport stdio --scope user geardox -- /path/to/geardox --mcp-stdio
```

On macOS, the path is `/Applications/Geardox.app/Contents/MacOS/geardox`.

## Transports

The server talks to the agent in one of two ways:

- **STDIO**, the recommended one: the agent starts Geardox and talks to it through its standard input and output. Use `--mcp-stdio`.
- **HTTP**: Geardox runs on its own, and the agent connects to it at `http://127.0.0.1:7777/mcp`. Start Geardox with `--mcp-http`, or use **Debug → MCP Server → Start HTTP Server** in a running app.

To listen on an address other than the local one, the HTTP server needs a token, in the `GEARDOX_MCP_HTTP_TOKEN` variable. See the [MCP readme](https://github.com/drhelius/Geardox/blob/main/MCP_README.md).

Add `--headless` together with `--mcp-stdio` or `--mcp-http` to run without a window, for example on a server. See [Command Line](Command-Line#other-options).

Starting the server keeps the saved **Debug → Enable** setting, so an agent can play a game in the normal window. The debugger opens when the agent needs it, for example to pause, step or set a breakpoint. It then stays on, also the next time you open Geardox, until you turn it off.

While the server runs, **Pause When Inactive** doesn't pause the game when the window loses focus.

### Fewer Tools

Geardox has many tools. Some agents work better with fewer. `--mcp-router` shows only the most used tools directly. The agent finds the others with the `search_tools` tool, and runs them with `execute_tool`. See the [MCP readme](https://github.com/drhelius/Geardox/blob/main/MCP_README.md#mcp-tool-router).

## Agent Skills

**Agent skills** are instructions that teach an agent how to use the Geardox tools well for a task. Geardox has three:

- **geardox-debugging**: debugging games and programs, tracing code, breakpoints, inspecting the hardware and reverse engineering.
- **geardox-romhacking**: creating cheats, searching memory, changing data, translating text and patching games.
- **geardox-dosdev**: developing DOS programs. Build them, run them through GDXDBG, Geardox's DOS loader for debugging, test them without a window, read their output and exit codes, and debug them with the MCP debugger or gdb. See [MS-DOS Development](MS-DOS-Development).

The plugin installs them. You can also install them with:

```bash
npx skills add drhelius/geardox
```

See the [skills readme](https://github.com/drhelius/Geardox/blob/main/skills/README.md) for details.

## MCP Bundles

Some MCP clients install servers from **MCP bundles**, `.mcpb` files that package Geardox with its server configuration. They are on the [releases page](https://github.com/drhelius/Geardox/releases).
