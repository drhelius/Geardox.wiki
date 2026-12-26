# 27. Compatible processors and CPU upgrades

Three PCs have the same model of 486 motherboard. One runs an AMD 5x86 at 133 MHz, another a Cyrix 5x86 at 100 MHz, and the third a Pentium OverDrive at 83 MHz. Which finishes a calculation first? A floating-point calculation and an integer loop can favor different chips. Before comparing times, we need to establish how one motherboard can run such different processors.

A compatible processor can preserve the instruction set while changing the circuitry under it. A socket-compatible processor goes further by matching the principal mechanical and bus connections. There is still a third requirement. The particular board must supply the right voltages, establish the right clock ratio, and keep memory coherent with the processor's caches.

## The 40 MHz 386

The AMD Am386DX-40 is a useful starting point because the relationship between the core and the external bus is so direct. It has a 32-bit data path, uses the familiar 386DX bus protocol, and depends on the board for a conventional memory cache. It accepts a CLK2 input at twice the operating frequency. An 80 MHz oscillator feeding CLK2 gives a 40 MHz processor. A clock marking on the board can therefore be twice the speed printed on the CPU.

At 40 MHz each processor clock lasts 25 ns. A basic nonpipelined two-clock read has just 50 ns for the entire transaction. The address takes time to appear at the processor pins. Chip selection and board traces consume more of the interval, and data must reach the processor before its setup deadline.

```text
   Processor clock       |<--- 25 ns --->|<--- 25 ns --->|<--- 25 ns --->|
   Zero wait states      |      T1       |      T2       |
   One wait state        |      T1       |      T2       |      T2       |
   Address               ----<============ valid ==========================>
   READY# with one wait  ----------------------------------------+__________
   Sampling point                                        ^               ^
                                                     too early        accepted
```

*Figure 27.1. An isolated Am386DX-40 read. The extra T2 gives the memory system another 25 ns.*

A 33⅓ MHz system completing the same read in two clocks needs 60 ns. A 40 MHz system needing three clocks takes 75 ns. The higher-frequency CPU can therefore lose on a stream of such accesses. A fast external SRAM cache can change the comparison again. At a 90% hit rate, with 50 ns hits and 100 ns misses including the lookup, the average is 55 ns. This simplified average assumes isolated accesses with no overlap. It shows why the cache jumpers and SRAM speed grade belong in a comparison of 386 systems.

There is a second clock to check. A board dividing a 33⅓ MHz processor clock by four supplies about 8.33 MHz to ISA. Retaining that divider at 40 MHz gives 10 MHz. Changing to five yields 8 MHz. A processor that executes a memory test correctly can still share a machine with an expansion card receiving cycles shorter than it can handle.

## Putting a cache in a 386 socket

The Cyrix Cx486DLC brings a different core and a 1 KiB unified write-through cache to the 386DX bus. It can execute additional 486 integer instructions while retaining the external coprocessor arrangement of a 386 system. It also introduces a problem absent from an ordinary cacheless 386 chip. Another bus master can change a byte that the processor already holds internally.

Consider a disk read into a buffer. The CPU reads the first word of the buffer while it contains zero, placing that value in its cache. During a bus grant, a DMA controller writes 1234h into the same location in RAM. The CPU takes the bus back. What will its next load return?

```text
   Event                       Internal cache       RAM
   CPU reads buffer            valid 0000h          0000h
   DMA writes buffer           stale 0000h          1234h
   CPU reads without action    returns 0000h        1234h

   With invalidation on the bus grant
   CPU grants bus              invalid              0000h
   DMA writes buffer           invalid              1234h
   CPU reads buffer            reloads 1234h        1234h
```

*Figure 27.2. Write-through updates RAM on CPU writes. It leaves the opposite direction of coherence to other hardware.*

The DLC can invalidate the cache on a bus grant when the BARB bit in configuration register CCR0 is set. The processor sees its own hold acknowledgment, HLDA, so this method can work even on a board that supplies no dedicated cache invalidation signal. The price is that each bus grant can discard useful code and data even when the external master touches an unrelated address. With suitable board support, setting the FLUSH bit in CCR0 enables invalidation through the FLUSH# input.

Memory-mapped device registers present a separate hazard. A status register can change between reads without any other master writing RAM. Caching that address could turn a poll into an endless loop. The configuration must exclude the relevant regions. This is why a DLC upgrade can run reliably but slowly with its cache disabled, then fail only during disk or display activity after a utility enables the cache.

## Three routes through the 486 socket

The move from a 486DX2 to a faster 486-class chip largely preserves the external data path. Consider a board clocked at 33⅓ MHz. The following examples all allow the board to keep that clock.

| Processor configuration | Core ratio | Core frequency | First-level cache |
| --- | ---: | ---: | --- |
| Enhanced Am486DX2-66 V16B | 2× | 66⅔ MHz | 16 KiB unified |
| Enhanced Am486DX4-100 V16B | 3× | 100 MHz | 16 KiB unified |
| AMD Am5x86-133 | 4× | 133⅓ MHz | 16 KiB unified |
| Cyrix 5x86-100 in triple-clock mode | 3× | 100 MHz | 16 KiB unified |
| Pentium OverDrive 83 for 486 systems | 2.5× | 83⅓ MHz | 16 KiB code and 16 KiB data |

These particular enhanced Am486 models are identified by their suffixes. Other Am486 versions have different cache sizes and write policies. A DX4 designation represents a threefold internal clock in the example. Neither the 4 in DX4 nor the 5 in 5x86 specifies a multiplier.

![Core clock ratios of two, three and four to one](https://raw.githubusercontent.com/wiki/drhelius/Geardox/pc-hardware/figures/upgrade.svg)

*Figure 27.3. The faster cores do more internal work between the same two host edges. The starting phases are illustrative.*

### AMD and the multiplier pin

The Am5x86 extends the 486 approach with a fourfold clock option. On the enhanced Am486, a low CLKMUL input at reset selects doubling. On the Am5x86 the same low level selects quadrupling. High or open selects tripling on both. A board jumper labeled 2× can therefore be the correct setting for a 133 MHz Am5x86 on a 33⅓ MHz bus. The same part left in the 3× position runs at 100 MHz.

The voltage setting deserves equal care. For example, the W in Am486DX5-133W16B specifies 3.45 V with a tolerance of 0.15 V. The V version of the same speed grade specifies 3.3 V with a tolerance of 0.3 V. Many earlier boards supply 5 V to the processor. A suitable upgrade module can include a regulator. The raw CPU and the module can consequently have different input requirements.

The 16 KiB cache can use write-back where the board supports it. Imagine the CPU changes a word in a sector buffer and then starts a disk DMA write from that buffer. RAM can still contain the previous word. Invalidating a modified cache line without first preserving its data loses the CPU's change. A write-back-capable board must arrange for modified data to reach the external reader. On a board supporting only write-through operation, select the supported protocol.

### Cyrix and a different pipeline

The Cyrix 5x86 also fits the 486 bus but has a different internal organization. Its deeper pipeline, separate load/store machinery, and branch handling change the cost of a sequence of instructions. A load/store unit can track memory operations while other parts of the core continue with independent work. If the next operation immediately needs the loaded value, that freedom largely disappears.

A branch target buffer can remember where a previously encountered branch led. When the prediction is correct the fetch unit can begin collecting instructions from that address early. A wrong prediction discards work. Some of these features are controlled by processor-specific configuration registers and depend on the revision and initialization. Two machines reporting the same processor frequency can therefore behave differently even with matching external cache hardware.

A 120 MHz Cyrix 5x86 configuration can use three times a 40 MHz bus. Its external period is 25 ns against 30 ns on the 100 MHz configuration above. A board that inserts a wait state for slower cache SRAM at 40 MHz can give back much of the gain on misses. Check local bus cards as well. A VESA Local Bus tied to the external processor clock sees the change directly.

### A Pentium core on a narrower bus

The Pentium OverDrive for 486 systems, often called P24T, takes a third route. It brings the Pentium's two integer pipelines and floating-point machinery to a 32-bit external data path. A 25 MHz board clock gives 62.5 MHz internally, sold as 63 MHz. The corresponding 33⅓ MHz configuration gives 83⅓ MHz. Its larger split caches reduce traffic through the narrower interface.

To see the constraint, count transfers for 32 bytes. A 64-bit Pentium data path can carry them in four transfers. A 32-bit path takes eight. This count leaves out address cycles and waits. A large number of operations on values already in registers can still benefit from the Pentium core. A program continually moving new data through the socket encounters the limits of the old board.

The OverDrive socket provides an outer row of contacts beyond the earlier 486 upgrade footprint. The fan and heat sink need clearance above and around the package. The board also has to support the required electrical connections, power delivery, and cache protocol. A crowded case can defeat an electrically suitable upgrade if an adjacent card blocks the fan.

## Socket 7 and performance ratings

On Pentium-class boards the 64-bit data bus became common to processors with quite different execution engines. A **performance rating**, or PR, expresses a comparison on selected workloads. It does not specify the oscillator frequency. Three processors carrying a number near 166 illustrate the distinction.

| Processor | Bus clock | Internal ratio | Approximate core clock |
| --- | ---: | ---: | ---: |
| Pentium 166 | 66⅔ MHz | 2.5× | 166.7 MHz |
| Cyrix 6x86 PR166+ | 66⅔ MHz | 2× | 133.3 MHz |
| AMD K5 PR166 | 66⅔ MHz | 1.75× | 116.7 MHz |

The original Cyrix 6x86 has two integer pipelines and a dual-ported 16 KiB unified cache. A small 256-byte instruction line cache helps feed the front end. Its scheduling rules differ from Pentium U and V pairing. A program tuned around a particular Pentium pair can execute quite differently here. Floating-point work introduces another independent variable. A rating derived from office programs gives little information about a loop dominated by dependent x87 operations.

The 6x86 PR200+ uses a 75 MHz bus and a 150 MHz core. With a fixed divide-by-two PCI clock the peripheral bus would run at 37.5 MHz, beyond the usual 33⅓ MHz rating. A board offering a 75 MHz oscillator setting still needs suitable peripheral clock generation and memory timings. A disk controller error that appears after changing the CPU clock can originate at that divider.

The K5 breaks x86 instructions into shorter internal operations, tracks their dependencies, and can execute ready work out of program order. Its first-level cache divides into 16 KiB for instructions and 8 KiB for data. Giving instructions a separate cache prevents a data stream from replacing the loop that consumes it. Conversely, an idle instruction cache cannot donate its free space to a large data set.

The K6 uses another internal design, with separate 32 KiB instruction and 32 KiB data caches and MMX support. A typical early Socket 7 K6 board supplies separate core and I/O voltages. These have distinct pins and purposes. The core supply feeds the dense switching logic. The I/O supply establishes levels for the external interface. A board with a single rail can match the socket shape and still be unsuitable. The regulator must also supply enough current for the exact speed grade and handle abrupt changes in load.

## Beyond the socket upgrade

The Pentium Pro and Pentium II mark a change in both execution and system organization. Their P6 core translates variable-length x86 instructions into micro-operations. It assigns temporary storage to successive register results, a technique called **register renaming**. A scheduling structure called the reservation station holds operations until their inputs and execution resources are available.

```text
   Fetch and predict --> decode --> rename --> reservation station
                                                    |    |    |
                                                integer load  floating point
                                                    |    |    |
                                                    v    v    v
   Architectural state <-- retire in order <-- completed operations
```

*Figure 27.4. An operation can finish ahead of an older one. Retirement makes its result part of the program's visible state in order.*

Suppose a load from a table misses in the first-level cache. An addition using the loaded value must wait. A shift of an unrelated index and a comparison of two other registers may execute immediately. The processor keeps track of the original order in a reorder buffer. If the load ultimately faults, later speculative results cannot become part of the interrupted program state.

The P6 can retire up to three micro-operations per clock under favorable conditions. That rate gives no guarantee that three x86 instructions finish every cycle. Some instructions need several operations. On this generation a first-level cache hit for a basic integer load has a latency of about three clocks, yet the load unit can accept one independent load per clock. Four independent loads can start on four consecutive clocks. Four loads that follow pointers, each using the previous result as its address, need about three clocks between starts even with all their data in cache.

Mixing register widths reveals another cost. After writing AL, an instruction that reads EAX needs the new low byte and the old upper 24 bits. On these early P6 implementations a partial-register write followed by such a wider read can stall until the write retires. If the program intends to use an unsigned byte as a full integer, a zero-extending load into EAX supplies the entire result directly. It would change the calculation if the old upper bits carried useful information.

### Where the second-level cache went

On an ordinary Pentium board the CPU reaches external cache SRAM through its motherboard bus. The Pentium Pro puts the L2 cache on separate silicon in the processor package and gives it a dedicated full-speed connection. Its Socket 8 system bus handles a different transaction protocol from Socket 7. A cache miss at the first level need no longer occupy the system bus if the second level can answer it.

The early desktop Pentium II moves the processor and separate cache components onto a cartridge that plugs into Slot 1. It retains a private L2 path, adds MMX to the P6 design, and typically operates its 512 KiB second-level cache at half the core clock.

```text
   Example                       Core clock      L2 clock       System bus
   Pentium Pro 200                200 MHz         200 MHz        66⅔ MHz
   Pentium II 300                 300 MHz         150 MHz        66⅔ MHz

   Corresponding periods
   Pentium Pro 200                  5 ns            5 ns          15 ns
   Pentium II 300                   3.33 ns         6.67 ns       15 ns
```

*Figure 27.5. Three clock domains in two representative systems. A clock period is only one part of cache access latency.*

The faster core in this comparison has the slower L2 clock. Neither machine can be ranked from those two numbers alone. Cache capacity, hit latency, the number of transfers in flight, and the useful work available during a miss all contribute.

Return to the three 486 upgrades. For a small arithmetic loop, examine dependencies and the operations the core can overlap. For a large sequential copy, count bus transfers and memory waits. For a disk or network workload, check DMA coherence and peripheral clocks. An informative comparison names the working set, the path the data takes, and the clock that actually governs that path.

---

[← Two processors on one board](PC-Hardware-Guide-26) · [Contents](PC-Hardware-Guide) · [New connections on late boards →](PC-Hardware-Guide-28)
