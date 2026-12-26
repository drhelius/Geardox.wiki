# 6. The processor bus

A memory controller sees requests for groups of bytes. It seldom knows which instruction caused a request. One instruction can cause several requests, a line fill can serve many instructions, and an address on the bus can belong to a different request from the data moving beside it.

Imagine probing the connector between a processor and its system logic. Start by identifying the clock, the signals that announce a new request, the selected byte lanes, and the signal that completes a transfer. Once those are clear, the difficult cases become much easier to recognize.

## Three meanings of cycle

A **clock period** is the interval between consecutive active edges. A **bus cycle** begins when the processor announces a request. It can occupy several clock periods. A **transfer**, also called a beat, is one accepted item of data. A burst bus cycle carries several beats.

In the clock tables below each numbered column spans one host clock period. A zero is a low pin level and a one is a high pin level. A dash means that the value is irrelevant to the example. For a signal ending in #, zero is the asserted state. The diagrams show logical decisions at the relevant sampling points. Real signals change after a finite output delay and need setup and hold time.

| Processor | Address group | Data pins | Selection within the group | Normal completion |
|---|---|---|---|---|
| 386SX | A23 through A1 | D15 through D0 | BHE#, BLE# | READY# |
| 386DX | A31 through A2 | D31 through D0 | BE3# through BE0# | READY# |
| 486DX | A31 through A2 | D31 through D0 | BE3# through BE0# | RDY# or BRDY# |
| Native desktop Pentium | A31 through A3 | D63 through D0 | BE7# through BE0# | BRDY# |

A 386DX has no dedicated A0 or A1 pin. It supplies the location of an aligned four-byte group and can select any required contiguous part of that group. BE0# selects D7 through D0, BE1# selects D15 through D8, and so on. The 386SX uses BLE# for the low byte and BHE# for the high byte of a two-byte group. The Pentium extends the idea to eight lanes.

### Following a split operand

Consider a doubleword read beginning at 1003h on a 386DX or original 486DX. Assume a full-width 32-bit memory bank and an uncached read. The four wanted bytes occupy addresses 1003h through 1006h. No single setting of the byte enables can select them all.

```text
aligned group             lane 3    lane 2    lane 1    lane 0
data pins                 D31..24   D23..16   D15..8    D7..0

1004h  first transfer     1007h     1006h     1005h     1004h
BE3# through BE0#           1         0         0         0

1000h  second transfer    1003h     1002h     1001h     1000h
BE3# through BE0#           0         1         1         1
```

*Figure 6.1. The higher-addressed group crosses the bus first. Lane 3 of the second transfer supplies the low byte of the result.*

If the selected bytes in increasing address order are 11h, 22h, 33h, and 44h, the result is 44332211h. The first transfer brings in 22h, 33h, and 44h on the bottom three lanes. The next brings in 11h on the top lane. Internal alignment hardware assembles the register value.

A 386SX needs three transfers for the same operand, two single bytes and one word. On a 64-bit interface the four bytes fit inside the aligned group beginning at 1000h. Internal alignment rules can still split a processor operation. Counting the groups touched gives a lower bound on bus traffic for an uncached access.

## What kind of request is it?

The **address status** signal ADS# marks a valid new address and cycle definition. Capture the address and byte enables along with the status pins. M/IO# distinguishes memory from I/O in ordinary transfers, D/C# distinguishes data from code or control, and W/R# is high for a write. The three signals must be decoded together.

| M/IO# | D/C# | W/R# | Meaning |
|---|---|---|---|
| 0 | 0 | 0 | Interrupt acknowledge |
| 0 | 0 | 1 | Special cycle on 486 and Pentium |
| 0 | 1 | 0 | I/O read |
| 0 | 1 | 1 | I/O write |
| 1 | 0 | 0 | Instruction fetch |
| 1 | 0 | 1 | Halt or shutdown on 386, reserved on the later buses here |
| 1 | 1 | 0 | Memory data read |
| 1 | 1 | 1 | Memory data write |

An immediate constant is fetched as part of the instruction stream. It arrives under the code-read status even when the arithmetic unit will soon treat it as data. Conversely, an instruction reading a byte from its own code segment as an ordinary operand makes a data request.

Special cycles convey information through the byte enables. A 386DX announcing a halt drives the address pins low and asserts BE2#. Shutdown selects BE0#. A 486 retains these two byte selections but changes the level of M/IO#. It also has codes for cache maintenance. The board must terminate a special cycle even when no ordinary memory or port is selected. A decoder that only produces ready for mapped RAM, ROM, and peripherals can leave the processor waiting indefinitely.

## The 386 bus, one state at a time

CLK2 runs at twice the rate of the 386 processor clock. Each bus state spans two CLK2 periods, called phase 1 and phase 2. At 25 MHz each state takes 40 ns and each phase takes 20 ns. Ti is an idle state. A conventional transfer begins in T1 and proceeds to T2.

```text
processor clock         1         2         3         4         5
bus state              T1        T2        T2        T1        T2
CLK2 phases            1 2       1 2       1 2       1 2       1 2
ADS#                    0         1         1         0         1
address group           A         A         A         B         B
W/R#                    0         0         0         1         1
READY#                  -         1         0         -         0
data accepted           -         -       read A      -      write B
```

*Figure 6.2. A 386DX read with one wait state followed by a zero-wait write. Address pipelining is disabled.*

The processor drives the address, byte enables, and status in T1. It samples READY# at the end of T2. If READY# is high, it repeats T2 and tests again. In the example the memory drives valid data in time for the end of clock 3. The processor starts the write in clock 4, driving write data from the second phase of T1 and holding it through the transfer. The receiver accepts it by the end of clock 5.

Never count an extended assertion of a write command as a series of independent writes. An output port might advance a pointer every time it accepts a byte. The controller must arrange exactly one acceptance for the requested transfer, however many T2 states it takes.

At 25 MHz the two transactions occupy 200 ns. If both use all four lanes, they move eight bytes for an average of 40 MB/s in decimal units. A continuous stream of aligned zero-wait doubleword cycles would achieve 4 bytes every 80 ns, or 50 MB/s. The same calculation for a 25 MHz 386SX gives 25 MB/s.

### How much time can memory use?

A two-state transfer at 20 MHz spans 100 ns. Take an example in which the address can take 30 ns to become valid at the processor pins and READY# needs 12 ns of setup. The return path for ready has 100 − 30 − 12 = 58 ns available, before allowing for clock uncertainty. An address decoder using 18 ns and return logic using 12 ns leave 28 ns for the rest of that path.

The read data has a separate path from address through selection, memory, and buffers to the processor inputs. It has its own setup requirement. A fast ready decoder can promise a word before the data path can deliver it. The controller must satisfy the slower of the two requirements. One added T2 buys a full 50 ns here.

### Presenting the next address early

When the controller has latched a request, it can use **NA#**, next address, to indicate that it can accept another address while the current transfer continues. This is address pipelining. The processor needs a pending request to take advantage of it. Data still moves in order.

```text
processor clock         1       2       3       4       5       6       7
bus state              T1      T2      T2P     T1P     T2P     T1P     T2I
ADS#                    0       1       0       1       0       1       1
address pins            A       A       B       B       C       C       C
NA# sampled             -       0       -       0       -       0       -
READY#                  -       1       0       -       0       -       0
transfer completed      -       -       A       -       B       -       C
```

*Figure 6.3. Starting a 386 address pipeline after idle. The address for B is already present while the data for A is accepted.*

The first request after idle starts conventionally. In clock 2 the controller requests another address while withholding completion of A. The 386 samples NA# at the start of phase 2 when eligible. Clock 3 is an extra state for A and presents B with a new ADS#. T1P begins the data cycle for a request whose address has already appeared. In T2P a subsequent address is present. In clock 6 the controller again offers to take an address, but the processor has no further request. T2I indicates that NA# was accepted while the next request was still unavailable.

Starting this sequence requires at least one extra clock in the first transfer. If READY# had already completed A in clock 2, the next request could start in clock 3 anyway. After startup, B and C each have three clocks from address presentation through completion, while completions occur two clocks apart. At 25 MHz this gives a memory path 120 ns from the start of its address clock to the final edge while sustaining one transfer per 80 ns.

A controller that selects the receiver from the live address pins at the instant READY# goes low would send A's data to B's destination. It must retain the old selection until the corresponding data phase finishes.

### A narrow target on the 386DX

A target can assert BS16# to request 16-bit operation. The 386DX then uses the low half of its data pins. A full doubleword needs two transfers. Board logic derives the halfword selection from the byte enables, because the processor's lowest separate address line is A2.

Size and pipelining decisions interact. If the controller allows another address with NA# while BS16# is inactive, it cannot subsequently announce that the old request needs an extra halfword. Establish the narrow size by the time NA# is recognized. A board can simplify the design by withholding NA# for narrow targets. The 386SX has its own fixed two-byte interface and makes the halfword selection available directly through A1.

## The 486 adds a burst handshake

The original 486DX uses a single external CLK. A DX2 runs two core clocks in each external period, but the memory controller still samples and returns signals on the external schedule. Separate nonburst transfers can run as T1 followed by T2 with RDY# low at the end. There is no 386-style NA# input on this interface.

A line fill calls for four doublewords. Four separate zero-wait cycles would need eight clocks. A **burst** shares the initial address phase and can deliver later doublewords one per clock. Four signals determine what follows the initial request.

| Signal | Driven by | Meaning at the relevant time |
|---|---|---|
| KEN# | System | Permit an eligible memory read to fill the internal cache |
| BRDY# | System | Accept this beat and allow burst continuation |
| RDY# | System | Accept this beat and end this bus cycle |
| BLAST# | Processor | This beat is the last one required in the burst |

For a simple full-width cacheable read, keep KEN# low throughout. Suppose the requested byte is at 1045h. It belongs to the doubleword starting at 1044h and the line starting at 1040h.

```text
host clock              1        2        3        4        5
state                  T1       T2       T2       T2       T2
ADS#                    0        1        1        1        1
address group         1044h    1044h    1040h    104Ch    1048h
KEN#                    0        0        0        0        0
RDY#                    1        1        1        1        1
BRDY#                   -        0        0        0        0
BLAST#                  -        1        1        1        0
accepted bytes          -       44-47    40-43    4C-4F    48-4B
```

*Figure 6.4. An original 486 line fill in 2-1-1-1 timing. The last row gives the low hexadecimal digits of the byte addresses.*

The initial byte enables can describe a single byte. Once the transfer becomes a cache line fill the controller must return a complete first doubleword. Otherwise three bad bytes could enter the cache beside the one that prompted the read. After each BRDY# the processor updates A3 and A2 and the necessary byte enables. A31 through A4 keep selecting the same line. ADS# need appear only once.

![Four accepted beats in five host clocks, starting at address 1044h](https://raw.githubusercontent.com/wiki/drhelius/Geardox/pc-hardware/figures/burst.svg)

*Figure 6.5. Edges 2 through 5 deliver data. With KEN# active, BRDY# accepts each group and BLAST# identifies the final one.*

The start position determines the full order. The first step changes the low bit of the doubleword index. The third beat starts the other pair at the same relative position as the first beat.

| First offset | Second | Third | Fourth |
|---|---|---|---|
| 0h | 4h | 8h | Ch |
| 4h | 0h | Ch | 8h |
| 8h | Ch | 0h | 4h |
| Ch | 8h | 4h | 0h |

This order supplies the requested doubleword first and alternates the low index bit on every beat. A controller can use that bit to select alternate memory banks. Each bank then has two clocks between successive transfers of its own.

### A decision one clock early

On the original 486, the values of KEN#, BS8#, and BS16# in the clock **before** ready determine the response the processor can prepare for that beat. BLAST# is invalid in the first clock. It follows the early inputs, so its level can change during waits. Evaluate it when a transfer is accepted.

For the fastest fill, KEN# must already be active in clock 1 for the first BRDY# in clock 2. It also has to be active one clock before the final ready for the fetched line to enter the cache. In the diagram that means clock 4 for acceptance in clock 5. A designer who can determine cacheability only during clock 2 can delay the first ready until clock 3.

Three responses that might look similar on a partial trace produce different results.

- With both ready inputs high, no beat is accepted. The controller can insert waits between any two beats.
- With BRDY# low, RDY# high, and BLAST# high, the current beat completes and the burst continues.
- With RDY# low, the current beat completes and the bus cycle ends, even if BRDY# is also low. If the processor still needs data, it announces a new cycle with ADS#.

A controller able to return two rapid doublewords at a time could therefore use BRDY# for the first doubleword and RDY# for the second. The 486 presents a new address for the rest of the line. Two runs of 2-1 take six clocks, compared with five for a continuous burst and eight for four separate 2-clock transfers.

### Width and locking exceptions

BS8# and BS16# let a 486 work with narrower devices. Its lane rule differs from the 386DX rule. Splitting a transfer to accommodate a narrow device also changes the ordering. The low part of that transfer goes first. For an aligned doubleword read over a 16-bit device, the first half arrives on D15 through D0 and the second on D31 through D16. External buffers steer the device's 16 wires to the required half. An eight-bit target similarly needs a route to the selected byte lane.

A burst need not be a cache fill. A narrow transfer can use repeated BRDY# responses to finish an operand. On an original write-through 486, burst writes are possible for subdivisions of a write of up to four bytes on a narrow bus. A full-width pair of consecutive 32-bit stores does not become a cache-line write burst.

LOCK# marks an indivisible sequence such as a locked memory update. A 486 also provides **PLOCK#**, a pseudo-lock for parts of certain multiple-transfer operations. One instructive case is an aligned 64-bit floating-point store on a 32-bit bus. It requires two separate writes. BLAST# is active for each, and PLOCK# is active on the first to indicate that the operation continues. Looking only at BLAST# would miss this relationship.

The write-back enhanced 486DX2 offers another bus mode. The WB/WT# level at reset selects the standard write-through or enhanced interface. Enhanced operation adds cache policy and inquiry information, including CACHE#, INV, and HITM#, and can generate write-back bursts. A board wired for the original protocol cannot infer these requirements from core frequency alone.

## The Pentium transfers eight bytes at a time

On a native Pentium processor bus the line doubles to 32 bytes and the path doubles to 64 bits. Four transfers still fill a line. BRDY# now completes **all** ordinary data transfers, including single ones. The controller determines how many responses to supply from the cycle definition and its own cacheability decision. There is no BLAST#.

For an eligible read the processor asserts CACHE#. If the controller also asserts KEN# at the decision point, it commits to supplying all four quadwords. Otherwise it returns the requested single transfer. For a write with CACHE# low, the processor is writing back a modified line. KEN# has no role in that write. An ordinary write uses a single transfer and does not allocate a line on a miss.

| First read offset | Second | Third | Fourth |
|---|---|---|---|
| 00h | 08h | 10h | 18h |
| 08h | 00h | 18h | 10h |
| 10h | 18h | 00h | 08h |
| 18h | 10h | 08h | 00h |

The Pentium supplies address and byte enables for the initial request. The controller generates the remaining positions itself. For a fill it returns all eight bytes on every beat, even when the original request selected fewer. A write-back always starts at line offset zero and follows the first row.

Suppose the first requested byte is 203Bh. The line begins at 2020h and the first quadword at 2038h. The controller must supply 2038h, 2030h, 2028h, and 2020h in that order. It can implement the sequence by taking the initial two-bit quadword index and applying exclusive OR with the beat number, counting from zero. The same rule works for the doubleword index on the 486.

A 32-bit memory bank on a Pentium board cannot ask the processor to take half a quadword by asserting a size pin. The controller collects both halves, steers them into the correct positions, and returns one BRDY# with all required bytes valid. Port instructions still transfer at most 32 bits. The wider pins permit more memory bandwidth without changing the instruction's port width.

### Overlapping two cycles

The Pentium again provides NA#. Up to two bus cycles may be outstanding. When the processor samples NA# and has an eligible request, it can present another address no sooner than two clocks later. For the current cycle the controller must settle KEN# and WB/WT# by the earlier of the first accepted NA# or first BRDY#. This applies even when no second request happens to be waiting.

```text
host clock         1    2    3    4    5    6    7    8    9   10
state             T1   T2   T2  T12  T2P   T2   T2   T2   T2   Ti
ADS#               0    1    1    0    1    1    1    1    1    -
new address        A    -    -    B    -    -    -    -    -    -
NA#                1    0    1    1    1    1    1    1    1    -
BRDY#              -    0    0    0    0    0    0    0    0    -
beat accepted      -   A0   A1   A2   A3   B0   B1   B2   B3    -
```

*Figure 6.6. Two eligible Pentium line reads with both fills granted. The controller accepts the address for B while returning the third quadword of A.*

T12 combines the first address clock of the new cycle with a data clock of the old one. T2P means two cycles remain outstanding and both addresses have been issued. Each BRDY# still belongs to the oldest unfinished cycle. A controller that starts counting B's beats at the second ADS# will lose track of both lines.

Two pipelined transfers in opposite directions need a **turnaround** clock, TD, between the last beat driven by one end and the first beat driven by the other. The processor does not sample a data transfer during TD. With separate, nonoverlapped cycles the intervening T1 already provides time to turn the bus around. Locked cycles and cache write-backs cannot be pipelined into another cycle or have another cycle pipelined into them.

The Pentium has one data parity pin per byte. Even parity means the eight data bits and the corresponding parity bit contain an even number of ones. For a byte of 07h there are three ones, so the parity bit is one. The parity accompanies the data. The PCHK# result for a checked read appears two clocks after BRDY#. An error indication during B's first beat in the diagram can therefore refer to A's third beat. Separate address parity covers A31 through A5.

## Giving the bus to another master

A device that needs the processor bus can request it through board arbitration logic. In the ordinary **HOLD** handshake the processor reaches a permissible boundary, releases the shared lines, and indicates the grant with HLDA. Released outputs are in a high-impedance state. They can now be driven by the other master. A pending locked operation can delay the grant.

Giving up the wires and keeping caches coherent are different jobs. Suppose a DMA controller writes a buffer that the processor has read before. A write-through 486 may still have the old bytes in its cache. A system can use AHOLD to release the address pins while allowing an existing data transfer to finish, then present the external address with EADS# to invalidate the corresponding cache line. A complete bus hold also permits an external address to be presented under the appropriate timing rules.

On a Pentium the external controller can issue an **inquiry**. It first obtains the address bus, drives the line address, and presents EADS# with INV high to request invalidation or low to request sharing. Two clocks after an accepted inquiry the processor reports a hit through HIT# and a modified hit through HITM#. A modified hit means the newest bytes have yet to reach memory. The controller must let the processor supply its write-back before another master relies on the old memory contents.

```text
DMA wants to read line L
        |
        v
obtain address bus -> present L and EADS# -> wait for inquiry result
                                                   |
                                  +----------------+----------------+
                                  |                                 |
                              HITM# high                        HITM# low
                                  |                                 |
                         no dirty copy here              allow processor write-back
                                  |                                 |
                                  +----------------+----------------+
                                                   v
                                    read current data from memory
```

*Figure 6.7. One processor and one DMA reader. A complete system must also account for other caches and any outstanding writes.*

For a partial DMA write, preserving an old modified line first can be just as important. A device overwriting only four bytes of a 32-byte line must leave the other 28 current. Discarding the entire dirty line would lose those unrelated changes.

### Backoff and restart

BOFF# is a more abrupt request available on the 486 and Pentium. It can resolve a situation in which another master needs the bus before the current transaction can finish. It takes precedence over a simultaneous ready response. The processor releases the bus without an ordinary HLDA grant and restarts interrupted work after BOFF# is removed.

Restart rules differ. On an original 486 burst, beats accepted before backoff remain valid. If BOFF# coincides with the third BRDY#, the processor ignores that third beat and resumes with the uncompleted transfer. A Pentium restarts an aborted outstanding bus cycle in its entirety. In a partially completed fill the controller can see the first quadword requested again. A repeated address following backoff need not correspond to a second execution of the instruction.

## The interrupt acknowledge pair

When an enabled INTR request is accepted through the external interrupt controller interface, the processor issues two locked acknowledge cycles. All three definition pins M/IO#, D/C#, and W/R# are low. The first cycle selects byte address 4 and the second selects byte address 0. On the 386DX and 486, A2 changes from high to low with BE0# asserted. On the Pentium, BE4# and then BE0# make the selection.

```text
386DX host clock       1    2    3    4    5    6    7    8
state                 T1   T2   Ti   Ti   Ti   Ti   T1   T2
ADS#                   0    1    1    1    1    1    0    1
LOCK#                  0    0    0    0    0    0    0    0
A2                     1    1    -    -    -    -    0    0
READY#                 -    0    -    -    -    -    -    0
D7 through D0          -    -    -    -    -    -    -   vector
```

*Figure 6.8. An acknowledge pair on a 386DX with no added wait states. Four idle states separate the transfers while the lock remains in force.*

The processor ignores the first data value. The controller uses this phase to settle the interrupt selection. The second returns the vector in D7 through D0. The original 486 also inserts four idle clocks between the cycles. A Pentium supplies at least one idle clock and leaves recovery timing to the system logic. The controller may need to stretch the transactions to meet the interrupt hardware's pulse widths.

The byte read here identifies the interrupt. The processor must still find the corresponding table entry, save state, and fetch handler code. These later accesses can hit caches, miss pages, or require a change of stack. Measuring only the acknowledge pulses misses much of the time from the device's request to the first instruction that services it.

## Turning a trace into a bandwidth figure

Take an isolated 486 fill at 33⅓ MHz. The pattern 2-1-1-1 takes five clocks, or 150 ns. Sixteen useful line bytes in 150 ns give about 106.7 MB/s. A slower 3-2-2-2 fill takes nine clocks, or 270 ns, giving about 59.3 MB/s. A DX2 core sees ten and eighteen internal clocks respectively.

At 66⅔ MHz a native Pentium fill in five clocks takes 75 ns for 32 bytes, about 426.7 MB/s. The pair of overlapped fills shown earlier takes nine active clocks for 64 bytes, or about 474.1 MB/s. A continuous data beat every 15 ns would give 533.3 MB/s. That last number assumes the address phases, waits, arbitration, direction changes, and refresh activity never leave a gap in the data stream.

A program that uses only one doubleword per line gets four useful bytes from each fill. For the isolated Pentium example its useful rate is then 4 bytes per 75 ns, about 53.3 MB/s. Improving access order so the program uses every word can matter more than shortening the first beat by a clock. To see which improvements the board can actually provide, follow the request beyond the processor pins into the memory controller.

---

[← Inside the 386, 486, and Pentium](PC-Hardware-Guide-05) · [Contents](PC-Hardware-Guide) · [The memory system →](PC-Hardware-Guide-07)
