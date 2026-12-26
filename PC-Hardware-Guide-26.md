# 26. Two processors on one board

One processor changes a sample count from 7 to 8. The second processor reads the count. The memory controller supplies 7, and all the electrical timing requirements are met. On a dual Pentium board this can be the first part of a perfectly successful read. The second processor can discard that result, arrange for the updated value to reach memory, and repeat its request.

The extra socket changes three parts of the system. Two processors must take turns on the memory bus, keep private copies of memory consistent, and deliver interrupts to the right destination. Each problem has its own signals and rules.

## What the sockets share

In **symmetric multiprocessing** (SMP), a single operating system can run ordinary work on any of several processors sharing main memory. Each processor has its own registers, instruction stream, privilege state, page translation buffers, and internal caches. Both can run at full speed when their work stays inside those resources. They compete for bandwidth when they need the board.

Consider a pair of Pentiums with integrated local interrupt controllers and support for the private dual-processor interface. This is a particular hardware design. Earlier multiprocessor boards could use external controllers such as the 82489DX and separate arbitration logic. The first 60 and 66 MHz Pentiums lack the integrated local controller used in this example.

An **advanced programmable interrupt controller** (APIC) is divided here into a local unit at each processor and an I/O unit connected to devices. The message bus can deliver an interrupt while the processor bus carries memory data. Conversely, owning the memory bus gives a processor no special priority for interrupt delivery.

```text
              +----------------+          +----------------+
              | processor A    |          | processor B    |
              | core, caches   |<-------->| core, caches   |
              | local APIC     | private  | local APIC     |
              +--+-----------+-+ signals  +-+-----------+--+
                 |           |              |           |
                 |           +------+-------+           |
                 |                  |                   |
                 |          shared host bus             |
                 |                  |                   |
                 |        +---------+---------+         |
                 |        | memory controller |--- RAM  |
                 |        | and I/O bridges   |         |
                 |        +-------------------+         |
                 |                                      |
                 +----------- APIC message bus ---------+
                                    |
                               +----+-----+
                device lines ->| I/O APIC |
                               +----------+
```

*Figure 26.1. Private arbitration and cache signals run between sockets. Interrupt messages use a separate three-wire bus.*

## Taking turns on the host bus

The most recent master (MRM) holds the bus grant. The other processor is the least recent master (LRM). The primary processor starts as MRM. These roles then follow ownership. Either processor can hold either role after startup.

The LRM asserts the private bus request PBREQ# when it needs a turn. The MRM grants a turn with PBGNT#. In the absence of another request the current master can stay parked, holding the right to start another cycle even while the bus is idle. On a grant, the request and grant roles change sides.

When address pipelining is available, a grant can let one processor put its next address on the bus before the other has finished its data phase. The system logic still sees an ordered stream of requests with the ordinary rules for ADS#, NA#, and BRDY#. It must observe turnaround time for a change in data direction. The private handoff need not add a separate idle interval of its own.

A locked update normally keeps the other processor out until the sequence finishes. An important exception arises if the other processor holds the only current copy of the operand. The hardware can arrange the required write-back before the locked operation proceeds on current data. No unrelated update may enter between the successful read and write parts of the operation.

## A read that has to run twice

Both sockets observe memory cycles on the common bus. Checking another master's address against local cache tags is called **snooping**. The private response PHIT# reports a valid copy in the other processor. PHITM# additionally identifies a modified copy. These pins connect the pair directly. The public HIT# and HITM# pins report the results of external inquiries and need not change during a private check.

Use an aligned 32-byte line starting at 00102000h. Our counter occupies four bytes beginning at 00102008h. Initially both processors lack the line and memory holds 7. Assume the controller permits write-back and no other cache holds a copy.

| Event | A's data cache | B's data cache | Memory |
|---|---|---|---|
| A reads the counter | Exclusive, 7 | Invalid | 7 |
| A stores 8 | Modified, 8 | Invalid | 7 |
| B starts a read and A signals PHITM# | Modified, 8 | Fill cannot be used | 7 |
| A writes back the line for sharing | Clean copy, 8 | Waiting to retry | 8 |
| B repeats its read | Shared, 8 | Shared, 8 | 8 |

A's first store required no external data transfer. The controller had no way to supply 8 on B's original request from DRAM alone. On detecting the modified hit, B allows the bus transaction to finish but ignores the returned data. Ownership passes to A for the write-back and back to B for the retry. On the successful fill, a private hit tells B to keep the line shared even if the board would otherwise permit exclusivity.

![A modified line forces processor B to discard old data and read again](https://raw.githubusercontent.com/wiki/drhelius/Geardox/pc-hardware/figures/snoop.svg)

*Figure 26.2. DRAM still holds 7 when the first read starts. Only processor A has the new value. The write-back makes 8 available for the retry.*

Suppose B now writes 9. Because the line is shared, B makes an external write. A observes the write and invalidates its copy. B can obtain exclusive ownership if the controller allows it. On A's next read, the system once again has to establish which copies exist. The essential property is **coherence**. The two processors must agree on the sequence of writes to this location.

### Independent variables in the same line

Place A's counter at 00102008h and B's at 0010200Ch. Each processor increments only its own counter. Their arithmetic is independent, but both counters occupy the same cache line. A write by one processor can invalidate the other's copy of its own counter. This is **false sharing**.

Move B's counter to 00102020h, the next aligned line. Once each processor has its line exclusively, thousands of local increments may need no intervening host transfers. Padding a structure by a few bytes can save whole 32-byte transfers. The reverse tradeoff applies to read-only data, where packing values together can reduce the number of fills.

## Making an update indivisible

Coherence alone cannot make three separate instructions behave as one operation. Imagine both processors adding one to the same counter.

```text
step        processor A              processor B             counter
  1         load 7                                              7
  2                                  load 7                     7
  3         add 1 to register                                   7
  4                                  add 1 to register          7
  5         store 8                                             8
  6                                  store 8                    8
```

*Figure 26.3. All reads and writes can be individually correct while one increment is lost.*

A single `LOCK INC DWORD PTR [counter]` on each processor makes each complete increment indivisible. Starting from 7, the two updates then leave 9. Disabling interrupts on A would still let B run its own sequence. A local interrupt mask and a shared memory lock solve different problems.

To protect several fields together, a program can use a separate lock word. An `XCHG` between a register and memory implicitly locks the exchange. Start with a free word containing zero. A processor exchanges a one for the word. Receiving zero means it acquired the lock. Receiving one means someone else held it. A waiting processor can use ordinary reads while the word remains one and attempt another exchange when it sees zero. Repeated locked exchanges while the owner works would keep demanding the shared bus.

The owner updates all protected fields, then publishes the free value. All participants must follow the same convention. A handler that interrupts the owner on the same processor and waits for that lock can wait forever. The owner cannot resume to release it. Systems that share data with interrupt handlers must account for both local interruption and concurrent execution elsewhere.

### In what order can another processor see the results?

**Ordering** concerns the relation between operations, including operations on different locations. On the Pentium, ordinary writes become visible to other observers in program order. A processor can, however, satisfy an internal read hit while an earlier write to another address waits in its buffer. The host bus can look perfectly ordered even when this has happened inside a core.

For a simple producer and consumer using ordinary coherent RAM, the producer can store a value in a buffer and then set a ready flag. The consumer tests the flag before reading the buffer. This reasoning assumes the machine instructions preserve the stated order, that the flag itself is accessed atomically, and that the producer waits for permission before reusing the buffer. A compiler also needs the correct synchronization instructions or language operations to preserve those assumptions.

A second example exposes a different hazard. A and B each set a separate flag and then immediately inspect the other flag. Each read might find an old cached zero while its own store is still waiting. Reasoning from store order alone cannot establish that one processor must see the other's new flag. A protocol based on a locked exchange provides an explicit point of agreement.

Device writes present an additional boundary. A bridge may have accepted a command and still be waiting for a turn on the expansion bus. A lock shared by the two processors can coordinate who issues the command. To learn whether the device has acted on it, software needs the completion indication defined by that device and bridge.

## Routing an interrupt to one processor

The I/O APIC has a **redirection table**. An entry associates an input pin with a vector, destination, delivery mode, trigger mode, polarity, and mask. These fields separate three numbers that can otherwise be confused. An adapter can be wired to input 11, assigned vector 51h, and targeted at local APIC ID 1. The handler is selected through IDT entry 51h on the receiving processor.

In fixed delivery the selected destination receives the stated vector. In lowest-priority delivery a local unit already handling or awaiting the same vector can claim the message when focus checking is enabled. Otherwise the eligible local units arbitrate to decide which processor should accept the work. On these Pentiums the arbitration priority includes information about pending and in-service interrupts and software priority. The result need not pick the processor running the shortest program.

The APIC bus has a clock, PICCLK, and two open-drain data wires, PICD0 and PICD1. A transmitter can pull a wire low or release it. The electrical encoding uses low for a logical one. Contending transmitters inspect the shared wires and withdraw during arbitration until one remains. Rotating arbitration priority gives other agents a chance on later messages. End-of-interrupt messages receive special priority.

At an example PICCLK of 12.5 MHz, one period is 80 ns. A 21-clock short message occupies 1.68 microseconds. A 14-clock end-of-interrupt message occupies 1.12 microseconds. A lowest-priority message requiring the full 34-clock arbitration sequence takes 2.72 microseconds. These are message lengths on the interrupt bus. They exclude waiting to send, time blocked by processor priority, entry through the IDT, and device service.

### Registers local to each socket

The integrated local APIC occupies a 4 KiB physical window at FEE00000h on this design. Treat its registers as uncached device data. Both processors can read FEE00020h and get different answers. Each reads its own ID register internally, without an ordinary external ADS# request for that data.

| Offset | Register | Role |
|---|---|---|
| 020h | Local APIC ID | Identifies this destination in bits 27 through 24 |
| 080h | Task priority, TPR | Software threshold for maskable vector classes |
| 090h | Arbitration priority, APR | Local priority used in lowest-priority arbitration |
| 0A0h | Processor priority, PPR | Effective threshold including service in progress |
| 0B0h | End of interrupt, EOI | Write zero to end the highest-priority service |
| 0F0h | Spurious vector | Supplies a fallback vector and software enable bit 8 |
| 100h–170h | In-service registers, ISR | Vectors currently being serviced |
| 180h–1F0h | Trigger mode registers, TMR | Edge or level information by vector |
| 200h–270h | Interrupt request registers, IRR | Pending vectors |
| 300h, 310h | Interrupt command register, ICR | Send a message to another local APIC |
| 320h | Local timer entry | Selects vector, mask, and timer mode |
| 350h, 360h | Local interrupt entries | Control LINT0 and LINT1 |
| 380h, 390h | Timer initial and current counts | Start the timer and observe its progress |
| 3E0h | Timer divide configuration | Selects the timer clock divisor |

The three vector bitmaps each contain eight 32-bit groups spaced 10h bytes apart. Vector 51h is decimal 81, so its request appears in group 2, bit 17, at local offset 220h. A set request bit records pending work. It cannot count several identical events. A device with a receive queue may need the handler to drain several items on one entry.

For ordinary fixed delivery, the high nibble of the vector gives its priority class. Suppose TPR is 40h and the highest vector in service is 52h. The effective processor priority class is 5. Vector 51h must wait. Vector 61h can interrupt if the processor permits maskable interrupts. After an EOI for 52h the class drops to 4, assuming nothing else is in service. The pending 51h then becomes eligible.

### A level-triggered request from start to finish

1. A device asserts its line. The unmasked I/O APIC entry sends the programmed message and records acceptance of the level request in its remote IRR state.
2. The destination local APIC records the request. When priority and IF permit, the processor enters the handler through its IDT. The vector moves into service.
3. The handler reads device status and clears the condition that held the line active. With a shared line it checks the other possible sources as well.
4. The handler writes zero to the local EOI register. The local unit retires the highest-priority in-service vector and sends an EOI message for the level-triggered interrupt. The I/O unit clears the corresponding remote state. A still-active line can now cause another request.
5. The handler restores processor state and returns with `IRET`.

On this Pentium the low four bits of the spurious vector are fixed at one. With FFh selected, for example, the operating system needs a handler at IDT entry FFh. A spurious local APIC vector has no corresponding in-service bit. Sending an EOI for it could retire an unrelated interrupt. Legacy routing also deserves care. A local input configured for ExtINT can pass a request from an 8259A-compatible controller and obtain its vector through the external acknowledge sequence. An ordinary fixed APIC message already contains its vector.

Each local APIC also has a 32-bit countdown timer. With a 60 MHz host clock and a divisor of 16, it counts at 3.75 MHz. An initial count of 37,500 gives a 10 ms interval. In periodic mode the count reloads automatically. In one-shot mode the timer stops at zero. The timer derives its rate from the host clock, even if the core runs at 120 MHz and the message bus at 12.5 MHz.

## Starting the second socket

The two processors have different responsibilities at reset. In this example the primary fetches from FFFFFFF0h. The second processor waits for a **startup interprocessor interrupt** (startup IPI). Hardware must have enabled the local APIC interface. In the default wiring the primary and secondary obtain physical APIC IDs 0 and 1. The four ID inputs share byte-enable pins at reset and the second processor inverts the low ID bit. Physical ID Fh is reserved for broadcast.

The bootstrap processor initializes enough RAM and system logic for both processors to run. It places a small real-mode startup routine in an available 4 KiB page below 1 MiB. For example, choose physical address 00008000h. The startup vector is 08h, the address divided by 1000h.

```text
primary processor                             second processor
-----------------                             ----------------
initialize memory                             wait for startup
install code at 00008000h
prepare private stack and shared ready word
select destination APIC ID 1
send startup IPI, vector 08h  ------------->  CS = 0800h, IP = 0000h
                                              establish private stack
                                              load tables and enter protected mode
                                              initialize local interrupt state
observe ready word             <-------------  publish ready word
assign work                                   accept work
```

*Figure 26.4. Startup vector 08h names a physical page. It does not invoke exception vector 8.*

To send the message the primary writes the destination in the high part of the ICR at offset 310h, then triggers transmission by writing the low part at 300h. Delivery mode binary 110 selects startup. A processor already running ordinary code ignores a startup message outside the required waiting state. An INIT IPI can return a target to the startup wait. Software checks delivery status and separately waits for the second processor to report progress. A sent message alone cannot prove that the startup page contained working code.

Both processors can now run the same operating system, but their hidden state remains separate. If one processor replaces a page table entry, coherence can make the new entry visible as memory without removing an old translation from the other processor's TLB. The first processor can send a fixed IPI requesting invalidation. The second invalidates the translation and acknowledges completion through shared memory. Only after all affected processors have done so can the system safely reuse the old frame. This exchange relies on shared bus access to update the table, coherent memory to publish the change, and a directed interrupt to remove the obsolete translation.

---

[← Portable PCs and power management](PC-Hardware-Guide-25) · [Contents](PC-Hardware-Guide) · [Compatible processors and CPU upgrades →](PC-Hardware-Guide-27)
