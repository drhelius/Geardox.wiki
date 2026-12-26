# Appendix A. Three boards on the bench

The front panel says *Turbo*. The display beside it changes from one number to another when the button is pressed. Which wire would show the speed change? The answer depends on which system controller sits beside the CPU. The three examples below reconstruct a clock tree and a memory path from the components on a board. Each is one possible configuration. Board makers can choose different straps, memory populations, and peripheral connections.

## A 386SX with an 82C283

Start with a 25 MHz 386SX. Its clock input in normal operation needs 50 MHz. With a 50 MHz CLK2 source, an 82C283 can divide by six to produce an 8⅓ MHz AT clock. A divider of four on that same source would yield 12.5 MHz, well outside the ordinary channel range. The presence of an option in a control register tells us the counter can do the division. It says nothing about the timing margin of the cards.

| Point | Frequency in this example | Period |
| --- | ---: | ---: |
| CLK2 source | 50 MHz | 20 ns |
| Processor in fast mode | 25 MHz | 40 ns |
| ATCLK with division by six | 8⅓ MHz | 120 ns |
| Processor in slow mode | 8⅓ MHz | 120 ns |

The 82C283 accepts configuration indices at port 22h and exchanges the selected byte at 24h. Each data access requires a fresh index write. A read-modify-write sequence therefore needs **two** index writes. To change register 10h, write 10h to 22h, read 24h, modify the byte, write 10h to 22h again, and send the new value to 24h. Bits 5 and 4 of register 10h select the local DRAM read and write waits respectively. A set bit adds one wait in the corresponding direction. At full speed, an aligned doubleword takes two 16-bit reads. One extra wait on each read adds 2 × 40 ns = 80 ns.

With the switch function enabled by bit 1 of register 14h, a low TURBO input selects the AT rate for the processor. Its doubled clock input consequently runs at twice the AT rate. The reference clock and the channel can continue at their original frequencies. A frequency counter on the reference oscillator alone would miss the change.

### Reset and memory

On this controller a low level at PWRGD# requests reset. The power supply and intervening board logic must present the required polarity. After that input goes high, the controller counts 128 CLK2 periods before releasing its reset outputs. At 50 MHz the delay is 2.56 µs. This is the interval inside the controller after the power indication changes, only a small part of the complete power-up time.

A pair of 1M × 9 SIMMs provides 2 MiB of data and one parity bit per byte. Two such pairs provide 4 MiB. This arrangement uses configuration code 0110 in the low four bits of register 10h. The controller supports 512-byte block interleaving for suitable configurations. Imagine alternating blocks between two banks. Consecutive words within a 512-byte block stay in one bank. A stride of 512 bytes alternates banks. A stride of 1,024 bytes returns to the same bank. This is very different from alternating every word.

The system ROM can occupy the eight-bit peripheral path, XD, or the 16-bit channel data path, SD. With the narrow arrangement each instruction fetch needing two new bytes may cost two ROM transfers. Bit 7 of configuration register 11h selects the F0000h shadow behavior. With the bit set, a read goes to ROM and a write goes to local RAM. With the bit clear, reads come from protected shadow RAM. Copying the image onto the 16-bit local path changes both the access time and the number of transfers needed.

## A 486DX with an 82C491

Now place a 33⅓ MHz 486DX beside an 82C491 controller with 256 KiB of second-level cache. Eight 32K × 8 SRAMs provide the data capacity. A 16K × 9 tag store has one entry for each 16-byte line. The CPU and this controller can both cache data, but the original 486DX writes through its internal cache. The board cache can hold the only modified copy.

| Address field | Bits | Purpose |
| --- | --- | --- |
| Position | A3…A0 | Select a byte in the 16-byte line |
| Index | A17…A4 | Select one of 16,384 tag entries |
| Tag | A25…A18 | Distinguish locations within a 64 MiB cacheable range |

Eight bits of each tag entry hold the address tag and the ninth records whether the line is dirty. A25 is the highest address bit compared, giving a 64 MiB span. The board may have considerably less DRAM installed.

### Follow a replacement

Take the lines beginning at 00102000h and 00142000h. Their difference is 40000h. Both select index 0200h, but the first tag is 04h and the second 05h. Begin with the first line present and clean.

1. The processor changes one byte of the first line. The L1 write reaches the board. The 82C491 sees a write hit, changes the selected SRAM byte and marks the line dirty. DRAM still holds the old byte.
2. A read of the second line misses in L1 and reaches the board. The tag comparison fails. Before replacing the dirty line the controller sends all sixteen old bytes back to their original DRAM address.
3. The controller obtains the requested line from DRAM, updates the tag and data SRAM and supplies the CPU. A clean victim would have saved the outgoing sixteen bytes.
4. A later write that misses in this board cache can go directly to DRAM without allocating a line. The read miss and write miss therefore have different traffic patterns.

Bit 1 of configuration register 21h selects the timing of a burst read hit. With sufficiently fast SRAM, setting the bit gives `2-1-1-1` timing. Clearing it selects `3-1-1-1`. The extra initial period changes a 16-byte hit from 150 to 180 ns on this bus. A dirty replacement is a different case. Quoting the fastest hit time would leave out two whole lines of DRAM traffic.

The controller can separate refresh on the AT channel from refresh in local memory. During **hidden refresh**, a CPU that finds its work in cache can proceed while local DRAM is busy. A miss may still wait. The slow refresh option stretches the nominal average interval from 16 to 64 µs and requires memory designed to retain data for the longer interval.

### Why the clock probe can lie

This time a low TURBO input makes the system controller hold the processor for roughly two thirds of the time. The clock input can look unchanged. Check HOLD, the corresponding grant, and the density of useful bus cycles. A loop with repeated external references and one working mostly in the on-chip cache can respond differently. The number on a two-position front panel can simply be a pair of preset patterns selected by the switch.

## A Pentium with 430FX and PIIX

Choose a 133 MHz class processor using a nominal 66⅔ MHz host clock and a twofold core multiplier. The PCI clock is half the host rate. The peripheral bridge divides PCI by four for the expansion channel. Two 8 MiB, 32-bit SIMMs form one 16 MiB bank. In a controller configuration accepting those modules, two such banks provide 32 MiB inside the 64 MiB L2 limit.

| Point | Period | Events in 120 ns |
| --- | ---: | ---: |
| Core | 7.5 ns | 16 clocks |
| Host | 15 ns | 8 clocks |
| PCI | 30 ns | 4 clocks |
| ISA | 120 ns | 1 clock |

### A display write followed by a disk request

A write to a linear display aperture misses the DRAM address range. The host bridge can accept it into a posted buffer and later win PCI to reach the card. The CPU may start other work before that transaction is finished. A disk master can win a subsequent PCI grant and write a sector into memory. For an aligned 512-byte sector, sixteen 32-byte cache lines are involved. A start eight bytes into a line increases the number to seventeen. Two of those lines are only partially covered.

The controller can probe the next line while the current line is moving. If both caches miss, the controller can write directly to DRAM. A hit on a clean line requires invalidation. A hit on a modified line requires a write-back before the device write proceeds. For either partly covered line this preserves the modified bytes outside the sector. A short gap on PCI can therefore have its cause on the host bus. The disk cable can continue delivering words to the controller's FIFO during part of that gap.

### Running slowly with a live bus

A PIIX board with clock control connected can use STPCLK# to request Stop Grant from a supporting processor. With clock scaling enabled, two timers in PCI function 0 control the low and high intervals of STPCLK#. They occupy configuration offsets ACh and AEh respectively. For a programmed value N, the interval lasts 1 + 1,056 × (N + 1) PCI clocks. At 30 ns per clock, writing zero to each gives 31.71 µs low and 31.71 µs high. The pin spends half its time asserted.

The processor still has to enter and leave Stop Grant, so a calculation need not take exactly twice as long as it would at full speed. It continues to participate in cache coherence while ordinary instruction execution is stopped. Firmware can use this mechanism for power management even on a system with no front-panel speed button.

Three observations now have different meanings. A slower processor clock suggests a changed clock source or divider. A steady clock beside a recurring HOLD suggests removal of bus ownership. A Stop Grant acknowledgment following STPCLK# identifies a coordinated processor power state. In each case compare an independent time reference, such as a channel 2 interval, with the amount of work completed. The front-panel number cannot distinguish them.

---

[← One machine, several deadlines](PC-Hardware-Guide-29) · [Contents](PC-Hardware-Guide) · [Ports, interrupt lines and transfer channels →](PC-Hardware-Guide-B)
