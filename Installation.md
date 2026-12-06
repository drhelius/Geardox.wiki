Geardox runs on Windows, macOS, Linux and BSD as a desktop app, and on many more platforms as a RetroArch core. This page explains how to get it on each one.

The download links for the latest release are in the [Downloads section of the README](https://github.com/drhelius/Geardox#downloads), and every release is on the [releases page](https://github.com/drhelius/Geardox/releases).

Geardox needs no BIOS or DOS files. Its BIOS and FreeDOS are built in.

## Windows

There are two zips for Windows. Choose **x64** for a PC with an Intel or AMD processor, or **ARM64** for a Windows on Arm PC.

Extract the whole zip to a folder of your choice, and run `Geardox.exe`.

If Windows reports missing files when Geardox starts, install the [Visual C++ Redistributable](https://go.microsoft.com/fwlink/?LinkId=746572). If your graphics driver has no OpenGL support, the [OpenGL Compatibility Pack](https://apps.microsoft.com/detail/9nqpsl29bfff) may help.

## macOS

The easiest way is Homebrew:

```
brew install --cask drhelius/geardome/geardox
```

If Homebrew asks you to trust the third-party tap, run `brew trust --tap drhelius/geardome` and install again.

You can also download the zip for **Apple Silicon** or **Intel**, extract it and move `Geardox.app` to your Applications folder.

## Linux

- **Ubuntu**: install from the [Geardome PPA](https://github.com/drhelius/ppa-geardome).
- **Fedora**: install from the [Geardome RPM repository](https://github.com/drhelius/rpm-geardome).
- **Zips**: the releases also have desktop zips built for Ubuntu 24.04 and 26.04, for **x64** and **ARM64**. They need the SDL3 library. Ubuntu 26.04 has it as the `libsdl3` package. On Ubuntu 24.04, install SDL3 as the [build instructions](https://github.com/drhelius/Geardox#linux) explain.

On other systems, build Geardox from source.

## BSD

The releases have a desktop zip for FreeBSD on x64. It needs the `sdl3` package. On other BSD systems, build Geardox from source. See [Building From Source](#building-from-source).

## RetroArch

The releases include builds of the core for some systems. On other systems, build the core from source. See [Libretro Core](Libretro-Core).

## MCP Bundles

Some AI apps install MCP servers from **MCP bundles**, `.mcpb` files. The releases have bundles of Geardox for Windows, macOS and Linux, on x64 and ARM64. See [MCP Server and Agent Skills](MCP-Server-and-Agent-Skills).

## Development Builds

Changes to the code of Geardox are built automatically. To get the newest build, open the [Build and Release workflow](https://github.com/drhelius/Geardox/actions/workflows/geardox.yml), choose a successful run, and download the artifact for your platform.

Development builds have the newest features and fixes, and they may have new bugs too.

## Building From Source

The steps for Windows, macOS, Linux, FreeBSD, NetBSD, OpenBSD and the libretro core are in the [build instructions](https://github.com/drhelius/Geardox#build-instructions).

## Files Next to the App

Keep the files of the desktop zip together. Some of them add features:

- The `shaders` folder holds the shader presets. See [Video and Shaders](Video-and-Shaders#shaders).
- `gamecontrollerdb.txt` adds mappings for many gamepads. See [Gamepads, Joysticks and Mouse](Gamepads-Joysticks-and-Mouse#controller-database).

On macOS, both are inside `Geardox.app`.

You can also add these yourself:

- An empty file named `portable.ini` makes Geardox keep its settings and files next to the app. On macOS, put it next to `Geardox.app`. See [Files and Folders](Files-and-Folders#portable-mode).
- On Windows, a `soundfonts` folder next to `Geardox.exe` is one of the places where the built-in General MIDI synth looks for a sound bank. See [Audio and MIDI](Audio-and-MIDI#the-general-midi-synth).

## Next Steps

Continue with [Quick Start](Quick-Start) to play your first game.
