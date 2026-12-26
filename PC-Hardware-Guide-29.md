# 29. One machine, several deadlines

A program draws a moving pointer over a scrolling picture and plays a continuous stereo recording. It reads more data from disk whenever a buffer runs low. On one machine the pointer jumps. On another the sound repeats. On a third the picture tears along a moving horizontal line. All three can have the same processor.

We can make useful predictions before knowing the execution time of a single instruction. The input, output and storage devices have their own clocks. First work out how long each device can wait. Then follow the traffic to find out which devices have to wait together.

## Begin at the screen

Use the progressive 640 × 480 timing from Chapter 19. The adapter sends one dot every 39.72 ns and completes a frame in about 16.68 ms. Choose an SVGA adapter that supports this timing in a packed mode with one byte per pixel, a 640-byte pitch and enough local memory for two complete images.

The visible part of one line takes 25.42 µs. During that interval the display logic needs 25.175 million visible bytes per second. It can fetch several together into a queue and shift them out one at a time. Including the time outside the active picture, the average is about 18.41 MB/s. Both figures matter. A small display FIFO may empty during a line even if memory supplies the right number of bytes over a whole frame.

Two images take 614,400 bytes. A 512 KiB card would be short by 90,112 bytes. A 1 MiB card has room if the chosen mode and start-address registers expose both images. A padded pitch of 1,024 bytes instead requires 983,040 bytes for the pair. A mode number and a memory capacity alone cannot establish that page flipping will work.

### Copy or flip?

If the CPU sends a whole packed image every refresh, it must deliver about 18.41 MB/s to the card. Even granting perfect three-clock ISA word writes at 8⅓ MHz, the limit is 5.56 MB/s. A single upload would take 55.296 ms before instruction overhead. No improvement to the arithmetic in the drawing routine can make this path deliver sixty full images per second.

A VLB path delivering a doubleword every two 33⅓ MHz clocks would carry 66⅔ MB/s under those assumptions. Transferring 307,200 bytes would take 4.608 ms. That fits in one refresh. Does it fit between the last visible line and the next picture?

The 45 lines outside the image occupy only `45 × 800 / 25,175,000 = 1.430 ms`. Starting at vertical sync leaves 35 lines, about 1.112 ms. Even an ideal 32-bit PCI stream at 33⅓ MHz would need 2.304 ms for the whole picture. The copy and scanout must overlap. That alone need not cause tearing. A steady top-to-bottom copy that starts ahead of the scan and stays ahead can produce a clean picture. A pause for another bus master can let the scan catch up. A bottom-to-top copy can leave the top of the screen showing the old image while the bottom already shows the new one.

With two pages, leave the current page alone. Finish drawing the second page and arrange for the adapter to adopt the new start address at a defined display boundary. A **page flip** changes the source of the scan. The memory traffic for drawing can be distributed across the preceding frame. If drawing finishes late, retaining the old page for another refresh avoids a split picture at the cost of a repeated frame. The actual register sampling point is a property of the adapter.

### Moving only what changed

Consider a 16 × 16 pointer. Its image occupies 256 bytes. Restoring the old rectangle from a background copy in system memory and sending the new rectangle takes at most 512 bytes of writes per move if the new pixels have already been composed. At sixty moves per second that is only 30,720 bytes/s. The memory traffic for saving a new background by reading the card can cost much more per byte. Keeping a system-memory copy avoids that slow read path.

A hardware cursor removes even those routine image writes. A small store holds a pattern and mask. As the display scans, a position comparator selects when to combine cursor pixels with the stream. Moving the pointer may require only a pair of register updates. The frame buffer can remain unchanged while the user sees movement.

## Put a second clock underneath

Now use the stereo ring from Chapter 22. At 44,100 sample frames per second, each four-byte frame consumes 22.676 µs of playing time. The 8 KiB ring lasts 46.44 ms. Each half becomes free every other block interrupt and must be ready again 23.22 ms after it is released.

![One timeline comparing screen refreshes, audio block changes and a delayed refill](https://raw.githubusercontent.com/wiki/drhelius/Geardox/pc-hardware/figures/deadlines.svg)

*Figure 29.1. The clocks start together for the drawing. A delayed refill of A finishes before A is needed again. The next block boundary has already moved relative to the picture.*

Suppose a program refills sound only on display boundaries. The first release at 23.22 ms waits until about 33.37 ms, leaving 13.07 ms. The second release at 46.44 ms waits until about 50.05 ms, leaving 19.61 ms. The difference is normal. The two clocks have no fixed phase relationship. Eventually a release can occur just after a display boundary. The worst wait then approaches 16.68 ms and leaves only 6.54 ms for all remaining work.

Try an 8 ms mixing job with the two clocks starting together as drawn. Even with no other delays, the eighteenth release at 417.96 ms must wait for the display boundary at 433.76 ms. The mixer finishes at 441.76 ms. Playback needs that half at 441.18 ms, so the refill is late by 0.58 ms. The first seventeen refills all met their deadlines.

A separate service path can begin work when a buffer actually becomes free. A short handler can record which half is free and arrange for a routine with a bounded delay to fill it. The system needs a bound on the delay as well as a fast average mixer.

### Follow one sample through memory

At the beginning of half B the byte address is 25000h. Word DMA channel 5 has page 02h and current word address 2800h. The controller builds `20000h + 2 × 2800h = 25000h`. The first memory word is the left channel and the second is the right. After the two word transfers the word address has advanced to 2802h. Four bytes have left RAM. A small card FIFO can hold them while the converter finishes earlier samples.

At a hypothetical 1.2 µs per word the bus would spend about `88,200 × 1.2 µs = 105.84 ms` per second doing sound transfers. That is roughly 10.6 percent occupancy before extra grant costs. A board can sustain this average and still starve the converter if a single long grant elsewhere blocks the next few requests. Conversely, late software can leave stale samples in memory while DMA timing remains perfect.

## Let the disk run

Give the program two 64 KiB staging buffers in system RAM. Each holds about 371.5 ms of this uncompressed stream. The mixer reads one while the disk fills the other. If the program starts the disk read when 16 KiB remain in the current buffer, it has about 92.9 ms before the mixer needs the next buffer, assuming steady consumption. A 5 MB/s sequential transfer of 64 KiB takes about 13.11 ms once data begins to flow. That leaves about 79.8 ms for a seek, rotational delay, retries and bus contention. A mixer that fetches its input in blocks needs to allow for the next block request arriving earlier than the steady-rate estimate.

The 3½-inch 1.44M floppy format from Chapter 16 delivers at best 46,080 payload bytes/s under the idealized track assumptions there. This is less than a third of the 176,400 bytes/s required. Increasing the staging buffer can delay failure. No finite buffer can keep this particular continuous stream running indefinitely from that drive.

A PCI disk master writes into main memory. In parallel the CPU may read source samples, generate an image and send writes to the display adapter. A simplified resource inventory helps locate the actual conflict.

| Operation | Host memory system | PCI | ISA | Local device storage |
| --- | --- | --- | --- | --- |
| PCI disk read into RAM | Writes and snoops | Disk master | — | Drive buffer drains |
| CPU mixes a sound block | Reads and writes, some cached | — | — | — |
| AT DMA plays a sound word on a PCI-to-ISA board | Read and possible snoop | Bridge path to memory | DMA transfer | Sound FIFO fills |
| CPU uploads a rectangle to a PCI card | Source reads if required | Posted or direct writes | — | Video memory changes |
| Monitor scans a local frame | — | — | — | Video memory reads |

The last row explains why the beam can continue steadily during a slow disk operation. The display fetches use local memory. They can still compete with incoming PCI writes at the graphics controller's own memory arbiter.

## Work backward from a symptom

### The pointer moves in bursts

Find the first place that loses the timing of the movement. A mechanical mouse can accumulate motion between reports. A serial transmitter then needs a whole character time for every byte. For a three-byte report at 1,200 bits/s with seven data bits, one start and one stop, the wire alone takes 22.5 ms. Sixty display refreshes per second cannot produce sixty independent reports per second over that link.

If reports arrive smoothly at the serial pins but the program sees a burst, inspect the receive FIFO, its trigger level, pending interrupt state and the time at which the handler drains it. If the handler records smooth motion and the display jumps, the delay is farther downstream. A trace of screen writes alone cannot distinguish the two cases.

### The same short piece of sound repeats

Separate three possibilities. A card that stops requesting data leaves the DMA count stationary. An unserviced interrupt can leave the count moving while the software's notion of the free half stops advancing. A mixer that misses its deadline can produce normal interrupts and a normal count while the bytes in memory stay unchanged. Compare the count, the device's source status and the contents of the next half in that order. Remember that some reads acknowledge events.

### A picture tears or rolls

A horizontal seam within an otherwise stable picture suggests the displayed data or start address changed during the scan. A whole image rolling vertically points toward the timing of synchronization. A stable picture with repeating wrong stripes can come from an incorrect pitch or bank position. The distinguishing measurement is whether the error follows time within a sweep, an address boundary or the monitor's ability to lock.

## Returning to the keyboard

At the beginning of the book a key arrived while the screen was being drawn. We can now place every part of that observation on a timeline. A keyboard scans contacts under its own clock. A controller holds a byte. The interrupt controller records a request. Further key actions can arrive while that request is pending, and the keyboard and controller have limited space to hold them. A handler transfers the byte to a longer queue. A program changes an image. The display reads the affected location when its counters reach it.

For a response that has just missed the scan of the relevant line, almost a whole frame can pass after the final memory write before the new pixel appears. Faster instructions can shorten the computation. A shorter wait for an interrupt, a better position in a queue or a different display update policy can matter just as much. To explain a PC at clock level, follow the byte all the way to the circuit that uses it.

---

[← New connections on late boards](PC-Hardware-Guide-28) · [Contents](PC-Hardware-Guide) · [Three boards on the bench →](PC-Hardware-Guide-A)
