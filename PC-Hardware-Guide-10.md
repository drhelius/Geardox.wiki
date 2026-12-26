# 10. From an interrupt pin to a handler

A keyboard byte arrives while a disk controller is asking for service. The processor has one ordinary maskable interrupt input, INTR. Both devices need an answer. How does the machine choose a handler, and what happens to the request that loses?

The **programmable interrupt controller** (PIC) provides the missing state. A conventional AT has the equivalent of two 8259A controllers. Each accepts eight request inputs and has one interrupt output. The second controller's output goes to input 2 of the first, which leaves fifteen independent external positions. This connection is called a **cascade**. We will call the controller nearest the CPU the primary and the other the secondary.

![Interrupt routing through the two controllers to the processor](https://raw.githubusercontent.com/wiki/drhelius/Geardox/pc-hardware/figures/interrupts.svg)

*Figure 10.1. Inputs are listed in ordinary fixed priority order. A request on the secondary competes as input 2 at the primary.*

## Pending, masked and in service

Each controller has three important eight-bit registers. Bit numbers correspond to local inputs, numbered 0 to 7.

| Register | Meaning of a one | How it changes |
| --- | --- | --- |
| Interrupt request register (IRR) | A request awaits selection | Input logic records a request. Acknowledgment accepts the selected request. |
| Interrupt mask register (IMR) | This input is excluded from selection | Software writes a mask byte. |
| In-service register (ISR) | This priority level is being serviced | Acknowledgment sets it in normal operation. An end-of-interrupt command clears it. |

An edge-sensitive input registers a low-to-high transition. On a discrete 8259A the device must keep the request high through the falling edge of the first interrupt acknowledge pulse (INTA#). To request again it has to return low and rise again. If several events occur while one request is pending, the IRR bit has room for only one. A UART, the device that converts between bytes and serial bits, can have a queue containing many received characters behind that single bit.

A level-sensitive input represents a continuing condition. The device asserts it until the condition has been serviced. Once the priority block is removed, an active level can cause another interrupt immediately. PCI boards commonly combine level-sensitive inputs for routed PCI requests with edge-sensitive inputs for traditional ISA devices. An **edge/level control register** (ELCR) selects the behavior on lines that support it. The PIIX places these controls at 4D0h and 4D1h. Several fixed board inputs can operate only as edges.

The PIC mask controls selection. The IF flag in the processor controls acceptance of ordinary maskable interrupts. A device can also have a local interrupt enable. Closing any one of these gates can stop the routine from running, but it does not necessarily stop the device receiving data.

## Priority with two controllers

In ordinary fixed priority mode, input 0 wins, followed by 1 through 7. A level in service blocks requests at the same or lower priority. A higher-priority request can interrupt a running handler if the CPU is accepting interrupts. At the primary, the eight secondary inputs together occupy the position of input 2.

```text
Highest   0   1   [ 8   9   10   11   12   13   14   15 ]   3   4   5   6   7   Lowest
                   <------- secondary controller ------->
```

*Figure 10.2. Priority for simultaneous eligible requests with neither controller already in service.*

Consider IRQ14 for the disk and IRQ1 for the keyboard. IRQ14 sets secondary IRR bit 6. The secondary raises its output, setting primary IRR bit 2. IRQ1 sets primary IRR bit 1. If all of these are pending when selection occurs, the keyboard wins. Once its service bit clears, the primary can accept input 2. An IRQ3 arriving in the meantime normally waits behind the disk.

Now let the disk enter service before the keyboard byte arrives. At this point primary ISR bit 2 and secondary ISR bit 6 are set. IRQ1 can preempt if IF permits. IRQ8 has high priority inside the secondary, but normal fully nested operation still has the primary's level 2 in service. This can hold up another request from the same cascade. A special fully nested mode changes that rule and requires more care when ending service.

## The two acknowledge cycles

The PIC raises INTR. When the CPU accepts it, the bus interface performs an **interrupt acknowledgment**, traditionally signaled to the controllers as two INTA# pulses. A modern bridge can generate those pulses internally from a processor interrupt-acknowledge transaction. These are bus operations of variable length.

```text
Event                 Request        First acknowledge      Second acknowledge
Secondary input 6     asserted       selected               in service
Primary input 2       pending        selected               in service
Cascade selection     —              primary sends 010      secondary selected
Vector on data bus    —              —                      secondary base + 6
```

*Figure 10.3. Ordinary 8086-compatible acknowledgment for IRQ14. The numbers in the cascade selection identify the secondary's connection to the primary.*

During the first acknowledgment the primary resolves the request, updates its service state and supplies the cascade identity when appropriate. On the second the selected controller supplies the vector. The CPU uses that number to locate the entry described in Chapter 4. A software interrupt instruction using the same vector performs no external acknowledgment. The matching routine cannot infer solely from the vector that a PIC service bit was set.

The traditional firmware mapping starts the primary at vector 08h and the secondary at 70h. IRQ1 uses 09h. IRQ14 uses 76h. Some primary vectors overlap processor exceptions in protected mode. A common operating system arrangement moves the two blocks to 20h and 28h. Under that arrangement IRQ14 becomes 2Eh. An IRQ number identifies wiring, while a vector identifies a dispatch entry.

### Programming the pair

The primary uses ports 20h for commands and 21h for data. The secondary uses A0h and A1h. An **initialization command word** (ICW) begins or continues a configuration sequence. The first goes to the command port. The remaining bytes go to the corresponding data port. Here is a complete choice of initialization words for edge-triggered cascaded controllers in 8086 mode with manual completion.

| Step | Primary | Secondary | Meaning |
| --- | --- | --- | --- |
| ICW1 | 11h | 11h | Begin initialization, cascade present, ICW4 follows |
| ICW2 | 20h | 28h | Aligned vector bases |
| ICW3 | 04h | 02h | Primary has a secondary at bit 2. Secondary identifies itself as input 2. |
| ICW4 | 01h | 01h | 8086 mode, normal end of interrupt |

Software prevents interrupt delivery while the mapping and handler table disagree, respects port recovery time and establishes the desired masks before allowing delivery. In ordinary operation a write to either data port updates its IMR. To allow only IRQ14 through this pair, the primary needs bit 2 clear and the secondary needs bit 6 clear. The masks are FBh and BFh. A working system normally enables other lines as well.

An **operation command word** (OCW) changes behavior after initialization. Writing 0Ah to a command port selects IRR for subsequent command-port reads. Writing 0Bh selects ISR. Reading the data port returns the mask. Read selection persists, so two routines inspecting the same PIC can disturb one another's choice.

## Finishing the job

The interrupt handler has three separate responsibilities. It services the device so its request can go away, ends service at the controller and returns to the interrupted program with the appropriate processor state. Returning with `IRET` handles only the last part.

An **end of interrupt** (EOI) command of 20h to the command port clears the highest-priority in-service bit in ordinary fully nested mode. A specific EOI of 60h plus the local input number names a particular bit. For a genuine IRQ14 under normal manual completion, send the secondary its EOI first, then the primary. Clearing only the secondary leaves the primary's cascade priority blocked. IRQ0 and IRQ1 may still work while the disk and many other devices appear dead.

A level-sensitive device should have its cause cleared before the line is allowed to trigger again. When two cards share a line, check the status of both and handle all active causes. On an edge-sensitive input, leaving the pin permanently high prevents a new rising edge. The two faults look quite different on a trace. One can give a dense stream of entries and the other just one.

### Spurious vectors

A request can disappear after INTR rises but before acknowledgment resolves it. An 8259A with no eligible request at that point supplies the vector for its local input 7 without setting the corresponding ISR bit. A routine handling a possible **spurious interrupt** checks the service register in normal manual-EOI mode.

- For an apparent IRQ7 with primary ISR bit 7 clear, there is no corresponding primary service to end.
- For an apparent IRQ15 with secondary ISR bit 7 clear, the primary may already have accepted its cascade. In the usual spurious IRQ15 case send an EOI to the primary alone.
- If the appropriate bit is set for a genuine request, use the normal service path. Nested service on the same level requires tracking the existing service state.

## The path that bypasses the PIC

A **nonmaskable interrupt** (NMI) has its own CPU input and uses vector 2. On AT boards, memory parity failure and the channel error signal IOCHCK# are common sources. The board can latch the cause so that firmware can inspect it after entry. Traditional port 61h exposes parity and channel error indications in bits 7 and 6. Port 70h combines a real-time clock register index with a board NMI mask in bit 7. Writing a one in that bit inhibits the board's NMI path.

Clearing IF leaves this path active. Disabling the board's NMI gate is a separate operation and can hide a hardware error. A diagnosis should distinguish a bad memory byte, a card reporting a bus problem and a perfectly ordinary device interrupt that happens to arrive while the CPU is busy.

---

[← PCI and the chipset](PC-Hardware-Guide-09) · [Contents](PC-Hardware-Guide) · [Direct memory access on the AT →](PC-Hardware-Guide-11)
