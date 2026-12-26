# 7. The memory system

Take a 32-byte line missing from a Pentium's data cache and the motherboard cache. There are four eight-byte deliveries to arrange. A single address on the processor pins has to become a choice of memory modules, a row of cells inside several chips, a set of columns within that row and a route back to the data pins. Much of the price of the first delivery goes into selecting the row. The next three can reuse that work.

## From a chip marking to a bank

A marking such as **1M × 4** describes a chip with 1,048,576 positions, each four bits wide. The whole chip stores 4,194,304 bits, or 512 KiB. Eight such chips selected together provide 1,048,576 doublewords, a total of 4 MiB. Each chip contributes four bits to every doubleword. To read even one byte, the controller needs data from two chips.

A **module** puts a group of chips on one small circuit board. A **bank** in a board installation table generally means a set of modules selected together to supply the full data width. A memory chip can also have internal banks that operate independently. Keep the two meanings separate. A **rank** is one group selected together on a module or set of modules. Chips on opposite faces need not belong to different ranks.

| Module family in a typical PC | Data width | With check bits | Examples of a full-width group |
| --- | ---: | ---: | --- |
| 30-contact single inline memory module (SIMM) | 8 | 9 | Two on a 386SX or four on a 386DX |
| 72-contact SIMM | 32 | 36 | One on a 486 or two on a Pentium |
| 168-contact dual inline memory module (DIMM) | 64 | 72 | One on a late Pentium board |

Contacts on opposite faces of a SIMM are electrically paired. A DIMM uses separate contacts. A 72-contact SIMM with 4M × 32 organization provides 16 MiB. Two matched modules in a 64-bit bank give 32 MiB. A controller needs to know the width, number of address bits, number of ranks and timing. Two modules with the same capacity may use different chip geometries. A missing high row address can make the upper half appear to repeat the lower half.

![Eight four-bit memory chips contribute one group of 32 bits to the data bus](https://raw.githubusercontent.com/wiki/drhelius/Geardox/pc-hardware/figures/bank.svg)

*Figure 7.1. All eight chips see the selected address. Each supplies a different four-bit slice. Separate column controls can select a byte for a write.*

Early boards often configure banks with jumpers or probe them during startup. One way to detect an address alias is to save two words, put distinct patterns at the suspected pair of addresses, read both back and restore the data. The test must actually reach the memory. A cache can preserve two apparently distinct values over the same physical cells. Later modules may provide **serial presence detect** (SPD), a small nonvolatile store of geometry and timing data read over a two-wire serial connection.

## What happens inside DRAM

A cell transistor connects a small capacitor to a bit line. Before access, a **precharge** circuit prepares the bit lines near a common voltage. Selecting a word line connects the cells of a row. A charged or discharged capacitor changes the voltage on its line only slightly. A **sense amplifier** detects the small difference between paired lines and drives them apart to full logic levels. While the word line remains active this also restores the charge in the cells.

The active sense amplifiers hold a whole row. A column selector connects part of that row to the outside pins. Reading another column can be quick. Opening a different row in the same bank requires closing the old one and preparing the bit lines again. A write drives selected positions to their new levels and must leave time for the cells to settle.

A chip with a million positions could use 20 address pins. With 1,024 rows and 1,024 columns it can reuse ten pins. The controller places the row number on the pins and asserts the **row address strobe**, RAS#. It changes the same pins to the column number and asserts the **column address strobe**, CAS#. This reuse of wires in time is **multiplexing**. A write enable, WE#, selects writing at the appropriate point in the sequence. Output enable, OE#, can keep read drivers off the data bus.

### The first word and the next word

A **fast page mode** (FPM) read keeps RAS# low across several column accesses. CAS# pulses for each column. With conventional page mode the chip releases its output after CAS# rises, subject to the output disable delay. In **extended data out** (EDO) memory a latch can keep the old output valid into preparation of the next column. This lets a controller overlap data capture with the next access.

![Row strobe, two column strobes, multiplexed address and the different output windows of FPM and EDO](https://raw.githubusercontent.com/wiki/drhelius/Geardox/pc-hardware/figures/dram.svg)

*Figure 7.2. Asynchronous page reads with OE# held active. The valid windows are illustrative. A particular chip specifies the earliest loss of old data and latest arrival of new data separately.*

Four time limits are especially useful.

- **tRAC** bounds the delay from RAS# assertion to valid read data under specified column and output timing.
- **tCAC** bounds the delay from CAS# assertion. A late column strobe can dominate even on a fast row access.
- **tRP** gives the minimum precharge interval before another row can open in the same array.
- **tRC** gives the minimum time from one row access to the next in that array. It includes the work needed to close and prepare the array.

Suppose a chip needs at most 60 ns from RAS#, 18 ns from CAS# and 30 ns from a valid column address. RAS# falls at 0 ns, the column becomes stable at 32 ns and CAS# falls at 45 ns. With all other requirements met, the three limits put valid data at `max(60, 45 + 18, 32 + 30) = 63 ns` or earlier. Add 7 ns of board and capture allowance. With edges every 15 ns the first safe edge in this example is 75 ns. Adding all three access times would count overlapping work several times.

A **page hit** can use a row that is already open. An idle, precharged bank needs a new row activation. On a **page conflict** the controller must close the old row first. This DRAM page is a physical property of chip organization and address wiring. Its size can happen to match a processor translation page without the two mechanisms sharing any state.

### A real controller at work

The 430FX Pentium chipset divides the work between an 82437FX system controller and two 82438FX data path chips. The controller generates memory commands and checks cache tags. The data chips carry and buffer the wide data path. In the memory controller's 4 KiB page, nine column bits choose one of 512 eight-byte positions. Three low byte bits choose a position within the eight bytes. The controller maps the other address bits according to the installed memory geometry.

The DRAM timing register at configuration offset 58h has a two-bit field in bits 6 and 5 for read spacing. Here `x` stands for the separately determined first access. The remaining digits count host clocks.

| Field in binary | EDO read | FPM read |
| --- | --- | --- |
| 00 | x-4-4-4 | x-4-4-4 |
| 01 | x-3-3-3 | x-4-4-4 |
| 10 | x-2-2-2 | x-3-3-3 |
| 11 | Reserved | Reserved |

With field 10, the three intervals after the first beat use six periods on EDO or nine on FPM. At 15 ns per period the saving is 45 ns. The controller has separate settings for the first access, row-to-column delay and writes. This part places a three-clock minimum on CAS# cycles for single writes even with the two-clock burst write setting. At 66 MHz the two-clock write setting is outside its recommended operation. A setup menu that says *fastest* can hide several independent decisions.

## Synchronous memory

A late Pentium board such as one using the 430TX can accept **synchronous DRAM** (SDRAM). The chip samples commands on clock edges. The traditional strobe names survive, but the combination of their levels now encodes a command. An **ACTIVATE** command selects a bank and a row. A **READ** command selects a column. The chip then advances an internal burst counter. **PRECHARGE** closes a row, either explicitly or as an automatic action requested with an access.

The minimum activation-to-column delay is **tRCD**. The programmed number of clocks from READ to the first output is **CAS latency** (CL). For a hypothetical 15 ns clock, a 25 ns tRCD requires two complete clocks. With CL 2 and a sequential four-beat read starting at a burst boundary, the chip can produce this sequence.

```text
Clock edge          0       1       2       3       4       5       6       7
Command             ACT     —       READ    —       —       —       —       —
Address             row             col
Data after edge                                     D0      D1      D2      D3
                    |<-- tRCD -->|  |<-- CL = 2 -->|
```

*Figure 7.3. Output changes after the indicated edge by the chip's clock-to-output delay. The drawing omits the receiver's capture pipeline.*

The controller must also respect minimum active time, precharge time and the delay between activations. It can start work in another bank while the first is busy. **Interleaving** distributes addresses among banks so that one can prepare while another delivers data. A poor stride can keep choosing the same bank and defeat the overlap. Two banks with independent row circuits can still contend for the same data wires.

## Refresh, errors and lost time

Suppose a device requires 4,096 refresh operations in 64 ms. Uniform spacing gives 15.625 µs per operation. If one operation occupies a shared bank for 90 ns, the average fraction of time taken is about 0.58 percent. A load that arrives just as refresh begins experiences nearly the full delay. A cache hit that needs no access to that bank may see none of it.

In **RAS-only refresh** the controller supplies row numbers and pulses the row strobe without a column transfer. In **CAS-before-RAS refresh** the reversed order tells a supporting chip to use its own refresh counter. SDRAM accepts a refresh command. Parts with **self-refresh** can keep the array alive from an internal timing source while much of the surrounding system sleeps. The refresh obligation belongs to every populated array, including upper rows that software seldom touches.

A **parity** bit makes the count of ones in a protected group even or odd. For odd parity, the byte 35h has four ones and needs a one in its check bit. One flipped bit is detected. Two flips in the same group can pass. On a PC with parity checking, a failure may reach the processor through the nonmaskable interrupt input. A module that merely generates the expected parity from the returned data cannot reveal an error in the stored byte.

An **error-correcting code** (ECC) uses several overlapping checks. The pattern of failed checks, the **syndrome**, can locate a single bad bit. A common extended code protects 64 data bits with eight check bits and distinguishes a correctable single-bit error from a detected double-bit error. For a partial write the controller may need to read the rest of the protected word, merge the changed bytes and generate new check bits. Extra chips on a module help only when the controller implements and enables the matching checks.

## The second-level cache on a motherboard

A direct-mapped 256 KiB cache with 32-byte lines contains 8,192 entries. Five address bits choose a byte and thirteen choose an entry. For a 64 MiB cacheable region the remaining eight bits distinguish the possible owners of that entry. A valid bit tells whether it contains anything useful. A modified or **dirty** bit tells whether the backing copy needs updating before replacement.

```text
Physical address within 64 MiB
  25            18 17                       5 4            0
 +----------------+--------------------------+--------------+
 |  tag, 8 bits   |  entry index, 13 bits    |  byte, 5 bits|
 +----------------+--------------------------+--------------+
          |                    |                     |
          |              select one row              |
          |              /           \               |
          +------ compare             data -------- select
```

*Figure 7.4. An example tag calculation. A separate range check decides whether this mapping is allowed at all.*

Addresses 00001234h and 00041234h select the same entry. Each can evict the other even if the remaining cache is empty. Two arrays separated by exactly the cache capacity can exhibit this behavior in a loop that alternates between them. An associative cache provides several possible entries for that index and reduces this particular conflict.

![Two tags compete for entry 091h](https://raw.githubusercontent.com/wiki/drhelius/Geardox/pc-hardware/figures/cache.svg)

*Figure 7.5. A separation of 40000h changes the tag by one. It leaves every index and byte-select bit unchanged.*

The 430FX supports 256 KiB or 512 KiB L2 configurations and up to 128 MiB of main memory. Only the lowest 64 MiB of main memory is eligible for L2. An address above that boundary can still benefit from the processor's L1. A memory upgrade can therefore improve capacity and change the observed speed of a program whose pages move upward.

Asynchronous SRAM responds to an address with a propagation delay. **Burst SRAM** can take a starting address and sequence the following words internally. A **pipelined** part inserts registers so one stage can process a new word while another finishes the preceding one. On this controller a standard SRAM burst read hit takes `3-2-2-2` host clocks. Burst SRAM allows `3-1-1-1`. Pipelining two suitable reads back to back can give `3-1-1-1, 1-1-1-1`. The two lines then take ten clocks in all. These counts describe L2 hits, including the initial address phase. A dirty victim or an intervening bus request changes the schedule.

## When a card wants the newest copy

Suppose the CPU has changed bytes 0 and 1 in a cached line. A disk controller is about to replace bytes 8 through 15 in memory. If the cached line later overwrites the entire line in DRAM, the disk data disappears. If the system simply discards the cached line first, the processor's changes disappear.

A **snoop** checks whether a cache holds the address being accessed by another master. On the 430FX the system controller presents the address to the processor with EADS# and looks up the L2 tag. A modified L1 hit is reported by HITM#. For the incoming write, the system arranges a write-back of the newest modified copy, invalidates the cached copies and then performs the device write. Both sets of changes survive. For a device read, a modified line must likewise supply current data, but a clean copy can remain useful in the CPU.

This property is **coherence**. It answers which copy is current. The program still has to wait until the device has finished filling the buffer before using it. Coherence alone cannot say whether the last sector has arrived.

---

[← The processor bus](PC-Hardware-Guide-06) · [Contents](PC-Hardware-Guide) · [Expansion from ISA to the local bus →](PC-Hardware-Guide-08)
