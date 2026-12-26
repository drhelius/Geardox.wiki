# 5. Inside the 386, 486, and Pentium

Take a loop that reads a word, adds it to a running total, advances a pointer, and jumps back. The first trip must bring the instructions into the processor. On the hundredth trip, the instructions might arrive from a cache, the next jump might already have been predicted, and two operations might start together. The word being read could still take exactly as long to arrive from the board.

Three quantities help separate these effects. **Latency** measures the time from the start of an operation until its result is available to a consumer. **Throughput** measures the number of operations completed per unit of time over a sustained interval. **Bandwidth** measures the amount of data carried per unit of time. A fast arithmetic unit can sit idle for lack of input even when its own latency is very short.

## The 386 keeps two queues

The 386DX overlaps several pieces of work. Its bus interface can fetch the next instruction bytes while the execution unit is busy with an earlier instruction. The decoder takes bytes from a queue and prepares operations for the execution unit. The segmentation and paging units process the addresses needed for instruction fetches and data.

```text
              +----------------------------+
              |       bus interface        |<========> processor bus
              +----------------------------+
                |                      ^
      instruction bytes                | addresses and data
                v                      |
        +---------------+       +------------------+
        | 16-byte queue |       | segmentation and |
        +---------------+       | paging, with TLB |
                |               +------------------+
                v                      ^
             decode                    | memory requests
                |                      |
                v                      |
        +---------------+       +------------------+
        | 3 instructions|------>| execution unit   |
        +---------------+       | registers, ALU   |
                                +------------------+
```

*Figure 5.1. The 386DX instruction path. The upper queue holds raw bytes. The lower queue holds decoded work. Address translation for instruction fetches is omitted for clarity.*

The bus interface gives operand transfers priority over speculative work for the sequential instruction stream. A long register calculation gives the prefetch unit time to refill. A stream of short memory operations consumes bytes while leaving fewer bus cycles free to replace them. Taking a jump discards sequential work that no longer belongs to the instruction stream. A short backward loop can fetch the same instruction bytes again on every trip.

The 386 has a 32-entry TLB but no general on-chip cache for instruction and data bytes. A motherboard cache can shorten each fetch. The fetch still has to cross the processor pins. A 386SX also has a 16-byte prefetch queue. Its 16-bit bus requires at least eight full-width transfers to bring in 16 bytes, compared with four on a 386DX. Both chips perform 32-bit arithmetic internally.

This separation matters for code that edits its own instructions. A store can finish while older bytes from the same address are waiting in a queue. On a 386 or 486, a taken jump to the updated instruction stream after the stores forces a fresh start to fetching. Falling straight through into the modified bytes makes the result depend on how far fetching and decoding have progressed. A change to memory wait states can change that distance.

## The 486 pipeline

A **pipeline** divides the work on an instruction into stages. In the 486 integer path, prefetch (PF) supplies bytes, the first decode stage (D1) identifies the instruction, and the second (D2) prepares operands and forms addresses. Execute (EX) performs the operation and writeback (WB) records the result. A simple sequence can advance one stage per clock.

![Four independent instructions entering a five-stage pipeline one clock apart](https://raw.githubusercontent.com/wiki/drhelius/Geardox/pc-hardware/figures/pipeline.svg)

*Figure 5.2. An ideal run with the instruction bytes ready. Starting at clock 5 an instruction completes on every clock.*

One instruction traverses five stages. Four such instructions occupy eight clocks from the first stage of the first to the last stage of the fourth. In the ideal case, a long stream of N instructions takes N + 4 clocks. A quoted one-clock instruction describes its contribution to a running stream.

There are several ways to break this rhythm. An instruction with both a displacement and immediate data can need extra decode time on a 486. So can an address containing both a base and an index. A memory read followed by arithmetic and a write needs several operations in the execution hardware. A branch to a new address changes the work required at the input.

One particularly clear delay occurs when a value needed in D2 is still being calculated by the preceding instruction in EX.

```text
core clock                 1    2    3    4    5    6    7
ADD EBX,4                 PF   D1   D2   EX   WB
MOV EAX,[EBX]                  PF   D1  wait  D2   EX   WB
```

*Figure 5.3. An address generation interlock. The load needs the new EBX to form its address.*

If an independent operation is available, placing it between the addition and the load can occupy the otherwise lost clock. Moving an instruction requires checking its effects on flags and on the order of memory accesses. A different way to traverse a table is to load from `[EBX+4]` first and update EBX later, provided the program can tolerate the different register state if the load faults.

## What fits in the 486 cache

The original 486DX integrates an 8 KiB cache shared by instructions and data. A **line** holds 16 consecutive bytes beginning at a multiple of 16. Fetching the line containing 1201Ch also brings in the bytes at 12010h through 1201Bh. This costs extra bandwidth now and can save several later transfers. Programs that soon use neighboring bytes have **spatial locality**. A loop that repeatedly uses the same bytes has **temporal locality**.

The cache has 8192 ÷ 16 = 512 lines. It is **four-way set associative**. An address chooses one of 128 sets, and a line can occupy any of four positions, or ways, within that set. A tag in each way records which region of physical memory the line came from. A valid bit tells whether the contents can be used.

```text
physical address       31                 11 10           4 3          0
                      +---------------------+--------------+------------+
                      |      line tag       |  set index   | byte index |
                      +---------------------+--------------+------------+
                                 |                 |              |
                                 |       select a row in          |
                                 |       all four ways            |
                                 v                 v              |
                       +-----------------------------------+      |
                       | compare tag and valid in each way |      |
                       +-----------------------------------+      |
                                 | matching way                   |
                                 v                                v
                            16-byte line ------------------> wanted bytes
```

*Figure 5.4. The original 8 KiB 486 cache. The set index and byte index both fit inside the unchanged 12-bit page offset.*

Address 0001201Ch has byte index Ch, set 1, and tag 24h. Increasing the address by 800h changes the tag while returning to the same set. The lines at 12010h, 12810h, 13010h, and 13810h can coexist. Accessing a fifth line at 14010h forces a replacement if all four are present, although these five lines occupy only 80 bytes. This is a **conflict miss**. Padding a table to change the distance between its rows can eliminate such a conflict.

The 486 approximates least-recently-used replacement with three bits per set. One bit directs replacement toward one pair of ways, and another bit within that pair selects a way. An access updates the choices along its path to favor replacement elsewhere. This arrangement remembers enough history to avoid immediately choosing the most recently used way. It cannot represent every possible ordering of four ways.

### Reads, writes, and visibility

On a read hit, the matching line supplies the operand. On a cacheable read miss, the bus interface fetches a line, requesting the needed part first. The original 486 uses **write-through**. A write hit changes the cached bytes and also sends the write toward memory. A write miss goes out to memory without first fetching a whole line. The latter policy is called **no write allocation**.

Up to four write requests can wait in the 486's write buffers. If the next operation uses registers, it can often proceed while the bus is busy. A fifth write stalls if no slot has become free. Under the original 486's normal caching rules a pending read can pass a group of buffered writes when all of them hit in the cache. After that bypass the writes lose eligibility for another such bypass. This bounds the delay and protects against reading a location whose latest value is waiting to be written.

Suppose four consecutive stores each take one core clock to issue and the external path can finish only one store every four core clocks. The queue can absorb a brief imbalance. A program issuing hundreds of stores to uncached destinations must eventually approach the external limit. Clock doubling shortens the time needed to fill the queue and leaves that external limit unchanged.

## Two integer paths in the Pentium

The original Pentium design, often called P5, can issue two instructions in program order in one clock. Its **U pipeline** accepts the full integer instruction set. The **V pipeline** accepts a subset. The decoder considers adjacent instructions and checks whether they can run as a pair. It cannot skip an inconvenient second instruction to find a better partner farther ahead.

```text
                         code cache
                             |
                   prefetch and prediction
                             |
                    decode and pair test
                     /                \
              U address unit      V address unit
                     |                |
              U execution         V execution
                     | \            / |
                     |  +----------+  |
                     |  |data cache|  |
                     |  +----------+  |
                     v                v
                 writeback        writeback
```

*Figure 5.5. The two paths share the instruction stream and data cache. The paths can stall together.*

Consider a few pairs on a classic Pentium, assuming ready instruction bytes and simple register operands.

| First instruction | Next instruction | What controls issue |
|---|---|---|
| `MOV EAX,EBX` | `ADD ECX,EDX` | Independent, suitable for U and V |
| `MOV EAX,EBX` | `ADD ECX,EAX` | Second needs the result of the first |
| `ADD EAX,EBX` | `ADC EDX,ECX` | Second needs the new carry |
| `CMP EAX,EBX` | `JNE target` | Special support permits compare and branch together |
| `PUSH EAX` | `PUSH EBX` | Stack hardware accounts for both changes to ESP |

A branch can be the second member of a pair. Many complex instructions must issue alone. Prefix processing on the classic Pentium can also cost decode clocks. Even a legal pair can take more than one clock to execute. The earlier address generation interlock can arise from a register written by either path in the preceding clock.

The data cache is divided into eight **banks**, sections that can serve separate accesses. Successive four-byte groups go to successive banks. For aligned doublewords the bank number is address bits 4 through 2. Two loads at 1000h and 1004h can use banks 0 and 1 concurrently. At 1000h and 1020h both need bank 0, even though the bytes lie in different lines. A bank conflict delays access to data already present. A set conflict can expel the data altogether.

### Predicting the next instruction address

A branch target buffer (BTB) remembers branch destinations and information about previous outcomes. The classic Pentium uses a four-state prediction for a known conditional branch, with weak and strong states for each direction. A miss in the BTB predicts fall-through. Two 32-byte prefetch buffers allow the front end to change instruction streams as predictions direct it.

Consider a loop whose branch is taken 99 times and falls through on the hundredth. The predictor can learn to fetch from the loop head before the counter has been tested. The last iteration can then cost extra clocks when the processor discards the incorrectly fetched path. With code available in cache, a mispredicted conditional branch on a classic Pentium costs three extra clocks in U or four in V. A V-pipe conditional branch is checked one stage later. A miss fetching the right destination can add further delay.

A later version of the Pentium adds **MMX**, a set of instructions that work on several small integers at once. This version also adds a fetch stage that handles instruction lengths and prefixes, a queue of parsed instructions ahead of decode, and four 16-byte prefetch buffers. Even a program containing no MMX instructions can run differently on this core.

## Separate caches and ownership of data

The classic desktop Pentium has an 8 KiB instruction cache and an 8 KiB data cache, each two-way set associative with 32-byte lines. The MMX version has two 16 KiB, four-way caches with the same line size. Separating them lets instruction fetching proceed alongside data accesses. A stream of data cannot directly evict the instructions of the loop from the instruction cache.

The translation paths are separate as well. A classic 75 to 200 MHz Pentium has 64 data TLB entries for 4 KiB pages and eight for 4 MiB pages. Its 32-entry code TLB handles large mappings in 4 KiB portions. The MMX design uses fully associative data and code TLBs with 64 and 32 entries respectively. A large array can exhaust translation capacity even when only a few useful bytes from each page occupy the data cache.

The data cache can use **write-back**. A modified line can hold the only current copy of some bytes until a later transfer writes the line to memory. This saves traffic when a loop repeatedly modifies the same data. It requires the processor and board to keep track of who has the current copy. The Pentium uses four states commonly abbreviated **MESI**.

| State | Meaning for this cache | Consequence |
|---|---|---|
| Modified | Exclusive current copy, newer than memory | Supply the updated line before another reader uses old memory |
| Exclusive | Clean copy with exclusive ownership | A local write can change it to Modified silently |
| Shared | Clean copy that other caches may also hold | A write requires external action |
| Invalid | No usable copy | A read needs another source |

For example, a cacheable read granted exclusive ownership brings a line into E. The first local write changes it to M. Fifty more writes to the same line can remain internal. If the line must be replaced, the processor writes back 32 bytes. If another master needs it sooner, an external address inquiry can force the write-back earlier. On a write hit to a shared line, the Pentium performs an external write and can acquire exclusive ownership according to the response. A write miss goes to the bus without allocating a line.

The 75 to 200 MHz non-MMX core has one 64-bit write buffer per pipeline. The MMX core has a pool of four. Ordinary external reads on these Pentiums wait behind posted writes. A completed store instruction can still precede its appearance on the external bus. An internal write-back hit may have no corresponding external store at all.

Cache policy is particularly important for device registers. A read may withdraw a byte from a queue, and two writes of the same value may represent two commands. Such a region needs appropriate uncached handling. When changing cache configuration, stopping new fills alone can leave old valid lines in place. `WBINVD` requests write-back of modified contents and invalidation. `INVD` can discard modified data and is unsafe when those bytes must be preserved.

## The x87 numeric unit

Floating-point numbers represent a significand multiplied by a power of a base, normally two. The exponent sets the scale. A 386 can work with an external 387 numeric coprocessor to perform this arithmetic. A 486DX or a Pentium performs the arithmetic on the processor die. Software sees a similar **x87** register stack in all three cases. Its eight physical registers hold 80-bit extended values. Each normal extended value has a sign bit, a 15-bit biased exponent, and a 64-bit significand that includes the leading integer bit explicitly.

The three-bit TOP field of the status word selects the current top, ST(0). ST(i) refers to physical register (TOP + i) modulo 8. A push decrements TOP and a pop increments it. Two tag bits per physical register classify its contents as valid, zero, special, or empty. The stack moves by changing the index and tags.

```text
instruction             TOP     ST(0)     ST(1)      memory result
FINIT                     0     empty     empty
FLD [x]     x = 1.5       7      1.5      empty
FLD [y]     y = 2.0       6      2.0       1.5
FMULP ST(1),ST(0)         7      3.0      empty
FLD1                      6      1.0       3.0
FADDP ST(1),ST(0)         7      4.0      empty
FSTP [z]                  0     empty     empty          4.0
```

*Figure 5.6. Evaluating x times y plus one. The P forms store a result and pop the stack. The load and store formats specify the widths in memory.*

A load can expand a 32-bit or 64-bit floating-point value to the internal format. A store to a narrower format rounds the result. For a useful experiment, imagine computing (16,777,216 + 1) − 16,777,216. A single-precision value has 24 significant binary digits. At 2²⁴ the spacing above it is two. Rounding the intermediate sum to single precision with ties to even returns 16,777,216, so the final subtraction gives zero. Keeping the sum in extended precision gives one.

The x87 control word after `FINIT` is 037Fh. It selects round to nearest with ties to even, extended significand precision, and masks all six numeric exception classes. The precision control affects selected arithmetic operations, including addition and multiplication. Selecting 24 significant bits still leaves the extended exponent range inside the unit. It cannot reproduce every effect of a store to a 32-bit memory value.

Invalid operation, denormal operand, division by zero, overflow, underflow, and inexact result each have status and mask bits. A masked exception can set a sticky status bit and deliver a defined result, such as infinity for a finite nonzero value divided by zero. A later successful operation does not clear the evidence. `FCLEX` clears the exception indications. A push onto a full stack is an invalid operation with stack fault information in the status word.

### Commands and synchronization

On a 386DX the processor decodes numeric opcodes in the D8h through DFh range and communicates with the 387DX by special I/O cycles. Address 800000F8h carries commands or status and 800000FCh carries data. These are processor-generated cycles outside the ordinary 16-bit port number range available to an `IN` or `OUT` instruction.

The 386 retains the memory address and transfer information. The 387 signals PEREQ when it needs operand service, BUSY# while working, and ERROR# for an unmasked numeric error. The 386 performs the memory cycles, keeping address translation and protection on the processor side. Independent integer work can proceed during a numeric calculation. Before using a result in memory the integer code may need `FWAIT` to synchronize.

With external error reporting, PC logic commonly routes a numeric error to interrupt request line 13 (IRQ13). The integrated numeric unit on a 486DX or Pentium can retain this style through FERR# and IGNNE#, or use native reporting with CR0.NE set. Native reporting uses exception 16, #MF, at a waiting instruction that detects the pending error. The saved x87 instruction and operand pointers help identify the earlier numeric operation that caused it.

CR0.TS lets the system defer a numeric context switch. After switching tasks the system can leave the old registers in place with TS set. A new task's first x87 operation raises #NM. A handler can clear TS with `CLTS`, save the previous owner's state, and restore or initialize the new owner's state. CR0.MP controls the interaction of TS with `WAIT`. CR0.EM can cause numeric escape instructions to fault so software can supply the operation on machines lacking the hardware.

The Pentium pipelines much of the arithmetic. In favorable conditions a register floating-point addition has a three-clock result latency and a one-clock issue interval for independent additions. A chain in which every addition needs the preceding sum still pays the dependency delay. Selected x87 instructions can pair with a following `FXCH`, an exchange of stack positions. This gives software a way to bring an independent operand to the top without always spending an extra issue clock.

## MMX and packed integers

The Pentium with MMX technology introduces eight 64-bit names MM0 through MM7. One register can hold eight bytes, four words, or two doublewords for operations on several independent values in parallel. Each element position is called a **lane**. Carries between lanes are suppressed.

```text
byte position          7    6    5    4    3    2    1    0
first input          250   10  255    0  120  200   90    1
second input          20   15    1    3  120  100   40    2
PADDB                 14   25    0    3  240   44  130    3
PADDUSB              255   25  255    3  240  255  130    3
```

*Figure 5.7. The same lanes with wrapping and unsigned saturation. All values in this example are decimal.*

Adding brightness to a row of eight-bit pixels usually calls for saturation. A value of 250 plus 20 should stay bright. For signed audio samples a signed saturating word addition can limit each result to −32768 through 32767. Pack and unpack operations change the arrangement of lanes, for example to widen bytes to words before doing intermediate arithmetic.

MMX registers alias the low 64 bits of the eight physical x87 registers. The names are fixed to physical positions, independent of the x87 stack ordering. Ordinary MMX instructions mark the floating-point tags occupied. `EMMS` marks them empty when the packed work ends. It does not reconstruct earlier floating-point values. A routine must finish or save live x87 calculations before reusing the storage and execute `EMMS` before returning to code that expects an empty x87 stack.

## Identifying the processor in front of you

A family name leaves several board-level questions open. The following examples describe common Intel desktop parts.

| Part | External data path | On-chip instruction and data cache | Numeric hardware |
|---|---|---|---|
| 386SX | 16 bits | None | Optional 387SX |
| 386DX | 32 bits | None | Optional 387DX |
| 486SX | 32 bits | 8 KiB unified | No working on-chip x87 available |
| 486DX and DX2 | 32 bits | 8 KiB unified | Integrated x87 |
| IntelDX4 | 32 bits | 16 KiB unified | Integrated x87 |
| Desktop Pentium | 64 bits | 8 KiB each | Integrated x87 |
| Desktop Pentium MMX | 64 bits | 16 KiB each | Integrated x87 and MMX |

The suffix SX changes meaning between the two generations. The 486SX retains the 32-bit external data path. Installing a 487SX upgrade on a suitable board hands execution to a complete processor with numeric hardware. A 387 alongside a 386 remains a separate participant in bus transactions.

A DX2 commonly runs its core twice as fast as the external clock. A 100 MHz IntelDX4 commonly triples a 33⅓ MHz clock. Original 486 cache behavior cannot be assumed for write-back enhanced versions. The motherboard must support the relevant pins and cache protocol. Likewise the first 60 and 66 MHz Pentiums, later clock-multiplied desktop parts, and the Pentium OverDrive for a 486 board have different electrical or bus requirements. The table's 64-bit path describes the native Pentium desktop interface.

Firmware can save a processor signature from DX immediately after reset. For example, 0308h and 2308h distinguish particular 386DX and 386SX revisions. Software running much later can test whether it can change the ID bit in EFLAGS, bit 21, restoring the original flags afterward. A changeable ID bit indicates support for `CPUID`. Early 486 processors lack it. With EAX zero, `CPUID` returns the highest basic function and a vendor string in EBX, EDX, ECX order. If function 1 is available it reports a signature in EAX and feature bits in EDX, including bit 0 for an on-chip floating-point unit and bit 23 for MMX.

On supporting Pentiums, `RDTSC` reads a 64-bit time-stamp counter into EDX and EAX. A difference of 1500 counts at a steady 150 MHz spans 10 microseconds. The same interval on a 50 MHz host clock contains 500 bus clocks. Interrupts, cache misses, and the measurement instructions themselves can all contribute to the interval. To distinguish them, the next step is to examine what actually crossed the pins.

---

[← Protection, paging, and interrupt delivery](PC-Hardware-Guide-04) · [Contents](PC-Hardware-Guide) · [The processor bus →](PC-Hardware-Guide-06)
