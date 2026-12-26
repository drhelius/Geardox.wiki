The **3dfx Voodoo Graphics** is a 3D graphics card. It sits next to the main graphics card and draws only the 3D picture. Many later DOS games have a version made for it, with smoother and sharper 3D.

Geardox emulates a Voodoo Graphics with 4 MB of memory, on the Pentium models.

## How It Works

On a real PC, a cable passed the picture of the main card through the Voodoo to the monitor. When a game turned on the Voodoo's output, the monitor showed the Voodoo's picture instead.

Geardox does the same. While the Voodoo's output is on, the window shows its picture. The rest of the time, it shows the main card's picture.

## Games With a 3dfx Version

Many games have a separate program for the Voodoo, next to the normal one. For these, use **Game → Boot To → 3dfx Voodoo**, on a Pentium model. Geardox opens the game again with the 3dfx program, and with the card fitted. It remembers this choice for the game, until you choose **Boot To → Game**, or forget the game's changes.

The [game database](Game-Database) knows the 3dfx programs of the games it recognizes. In a [game descriptor](Game-Descriptors), the `.gdox` file that tells Geardox how to run a game, name it with `voodoo_exe` under `[run]`, and its arguments with `voodoo_args`. To make the 3dfx program the one that starts by default, add `program = voodoo`.

## Games That Need the Card

Some games run only on a Voodoo, or use it from their normal program. For those, the card must be on while the normal program runs:

- **Emulator → Machine → Video Card → 3dfx Voodoo Graphics** turns it on, for all games or, with a game open, for that game. Reset to apply.
- A descriptor sets `voodoo = on` under `[machine]`.

The game database turns the card on by itself for the games that need it.

## The Glide Driver

Games draw on the Voodoo through 3dfx's driver, **Glide**. Some games have Glide built into their program. Others load it from a file, `GLIDE2X.OVL`, which Geardox doesn't include. Import it once:

1. Choose **Video → 3dfx Voodoo Driver → Import Driver...**.
2. Select the ZIP of a Voodoo Graphics DOS driver, or the `GLIDE2X.OVL` file from it.

On a Pentium or a Pentium MMX, use the driver version 2.43, such as the one in Orchid's Righteous 3D 3.00 package. Versions 2.46 and 2.48 use processor features that the Pentium and the Pentium MMX don't have, so they need one of the Pentium II models. We tested version 2.48 there, with Blood, Descent II and Extreme Assault.

Geardox keeps a copy of the imported driver in its `System` folder. When the card is on, it puts the driver on the DOS `PATH` of the games it opens. A copy in the game's own folder wins, if it suits the card. Geardox skips the small stand-in drivers that some digital releases include in place of the real one.

**Remove Driver**, in the same menu, deletes Geardox's copy.

### Without the Driver

If a game's 3dfx program needs the driver, and Geardox can't find one, **Boot To → 3dfx Voodoo** isn't available. A game set to start that program starts its normal program instead, or the DOS prompt when it has none, and Geardox tells you why.

When a game's normal program needs Glide, Geardox tells you about the missing driver when the game starts.

## Windows 95 and Windows 98

The Voodoo also works in Windows 95, with 3dfx's own driver for Windows, and in [Windows 98](Windows-3.11-and-Windows-95#windows-98), which includes a driver for it. See [Windows 3.11 and Windows 95](Windows-3.11-and-Windows-95#3dfx-voodoo).

For both, we recommend **64 MB** under **Emulator → Machine → Main RAM**. With less RAM, games such as GLQuake can pause briefly while Windows reads textures back from the swap file.

## RetroArch

In RetroArch:

- Set **Game Runs (Restart)** to **3dfx Voodoo** and choose **Quick Menu → Restart** to run the game's separate 3dfx program.
- Set **3dfx Voodoo Graphics (Close and Reopen)** to **On** to add the card to a Pentium model. Close the content and load it again.
- Put the driver's ZIP, or `GLIDE2X.OVL`, in `geardox/3dfx` inside RetroArch's system directory.

See [Libretro Core](Libretro-Core).
