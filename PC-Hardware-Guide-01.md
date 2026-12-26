# 1. Inside the PC

Press a key while a PC is drawing a picture. How long can the machine leave the key waiting? The screen keeps scanning, the keyboard sends a string of bits and the program continues to run. The processor could stop for several microseconds without disturbing either stream. Yet a few characters later the machine might lose input. To understand why, find the source of each clock and the storage between components.

The personal computers in this book belong to the **PC-compatible** family. They inherit a set of addresses and device connections from the PC/AT, an earlier 16-bit machine. A newer board can reproduce the same connections inside a few chips. This common arrangement is what the term **AT-compatible** means here. The 386, 486 and Pentium are successive families of processors that can run much of the same software.

## A machine laid flat

The **system board**, also called the motherboard, carries the processor, main memory and the circuits that connect them to the outside world. An **adapter** is a circuit that connects a particular kind of device to the computer. It might occupy a removable board, called a card, or sit on the system board itself. A **slot** is the connector for a card. Several slots may tap the same group of wires. Those shared wires and the rules for using them form a **bus**.

![Plan of a 486 system board with processor, memory sockets, cache, expansion connectors and supporting circuits](https://raw.githubusercontent.com/wiki/drhelius/Geardox/pc-hardware/figures/board.svg)

*Figure 1.1. A representative 486 board seen from above. Follow the numbered groups below. The drawing groups related parts and omits most small components.*

1. **Processor.** The central processing unit (CPU) fetches instructions and executes them. The large square package plugs into a socket here. A corner mark identifies the first pin. The socket determines the physical connections. Voltage, clock and signal compatibility determine which chips can actually run.
2. **Main memory.** Long, narrow modules carry dynamic random access memory (DRAM). A cell stores charge that leaks away. The board keeps its contents alive by periodically restoring rows, a process called **refresh**. Programs and their working data normally live here.
3. **Cache.** A cache keeps selected blocks of memory close to the processor. The small rectangular chips in this group use static random access memory (SRAM). They retain bits under power without refresh. One group holds the bytes. A smaller store holds **tags**, the address information that identifies those bytes. The processor may also have a cache inside its package.
4. **System logic.** A **controller** accepts requests and generates the signal sequence required by a device. A **bridge** accepts a transfer on one bus and carries it to another. The collection of chips that provides these and related functions is the **chipset**. The square chips here handle memory and expansion traffic.
5. **Expansion.** A long connector may contain several separate sections. A card with a short edge can use the first section while a wider card reaches the others. The extra section at the far end of two slots in this drawing connects the card much closer to the processor.
6. **Startup and housekeeping.** A nonvolatile memory chip holds **firmware**, the instructions available when power comes on. The chip acts as read-only memory (ROM) during normal operation. A small battery supports the time-of-day clock and, on many boards, a few dozen bytes of setup data. A keyboard controller exchanges bytes with the keyboard. An oscillator and clock distribution circuits provide timing.
7. **Power.** The supply feeds several voltages to the board. Broad copper paths distribute current. Small capacitors close to the chips supply short pulses of current while longer paths respond. A jumper is a removable link between pins, often used to choose a clock ratio, voltage or memory arrangement.

Look for the parts that are missing. A machine built around this board may put the disk interfaces, printer port and two serial ports on a single expansion card. Its monitor cable goes to a different card. A later board may bring almost all those connectors to the rear panel. A program can still communicate with those circuits in the same way.

## Following one byte

A **register** is a small storage location with a defined function. The CPU has registers of its own for operands, addresses and results. A device may present a register that returns the oldest received byte and another that reports whether a byte is available. The processor selects a location by presenting an **address** and a kind of operation. A **decoder** recognizes the combination and selects the circuit that should respond.

This book uses the suffix `h` for hexadecimal addresses and values. Bits are numbered from zero at the least significant end. A word on these processors is 16 bits, a doubleword 32 and a quadword 64. One KiB is 1,024 bytes and one MiB is 1,024 KiB. Transfer rates written in MB/s use a million bytes per second.

An **address space** is a set of numbered locations selected by a particular kind of request. The PC uses two main address spaces. The **memory space** holds ordinary memory, firmware and selected device windows. A **window** is a range of addresses through which the CPU can reach another store, such as memory on a display card. An access to a device through such a window is **memory-mapped input/output**. The separate **I/O space** has 65,536 numbered byte positions called ports. Special processor instructions read and write these ports. A memory read at address 60h and a port read at 60h are different electrical requests.

To **assert** a signal is to make it active. An **active-low** signal, marked with a final `#`, is asserted at a low voltage and released to its inactive state at a high voltage. For example, a low level on a pin labeled RESET# requests a reset.

Consider a keyboard byte already received by the board.

1. The keyboard controller stores the byte and sets a bit in its status register. The bit can stay set across thousands of processor clocks.
2. The CPU reads port 64h. The board decodes an I/O read, selects the controller and routes its status byte back to the CPU.
3. If bit 0 is set, the controller has output for the computer, often called the **host**. The CPU reads port 60h. The controller supplies the byte and releases that entry for reuse. On a machine with a mouse on the same controller, the software also needs to check which device supplied the byte.
4. The CPU stores the byte in a queue in memory. A program can take it later. The program may need several bytes to identify one key action.

The word *output* in step 3 takes the controller's point of view. A useful habit is to put a finger on the chip whose register you are reading. Identify its producer, its consumer and the operation that frees the storage. Reading an ordinary memory byte twice usually gives two copies. Reading a device data port twice may consume two different bytes.

### Three ways to get work done

Checking the status repeatedly is **polling**. A short wait can be cheaper than setting up anything more elaborate. For a human typing at a keyboard the CPU would spend most of its time asking the same question.

An **interrupt** lets a device request attention. Each interrupt request line has a number, written **IRQ** followed by that number. An interrupt controller records requests, chooses one and signals the CPU. At an eligible instruction boundary the CPU can save its place and enter a service routine. That routine reads the device, deals with the cause and tells the interrupt controller when service is complete. Several events can merge into one pending request. The receiving circuit still needs storage.

For a long stream, **direct memory access** (DMA) lets a circuit move data between a device and memory once the CPU has set up the transfer. An older card might request the services of a controller on the system board. A newer card might generate memory addresses itself. A circuit that can initiate bus transfers is a **bus master**. When several masters share a bus, an **arbiter** decides who gets a turn.

A disk adapter can use all three methods for one operation. Software polls until the adapter can accept a command, starts a DMA transfer, then takes an interrupt at completion. Moving the bytes, reporting completion and deciding what to do next are separate jobs.

## From addresses to wires

On a bus with a 32-bit data path, four groups of eight wires form four **byte lanes**. At a four-byte boundary, lane 0 carries the byte at the lowest address, lane 1 the next and so on. The CPU uses **little-endian** order for multibyte integers. The least significant byte lives at the lowest address.

| Byte address | 1000h | 1001h | 1002h | 1003h |
| --- | --- | --- | --- | --- |
| Lane on a 32-bit bus | 0 | 1 | 2 | 3 |
| Bytes of 12345678h | 78h | 56h | 34h | 12h |

A word at 1001h occupies lanes 1 and 2. A word at 1003h crosses to the next group. Even if both contain exactly two bytes, the second may require two bus transfers. A **byte enable** tells the receiver which lanes participate. A bridge to an eight-bit device may have to put the selected byte on the low eight wires for every transfer. An adapter that accepts a word in one operation may behave differently if software tries two byte operations.

A bus address also has a lifetime. A **latch** can hold it after the source has started doing something else. A **transceiver** can connect two sets of data lines in either direction and isolate them when neither side should drive through. A **buffer** can store data until the next part of the path is available. These simple functions account for much of the space between the CPU and a distant adapter.

## Three generations on the bench

The number in a processor name describes one part of a computer. Consider three common ways of surrounding that part. Each is a working design pattern. A particular manufacturer could combine features from adjacent generations.

### A 386 with a shared expansion channel

The 386 introduced a 32-bit programming model to this line of PCs. The 386DX carries 32 data bits to the board at once. The smaller 386SX carries 16. Both can add two 32-bit values internally. The difference becomes visible when those values must cross the pins.

Main memory sits on a fast path controlled by the chipset. Many boards add an external cache. The expansion connectors usually carry the older AT bus, often called **Industry Standard Architecture** (ISA). Its ordinary cards use eight or 16 data wires. A display adapter stores the picture in its own memory and repeatedly reads it to drive the monitor. The CPU can draw through a window onto that memory. Every such write may have to cross the slow expansion channel.

### A 486 with a local display path

The first 486DX brought a cache and a floating-point arithmetic unit onto the processor chip. The later 486DX2 could run its internal circuits at twice the board clock. A board could retain its external cache as a second level. The first level is **L1** and the second **L2**. A request satisfied in a cache is a **hit**. A **miss** has to go farther.

A **local bus** carries signals closely related to those at the CPU. The VESA Local Bus (VLB) extends many of the 486 bus signals to a small number of cards. A display write can finish there without crossing ISA. The keyboard and a sound card can stay on the old path. A faster display connection does little for the time a keyboard takes to transmit a byte.

### A Pentium with a separate peripheral bus

The original Pentium presents a 64-bit data path to the system board while retaining 32-bit general-purpose registers. The **host bridge** links the processor and memory system to the Peripheral Component Interconnect (PCI) bus. PCI has its own clock and transfer rules. A typical PC has a 32-bit PCI data path.

A PCI display card and a PCI disk controller can share that bus. A second bridge serves ISA and the traditional board devices. The host bridge and peripheral bridge are often called the **northbridge** and **southbridge**. On this generation they communicate over PCI. A disk transfer to memory can compete with a display write on PCI even if neither uses an ISA slot.

![Three board architectures showing the route from the CPU to RAM, graphics and slower devices](https://raw.githubusercontent.com/wiki/drhelius/Geardox/pc-hardware/figures/generations.svg)

*Figure 1.2. Read each machine from top to bottom. Side branches show where memory and display traffic can leave the shared path. Blocks group functions even when several chips implement one block.*

## A question to carry through the book

Suppose a processor runs twice as fast after an upgrade. Its loop that adds two numbers may finish much sooner. Its loop that waits for the keyboard may execute more times and finish at the same instant. Its loop that writes a picture may run fast until a small buffer fills, then settle to the speed of the display path.

To predict which result you will see, mark the path of one operation on the board. Circle every place the data can wait. Then put a clock beside every circle.

---

[Contents](PC-Hardware-Guide) · [Reading a clock diagram →](PC-Hardware-Guide-02)
