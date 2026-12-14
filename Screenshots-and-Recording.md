Geardox can save screenshots, record videos with sound, and record the music of the FM sound chips. This page explains each one, and where the files go.

## Screenshots

**Geardox → Screenshots → Save** (`Ctrl+Shift+X`) saves a screenshot of the PC's picture. **Save As...** asks for a file name first.

- Screenshots are PNG files, at the size of the PC's picture, without shaders.
- Their names are the game's name, or the name of the disk image in use, followed by the date and time.
- They go to the `Screenshots` folder. **Emulator → Directories → Screenshots** can move them, or keep them with the game or disk. See [Files and Folders](Files-and-Folders#choosing-other-folders).

## Video Recording

**Geardox → Video Recording → Start Recording** (`Ctrl+Shift+C`, or `Cmd+Shift+C` on macOS) records a video with sound. Press the same hotkey again, or use **Stop Recording**, to stop. **Start Recording As...** asks for a file name first. The menu bar shows **REC VIDEO** while a recording runs.

The videos are AVI files with stereo sound at 44.1 kHz. They are named and placed like screenshots, in the `Video Recordings` folder.

These settings, in the same menu, apply to the next recording:

- **Scale** multiplies the size of the picture, from 1x to 20x. The default is 2x.
- **Aspect Ratio** chooses the shape of the video. **Follow Screen**, the default, uses the shape from **Video → Aspect Ratio**. The other choices are the same as there.
- **Quality** chooses the video format:

| Quality | Format |
| --- | --- |
| **Low**, **Medium**, **High** | Motion JPEG. High is the default. Low and Medium halve the color resolution, and look best at 2x or more. |
| **Lossless (Uncompressed)** | Uncompressed frames. The files are very large. |
| **Lossless (Compressed)** | PNG frames. They need a player based on FFmpeg, such as VLC or mpv. |

When a shader preset is active, the video records the picture with the shader, at the size the shader draws it. **Scale** and **Aspect Ratio** then don't apply.

While a recording runs, these settings, fullscreen and the window size can't change.

## VGM Recorder

VGM is a file format that records the music of sound chips, as the commands the game sends to them. Many music players play VGM files.

**Audio → VGM Recorder → Start Recording...** asks for a file name, and records the FM chip of the sound card. That is the OPL2 of the AdLib and the early Sound Blasters, the two OPL2 chips of the Sound Blaster Pro, or the OPL3 of the Sound Blaster Pro 2 and the Sound Blaster 16. **Stop Recording** ends the recording. The menu bar shows **REC VGM** while it runs.

A VGM file holds only the FM music. It doesn't hold digital sound, CD audio, the Gravis UltraSound or MIDI music. The recorder can't start if the PC's sound card has no FM chip.

## RetroArch

RetroArch has its own screenshots and recording. The core has no VGM recorder. See [Libretro Core](Libretro-Core).
