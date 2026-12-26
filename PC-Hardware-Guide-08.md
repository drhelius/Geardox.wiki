# 8. Expansion from ISA to the local bus

A 486 executes a word write to a display adapter. The board sees two enabled bytes. How does it find out whether to send one word, two bytes or nothing at all to the expansion slots?

On a classic AT board, the answer comes from the addressed card during the transfer. There is no central list telling the CPU the width of every address. Several generations of PC expansion grew out of the need to make this decision earlier, move more bytes per decision and give other bus masters a fair turn.

## Reading an ISA connector

The original part of an Industry Standard Architecture (ISA) connector carries eight data lines, SD0 through SD7. It also carries twenty address lines, SA0 through SA19, enough to select a byte in the first MiB. The AT extension adds SD8 through SD15, early address lines LA17 through LA23, more request lines and signals for wider transfers. The full 24-bit address selects any byte from 000000h through FFFFFFh, a span of 16 MiB. A processor with a larger address range can still have an ISA card that sees only the bottom of that range.

The two address groups overlap for a reason. **LA** carries an early, unlatched address. A fast decoder can begin its decision on those wires. **SA** provides an address that stays useful through the command. The bus address latch enable, BALE, gives cards a way to retain the early information. A card needing the upper bits must observe when they are valid. Sampling them late during a long transfer can give the address of a different request.

| Signal group | Job during a normal processor access |
| --- | --- |
| MEMR#, MEMW# | Read or write memory on the extended channel |
| SMEMR#, SMEMW# | Commands restricted to the first MiB, for the original connector |
| IOR#, IOW# | Read or write a port |
| AEN | High during ordinary system DMA ownership so unrelated port decoders can stay off |
| IOCHRDY | Low asks the controller to stretch a transfer |
| MEMCS16#, IOCS16# | Card signals a 16-bit memory or port path |
| SBHE# | Select the high byte lane of a 16-bit path |
| RESET DRV | Active-high reset on the expansion channel |

The slot also supplies ground, power and clocks. The roughly 14.31818 MHz **OSC** signal is an oscillator reference, distinct from the slower channel clock. The channel clock itself can be divided down from the host or generated separately. A value near 8 MHz is common. An adapter counting OSC pulses and an adapter counting channel periods can disagree about elapsed time if the board changes its host divider.

### A word write down to the lanes

For a 16-bit target, SA0 and SBHE# carry a compact description of the bytes being requested. In this table zero on SBHE# means asserted.

| SA0 | SBHE# | Selected bytes | Wires |
| ---: | ---: | --- | --- |
| 0 | 1 | Even byte | SD7…0 |
| 1 | 0 | Odd byte | SD15…8 |
| 0 | 0 | Both at an even boundary | SD15…0 |
| 1 | 1 | No byte in this encoding | — |

For a word value B72Ah at memory address A0000h the even byte is 2Ah and the odd byte B7h. A 16-bit memory adapter can take both at once. If the board detects an eight-bit path, it can send 2Ah on the low wires at A0000h, then B7h on those same wires at A0001h. The bridge has to steer the second byte across the bus. A write beginning at an odd address on a 16-bit path also crosses a word boundary and must be split.

![The low byte and high byte use the same eight data wires in sequence](https://raw.githubusercontent.com/wiki/drhelius/Geardox/pc-hardware/figures/isa.svg)

*Figure 8.1. The bridge stores the second byte while the card accepts the first.*

The original fast memory-width decision uses LA23…17 alone. These seven bits leave 17 lower address bits unspecified, so the smallest region they can distinguish is **128 KiB**. The card can decode its own smaller window later, but the early width indication already applies to the region. Two cards can occupy disjoint windows and still interfere if one announces a 16-bit memory path where the other needs eight. The I/O width decision is made on a different schedule, with more time for port decoding.

## Timing a channel access

Call the channel clock BCLK for this example. In the conventional timing used here, a 16-bit target gets three periods by default and an eight-bit target gets six. The address appears early, then the board supplies the latched address and issues the appropriate command. Compared with a 16-bit memory access, an eight-bit memory access or any I/O access allows an extra half period for decoding before the command.

```text
Elapsed BCLK       0       1       2       3       4       5       6
                   |-------|-------|-------|-------|-------|-------|
16-bit default     [   address and transfer  ]
8-bit default      [           address and transfer                ]
8-bit plus wait    [           address and transfer                ] + 1
```

*Figure 8.2. Occupancy on one conventional controller. The brackets cover the entire access, including the time before the command becomes active.*

A slow target pulls IOCHRDY low early enough for the controller to detect it. The controller extends the command until the card releases the line and the release has been sampled. A different input, NOWS# or zero wait, can shorten eligible cycles. In this timing scheme a 16-bit memory transfer can shrink to two clocks. A 16-bit I/O transfer cannot use the same shortcut because its command starts later. Chipsets offer other programmable defaults. A setup field labeled *one wait* has meaning only together with the underlying cycle.

At 8⅓ MHz these defaults give 360 ns for one word or 720 ns for one byte. A 64,000-byte picture sent in aligned words requires at least 11.52 ms under these assumptions. Byte writes take 46.08 ms. The factor of four comes from twice the width and half the time. Processor instruction overhead, arbitration and waits all come on top.

**Recovery time** is a quiet interval between commands. An adapter may accept one command at full speed yet need a pause before another. On an EISA board following the classic ISA compatibility timing, separate processor cycles to ISA ports leave at least 2½ BCLK between the end of one I/O command and the beginning of the next. At 8⅓ MHz that gap alone is 300 ns. A memory copy benchmark cannot tell you the gap between two port writes.

### Becoming a master

An ISA master can use a DMA request line to ask for the bus. The board's DMA channel is put into **cascade** mode so the grant passes control to the card. After the corresponding acknowledgment the card asserts MASTER# and takes responsibility for generating addresses and commands. The card still has to release the bus for other users, including refresh. A device asking the board to transfer one byte for it uses the same family of request wires in a different way, which we will examine in Chapter 11.

## Finding a place for a card

Early cards use jumpers or switches to select a port range, a memory window, an interrupt input and sometimes a DMA channel. Two outputs driving the same data wires can corrupt reads. Two devices listening to the same write can both change state. An adapter decoding only the low ten port bits sees 0300h and 0700h as identical. The alias repeats every 400h. An inventory built from the labels on switches alone can miss this problem.

**ISA Plug and Play** gives cooperating cards a shared configuration interface. Software writes a special initiation sequence to the address port at 279h. A write-data port at A79h and a programmable read-data port let it communicate with the cards. The first challenge is to select one when none has an assigned number.

Each card has a 72-bit serial identifier including a checksum. The host performs two reads per bit. A card with a one drives 55h and then AAh. A card with a zero releases the bus and listens. If it sees the driven pair it drops out of this round. Cards still tied continue. At the end, software can give the survivor a **card select number** and repeat the procedure with the remaining cards. One round takes 72 × 2 = 144 data reads, plus the commands that control the procedure. Two cards with identical identifiers would survive together and receive the same number.

The selected card describes its **logical devices**, individually configurable functions such as a sound engine and a game port. Software chooses resources, programs the registers and activates each function. Older fixed cards do not join the exchange. Their resources still have to be reserved. A configuration that works until a particular legacy card is inserted is often a resource conflict.

## Two ways to widen a system bus

**Micro Channel Architecture** (MCA) uses new connectors and a new setup protocol. The board selects one slot for setup. Software reads the adapter identification bytes and programs **programmable option select** (POS) registers through a common window beginning at 0100h. The selected slot gives those port numbers a private meaning. Outside setup the adapter responds at its assigned addresses.

For a basic transfer the master supplies address and status. An address latch signal marks the early information. The command signal controls the transfer, and a card can withdraw channel ready to extend it. Arbitration is distributed among contenders under central control. Each contender presents a four-bit priority level and compares the shared lines with its own value, most significant bit first. A dominant zero removes contenders offering a one at the first differing position. Level 5, binary 0101, beats level 10, binary 1010, on the very first bit. Fairness rules limit repeated wins. Level-sensitive interrupt lines support sharing when the handlers examine each possible source.

**Extended Industry Standard Architecture** (EISA) puts an extra tier of contacts deeper in the slot. An ISA card reaches the original contacts. An EISA card can reach additional address and data lines for a 32-bit transfer. The controller recognizes the kind of target and generates a compatible cycle for an old card. Slot-specific configuration and board identification allow a setup utility to plan resources. A central arbiter handles requests from bus masters.

An ordinary EISA transfer uses an address phase marked by START# and a command phase marked by CMD#. An eligible compressed processor cycle can take 1½ periods. In a negotiated burst the two ends carry on at successive addresses, approaching one 32-bit transfer per BCLK. At 8⅓ MHz that gives 33⅓ MB/s after startup. A burst must stop or pause when the target, address boundary or arbitration rules require it. An ISA adapter plugged into that same board retains its slower protocol.

## Taking the shorter route

The VESA Local Bus attaches a second connector beyond the ordinary expansion connector. The extra contacts carry a 486-like address and data path, byte enables and local control signals. A display card can use ISA for some compatibility functions and the local connection for fast memory traffic.

A local read progresses as follows.

1. The master presents address, byte enables and status and marks the start with ADS#. The local bus clock is LCLK.
2. A local target recognizes the request and asserts LDEV#. The system controller samples this indication to decide whether the slower channel should start a cycle. The sampling point depends on clock speed and controller design.
3. The target supplies data and asserts LRDY# for completion. The controller supplies the processor with the appropriate ready indication. A bridge can insert a wait in this path.
4. The target releases the data and response lines according to their hold and turnaround requirements.

For a local bus master, LREQ# and LGNT# arrange ownership before the transfer. A disk card can therefore move data on the fast path too. The physical limit is the load on the local signals. Every connector, trace stub and input adds delay. A 50 MHz 486 with a 20 ns period can be a harder electrical problem than a 66 MHz DX2 with a 30 ns external period.

A separate peripheral bus trades that close electrical coupling for a bridge. It can hold a steady frequency across processor upgrades and provide a uniform way to identify every function. That is the design we meet next.

---

[← The memory system](PC-Hardware-Guide-07) · [Contents](PC-Hardware-Guide) · [PCI and the chipset →](PC-Hardware-Guide-09)
