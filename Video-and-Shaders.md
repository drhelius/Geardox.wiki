The **Video** menu controls how the PC's picture is shown in the window: its size and shape, the sync with your monitor, and its colors. It also adds effects, such as the scanlines of a CRT, through shaders, small programs that process the picture as it is drawn.

## Video Settings for One Game

Add a `[video]` section to the game's [descriptor](Game-Descriptor-Reference#video). For example, these settings keep a 4:3 picture, fill the window height and apply CRT Lottes to the game's original pixels.

```ini
[video]
aspect_ratio = 4:3
native_resolution = on
scale = height
shader = crt_lottes.gshader
```

Use `scale = 3` for a fixed 3× picture or `shader = off` for Pixel Perfect. When the game closes, your usual settings return.

## Window and Fullscreen

- **Full Screen** switches to fullscreen. The hotkey is `Alt+Enter`.
- **Fullscreen Mode**, on Windows, Linux and BSD, chooses **Borderless**, the default, or **Exclusive**. Borderless covers the desktop without changing the display mode. Exclusive takes over the display.
- **Always Show Menu** keeps the menu bar visible in fullscreen. Without it, the menu bar hides in fullscreen. `Ctrl+Shift+M` turns it on and off. With the debugger enabled, the menu bar is always visible.
- **Resize Window to Content** sizes the window to fit the picture and the menu bar. It does nothing while the debugger is enabled.

Going fullscreen also captures the mouse. See [Keyboard](Keyboard#capture-mouse).

## Scale

**Scale** decides how the picture grows to fill the window:

- **Integer Scale (Auto)**, the default: the largest whole multiple of the picture, with its shape, that fits the window, and at least 1x. Whole multiples keep the pixels sharp and even.
- **Integer Scale (Manual)**: a fixed multiple, from 1x to 20x, that you set with a slider.
- **Scale to Window Height**: fills the height of the window and keeps the shape of the picture.
- **Scale to Window Width & Height**: stretches the picture to fill the whole window, ignoring its shape.

## Aspect Ratio

The pixels of many PC video modes aren't square. A 320×200 game, for example, filled a 4:3 monitor, so its pixels were taller than wide.

**Aspect Ratio** chooses the shape of the picture. Its choices name one of two shapes. The **display aspect ratio**, DAR, is the shape of the whole picture. The **pixel aspect ratio**, PAR, is the shape of each pixel:

- **Standard (4:3 DAR)**, the default: the shape of a 4:3 monitor, as on a real PC.
- **Square Pixels (1:1 PAR)**: every pixel is square.
- **Wide (16:9 DAR)** and **Wide (16:10 DAR)**: stretched to a wide screen.

## Native Resolution

Many PC video modes draw each pixel more than once. For example, the common 320×200 VGA modes draw each pixel twice across and each line twice, so the monitor shows them as 640×400. **Native Resolution** decides how Geardox outputs such a picture:

- **On**, the default: one output pixel for each game pixel. A 320×200 game is output at 320×200. This gives shaders the original grid of pixels, which is what they expect.
- **Off**: the picture is output as the monitor shows it, with the pixels and lines drawn as many times as the video mode draws them.

## Vertical Sync

Vertical sync times each frame to your monitor's refresh, which avoids tearing.

On Windows, **Vertical Sync** has three choices:

- **Disabled**.
- **Fixed Vertical Sync**, the default: frames follow the fixed refresh of your display.
- **Variable Refresh Rate (VRR)**: the display follows the frame rate of the PC. It needs fullscreen, a VRR display, and G-SYNC, FreeSync or Adaptive Sync turned on in the monitor and the graphics driver.

On macOS, Linux and BSD, the choices are **Disabled** and **Enabled**, which is the default.

Turning vertical sync on stops fast forward.

## Show FPS

**Show FPS** draws the number of frames per second over the picture.

## Shaders

A **shader** is a small program that the graphics card runs on each frame. Geardox uses shaders to imitate how the picture looked on a CRT monitor, or to smooth it.

**Video → Shader** lists the shader presets:

- **Pixel Perfect**, the default, shows the picture with sharp pixels and no effect.
- **Bilinear**, **Sharp Bilinear** and **Sharp Bilinear 2x** smooth the picture. Sharp Bilinear keeps the pixels crisp while it scales.
- **Scanlines** draws the dark lines between the rows of a CRT. Some presets combine it with Bilinear or Sharp Bilinear.
- **Ghosting** imitates the trails of a slow monitor.
- **NTSC Composite** imitates a composite video signal.
- **MMPX** and **MMPX Enhanced** smooth the edges of pixel art.
- **CRT Consumer**, **CRT Lottes** and **Zfast CRT** imitate a CRT monitor. Each one has versions that add NTSC artifacts or ghosting.
- **CRT Guest Sonkun** imitates a CRT with several video signals: RGB, S-Video, Composite, Composite Rainbows and RF.

Some presets have **variants**, which appear as a submenu. The CRT Guest Sonkun presets, for example, offer slot mask, shadow mask and aperture grille masks for 1080p, 1440p and 4K screens.

When the active preset has settings, such as the strength of the scanlines, **Parameters...** opens a window with them. Ctrl+click a slider (Cmd+click on macOS) to type a value. **Restore Defaults** brings back the values of the preset, or of its variant. Your changes are saved for each preset.

The NTSC presets skip their own color artifacts when the CGA card already outputs composite color. See [CGA Output](#cga-output).

Shaders aren't used while the [debugger](Debugger) is enabled.

### Adding Your Own Presets

Shader presets are `.gshader` files in the `shaders` folder that comes with Geardox. On macOS, the folder is inside the app, in `Contents/Resources/shaders`.

To add a preset, copy its `.gshader` file and the shader files it uses into that folder, then restart Geardox. Up to 64 presets are listed.

The format of presets and shaders is documented in the [shaders readme](https://github.com/drhelius/Geardox/blob/main/platforms/shared/desktop/shaders/README.md).

## Monitor Controls

**Video → Monitor Controls** adjusts the colors of the picture, like the controls of a monitor:

| Control | Range | Default |
| --- | --- | --- |
| Brightness | -100 to 100 | 0 |
| Contrast | 50% to 200% | 100% |
| Saturation | 0% to 200% | 100% |
| Hue | -60 to 60 | 0 |
| Temperature | 4000 K to 12000 K | 6500 K |
| Gamma | 0.50 to 2.00 | 1.00 |

**Restore Defaults** sets every control back to its default.

## CGA Output

The IBM CGA card could drive two kinds of monitor. An **RGB monitor** shows the card's 16 colors. A **composite monitor**, such as a television, mixes neighboring pixels into new colors, and some games were drawn for that.

**Video → CGA Output** chooses the monitor, when the PC has the CGA card:

- **Auto**, the default, shows composite color when a game uses the 640×200 mode with the color burst on, and RGB otherwise.
- **RGB Monitor** always shows RGB.
- **Composite Monitor** always uses the composite signal. It suits games drawn for a television. A video mode with the color burst off then shows in black and white, as on a real composite monitor.

The change applies at once. While a game is open, it is kept for that game. A descriptor sets it with `cga_output` under `[machine]`. See [Machine Settings](Machine-Settings#video-card) to choose the CGA card.

## The 3dfx Voodoo Picture

The 3dfx Voodoo Graphics is a second graphics card, for 3D games. On a real PC, a cable passed the picture of the main card through the Voodoo to the monitor. When a game turned on the Voodoo's output, the monitor showed the Voodoo's picture instead.

Geardox does the same. While the Voodoo's output is on, the window shows its picture. The rest of the time, it shows the main card's picture. See [3dfx Voodoo](3dfx-Voodoo).

**Video → 3dfx Voodoo Driver** imports the driver that some 3dfx games need. See [3dfx Voodoo](3dfx-Voodoo#the-glide-driver).

## Theme and Background

- **Theme** chooses the **Dark** or **Light** look of the menus and windows. Dark is the default.
- **Background Color** sets the color around the picture, and the background of the debugger, for each theme.

## While Recording

While a [video recording](Screenshots-and-Recording#video-recording) runs, Full Screen, Fullscreen Mode and Resize Window to Content are disabled, and the window can't be resized.

## RetroArch

In the RetroArch core, the core draws the PC's picture, and RetroArch handles the scaling, the shaders and the sync. See [Libretro Core](Libretro-Core).
