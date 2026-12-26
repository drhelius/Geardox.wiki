# Appendix C. Reading a trace by signal name

The first question to ask about a trace is what counts as an event. A signal can stay asserted across four data transfers. An address can change while a previous request is still in progress. A status read can also clear the condition it reports. Use the rows below to decide where to place the first time marker.

## What counts as one transfer?

| Interface | Find the beginning | Count progress | Look for a delay |
| --- | --- | --- | --- |
| [386DX](PC-Hardware-Guide-06#the-386-bus-one-state-at-a-time) | ADS# with address and status | READY# sampled active at a completion opportunity | Additional T2 states. NA# can invite the next address early. |
| [486](PC-Hardware-Guide-06#the-486-adds-a-burst-handshake) | ADS# starts a bus cycle | RDY# completes a nonburst transfer. BRDY# accepts a burst beat. BLAST# identifies the last required beat. | A period with neither ready input active when the processor could accept data |
| [Pentium](PC-Hardware-Guide-06#the-pentium-transfers-eight-bytes-at-a-time) | ADS# with a new request | BRDY# accepts a data beat. An ordinary full line needs four. | Separate the order of addresses from the order of returning data. |
| [ISA](PC-Hardware-Guide-08#timing-a-channel-access) | Early address and BALE followed by a command | One completed command for each selected byte or word group | IOCHRDY low within a cycle or recovery time between commands |
| [PCI](PC-Hardware-Guide-09#decoding-a-burst-from-the-pins) | FRAME# with address and command | One data phase per rising edge with IRDY# and TRDY# both low | Either end can wait. STOP# can interrupt the planned burst. |
| [Asynchronous DRAM](PC-Hardware-Guide-07#what-happens-inside-dram) | Row valid at RAS# | Column selection with CAS# and the valid-data interval | New row, precharge or refresh |
| [AT DMA](PC-Hardware-Guide-11#the-clock-states) | DREQ then grant and DACK# | One unit per completed command pair | Ownership, address latch and READY waits |
| [PS/2 input](PC-Hardware-Guide-14#two-wires-and-a-clock) | Device clocks a start bit | Host samples device data on falling edges | Host holds clock low or the device waits to transmit |
| [ATA programmed read](PC-Hardware-Guide-17#timing-the-cable) | Data request established for the block | A read strobe for each word at the data register | IORDY extension and recovery between strobes |
| [Parallel SCSI](PC-Hardware-Guide-18#moving-one-byte-and-then-many) | Selected phase and REQ# | Pair requests and acknowledgments under the negotiated timing | Distinguish an asynchronous handshake from several outstanding synchronous requests |
| [VGA](PC-Hardware-Guide-19#accounting-for-the-entire-sweep) | Horizontal or vertical sync edge | Dot periods per line and lines per frame | Displayed image, porch, sync and blanking have different boundaries |

Signals ending in # are active low. A slash inside a name can instead separate two meanings. On the processor bus, M/IO# distinguishes memory from I/O. It is not a request for both operations at once.

## Useful scales

All values below are nominal or use the stated example. A crystal tolerance, a divider setting or a programmed mode can change the result. The period is the time between repetitions of the event in the left column.

| Event | Interval | Derivation |
| --- | ---: | --- |
| One 100 MHz core period | 10 ns | 1 / 100 MHz |
| One 66⅔ MHz host period | 15 ns | 1 / 66⅔ MHz |
| One 33⅓ MHz PCI period | 30 ns | 1 / 33⅓ MHz |
| One dot of the 640 × 480 example | 39.72 ns | 1 / 25.175 MHz |
| One full-speed USB bit | 83.33 ns | 1 / 12 MHz |
| One bit on 10 Mbit/s Ethernet | 100 ns | 1 / 10 MHz |
| One channel period at 8⅓ MHz | 120 ns | 1 / 8⅓ MHz |
| One 4 MHz DMA period | 250 ns | 1 / 4 MHz |
| One PIT input period | 838.1 ns | 12 / 14.31818 MHz |
| One 500 kbit/s floppy data bit | 2 µs | 1 / 500,000 |
| One 44.1 kHz stereo frame | 22.68 µs | 1 / 44,100 |
| One 32,768 Hz oscillator period | 30.52 µs | 1 / 32,768 |
| One line of the 640 × 480 example | 31.78 µs | 800 / 25.175 MHz |
| One MIDI byte on the cable | 320 µs | 10 / 31,250 |
| One RTC event at rate code 6 with the standard divider | 976.56 µs | 1 / 1,024 |
| One USB 1.x frame | 1 ms | 1 / 1,000 |
| One 8N1 serial character at 9,600 bits/s | 1.042 ms | 10 / 9,600 |
| One sector at single-speed CD rate | 13.33 ms | 1 / 75 |
| One 640 × 480 example frame | 16.68 ms | 800 × 525 / 25.175 MHz |
| One default timer tick | 54.93 ms | 65,536 / 1,193,182 |
| One revolution at 300 rpm | 200 ms | 60 / 300 |

## A capture with three possible readings

Suppose a trace shows ADS# once, then four pulses on a ready line. On a 486, BRDY# with BLAST# low only for the last accepted beat can describe one line fill. The same count of pulses on READY# of a 386 would need more context. The 386 has no equivalent four-beat line-fill protocol. Check for additional address strobes, clock phase and which component drives the line.

Suppose a second trace shows a PCI transaction that lasts eight periods. The initiator puts down a read address. There is one turnaround period. Four beats transfer and the remaining two intervals are stalls. On a 32-bit bus, with all lanes enabled, the transaction moves sixteen bytes. At 30 ns per clock the rate over the transaction is `16 / 240 ns = 66.7 MB/s`. Counting eight groups of four bytes would have doubled the result.

Finally suppose a service routine begins 15 µs after a card asserts its request. That is 1,500 core periods at 100 MHz. Some of those periods can belong to a bus grant, some to a higher-priority handler and some to entry through the interrupt gate. To measure the actual handler, mark its entry and the instruction that services the device. To measure response from the device's point of view, start at the request pin and finish at the operation that frees its buffer. Those are both useful numbers. Only the second answers whether the next byte will fit.

## Where to look next

| Observation | First discriminating check | Worked example |
| --- | --- | --- |
| A fast processor gains little on an old board | Compare external clock, cache hits and channel waits | [Three boards on the bench](PC-Hardware-Guide-A) |
| The first interrupt works, then the line stays quiet | Check the device's acknowledgment and both PIC service bits | [Finishing the job](PC-Hardware-Guide-10#finishing-the-job) |
| A block transfers correctly until a fixed address | Check the low counter rollover independently of the page latch | [Seven data channels](PC-Hardware-Guide-11#eight-numbers-seven-data-channels) |
| Only the upper half of RAM is slow | Compare installed capacity with the tag range | [Motherboard cache](PC-Hardware-Guide-07#the-second-level-cache-on-a-motherboard) |
| A received character is correct when polled but never causes an interrupt | Follow UART enables, OUT2 and the PIC mask | [Programming a COM port](PC-Hardware-Guide-15#programming-a-com-port) |
| The disk reports completion but part of the buffer still contains old data | Compare the DMA address, descriptor length and cached copies | [Bus master read](PC-Hardware-Guide-17#a-pci-bus-master-read) and [coherence](PC-Hardware-Guide-07#when-a-card-wants-the-newest-copy) |
| A write changes pixels outside the intended shape | Check the last latch load, plane mask and bit mask | [Writing through the latches](PC-Hardware-Guide-20#writing-through-the-latches) |
| A transferred rectangle breaks at a fixed horizontal boundary | Compare pitch, window size and bank granularity | [Moving a window](PC-Hardware-Guide-21#moving-a-window-over-memory) |
| Sound repeats at a regular interval | Compare the DSP block length, DMA ring and refill times | [Two clocks](PC-Hardware-Guide-29#put-a-second-clock-underneath) |
| A receive queue fills even though interrupts arrive | Check for multiple packets per pending bit and a delayed boundary update | [Receive ring wrap](PC-Hardware-Guide-24#a-receive-packet-across-the-wrap) |
| Two independent counters slow each other down | Check which cache line contains each one | [False sharing](PC-Hardware-Guide-26#independent-variables-in-the-same-line) |

---

[← Ports, interrupt lines and transfer channels](PC-Hardware-Guide-B) · [Contents](PC-Hardware-Guide) · [Subject index →](PC-Hardware-Guide-Index)
