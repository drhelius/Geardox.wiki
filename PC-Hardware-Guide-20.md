# 20. VGA from memory access to monitor

A program in BIOS mode 13h writes one byte to A0000h and changes the color of the upper left pixel. In mode 12h a byte written to the very same address can change eight pixels at once. In both cases a standard Video Graphics Array (VGA) has four planes of 64 KiB each. The difference lies in the circuits between the processor and memory, and in a second set of circuits between memory and the monitor.

## Two paths through the adapter

Call the processor side the **host interface**. It accepts memory and port cycles whenever software issues them. The other side performs **scanout**, the repeated reading and conversion of a stored picture to meet the monitor timing. A sequencer schedules memory activity and controls the way parallel data is shifted out. An internal memory cycle can fetch a byte from each of four planes in parallel.

```text
processor address ---> window and plane selection --------------------+
                                                                      |
processor data <-----> graphics controller <----> four read latches   |
                                |                     ^               v
                                +-----------------> video RAM <--- address mux
                                                      |               ^
                                                display fetch         |
                                                      v               |
dot clock ---> sequencer ----------------------> shift logic         CRTC
                   |                                  |               |
                   +---- character clock -------------|---------------+
                                                      v
                                             attribute controller
                                                      |
                                                palette RAM
                                                      |
                                             three converters ---> RGB
```

*Figure 20.1. The memory address multiplexer selects a host or display address. Display fetches have their own storage and leave the host read latches intact.*

The address multiplexer, labeled mux, selects which side gets to address video RAM. The CRT controller (CRTC) supplies display addresses and timing. The graphics controller steers host data and controls how display data is interpreted. The attribute controller combines pixel values with palette and display controls. Finally, a digital-to-analog converter (DAC) for each primary drives the monitor.

Most controls are indexed. To change one, write its number to an index port and then its value to a data port. These two writes constitute one operation from the driver's point of view. If an interrupt handler changes the same index between them, the second write reaches the wrong register.

| Block | Index port | Data port | Examples |
| --- | --- | --- | --- |
| Sequencer | 3C4h | 3C5h | Map Mask 02h, Memory Mode 04h |
| Graphics controller | 3CEh | 3CFh | Graphics Mode 05h, Bit Mask 08h |
| Color CRTC | 3D4h | 3D5h | Start Address 0Ch and 0Dh, Offset 13h |
| Monochrome CRTC | 3B4h | 3B5h | Same registers at alternate ports |
| Attribute controller | 3C0h | 3C0h write, 3C1h read | Palette 00h through 0Fh, Mode Control 10h |

Bit 0 of Miscellaneous Output, written at 3C2h and read at 3CCh, selects the CRTC port group. A one selects the color ports. The same choice locates Input Status 1 at 3DAh or 3BAh. A read of this status register has a side effect that matters even if the program discards the value.

## What a processor address selects

Bits 3–2 of graphics register 06h select a window in the processor's physical address space. The four choices are 128 KiB at A0000h, 64 KiB at A0000h, 32 KiB at B0000h and 32 KiB at B8000h. The window determines which bus cycles reach the adapter. The addressing controls determine what those cycles reach inside it.

In planar graphics with sequential addressing, one host offset selects the same offset in all four planes. Sequencer register 02h, the **Map Mask**, has one write enable per plane. A mask of 05h enables planes 0 and 2. A mask of 0Fh enables all four.

In ordinary text mode, odd/even addressing directs the even character bytes and odd attribute bytes into separate planes. At cell 10, counting from zero, host offsets 20 and 21 reach the character in plane 0 and the attribute in plane 1. Plane 2 holds the font. To upload a font, software temporarily selects plane 2, arranges sequential access, writes the patterns and restores text addressing. A glyph occupies a 32-byte slot even when the display uses only sixteen rows. In a font starting at offset zero, the top row of character 41h is at 41h × 32 = 0820h.

In **chain-4** addressing, the two low bits of the host offset select a plane. In the standard 256-color mode the byte sequence seen by software can be pictured as follows.

```text
host offset       0    1    2    3       4    5    6    7
plane             0    1    2    3       0    1    2    3
group             0    0    0    0       1    1    1    1
visible pixel     0    1    2    3       4    5    6    7
```

*Figure 20.2. Consecutive mode 13h pixels visit all four planes. A group is four adjacent pixels in the logical image.*

Mode 13h presents 320 × 200 = 64,000 bytes. Pixel (13, 41) is at host offset 41 × 320 + 13 = 334Dh. Its low bits select plane 1. The 64 KiB window has only 1,536 bytes left beyond the image even though the board contains 256 KiB. Changing how the display addresses advance and unchaining the host interface will make the extra storage useful.

## Reading eight colors at a time

Consider mode 12h, a 640 × 480 display with four bits per pixel. Each plane contributes 80 bytes per line. A host read from offset 1951h selects byte 1 of line 81, covering pixels 8 through 15. The adapter loads all four bytes into **latches**, registers that hold their values until another host read replaces them.

In read mode 0, graphics register 04h selects which latch reaches the processor in sequential addressing. In read mode 1, the processor receives eight comparison results, one per pixel. Bit 3 of graphics register 05h selects the read mode independently of the write mode.

```text
screen x             8  9 10 11 12 13 14 15
plane 3    04h       0  0  0  0  0  1  0  0
plane 2    ACh       1  0  1  0  1  1  0  0
plane 1    28h       0  0  1  0  1  0  0  0
plane 0    C6h       1  1  0  0  0  1  1  0
color index          5  1  6  0  6  D  1  0
match 5    80h       1  0  0  0  0  0  0  0
match low 3 bits
of 5       84h       1  0  0  0  0  1  0  0
```

*Figure 20.3. Reading down a column gives one pixel. Reading across a row gives one memory byte.*

Set Color Compare, graphics register 02h, to 05h. Set Color Don't Care, register 07h, to 0Fh to compare all planes. Despite the register name, a one includes a plane in the comparison. With 07h in this register, plane 3 drops out. Color 0Dh now qualifies along with 05h. This operation can locate the boundary of a filled area without unpacking the eight pixels in software.

![Eight pixels made from four bit planes in mode 12h](https://raw.githubusercontent.com/wiki/drhelius/Geardox/pc-hardware/figures/planes.svg)

*Figure 20.4. The same stored bytes with a sample palette. The two pixels that match the low three bits of index 5 can look quite different.*

## Writing through the latches

The simplest way to understand a masked write is to follow one plane. In the common replacement operation, a one in the effective bit mask selects new data and a zero selects the corresponding latch bit.

```text
new plane byte = (new data AND mask) OR (latch AND complement of mask)
```

The **Bit Mask** in graphics register 08h controls horizontal positions within a byte. The **Map Mask** controls which planes accept the computed result. A plane disabled by the Map Mask receives no write at all. A plane enabled with a zero Bit Mask can receive an entire byte of old latch data. Confusing the two masks can copy a pattern from a completely different part of the screen.

The low two bits of graphics register 05h select four ways to supply the operands.

| Write mode | Source of new data | Useful operation |
| --- | --- | --- |
| 0 | Rotated processor byte or a constant per plane | Patterns, masked pixel writes |
| 1 | Four bytes already in the latches | Aligned screen copies |
| 2 | Low four bits of the processor byte, each repeated eight times | Change the drawing color with each store |
| 3 | Constant per plane, with the rotated processor byte contributing to the mask | Transparent lettering |

In mode 0, graphics register 03h specifies a right rotation of zero to seven positions. For each plane selected by Enable Set/Reset (01h), the matching bit of Set/Reset (00h) replaces the rotated byte with FFh or 00h. The function field in bits 4–3 of register 03h selects replacement, AND, OR or XOR with the latch. This stage precedes the final mask merge. Mode 2 also supports these logical operations.

Suppose the task is to change pixel (13, 81) in Figure 20.3 to color 2. Bit 2 of each byte represents that position. The following trace assumes a standard mode 12h setup with read and write modes zero. Each indexed row expands to two port writes.

```text
operation                  value    effect
3C4h index 02h             0Fh      allow all planes to change
3CEh index 00h             02h      choose drawing color 2
3CEh index 01h             0Fh      use Set/Reset on every plane
3CEh index 03h             00h      replace, no rotation
3CEh index 08h             04h      change only bit 2
read byte at A1951h        --       latch C6h, 28h, ACh, 04h in plane order
write byte at A1951h       00h      store C2h, 2Ch, A8h, 00h
```

The store byte is arbitrary because Set/Reset supplies all four sources. The read is essential. Even when its return value goes unused, it must reach the bus. A compiler can eliminate a discarded ordinary read, so hardware access routines must preserve it. An unrelated video read between these two operations would replace all four latches.

For a transparent glyph in mode 3, leave Set/Reset at the foreground color, select replacement with no rotation, and set Bit Mask to FFh. Read a destination group and write the glyph row, say 3Ch. The rotated processor data AND the Bit Mask gives 00111100 in binary. The four middle pixels receive the foreground color and the outer four retain their latched values. A narrower Bit Mask can clip the glyph at the edge of a window.

Read mode 1 and write mode 3 work particularly well together. Select color 5 for comparison, color 2 for Set/Reset, and enable all four comparisons. Read a group, then write the returned byte directly back. The read both captures the old picture and constructs the replacement mask. Only pixels that held color 5 change to color 2.

Write mode 1 turns the same latches into a four-byte transfer register. Read the source and write the destination. The processor's write data and the Bit Mask play no part. An aligned eight-pixel group moves with one host read and one host write. When the destination overlaps the source at a higher address, work backward so that each source group is read before it is overwritten.

## From stored bits to analog color

In sixteen-color graphics the shifters deliver one bit per plane for each pixel. In text the glyph bit selects foreground or background from the attribute. A nine-dot text cell usually inserts a background dot after the eight glyph dots. With line graphics enabled, characters C0h through DFh can repeat the eighth dot in the ninth position. Horizontal rules then join across adjacent cells.

The resulting four-bit index selects one of sixteen attribute palette registers. Each gives six bits. Color Select supplies the upper two bits of the eight-bit DAC address and can also substitute for palette bits 5 and 4. In 256-color graphics the shifters and attribute controller instead assemble a full eight-bit index from the pixel stream. The pixel mask at 3C6h is ANDed with the index. Its usual value is FFh.

The attribute controller shares one write port between index and data. A flip-flop remembers which is due next. Reading Input Status 1 resets it to the index phase. The following color-mode sequence assigns palette entry 2 the six-bit value 14h.

```text
read   3DAh          select index phase
write  3C0h   02h    index 2, give software access to the palette
write  3C0h   14h    palette data, return to index phase
write  3C0h   20h    restore normal display access
```

An interrupt routine polling 3DAh between the first two writes would turn 14h into an index. A self-contained routine establishes the phase each time it starts a transaction and protects the whole sequence from competing accesses.

The DAC palette contains 256 triples of six-bit red, green and blue components. It offers 262,144 possible colors for each entry. To make entry 14h orange, write 14h to 3C8h and then 3Fh, 20h and 00h to 3C9h. The third component advances the index to 15h. A palette read starts by writing the desired index to 3C7h and reading triples from 3C9h. A full update needs 768 component transfers. Replacing just a few entries during retrace can animate a row of lamps with no picture-memory traffic.

The three analog outputs typically range from black near 0 V to full intensity near 0.7 V into 75 Ω. At full scale each terminated input draws about 9.3 mA. The monitor sees continuously varying voltages synchronized to the sweep. It has no knowledge of the palette index or the memory organization that produced them.

## Counting lines and moving the picture

In an eight-dot 640 × 480 mode, CRTC register 00h = 5Fh means 95 + 5 = 100 character times per line. Register 01h = 4Fh means 79 + 1 = 80 displayed. These different biases matter when reconstructing the timing. The vertical total has a bias of two lines, and the vertical display end has a bias of one.

For example, let register 06h hold 0Bh, register 12h hold DFh and the Overflow register 07h hold 3Eh. Overflow bits 0 and 5 supply bits 8 and 9 of the vertical total. Bits 1 and 6 supply bits 8 and 9 of the display end.

```text
total lines        200h + 0Bh + 2 = 525
displayed lines    100h + DFh + 1 = 480
```

A write to register 07h can therefore affect several boundaries. The vertical retrace end is a smaller comparison. Only the low four line-counter bits are compared with the low nibble of register 11h. If retrace starts at line 490 (1EAh), an end field of 0Ch matches two lines later at 492 (1ECh). Another complication is write protection. Bit 7 of register 11h protects registers 00h through 07h with an exception for the line-compare bit in 07h. A driver changing timing saves the protection state and clears that bit of 11h before programming the protected fields.

The start address in registers 0Ch and 0Dh sets the origin of the display. The Offset register 13h controls the step to the next stored row, or **pitch**. Addressing units depend on the mode. In ordinary planar byte addressing, Offset = 28h gives a step of 2 × 40 = 80 bytes per plane. In 80-column text the same value gives 80 character positions, occupying 160 host bytes. A wider pitch than the visible width permits horizontal scrolling across a larger image.

The original VGA latches the start address at the start of vertical retrace. Bit 3 of Input Status 1 indicates this interval. Waiting first for the bit to clear and then for it to set detects a new leading edge. Writing a new start address after detecting that edge can be too late for the imminent frame. To present a page at that edge, complete both address writes beforehand. A mixture of the new high byte and the old low byte can otherwise become visible for one frame.

A **line compare** can divide the picture into two regions. After the selected scan line the lower region starts fetching at address zero. Its origin stays fixed while the top scrolls. The comparison uses register 18h and high bits in registers 07h and 09h. Horizontal pixel panning provides a fine shift within a fetched group. Attribute Mode Control bit 5 can reset that shift at the split, keeping the lower panel stationary even during fine scrolling.

## Why unchain the planes?

Mode 13h uses two dot periods per color pixel and two output lines per stored row. With 800 dot clocks per line and 449 lines per frame, a 25.175 MHz clock gives about 70.09 Hz. The stored 320 × 200 picture fills a nominal 4 to 3 screen. One logical pixel is then about 5/6 as wide as it is tall. A circle drawn with equal radii in memory looks tall.

A family of unchained 256-color modes, often called Mode X, uses sequential plane addressing and suitable CRTC byte addressing. Adjusted timing can give 320 × 240 with a more nearly square pixel. In that arrangement pixel (13, 41) occupies plane 1 at offset 41 × 80 + 3 = 0CD3h. The host enables that plane with Map Mask 02h. Enabling all four planes and writing a common byte paints four adjacent pixels at once.

Each page uses 80 × 240 = 19,200 bytes per plane. Three pages fit in each 64 KiB plane, starting at offsets 0000h, 4B00h and 9600h. The program can display the first, draw the second and retain a completed third page. Clearing chain-4 alone does not establish this layout. The display fetch addressing, pitch, row repetition and timing must agree with the new organization.

The unchained mode illustrates the central bargain of VGA programming. A convenient linear array makes individual pixels cheap to locate. Direct access to the planes permits parallel writes and several complete pages. Larger displays will demand more storage and faster ways to move it.

---

[← The raster and the first PC display adapters](PC-Hardware-Guide-19) · [Contents](PC-Hardware-Guide) · [Super VGA and graphics acceleration →](PC-Hardware-Guide-21)
