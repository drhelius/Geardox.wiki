Geardox is created by Nacho Sánchez ([@drhelius](https://github.com/drhelius)). It is open source, under the [GNU General Public License](https://github.com/drhelius/Geardox/blob/main/LICENSE), version 3 or later.

## Support the Project

The ongoing development of Geardox is made possible by its [backers](https://github.com/drhelius/Geardox/blob/main/backers.md). If you find it useful, please consider [sponsoring](https://github.com/sponsors/drhelius).

Thanks also to everyone who has [contributed](https://github.com/drhelius/Geardox/graphs/contributors) code, reports and ideas.

## Third-Party Software

Geardox uses these libraries and assets:

| Component | Copyright | License |
| --- | --- | --- |
| Dear ImGui | 2014-2026 Omar Cornut and contributors | MIT |
| ImPlot | 2020-2024 Evan Pezent, 2025-2026 Breno Cunha Queiroz | MIT |
| nlohmann/json | 2013-2025 Niels Lohmann | MIT |
| libchdr | Romain Tisserand and contributors | BSD-3-Clause |
| LZMA SDK | Igor Pavlov | Public domain |
| mINI | 2018 Danijel Durakovic | MIT |
| miniz | Rich Geldreich and contributors | Unlicense |
| stb | Sean Barrett and contributors | Public domain or MIT |
| zstd | Meta Platforms, Inc. and affiliates | BSD-3-Clause or GPL-2 |
| glad | glad contributors | WTFPL or CC0-1.0 and Apache-2.0 |
| minivorbis | 2002-2020 Xiph.org Foundation, 2020 Eduardo Bart | BSD-3-Clause |
| GNU lightning | Free Software Foundation | LGPL-3.0 or later |
| Berkeley SoftFloat 3e | 2011-2018 The Regents of the University of California | BSD-3-Clause |
| SoftFloat x87 extensions | 2003-2018 Stanislav Shwartsman | SoftFloat 2b license and LGPL-2.1+ |
| Munt (libmt32emu) | 2003-2026 Dean Beeler, Jerome Fisher, Sergey V. Mikayev | LGPL-2.1+ |
| Munt SHA-1 | 2011 Micael Hildenborg | BSD-3-Clause |
| FluidSynth | 2003 Peter Hanappe and others | LGPL-2.1+ |
| libretro API header | 2010-2024 The RetroArch team | MIT |
| BIZ UDGothic font | 2022 The BIZ UDGothic Project Authors | SIL Open Font License 1.1 |
| SDL_GameControllerDB, in `gamecontrollerdb.txt` | Its contributors | See [its project](https://github.com/mdqinc/SDL_GameControllerDB) |
| Shader assets | Their respective authors | GPL-2+, MIT and public domain |

## The BIOS and DOS

The PC's firmware and DOS that come with Geardox are free software too:

| Component | Copyright | License |
| --- | --- | --- |
| SeaBIOS and SeaVGABIOS, with Geardox's changes | The SeaBIOS developers | LGPL-3.0 |
| FreeDOS 1.4: the kernel, FreeCOM and the programs on the built-in disks | Their respective authors | Mostly GPL-2.0 or later. A few programs use the Artistic License, public domain or other free terms. |
| CuteMouse, UDVD2, SHSUCDX and the Crynwr NE2000 packet driver, from FreeDOS | Their respective authors | GPL, or free terms given by their authors. The NE2000 packet driver is under GPL version 1. |
| Enhanced DOSKEY 2.0a | Paul Houle | GPL-2.0 or later |

The DOS tools of Geardox, such as GDXDBG and GDXIPX, are part of Geardox. The `gdxdbg` helpers for [MS-DOS development](MS-DOS-Development) are under the MIT license, so they can go into any program.

## What Geardox Doesn't Include

Some features need files that Geardox doesn't include, and that you supply yourself:

- MS-DOS setup disks, to use MS-DOS instead of FreeDOS. See [Built-in DOS and MS-DOS](Built-in-DOS-and-MS-DOS#importing-ms-dos).
- MT-32 or CM-32L ROMs, and a General MIDI sound bank. See [Audio and MIDI](Audio-and-MIDI#midi-music).
- The Gravis UltraSound software. See [Gravis UltraSound](Gravis-UltraSound).
- The 3dfx Voodoo driver, `GLIDE2X.OVL`. See [3dfx Voodoo](3dfx-Voodoo#the-glide-driver).
- Windows, and its drivers. See [Windows 3.11 and Windows 95](Windows-3.11-and-Windows-95).

## License Texts

The license of Geardox is in the [LICENSE](https://github.com/drhelius/Geardox/blob/main/LICENSE) file of the repository. The license texts and notices of the dependencies are with their sources, in [platforms/shared/dependencies](https://github.com/drhelius/Geardox/tree/main/platforms/shared/dependencies). The FreeDOS readme there summarizes their licenses, and each package has its own notices. The [credits file](https://github.com/drhelius/Geardox/blob/main/platforms/shared/README.txt) that comes with Geardox lists the libraries too.
