If something doesn't work, first check [Troubleshooting and FAQ](Troubleshooting-and-FAQ). If your problem isn't there, please report it in the [issue tracker](https://github.com/drhelius/Geardox/issues). Feature requests are welcome there too.

## What to Include

A good report helps find the problem quickly. Please include:

- **The Geardox version.** In the desktop app, the **About** menu opens the **About Geardox** window. Click **Copy** in its **Build Info** tab, and paste it into the report. If you use a development build, say so.
- **Where you run it**: the desktop app or the RetroArch core, and your operating system. For RetroArch, include its version and platform.
- **The game**: its name, its edition or store if you know it, and how you opened it: a folder, a ZIP, a descriptor, or a disk image. Say whether Geardox recognized it from the game database.
- **The descriptor**, if the game has one. Attach the `.gdox` file.
- **The machine**: in the desktop app, include the text of **Emulator → Machine → Summary**. In RetroArch, include the core options you changed.
- **The DOS**: FreeDOS, or your MS-DOS and its version, as **DOS → MS-DOS** shows it.
- **What happens, and what you expected.** Describe the steps that lead to the problem, and where in the game it happens.
- **Screenshots** or a short video, when the problem is visible.
- **A save state** from just before the problem, if you can make one. Attach it in a zip file, and say which game and media to load first. A state of the desktop app holds the floppies in the drives, and can hold files of the game's drive, so check that you can share them.

If Geardox crashes, start it from a terminal and copy the last lines it prints. They help find where it failed. On macOS, open the terminal in the folder that has the app, and run `./Geardox.app/Contents/MacOS/geardox`.

## One Problem per Report

Please report each problem on its own. Separate reports are easier to follow, and each one can be closed when it is fixed.
