# 21. Super VGA and graphics acceleration

Consider a desktop at 1024 × 768 with one byte per pixel. The picture alone takes 768 KiB. At 60 frames per second, scanout consumes 47,185,920 bytes of visible data per second. Moving a large window by reading its old pixels through the expansion bus and writing them back elsewhere can cost another two transfers per pixel. Even the fastest processor in the system has to wait for those transfers.

Display adapters attacked this problem in stages. More local storage held larger pictures. Wider memory paths fed the monitor. A block transfer engine moved rectangles within the card. A triangle engine could generate an entire textured surface from a relatively short list of parameters. Each stage changed what the processor had to send over the bus.

## The cost of a larger picture

Super VGA (SVGA) describes a family of enhancements to VGA. An early board might offer 800 × 600 in sixteen colors using planar memory. Another might provide 1024 × 768 with one byte per pixel or 640 × 480 with two bytes per pixel. Their extended register sets could be completely different.

In **packed-pixel** modes, adjacent pixels occupy adjacent fields or bytes in memory. An eight-bit pixel often selects a palette entry. A **direct-color** pixel stores the primary intensities in the pixel itself. A common sixteen-bit organization, RGB565, gives green one more bit than red or blue.

```text
bit        15             11 10                5 4               0
           +----------------+-------------------+-----------------+
RGB565     | R  R  R  R  R  | G  G  G  G  G  G  | B  B  B  B  B  |
           +----------------+-------------------+-----------------+
fields            31                  32                  0
word       (31 × 2048) + (32 × 32) + 0 = FC00h
x86 bytes  00h at the lower address, FCh at the higher address
```

*Figure 21.1. Component positions describe the numeric value of the word. Byte order determines how that word appears on the bus.*

The pitch can exceed the number of visible bytes in a row. At 640 × 480 with three bytes per pixel, a visible row occupies 1,920 bytes. A controller may use a pitch of 2,048 bytes to simplify address generation. The 128 unused bytes per row add 61,440 bytes to a full allocation of 480 rows. The start of pixel (10, 2) is then 2 × 2,048 + 10 × 3 = 4,126 bytes from the origin. A routine using the visible row size would be 256 bytes early by the third line.

Capacity and bandwidth impose separate limits. At a 65 MHz dot clock, a sixteen-bit display consumes 130 MB/s during active pixels. Here MB/s counts millions of bytes per second. A 32-bit memory path transferring one doubleword per clock at 40 MHz has an ideal rate of 160 MB/s. Page changes, refresh and bus direction changes reduce the usable rate. Very little may remain for drawing during active video.

A short first-in, first-out buffer (FIFO) lets the memory controller fetch bursts ahead of the display. Suppose the FIFO holds 128 bytes at the instant another client takes the memory bus. At 130 MB/s those bytes last only 0.985 µs. A request for refill must occur early enough to cover arbitration and memory latency. This is why a display controller can give its fetches priority over a much longer drawing operation. Some boards use dual-ported video RAM with a serial output register. A row transfer fills the register and the serial port shifts out the image while the random-access port handles other work.

## Discovering a mode through VBE

The Video Electronics Standards Association (VESA) defined a firmware interface called the VESA BIOS Extensions (VBE). These services give software a common way to discover modes and reach their display memory. An application can use these services without knowing how each card programs its clock generator or extends the VGA counters.

The following sequence uses INT 10h. Check for AX = 004Fh after each call. Checking AL alone would miss a failure reported in AH.

1. Reserve 512 bytes, place the four characters `VBE2` at the beginning, and pass the buffer in ES:DI with AX = 4F00h. Check for the returned signature `VESA` and inspect the version. An older BIOS may supply only the original information.
2. Follow the far pointer at offset 0Eh in that buffer. It points to a list of sixteen-bit mode numbers terminated by FFFFh. Keep the buffer intact while following its pointers. Some implementations build the list inside it.
3. For each candidate, call AX = 4F01h with CX holding the mode number and ES:DI pointing to a separate 256-byte mode information block. Check ModeAttributes bit 0 for current hardware support and bit 4 for graphics. Inspect resolution, memory model, bits per pixel and pitch.
4. Choose a supported access method. For a linear frame buffer on VBE 2.0 or later, require ModeAttributes bit 7 and set bit 14 of the mode number in BX. For a banked mode, check the window attributes and leave bit 14 clear. Set the mode with AX = 4F02h.

A mode number alone cannot describe every board. Even two direct-color modes occupying two bytes per pixel may place green in different fields. The mode block supplies component widths and positions. VBE 3.0 has separate linear-mode fields for pitch, color layout and page count. Use the fields appropriate to the selected access method. An image page count of one means one additional image beyond the visible page.

### Moving a window over memory

With **bank switching**, a small processor window exposes a movable part of a larger memory. The mode block gives its segment, size, read and write permissions, and **granularity**, the smallest step by which its base can move. Window A may be writable while a different window must be used for reads.

Suppose a writable 64 KiB window at segment A000h moves in 4 KiB steps. A call to 4F05h with BH = 0, BL = 0 and DX = 1 places the base of window A at video offset 4,096. If the window previously began at zero, it has moved only 4 KiB. It overlaps most of its old contents. To place the window just beyond bank 0, use DX = 16. The bank number is an absolute position.

```text
video offset     00000h   01000h                    10000h   11000h
                 |        |                         |        |
bank 0           [----------------------------------)
bank 1                    [----------------------------------)
bank 16                                             [-----------------...
```

*Figure 21.2. A bank number measures the position in granularity units. The right edge of each interval is excluded.*

Consider an eight-pixel span in a packed 24-bit mode starting at video offset FFFFh. Even the first pixel crosses the boundary of bank 0. A byte-copy routine can send one byte, select bank 16, then send the remaining 23 bytes at window offset zero. Another solution is to select bank 15 first. It begins at F000h, so the complete span fits starting at window offset 0FFFh. The ability to overlap windows can save a BIOS call and avoid splitting a pixel.

### Linear access and display start

In a linear mode, PhysBasePtr gives a physical bus address. A protected-mode program typically asks its operating system or DOS protected-mode host to map the range into its address space. The pointer used by the program comes from this mapping. Feeding the physical address directly to a paged application can reach unrelated memory.

Function 4F06h can request a logical scan-line length. The returned pitch is the one the card can actually produce. Function 4F07h can place the visible origin at a selected pixel and line. With two full 800 × 600 pages stacked vertically at a pitch of 1,664 bytes, the second begins 998,400 bytes after the first. Its display coordinates are (0, 600). A supported retrace-synchronized change lets software present this second page without copying it. The two pages occupy 1,996,800 bytes, just under 2 MiB. Increasing the pitch to 1,792 would raise that requirement to 2,150,400 bytes and lose the second page.

## Moving a rectangle on the card

A **bit block transfer** (BitBLT) engine has source and destination address counters, row pitches, width and height counters, and logic to combine incoming data with the old destination. A Boolean combination such as source XOR destination is a **raster operation** (ROP).

```text
source address ----> read source -------+
                                        v
pattern or fill --------------------> selector
                                        |
                                        v
destination address -> read old -----> ROP ------> write destination
         ^                                           |
         |                                           |
         +-------- width, height, pitch, direction ---+
```

*Figure 21.3. A copy can omit the old destination read. A logical operation that needs the previous pixel must obtain it before writing.*

Moving a rectangle down one row exposes a subtlety. If the engine copies the top row first, it destroys the source for the next row. After a few iterations the whole rectangle contains copies of the first row. The remedy is to start at the bottom. A number of engines have a single direction bit that reverses both axes together.

For a concrete example take a Cirrus Logic CL-GD5428 in eight-bit packed mode with a 1,024-byte pitch. Move a 100 × 10 rectangle from (20, 40) to (20, 41). The last source pixel is (119, 49) at offset C477h. The last destination pixel is (119, 50) at C877h. With the extended registers enabled and the engine idle, the driver writes the following graphics controller registers. Multi-byte quantities occupy successive registers, low byte first.

```text
registers    bytes        meaning
20h–21h      63 00        100 bytes minus one
22h–23h      09 00        10 lines minus one
24h–25h      00 04        destination pitch
26h–27h      00 04        source pitch
28h–2Ah      77 C8 00     destination last byte
2Ch–2Eh      77 C4 00     source last byte
30h          01           decrement both addresses
32h          0D           copy source
31h          02           start
```

The first row of the transfer runs from right to left. The next starts at source C077h, one pitch lower in memory and one line higher on the screen. The engine subtracts the pitch from the previous row's starting address. Subtracting it from the already decremented working pointer would move every row an extra 100 bytes to the left.

The processor can work in system RAM while the transfer proceeds. For this chip and display-to-display operation it must wait for bit 0 of register 31h to clear before touching display memory or reprogramming the transfer registers. Acceptance of the start write proves only that the command has been issued.

**Color expansion** provides a different saving. A monochrome font stored as one bit per dot can supply either a foreground or background color at each destination. With transparent expansion the zero bits leave the picture untouched. A 16 × 16 glyph takes 32 source bytes and can cover 512 bytes of a sixteen-bit destination. Reusing the same glyph on the card avoids sending even those 32 bytes every time.

## From rectangles to triangles

A rectangle copy presupposes an image of the right size and shape. A wall in a three-dimensional scene becomes a different quadrilateral each time the viewpoint moves. Dividing it into triangles gives a renderer a shape with straight edges and a simple rule for interpolating values across the interior.

The processor transforms the corners into camera coordinates, clips geometry that crosses the viewing boundaries, and projects the surviving vertices onto the screen. A **rasterizer** determines which sample positions fall inside each projected triangle. The candidate at one position is a **fragment**. Its color may still change or it may fail a visibility test.

For an edge from A to B, consider a sample P. The signed quantity

```text
E(P) = (Bx − Ax)(Py − Ay) − (By − Ay)(Px − Ax)
```

is zero on the edge and changes sign across it. Moving one pixel right subtracts By − Ay. Moving one line down adds Bx − Ax for downward-increasing screen coordinates. After the first evaluation, simple additions suffice. The three edges together delimit the triangle. A consistent rule for samples exactly on a shared edge gives them to just one triangle. A gap produces a crack, while drawing the same translucent edge twice produces a dark or bright seam.

An interpolated parameter also advances by additions. Take A = (10, 10), B = (50, 10) and C = (10, 30) with red values 40, 120 and 60. Red increases by 80 over 40 horizontal pixels and by 20 over 20 vertical pixels.

```text
R(x,y) = 40 + 2(x − 10) + 1(y − 10)
R(20,15) = 65
```

This is the value at the stated coordinate. If samples are taken at half-integer centers, the value at (20.5, 15.5) is 66.5. Specifying the sampling point prevents a half-pixel discrepancy between the edge equations and the color interpolation.

![Rising red intensity across a right triangle sampled on a grid](https://raw.githubusercontent.com/wiki/drhelius/Geardox/pc-hardware/figures/triangle.svg)

*Figure 21.4. Moving from A to P adds twenty red units horizontally and five vertically. The grid shows integer sample positions, including the boundary for illustration.*

## Voodoo Graphics

The original Voodoo Graphics board, also called SST-1, provides a useful example of the division of work in a Pentium PC. A separate VGA card supplies the normal desktop. Its analog output reaches the 3D board through a short pass-through cable. The board selects that signal or its own display output for the monitor. The two cards do not have to copy complete frames between their memories.

```text
                                 +---- texture memory
                                 |
processor --- PCI ---+       texture unit (TREX)
                     |           ^        |
                     v           |        v
                frame buffer interface (FBI) <----> color and depth memory
                     |
                     v
                 video DAC ------+
                                 v
VGA analog output -----------> switch -----------> monitor
```

*Figure 21.5. The frame buffer interface handles the PCI transactions and display timing. Texture reads have an independent memory path.*

On a common 4 MiB board, 2 MiB belong to the frame buffer interface and 2 MiB to the texture unit. The front color buffer supplies scanout. The back color buffer receives drawing. An auxiliary buffer can hold depth. At 640 × 480 with sixteen bits per buffer element, these three arrays use 3 × 614,400 = 1,843,200 bytes before any extra alignment. At 800 × 600 the same calculation gives 2,880,000 bytes. Unused texture memory cannot cover this shortage. Giving up the depth buffer changes what fits and how the application must handle visibility.

### Submitting a triangle

The processor calculates the starting parameters and their horizontal and vertical rates of change. It sorts vertices by increasing screen y and supplies the orientation sign of the sorted triangle with the draw command. A zero-area triangle has no interior and cannot supply well-defined gradients. Reject it before dividing by its area.

The board occupies a 16 MiB region in PCI memory space. Offsets below 400000h access registers and their aliases, 400000h through 7FFFFFh address the linear frame buffer interface, and the upper 8 MiB serve texture downloads. These are access regions. Their lengths do not measure installed RAM.

Here is part of the register stream for the red triangle above, with the normal register layout. Register writes are aligned 32-bit transfers. Fixed-point vertex coordinates have four fractional bits, so 10 is encoded as 160. Color values and their gradients have twelve fractional bits.

```text
offset   register       value        decoded
008h     vertexAx       000000A0h    10
00Ch     vertexAy       000000A0h    10
010h     vertexBx       00000320h    50
014h     vertexBy       000000A0h    10
018h     vertexCx       000000A0h    10
01Ch     vertexCy       000001E0h    30
020h     startR         00028000h    40
040h     dRdX           00002000h     2
060h     dRdY           00001000h     1
080h     triangleCMD    00000000h    positive orientation, launch
```

The example assumes the other parameters, clip rectangle, buffer masks and color controls are already set. The determinant is 40 × 20 − 0 × 0 = 800, twice the signed area. Only its sign matters to the command, so bit 31 is clear. The sign must agree with the order of the submitted vertices. An incorrect sign can leave this engine drawing indefinitely. A second register range accepts floating-point inputs that the hardware converts internally. The host still supplies the gradients. A fast floating-point unit can therefore improve triangle throughput even when every pixel is drawn by the card.

### Looking up a texture

A texture is an array of color samples called **texels**. Suppose two points on a receding surface have texture coordinates s = 0 and s = 100. Their projection divisors w are 1 and 4. Straight interpolation of s halfway across the screen would give 50. That midpoint on the screen lies closer to the near end in surface coordinates.

The host instead supplies s/w, t/w and 1/w, where t is the other texture coordinate. Each varies linearly over the projected triangle. At the screen midpoint the texture unit obtains

```text
s/w = (0 + 25) / 2      = 12.5
1/w = (1 + 0.25) / 2    = 0.625
s   = 12.5 / 0.625      = 20
```

Dividing per pixel keeps the pattern attached to the surface as the camera moves. A nearest-sample lookup then picks one texel. Bilinear filtering mixes four neighbors. At a point one quarter of a texel to the right and halfway down a cell, the four weights are 3/8, 1/8, 3/8 and 1/8.

Farther away, one pixel may cover dozens of texels. Four neighboring samples from the original texture then represent too small an area. A **mipmap** stores successively smaller, filtered copies, each half the previous width and height. A footprint around four texels wide suggests using the level two steps down. A square 256 × 256 texture with all levels down to 1 × 1 contains 87,381 texels, about one third more than the base alone. Trilinear filtering blends samples from two neighboring levels to soften the transitions. The single-texture-unit SST-1 requires two passes for this operation.

### Deciding what reaches the monitor

The card can combine a texture sample with the interpolated color, blend toward a fog color with distance, and mix the result with the old pixel. For ordinary source-alpha blending with opacity 0.25, a source red of 200 over a destination red of 40 gives 0.25 × 200 + 0.75 × 40 = 80. The destination read makes this more expensive than an opaque write.

A depth comparison can reject a fragment behind a previously drawn surface. With smaller values defined as nearer, an incoming depth of 300 passes against 500 and can replace it. A later depth of 400 then fails. Translucent surfaces need extra care. If the first translucent layer writes depth, a later layer behind it may be rejected even though it should contribute through the first. A common sequence draws opaque surfaces with depth writes, then translucent ones from far to near with depth testing retained and depth writes disabled.

The board reduces the computed color to RGB565 for storage. Ordered dithering varies the rounding threshold over a small repeating screen pattern. Adjacent pixels can then express an intermediate average intensity that a single pixel cannot store. This trades visible bands in a gradient for a fine texture.

Finally a write to swapbufferCMD at offset 128h requests a buffer exchange. A value of 1 enables vertical synchronization with a zero interval field. An unsynchronized exchange can reveal part of one frame above part of the next, an artifact called **tearing**. Three events are now distinct. The processor has submitted the drawing, the hardware has completed the image, and the monitor has begun to scan it. Measuring any one of these alone gives an incomplete picture of the time from an input event to a visible response.

---

[← VGA from memory access to monitor](PC-Hardware-Guide-20) · [Contents](PC-Hardware-Guide) · [From the PC speaker to stereo digital audio →](PC-Hardware-Guide-22)
