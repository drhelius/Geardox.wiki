# 19. The raster and the first PC display adapters

A stationary letter on a monitor requires a surprising amount of activity. The processor may have written two bytes several minutes ago. Meanwhile the display adapter has read those bytes thousands of times, selected a different slice of the letter for each line, and sent a stream of pulses to the monitor. To understand why a letter can flicker, change color, or break into pieces, follow one refresh from the glass back to the memory chips.

## Drawing with a moving spot

Inside a cathode-ray tube (CRT), a heated cathode emits electrons. Electrodes control the current, accelerate the electrons, and focus them into a narrow beam. Where the beam strikes the phosphor coating on the inside of the screen, the phosphor emits light. Varying the beam current controls the light output. The light takes time to decay after the beam moves away. This **persistence** helps bridge the interval between visits to the same part of the screen. Long persistence reduces flicker but leaves a trail behind moving objects.

Two sets of coils around the neck of the tube form the deflection yoke. Their magnetic fields steer the beam. A horizontal sweep carries the spot across the screen while a much slower vertical sweep moves it downward. Together they trace a **raster**, a succession of closely spaced, nearly horizontal lines. During the rapid return at the end of each sweep, called retrace or flyback, the beam should be dark.

![An electron gun, deflection coils and three possible paths to the phosphor screen](https://raw.githubusercontent.com/wiki/drhelius/Geardox/pc-hardware/figures/crt.svg)

*Figure 19.1. One beam at three stages of the vertical sweep. The horizontal motion takes place across the width of the screen, out of the plane of this drawing.*

A color tube directs three beams toward groups of red, green, and blue phosphors. In a shadow-mask tube the beams approach the holes in a metal sheet at different angles. A hole allows each beam to illuminate its intended color. The beams must converge closely enough that the three components of a white line appear together. A convergence error produces colored fringes even when the adapter sends three identical signals.

The adapter divides a line into time slots. One period of its **dot clock** advances the output by one slot. A picture element, or pixel, may occupy one or several slots. The phosphor pattern has its own physical pitch. There is no requirement that each stored pixel line up with one phosphor group. A short pulse also passes through a video amplifier of finite bandwidth. A monitor can lock to the timing of a high-resolution signal and still blur fine vertical stripes.

## Accounting for the entire sweep

The adapter sends synchronization pulses to give the monitor a stable reference for each sweep. Horizontal sync marks the line rhythm. Vertical sync marks the frame rhythm in a progressive display, where every frame contains a complete set of lines. An interlaced display instead draws alternating sets of lines in successive fields. The half-line offset in the timing of the second field places its lines between those of the first. A rate of 60 fields per second then provides only 30 complete frames per second.

Consider a progressive 640 × 480 signal with a 25.175 MHz dot clock. The following timing uses negative sync pulses. The front porch is the interval from the end of the picture to the sync pulse. The back porch runs from the end of the pulse to the next picture. The widths in the drawing are schematic.

```text
dot number     0                         640    656         752    800
               |                          |      |           |      |
video          |======== picture =========| front|   sync    | back |====
HSYNC#         ----------------------------------+           +-----------
                                                 +-----------+
               |<--------- 640 ---------->|<-16->|<--- 96 -->|<-48->|

line number    0                         480    490         492    525
               |                          |      |           |      |
frame          |===== picture lines ======| front|   sync    | back |====
VSYNC#         ----------------------------------+           +-----------
                                                 +-----------+
               |<--------- 480 ---------->|<-10->|<--- 2 --->|<-33->|
```

*Figure 19.2. A line counter advances once per complete horizontal period, including the lines occupied by vertical sync.*

Count all the slots, including the ones outside the picture.

```text
dot period       1 / 25,175,000              = 39.72 ns
line period      800 / 25,175,000            = 31.78 µs
line frequency   25,175,000 / 800            = 31,468.75 Hz
frame period     800 × 525 / 25,175,000      = 16.68 ms
frame frequency  31,468.75 / 525             = 59.94 Hz
```

A timing measurement makes the distinctions clear. The picture occupies about 25.42 µs of each active line. The horizontal sync pulse lasts 3.81 µs. Vertical sync lasts just two lines, or about 63.56 µs. The full interval outside the 480 picture lines lasts 45 lines, or 1.43 ms. A program that detects the start of vertical sync has already missed ten of those lines.

The controller can distinguish three kinds of output. Inside the picture it selects data from display memory. Around the picture it can generate a border of a programmed color. During **blanking** it suppresses the video to let the spot return invisibly. A timing table may group the border and blanking together when it gives porch widths. Separate controller registers can still adjust them independently. A black picture, a black border, and blanking can look identical on the video pins.

## How a controller counts characters

Many early PC adapters use a 6845 CRT controller. It counts **character clocks**, each long enough for the surrounding logic to deliver a group of dots. It also supplies a memory address and a raster address. In text mode the memory address identifies a character cell. The raster address identifies the line within that cell.

```text
                                      cell code
character clock -> 6845 -> address -> display RAM ----> character ROM
                     |                    |                  |
                     +-- raster address --|------------------+
                     |                    | attribute        | glyph row
                     |                    v                  v
                     |                 color logic <--- shift register <- dot clock
                     |                    |
                     +-- display enable ->+----> video
                     +-- sync -----------------> monitor timing
```

*Figure 19.3. A parallel fetch supplies a row of dots. The shift register presents them one at a time.*

For a character eight lines high, the controller scans the same row of cells eight times before moving to the next row. Each pass selects another byte of the character pattern, or glyph. The attribute selects the appearance of the foreground and background. A cursor can be generated by comparing the current address with a cursor address and checking the raster number against a start and end line.

The 6845 also counts through positions outside the picture. On a Color/Graphics Adapter (CGA) in 80-column text, horizontal total register R0 holds 71h. Counting from zero through 71h takes 114 character clocks. R1 holds 50h, giving 80 displayed characters. The clock comes from the same nominal 14.31818 MHz crystal frequency used elsewhere in the early PC.

```text
14.31818 MHz -- divide by 8 --> 1.78977 MHz character clock
                                      |
                                divide by 114
                                      |
                                 15.700 kHz line rate
                                      |
                                divide by 262
                                      |
                                  59.92 Hz frame rate
```

*Figure 19.4. CGA text timing. The horizontal counter runs through 912 dot positions to display 640 dots.*

To reach these registers on CGA, write the register number to port 3D4h and its value to 3D5h. For example, the pair of writes 01h to 3D4h and 50h to 3D5h selects R1 and sets the displayed width to 80 character times. These writes set a count. The adapter then repeats it for every line without another port access.

The frame height comes from three registers. R4 contains the last character row number, R9 the last raster number in a row, and R5 a final adjustment in whole lines. With R4 = 1Fh, R9 = 07h and R5 = 06h, the controller scans 32 × 8 + 6 = 262 lines. R6 = 19h displays just 25 rows, or 200 lines. Changing the character height alone will therefore change the frame rate unless the other counts are adjusted too.

## Monochrome text and Hercules graphics

The Monochrome Display Adapter (MDA) devotes 4 KiB at B0000h to text. A screen of 80 × 25 cells consumes 4,000 bytes. Each cell has a character byte followed by an attribute byte. A write of 41h and 07h to the first two locations produces a normal letter A. The monochrome attribute logic supports effects such as bright text, underline, reverse video, and blinking.

The character box is nine dots wide and fourteen lines high, giving 720 × 350 visible dot positions. A horizontal rate near 18.43 kHz and a frame rate near 50 Hz suit a monitor with a high-persistence green phosphor. The monitor receives digital video and intensity signals. An arbitrary pattern of dots cannot be drawn by writing the character cells. The character generator determines which shapes are available.

The Hercules Graphics Card retains this text interface and adds a 720 × 348 bitmap. One bit controls one pixel, with the most significant bit on the left. A line takes 90 bytes. Groups of four consecutive lines are distributed across four 8 KiB banks. The raster number within a group selects the bank.

```text
bank base     lines in increasing address order
0000h         0, 4, 8, 12, ... 344
2000h         1, 5, 9, 13, ... 345
4000h         2, 6, 10, 14, ... 346
6000h         3, 7, 11, 15, ... 347

offset = (y mod 4) × 2000h + floor(y / 4) × 90 + floor(x / 8)
mask   = 80h shifted right by (x mod 8)
```

At (17, 7) the bank is 6000h, the line within the bank begins 90 bytes later, and the pixel is in byte 2, counting from zero. Set bit 6 at offset 605Ch to light it. Each bank uses 87 × 90 = 7,830 bytes, leaving a gap of 362 bytes. Copying a linear block of 31,320 bytes into the start of the page would place some of the image in those gaps.

A second 32 KiB page can occupy B8000h. The configuration register at 3BFh controls permission to use graphics and the second page. The mode register at 3B8h includes the graphics and page selections. Disabling the second page leaves B8000h available for a separate color adapter. This explains how one PC could display a debugger on a monochrome monitor while a program drove a color display.

## CGA color and composite video

CGA uses 16 KiB beginning at B8000h. In 320 × 200 graphics each byte contains four two-bit pixels. In 640 × 200 graphics each byte contains eight one-bit pixels. Both organizations consume 80 bytes per visible line. Even lines occupy the first 8 KiB and odd lines the second. The 6845 runs with two raster lines per row in these graphics modes. One raster address bit supplies the bank selection.

For 320 × 200 graphics, pixel (13, 5) lies at offset 2000h + 2 × 80 + 3 = 20A3h. The four pixels in that byte occupy bits 7–6, 5–4, 3–2 and 1–0 in screen order. The target is the second pixel. To select color code 2 while preserving its neighbors, clear bits 5–4 and insert 10 in binary.

```text
old byte                 11 01 00 11    D3h
AND with CFh             11 00 00 11    C3h
OR  with 20h             11 10 00 11    E3h
```

In the ordinary 320 × 200 color mode, the low four bits of port 3D9h give code zero its own color. For codes 1, 2 and 3, clearing bit 5 selects green, red and brown. Setting it selects cyan, magenta and white. Bit 4 selects the intensity of those three colors. A change to this register recolors pixels already in memory. The monitor receives four digital signals, red, green, blue and intensity (RGBI). Its circuitry can modify particular combinations, notably by reducing green to turn dark yellow into brown.

CGA also provides a composite output. Brightness, color information and synchronization share a single waveform. A color receiver uses a short burst of a 3.579545 MHz subcarrier as a phase reference. At the high dot rate, four dot periods fit one color cycle. A repeating pattern of four bright and dark dots can therefore put energy right into the color band. Shifting that pattern by one dot changes its phase by a quarter cycle and can change the perceived hue. The line lasts exactly 228 nominal subcarrier periods, so a repeated pattern can give a stable field of color. On a digital RGBI monitor the same bytes produce stripes.

Another artifact arises inside the card. In 80-column text the original CGA must fetch character and attribute pairs rapidly. A processor access during a display fetch can disturb the data sent to the character generator. The resulting brief streaks are called **snow**. The stored text may be entirely correct on the next refresh. Timing writes to gaps in display activity trades processor time for a cleaner picture.

## EGA separates color into planes

The Enhanced Graphics Adapter (EGA) makes a useful change to the organization of color. Imagine four monochrome pictures laid over one another. Each **plane** supplies one bit of a four-bit pixel value. A single address can select a byte in every plane, covering the same eight horizontal positions. Four parallel shift registers can then deliver a complete color index on every dot clock.

A 640 × 350 picture requires 80 × 350 = 28,000 bytes per plane. A base 64 KiB EGA can display four colors at this resolution. An expanded adapter with at least 128 KiB can hold the 112,000 bytes needed for sixteen colors. The sixteen palette entries translate the pixel values into six output bits. An enhanced color monitor in its 350-line mode accepts two bits per primary, giving 64 possible colors. In the 200-line compatibility modes the monitor uses the four RGBI signals.

The enhanced 350-line color timing runs near 21.85 kHz horizontally, compared with about 15.7 kHz for CGA. Matching a monitor to a card requires agreement on sweep rates as well as signal levels and connector wiring. Even a perfectly encoded picture is useless if the monitor cannot follow the line timing.

The planar organization leaves one practical question. How can an eight-bit processor write change just one pixel when that pixel occupies one bit in each of four memory chips? The next chapter follows the hardware that performs this operation on the adapter.

---

[← SCSI, CD-ROM, and removable storage](PC-Hardware-Guide-18) · [Contents](PC-Hardware-Guide) · [VGA from memory access to monitor →](PC-Hardware-Guide-20)
