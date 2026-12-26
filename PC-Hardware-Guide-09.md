# 9. PCI and the chipset

Imagine replacing a 90 MHz Pentium with a 120 MHz part on a board that supports both. Each can use a 60 MHz host bus. The PCI clock can stay at 30 MHz. Dividing that clock by four keeps ISA at 7.5 MHz. An adapter sees the same clock before and after the upgrade. The change it might notice is a shorter gap between requests from the processor.

## Two bridges and a shared middle

Take a 430FX board. The 82437FX and its two data path chips connect the CPU, L2, DRAM and PCI. The 82371FB, called **PIIX**, provides a PCI-to-ISA bridge, traditional interrupt, DMA and timer functions, and a disk interface. It presents two PCI **functions**, individually addressable parts of one physical device. A separate **Super I/O** chip commonly provides a floppy controller and several ports. A bridge can absorb a whole board's worth of older logic while keeping its familiar port numbers.

![Host path, PCI bus, disk master and legacy channel on a Pentium chipset](https://raw.githubusercontent.com/wiki/drhelius/Geardox/pc-hardware/figures/chipset.svg)

*Figure 9.1. The Pentium board in this chapter. The disk engine can initiate PCI transactions. The memory controller is involved even when the CPU issues no instruction to move the data.*

A PCI **initiator** starts a transaction. The **target** claims the address and responds. Roles change with the operation. A network adapter is a target when the CPU writes a command. It becomes an initiator when it fetches a transmit buffer from main memory. For that fetch, the host bridge is the PCI target.

Each potential initiator on a conventional shared bus has a request and grant path to the arbiter, REQ# and GNT#. Arbitration can take place while the current transaction is still running. A grant gives permission to begin when the bus is available. The next master still waits for the current one to finish and for the necessary turnaround. An arbiter can leave the bus **parked** on a likely user to reduce startup time.

## Decoding a burst from the pins

In a common 32-bit implementation, AD31…0 carry the address first and data later. Four more wires, C/BE3#…0#, carry a bus command during the address phase and active-low byte enables during the data phases. PCI samples control and data on rising edges.

- **FRAME#** comes from the initiator. Its assertion begins the transaction. The initiator releases it to mark the final data phase in a normal completion.
- **DEVSEL#** means a target has claimed the request.
- **IRDY#** means the initiator can complete this data phase. On a read it can accept data. On a write it has supplied data.
- **TRDY#** means the target can complete this phase. Its data direction is the reverse of the initiator's.

Once the target has claimed the request, count a beat on each rising edge with **both ready signals low**. Either end can introduce a wait. Once an end has declared itself ready for a phase, it has to honor that commitment until the phase finishes.

![Two PCI data transfers with an address-to-data turnaround and a target wait](https://raw.githubusercontent.com/wiki/drhelius/Geardox/pc-hardware/figures/pci.svg)

*Figure 9.2. The numbers identify clock edges. Low levels mean asserted. Idle levels are simplified. The two data words change hands at edges 4 and 5.*

| Edge | What is sampled |
| ---: | --- |
| 1 | FRAME# is low. AD carries the address and the command requests a memory read. |
| 2 | The target has claimed the request. The initiator has released AD for the target to take over. |
| 3 | The initiator is ready. The target still holds TRDY# high. No data transfers. |
| 4 | Both ends are ready. D0 transfers while FRAME# is low. |
| 5 | Both ends are still ready and FRAME# is high. D1 transfers and ends the burst. |

On a write the initiator drives both address and data, so it can present the first word immediately after the address phase. On a read the change of driver costs the turnaround interval. A target that needs more time can leave TRDY# high. In either direction, holding both ready signals low for successive edges transfers a new word at each edge, even if the data happens to be identical.

A 32-bit transfer every 30 ns gives 133⅓ MB/s. In the drawing eight bytes use five clock periods from launch at edge 0 through the final transfer at edge 5. At that clock the rate over the illustrated interval is 53⅓ MB/s. A longer burst spreads the address and turnaround costs over more data. An idle interval before the next owner lowers the sustained rate again.

### When the target ends the burst

**STOP#** lets the target ask the initiator to stop. If TRDY# is low and the initiator is ready, that last beat still counts. If the target stops before transferring any data and keeps DEVSEL# asserted with TRDY# high, the result is a **retry**. The initiator must try again later. A stop after some data has moved is a **disconnect**. The initiator can continue later from the first untransferred position.

A bridge can use retry to implement a **delayed transaction**. It records a slow request, frees PCI, performs the slow work, then supplies the result when the same initiator returns with a matching request. A port read could remove an item from a first-in, first-out buffer (FIFO). The bridge must recognize the returning request so that the slow read happens only once.

An unclaimed address leads to a **master abort** after the allowed target-selection interval. A target that claimed a request but cannot complete it can signal **target abort** by withdrawing DEVSEL# with STOP# asserted under the abort rules. These cases are separate from normal flow control. Status bits let software distinguish failures.

The **latency timer** limits how long a master can keep using the bus under contention. Expiration matters when the grant is withdrawn. It does not impose a pause every fixed number of clocks if nobody else needs the bus. A long burst can be efficient for a disk controller yet delay service to a small audio FIFO.

### Checking the wires

PAR provides even parity over the AD and C/BE# lines, including unused byte lanes that must be driven to defined values during a data phase. The sender provides parity one clock after the associated address or data. The receiver can report a data parity failure using PERR#. Address parity errors use the system error path, SERR#, when enabled. In a capture, compare the parity bit with the preceding phase. Using the simultaneous data gives an apparent error whenever the parity changes.

## Finding a function before it has an address

PCI has a third space alongside memory and I/O, **configuration space**. Conventional PCI assigns 256 configuration bytes to each function. Software identifies the function by bus number, device number on that bus and function number within the device. The tuple `00:07.1` means bus 0, device 7, function 1.

On the example PC, **configuration mechanism 1** converts two port operations into a configuration access. A full 32-bit write to CF8h sets the selector. An access within CFCh through CFFh reaches bytes of the selected doubleword. Software must keep another user from changing the selector between the two operations.

```text
31  30       24 23           16 15         11 10       8 7         2 1 0
+--+-----------+---------------+-------------+----------+-----------+---+
|1 | reserved  |      bus      |   device    | function | dword no. | 0 |
+--+-----------+---------------+-------------+----------+-----------+---+
```

*Figure 9.3. Bits 7 through 2 carry the aligned byte offset with its two zero bits omitted.*

Suppose this board wires the PIIX to device 7. To read the first doubleword of its second function, select `80000000h + (7 × 800h) + (1 × 100h) = 80003900h`, then read CFCh. The low word contains the vendor ID and the high word the device ID. On the 82371FB IDE function these are 8086h and 1230h, so the CPU reads 12308086h. Changing the selector to 80003800h addresses function 0, the bridge, and gives 122E8086h. An absent function typically returns all ones on this path. FFFFh is an invalid vendor ID. Device 7 is a wiring choice on this board.

On the local bus a **type 0** configuration cycle selects a device through its IDSEL input. The 82437FX translates a supported external device number into one of the high AD lines for this purpose. Device 1 selects AD12 and device 7 selects AD18. A trace of the address phase therefore shows a single asserted selection bit in the upper field, even though software put the binary value 7 into its selector. A **type 1** cycle carries a bus number toward a downstream bridge. The bridge serving the destination bus converts the request to type 0 there. Software assigns bus numbers and forwarding windows to bridges as it discovers the tree.

Software probes function 0 first. Bit 7 of the header type at offset 0Eh identifies a multifunction device. The lower seven bits describe the header layout. On a normal endpoint, these fields are especially useful.

| Offset | Field | What software learns or controls |
| --- | --- | --- |
| 00h–03h | Vendor and device | Which function responded |
| 04h–05h | Command | Bit 0 enables I/O response, bit 1 memory response and bit 2 bus mastering |
| 06h–07h | Status | Capabilities and recorded events, several cleared by writing a one |
| 08h–0Bh | Revision, interface, subclass and class | What kind of device this is and what programming interface it offers |
| 10h–27h | Base address registers | Where the function's windows will live |
| 3Ch–3Dh | Interrupt line and pin | The assigned system line recorded by software and the pin the function uses |

A doubleword read followed by a doubleword write at offset 04h can accidentally clear status bits that were set. A word access to Command leaves the neighboring Status register alone.

### Sizing a window

A **base address register** (BAR) contains address bits and low bits describing the window. Bit 0 is one for an I/O BAR and zero for a memory BAR. In a memory BAR, bits 2 and 1 encode its address type and bit 3 indicates whether reads can safely be prefetched. Reading a FIFO ahead of demand could consume bytes. A prefetchable window must permit such reads without side effects.

During allocation, with the function quiescent and its relevant address decoding disabled, firmware saves the BAR, writes all ones and reads back the bits that can hold an address. For a 32-bit memory BAR returning FFC00008h, remove the low four attribute bits. The mask is FFC00000h. Invert it within 32 bits and add one. The result is 00400000h, or 4 MiB. The base must be a multiple of that size. At E0000000h the window ends at E03FFFFFh. The allocator restores or assigns the BAR and enables the needed responses after resolving conflicts. A 64-bit BAR uses a pair of registers and requires the full-width calculation.

The board has to route the assigned range to PCI instead of DRAM. A BAR can be much larger than the memory physically installed on a card. It specifies how much **address space** the function decodes. Several offsets may expose registers, different views of the same memory or unused regions.

### From the slot to an interrupt

A PCI function can hold one of INTA# through INTD# low until serviced. Board wiring connects those pins to interrupt routing inputs on the peripheral bridge. Different slots can rotate the connections so that their first pins reach different inputs. The bridge can route an input to a conventional interrupt request line, abbreviated **IRQ**. On the PIIX, configuration offsets 60h through 63h control four such routes. The destination must be configured for level sensing. For example, programming 0Bh at offset 60h enables the first route and sends it to IRQ11. Setting bit 7 of that register disables the route.

Writing a number into the endpoint's Interrupt Line field records a choice. The actual electrical path depends on the board and the bridge. Two functions can legitimately share one level-sensitive line. The processor needs a circuit that can accept that line, compare its priority with other requests and deliver a number the processor can use. We turn to that circuit next.

---

[← Expansion from ISA to the local bus](PC-Hardware-Guide-08) · [Contents](PC-Hardware-Guide) · [From an interrupt pin to a handler →](PC-Hardware-Guide-10)
