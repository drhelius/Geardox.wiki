# 13. From power to the first sector

On the bench sits a board with no memory installed. It can still produce a sequence of beeps. How can it run a program without RAM?

The processor comes out of reset with a known place to fetch instructions. A nonvolatile chip can supply those instructions. Registers can hold a few working values and branches can keep the code moving without a stack. The speaker can be driven by port writes. A beep in this situation is evidence that a surprisingly long chain of events has already succeeded.

## Power before reset

The **form factor** specifies a physical arrangement of the board, mounting points and connectors. Full-size AT and the smaller Baby AT commonly put a round keyboard socket at the rear edge and use ribbon cables to take other ports to brackets. A low-profile LPX machine may put the expansion cards parallel to the board on a **riser**, a board that turns the slot connections through a right angle. ATX moves a group of I/O connectors to a common rear opening and changes the power interface. These names describe mechanical and electrical arrangements. They say little about processor speed.

A traditional AT supply delivers most logic power at +5 V. Drives also use +12 V for motors. Negative rails serve circuits such as older serial interfaces and some expansion cards. Two six-contact connectors commonly labeled P8 and P9 bring power to the board. On the conventional arrangement the ground leads meet at the center. A series of almost identical-looking connectors can hide completely different pin assignments on a proprietary machine.

Later CPUs require lower voltages. A **voltage regulator** near the socket supplies the required rail. A linear regulator dropping 5 V to 3.3 V at 3 A would dissipate `(5 − 3.3) × 3 = 5.1 W` in the regulator itself. A switching regulator moves energy through an inductor and controls its average output by varying the switch duty cycle. Capacitors supply the rapid changes in current while the regulator adjusts. A split-supply processor can require one voltage at its core and another at its bus pins.

Power also limits the choice of cooler. **Thermal resistance** measures the steady temperature rise per watt along a specified heat path. For a hypothetical 15 W chip with a total junction-to-air resistance of 3 °C/W, the junction runs about 45 °C above the local air. That air may already be warmer than the room. A heat sink spreads heat into a larger area and a fan moves the warmed air away. Fans on the processor and power supply can still leave a pocket of hot air between closely spaced cards.

The supply asserts **power good** after its main outputs have settled. The board keeps reset active while power and clocks become usable. Processor reset and expansion reset can have different release times. Some pins are sampled during reset to select bus options. A **strap** is a resistor or jumper that establishes one of these startup states.

ATX adds a standby supply, +5VSB. While the main rails are off, a small controller can still detect the front button or a wake event. It pulls PS_ON# low to start the main outputs. The supply then raises its power-good output. A board can therefore be electrically active with the fan stopped. Resetting the CPU, stopping the main rails and removing standby power are three different operations.

![Standby power, power request, main rails, power good and board reset release](https://raw.githubusercontent.com/wiki/drhelius/Geardox/pc-hardware/figures/power.svg)

*Figure 13.1. Relative order on an example ATX board. The flat main-rail trace means the outputs are within tolerance. The intervals are intentionally drawn without a common time scale.*

## The first fetch

The **basic input/output system** (BIOS) is the firmware that initializes the machine and supplies traditional low-level services. Older boards often store it in a read-only memory (ROM) or a programmable part erased under ultraviolet light. Later boards commonly use electrically erasable flash memory. Normal instruction fetches read the chip through a decoder. Erasing or programming it requires special operations and permission from the board's write controls.

At reset a 386DX, 486 or Pentium starts at linear address FFFFFFF0h with paging off. The special code-segment base from Chapter 3 puts the fetch at the high end of memory. A 386SX brings out only the low 24 address bits and reaches FFFFF0h. The board arranges a high **alias** of the firmware so the appropriate chip answers. A far jump can reload CS with an ordinary real-mode base and continue through the low firmware mapping near F0000h.

Suppose a 64 KiB chip appears at both FFFF0000h and 000F0000h. The first fetch selects offset FFF0h within the chip. A far jump to F000h:E000h selects offset E000h on the same chip through the other window. There are sixteen bytes between the initial instruction address and the top of the space. The initialization program itself can be much larger.

### Getting enough RAM to work

During the **power-on self-test** (POST), firmware brings the machine up in stages. Each stage establishes resources the later code can use. The precise order varies by chipset.

1. Establish a safe processor and chipset state. Keep interrupts controlled and use conservative memory timing. Set up essential clock and bus decoding.
2. Select memory geometry, start the required initialization and refresh sequence, and test enough low memory for working storage. On an SDRAM board the controller issues the required precharge, refresh and mode programming commands before ordinary reads and writes.
3. Establish a stack, initialize the interrupt vector table and build a small working record called the BIOS data area. Initialize the timer, PICs, DMA cascade and keyboard interface.
4. Discover memory size, set cache policy and check the stored setup information. Initialize the display early enough to report later faults. Enumerate configurable buses, assign resources and run adapter initialization code.
5. Establish the boot device order and request a boot record from a usable device.

A diagnostic card can latch each byte written to port 80h and show it on a pair of hexadecimal digits. Each value marks a **checkpoint** in the startup code. A displayed value usually tells which stage was entered most recently. A failed operation may lie within that stage or immediately afterward. Values and beep patterns belong to a firmware family and version. A silent machine could lack a working speaker path even though instructions are executing.

## Making sense of the first MiB

A common PC memory map survives from a time when 1 MiB was the whole processor address space. A slot in this table means an address range. It need not contain a chip at every address.

| Physical range | Conventional use |
| --- | --- |
| 00000h–003FFh | 256 real-mode interrupt vectors of four bytes each |
| 00400h–004FFh | BIOS data area, including equipment, port addresses and timer state |
| 00500h–9FFFFh | Low RAM, with possible reservations near the top |
| A0000h–AFFFFh | Graphics window in many display modes |
| B0000h–B7FFFh | Monochrome display window on compatible adapters |
| B8000h–BFFFFh | Color text and some graphics modes |
| C0000h–C7FFFh | Common video firmware location |
| C8000h–DFFFFh | Adapter ROMs, device windows and unused gaps |
| E0000h–EFFFFh | Firmware extension or other board-dependent use |
| F0000h–FFFFFh | Traditional system firmware segment |

The first 640 KiB is **conventional memory**. Firmware can reserve an **extended BIOS data area** (EBDA) just below its upper end. A word at physical 413h reports the conventional size in KiB. On machines with an EBDA the word at 40Eh commonly gives its segment. A value of 9FC0h places it at 9FC00h, leaving 639 KiB below it.

RAM above 1 MiB is usually called **extended memory**. With the A20 gate open, real-mode software can reach the first 65,520 bytes above 1 MiB with ordinary segment arithmetic. This is the **high memory area**. A keyboard controller output or a faster board control at port 92h can control A20. On many boards bit 1 of 92h enables the fast A20 path and bit 0 can request reset. Multiple enable paths can be combined. Observing the actual alias between two test addresses is more reliable than reading one control bit.

A different technique makes a large store visible through a small window. In **expanded memory**, a common 64 KiB page frame has four 16 KiB slots. Writing mapping registers changes which backing pages appear in them. A hardware expansion card can supply that storage. On a 386 the processor page tables can instead map four consecutive 4 KiB translations for each 16 KiB slot. A program sees similar windows while the hardware traffic follows very different paths.

The region between 640 KiB and 1 MiB contains holes where no adapter responds. Mapping RAM into a free gap can create an **upper memory block**. Doing so over a network card's shared buffer or a video window hides the device. Some larger ISA adapters need a window just below 16 MiB. On the 430FX a selectable 15–16 MiB hole sends those CPU accesses toward PCI and leaves the displaced DRAM unavailable. It does not automatically move the lost megabyte to the top of RAM.

### Shadowing firmware

Reading an eight-bit ROM across a slow bridge is expensive. **Shadowing** copies the bytes into RAM and changes the decoder so that future instruction fetches come from RAM. It is possible to copy from an address to the same numerical address and do useful work.

On the 430FX, programmable attribute map (PAM) fields control reads and writes separately. For the F0000h–FFFFFh region, the upper field of PAM0 at configuration offset 59h controls the route. With caches managed so that the copy reaches the intended devices, firmware can use these stages.

| Stage | Reads | Writes |
| --- | --- | --- |
| Original mapping | Expansion path to ROM | Expansion path, subject to write protection |
| Copy | Expansion path to ROM | Local DRAM |
| Run | Local DRAM | Forwarded away from local DRAM |

In PAM0, bit 4 selects local reads and bit 5 selects local writes. With caching disabled and the reserved bits zero, the three rows correspond to 00h, 20h, and 10h. During the copy, a read at F1234h supplies a byte from ROM. A store to F1234h places it in DRAM. After the change to 10h a read at that address obtains the copy. A write now travels back toward the expansion path, so the original ROM still needs its own write protection. Cache enable in bit 6 must stay clear when local reads are disabled. On this chipset it must also stay unchanged while L2 is enabled.

## A card that brings its own firmware

A conventional **option ROM** begins with bytes 55h and AAh. The next byte gives its length in 512-byte units. A value of 20h describes 16 KiB. Adding every byte in that length modulo 256 should give zero. Traditional startup code scans candidate boundaries, often 2 KiB apart, and makes a far call to offset 3 of a valid image. Display initialization can have a special earlier scan. PCI firmware can also map an expansion ROM through its configuration register.

A disk adapter can use this call to initialize its controller and install a new interrupt vector for disk services. When asked for a drive it does not own it can pass control to the previous handler. The code returns from initialization, but the service entry points must remain accessible. Removing an option ROM mapping without preserving its resident code would leave a vector pointing into an empty window.

## Passing control to a disk

A common hard-disk startup reads the first 512-byte sector to physical 7C00h, recognizes the boot signature 55h AAh at offsets 510 and 511 and transfers control there. The boot drive number is conventionally passed in DL. Firmware can reach the same byte as 0000h:7C00h or 07C0h:0000h. Code that needs a particular segment arrangement establishes it explicitly.

On a conventionally partitioned disk this first sector is the **master boot record**. Its four 16-byte partition entries start at byte 446. Boot code can relocate itself, choose a partition, and read that partition's starting sector into the old location at 7C00h. A floppy often starts directly with a volume boot record. Optical boot firmware can consult a boot catalog and load an image according to the entry's requested device behavior.

At this point the running program can rely on firmware entry points such as INT 10h for video, INT 13h for disks and INT 16h for keyboard services. Each entry eventually depends on devices on the board. The next chapters follow those devices from their physical inputs to their registers.

---

[← Interval timers and the calendar clock](PC-Hardware-Guide-12) · [Contents](PC-Hardware-Guide) · [Keyboards, mice, and the game port →](PC-Hardware-Guide-14)
