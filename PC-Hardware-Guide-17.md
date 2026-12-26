# 17. Hard disks, IDE, and ATA

A hard disk combines a precision mechanical system with a digital communications channel. A read may take 20 ms while the mechanism finds a sector, then move the entire sector across the host cable in a few tens of microseconds. The two times describe different parts of the operation. Understanding where the controller and its buffer sit explains much of the development of PC storage.

## Following a track

Rigid platters rotate together on a spindle. A slider carrying the read and write elements flies on a thin air bearing over each active surface. A particle that would be harmless on the outside of the enclosure can disturb this clearance. Contact at operating speed can damage both the head and the recorded surface.

The arms move together. Early drives often counted stepper motor steps. A voice-coil actuator instead moves in response to current through a coil in a magnetic field. A **servo** closes the control loop by measuring the actual head position. In an embedded servo design, special recorded areas occur at regular intervals among the data. A track address gives coarse position. The relative amplitudes of bursts recorded slightly to either side of the track center indicate which way to correct a small error.

![Disk platter, track, sector, spindle and the actuator arm carrying a head](https://raw.githubusercontent.com/wiki/drhelius/Geardox/pc-hardware/figures/drive.svg)

*Figure 17.1. The head moves in an arc while successive sectors rotate beneath it. The selected track is enlarged for clarity.*

```text
   Desired track ---> (+) ---> control ---> coil ---> arm and head
                       -          law                     |
                       ^                                  |
                       +----- position estimate <--- servo patterns

   Surface passing the head
   | servo | data and checks | servo | data and checks | servo | ...
```

*Figure 17.2. The drive samples position repeatedly as the platter turns. The loop stays active after the seek settles.*

A seek accelerates the arm, slows it as it approaches the target, and allows it to settle. The head then follows the track despite small disturbances. During a read, an amplifier and detector recover recorded transitions, a decoder reconstructs data, and an error-correcting code (ECC) allows the drive to repair certain errors. A bad sector can be reassigned to a spare location without changing its external address.

All tracks make the same number of revolutions per minute. Outer tracks have a greater circumference. **Zoned recording** groups tracks into bands and places more sectors on the outer bands. At 3,600 rpm, 60 turns per second, a band with 60 sectors of 512 bytes delivers 1,843,200 payload bytes/s. A band with 50 sectors gives 1,536,000 bytes/s. A sequential benchmark can fall by one sixth as the head moves inward while spindle and host interface speeds stay fixed.

For a random request on that disk, take 12 ms for seeking and settling and half a turn, 8.33 ms, for average rotational delay. Reading one of 60 evenly spaced sectors uses about 0.28 ms of angular time. That gives roughly 20.6 ms per request before host overhead, about 49 requests/s or 24 KiB/s for isolated 512-byte reads. Reading adjacent sectors after one seek changes the result dramatically. A read-ahead buffer can even satisfy the next request without another turn.

## What moved into the drive

Several interface generations coexisted in early 386 systems. The quickest way to distinguish them is to follow the data out of the mechanism.

```text
   ST-506 family
   [heads, amplifier] -- encoded pulses --> [separator, codec, ECC, buffer] -- PC
           drive                                      controller card

   ESDI
   [heads, read channel, separator] -- clocked bits --> [control, buffer] -- PC
                drive                                      controller card

   IDE / ATA
   [heads, read channel, ECC, buffer, command processor] <-- words --> [host port]
                             drive                                       PC
```

*Figure 17.3. Read paths with the functions grouped by physical location. Each generation also has a control path.*

The ST-506/ST-412 interface typically uses a shared 34-conductor control cable and a separate 20-conductor data cable per drive. The controller selects the head, sends direction and step pulses, and interprets the encoded read stream. On a write it generates the encoded transitions. Some controllers change their timing slightly on inner cylinders to compensate for the interaction of closely spaced magnetic transitions. This is **write precompensation**.

The term **MFM drive** usually refers to a drive and controller using the modified frequency modulation described for floppies. Another family of controllers used **run-length-limited** encoding, often called 2,7 RLL. In this notation there are at least two and at most seven zero channel positions between successive transition symbols. The lower bound limits how closely transitions approach and the upper bound keeps the reading clock synchronized. MFM itself obeys a 1,3 constraint.

An MFM controller might store 17 sectors per track at 5 Mbit/s and a 2,7 RLL controller 26 at 7.5 Mbit/s. With 615 cylinders and four heads in both cases the capacities are 21,411,840 and 32,747,520 bytes. The encoding and sector layout change. The drive needs sufficient timing precision to read the denser format reliably. Selecting a different geometry in setup cannot change what was written on a track.

Controller speed also affected **interleave**. Suppose a controller needs two more sector times to finish a transfer before it can read another sector. A layout with record numbers 1, 7, 13, 2, 8, 14 and so on places record 2 three slots after record 1. This 3-to-1 interleave can save nearly a revolution per record compared with missing the next record in a consecutive layout. Faster buffered controllers can use 1-to-1 order.

The Enhanced Small Device Interface, **ESDI**, moved data separation closer to the heads and introduced a serial command and configuration path. The drive could report its characteristics and provide clocked data to the controller. Rates of 10 Mbit/s and higher were available. Familiar-looking control and data connectors did not imply electrical compatibility with ST-506 cards.

**Integrated Drive Electronics**, or IDE, put the controller and buffer on the drive. The host retained a register interface familiar from AT hard disk cards such as the WD1003. **AT Attachment**, or ATA, standardized the interface. A request now travels over the cable as register writes and complete data words. The drive decides how to map a sector, position the head, and recover errors. A host low-level format routine for an ST-506 controller has no general way to recreate factory servo tracks or an ATA drive's private mapping.

## The shared ATA channel

A desktop parallel ATA cable has 40 contact positions. It carries a 16-bit data bus, three register address bits, two chip selects, read and write strobes, handshaking, reset, interrupt, and grounds. A separate power lead feeds a typical desktop drive. Later 80-conductor cables retain 40 contacts and interleave extra grounds to reduce coupling between signals. Compact 44-pin notebook interfaces include power in the connector.

Two devices can share the signal wires. Jumpers identify device 0 and device 1, traditionally marked master and slave. Some older drives distinguish a single-drive setting from device 0 with a partner present. With **cable select**, both devices sample CSEL and the cable wiring decides their numbers. DASP# can signal device presence at startup and activity afterward. PDIAG# lets device 1 report diagnostic completion to device 0.

The host selects a device by writing its number in bit 4 of Device/Head. The address fields below can hold a cylinder, head, and sector or parts of a single logical block address (LBA). The selected device handles ordinary command traffic. Both devices share bandwidth and reset. In a typical nonoverlapped installation a slow CD-ROM command can hold up a disk on the same channel. A second channel gives that drive a separate register set and cable.

| Primary | Secondary | Read | Write |
| --- | --- | --- | --- |
| 1F0h | 170h | Data, 16 bits | Data, 16 bits |
| 1F1h | 171h | Error | Features |
| 1F2h | 172h | Sector count | Sector count |
| 1F3h | 173h | Sector number or LBA low | Same |
| 1F4h | 174h | Cylinder low or LBA middle | Same |
| 1F5h | 175h | Cylinder high or LBA high | Same |
| 1F6h | 176h | Device/Head | Device/Head |
| 1F7h | 177h | Status | Command |
| 3F6h | 376h | Alternate Status | Device Control |

This group of command parameters is called the **task file**. The nondata registers use byte transfers. The compatibility interrupt lines are IRQ14 and IRQ15. A PCI controller operating in native mode can relocate the registers and use PCI interrupt routing.

In Status, bit 7 is BSY. While it is set, wait before interpreting the other bits. Bit 6 is device ready, DRDY. Bit 5 indicates a device fault on conventional disks. Bit 3, DRQ, says a data block requires service. Bit 0, ERR, directs software to the Error register. Typical error indications include aborted command in bit 2, ID not found in bit 4, and uncorrectable data in bit 6.

Reading regular Status acknowledges the device interrupt. Alternate Status gives the same operating information without clearing it. A polling routine sharing the channel with an interrupt handler should take particular care with this distinction. Device Control bit 1, nIEN, inhibits device interrupts when set. Bit 2 asserts software reset on the channel.

## Addressing and capacity limits

In cylinder, head, sector (**CHS**) addressing, the first sector is usually 0, 0, 1. In **logical block addressing**, it is block zero. For a uniform logical geometry with H heads and S sectors per track, the conversion is

```text
   LBA = (cylinder × H + head) × S + sector − 1
```

*Figure 17.4. The minus one converts the one-based sector number to a zero-based offset.*

With 16 heads and 63 sectors per track, CHS 10, 3, 5 gives (160 + 3) × 63 + 4 = 10,273. To reverse it, divide 10,273 by 63. The remainder is 4, so the sector is 5. Dividing the quotient 163 by 16 gives cylinder 10 and head 3.

The original BIOS INT 13h CHS calls carry ten cylinder bits, eight head bits, and six sector bits. The ATA register layout has a much wider cylinder field but only four head bits. Passing values through unchanged restricts the combination to 1,024 cylinders, 16 heads, and 63 sectors, or 528,482,304 bytes, exactly 504 MiB.

A translating BIOS can present 1,024 cylinders and 64 heads for a drive reporting 4,096 cylinders and 16 heads. Both have 65,536 tracks. The BIOS converts the CHS values supplied by the program to a linear block and then to the drive's accepted address. Changing translation after partitioning can make old CHS entries point at different blocks. Extended INT 13h services accept a disk address packet with a linear address, avoiding the legacy register packing.

ATA's 28-bit LBA commands use three full task file bytes and the low nibble of Device/Head. Bit 6 selects LBA. With 512-byte sectors the address space spans 2^28 × 512 bytes, or 128 GiB. This limit is independent of the BIOS limit.

Command ECh, Identify Device, returns 256 words. Word 49 bit 9 advertises LBA support. Words 60 and 61 together give the number of user-addressable sectors for the conventional LBA interface, low word first. The last valid address is one less than the count. Text fields such as the model in words 27–46 put the first character in the high byte of each word. Reading those words into a little-endian memory buffer and displaying the raw bytes swaps adjacent letters.

## A programmed I/O read and write

For a two-sector read starting at LBA 01234567h on primary device 0, first wait for BSY and DRQ to clear on the current selection. Select the target and allow the selection to settle before checking readiness. On an ATA-4 interface allow at least 400 ns after changing the selection before reading status. Observe the settling interval after command issue and after transferring each block as well.

```text
   Transfer            Meaning
   OUT 1F6h, E1h       device 0, LBA, address bits 27–24 = 1
   wait                BSY clear, DRQ clear, disk ready
   OUT 1F2h, 02h       two sectors
   OUT 1F3h, 67h       address bits 7–0
   OUT 1F4h, 45h       address bits 15–8
   OUT 1F5h, 23h       address bits 23–16
   OUT 1F7h, 20h       Read Sectors
   IRQ14               first sector ready
   IN  1F7h            check status, acknowledge interrupt
   IN  1F0h × 256      read words for block 01234567h
   IRQ14               second sector ready
   IN  1F7h            check status, acknowledge interrupt
   IN  1F0h × 256      read words for block 01234568h
   check status        transfer finished, DRQ clear
```

*Figure 17.5. Successful programmed I/O (PIO) input with interrupts enabled. IN and OUT describe bus transfers. An x86 instruction uses DX to hold these port addresses.*

Check each phase for timeouts and errors. The last read interrupt announces data ready. Waiting for an additional interrupt after taking the final word can stall a driver indefinitely. For these commands a sector count byte of 00h means 256 sectors, so a zero-length application request must be handled before constructing the task file.

For Write Sectors, opcode 30h, poll for the **first** DRQ. The drive expects the host to supply the first 256 words without a preceding data-ready interrupt. It interrupts for subsequent blocks and finally reports completion with DRQ clear. An enabled volatile write cache can allow successful completion before the recording is durable. Where supported, Flush Cache, E7h, asks the drive to finish writing cached data and report the outcome.

Read Multiple and Write Multiple group sectors into blocks after Set Multiple Mode. With eight sectors per block, a request for 19 sectors has phases of eight, eight, and three. The CPU still transfers all 4,864 words. The saving comes from fewer interrupt and status exchanges.

## Timing the cable

In programmed I/O (PIO) the host generates DIOR# or DIOW# for each transfer. Address setup, active strobe width, and recovery all have minima. A device can stretch supported cycles with IORDY. For an ideal sequence of 16-bit words the rate is two bytes divided by the cycle time.

| Transfer mode | Nominal fastest interval per word | Ideal MB/s |
| --- | ---: | ---: |
| PIO 0 | 600 ns | 3.33 |
| PIO 2 | 240 ns | 8.33 |
| PIO 3 | 180 ns | 11.11 |
| PIO 4 | 120 ns | 16.67 |
| Multiword DMA 2 | 120 ns | 16.67 |
| Ultra DMA 0 | 120 ns | 16.67 |
| Ultra DMA 1 | 80 ns | 25.00 |
| Ultra DMA 2 | 60 ns | 33.33 |

Here MB/s uses one million bytes per second. PIO 4 and multiword DMA 2 have equal peak rates. DMA removes the CPU's job of executing a data transfer for every word. The device asserts DMARQ and the host responds with DMACK#. In multiword DMA a burst can move many words under one acknowledgment.

**Ultra DMA** makes the sender supply a strobe alongside the data. On a disk read the drive supplies it. On a write the host does. Both edges transfer words, reducing the effect of a round trip down the cable on each word.

```text
   Time (ns)      0       60      120     180     240
   Strobe      ___/-------\_______/-------\_______/-----
   Data        < W0  > < W1  > < W2  > < W3  > < W4  >
                  ^       ^       ^       ^       ^
```

*Figure 17.6. Idealized Ultra DMA mode 2 burst. Each edge samples a stable word, with two words per 120 ns strobe period.*

Both ends compute a CRC across a burst to detect interface errors. The host sends its check to the device at burst termination. An interface CRC error points toward the transfer path, including cable and timing. A disk ECC failure concerns the data recovered from the medium. Repeated interface errors at a fast mode warrant checking the cable and trying a slower mutually supported mode.

The driver must configure both ends. If Identify word 53 bit 2 is set, word 88 describes supported Ultra DMA modes in the low byte and the selected mode in the high byte. For mode 2, a capable drive accepts Set Features, EFh, with Features 03h and Sector Count 42h. The controller also needs the appropriate timing and enable settings. Its clock and cable impose their own limits.

## A PCI bus master read

A PCI IDE bus master takes data from the ATA interface and initiates PCI memory transactions. This leaves the ISA DMA controller out of the transfer. The disk knows the block number and count. The bus master knows where the bytes go in RAM. Software must make these two descriptions agree.

A **physical region descriptor** (PRD) is an eight-byte entry. The first doubleword holds the physical start address. The second holds a 16-bit byte count, reserved bits, and an end-of-table flag at bit 31. A zero count represents 64 KiB. Keep each memory region inside one 64 KiB window. For this PIIX4 example, align the data buffers to four bytes and place the table at 00100000h. This starts the table on a 64 KiB boundary and keeps both descriptors inside a single 4 KiB page. The table placement constraint applies to the descriptors themselves, independently of the 64 KiB limit on each data region.

For an eight-sector read into 0012F800h, 4,096 bytes would straddle 00130000h. Split at the boundary.

```text
   Table address     Physical start    Flags and count    Byte range
   00100000h         0012F800h         00000800h          0012F800h–0012FFFFh
   00100008h         00130000h         80000800h          00130000h–001307FFh
```

*Figure 17.7. Two 2,048-byte regions. The second entry ends the table. The regions could also be physically discontiguous.*

On a PIIX4-style controller the primary bus master command, status, and table pointer are at offsets 0, 2, and 4 from the PCI bus master I/O base. Add eight for the secondary channel. Enable PCI bus mastering and prepare DMA-capable memory before starting.

1. With the engine stopped, load the table pointer. Set command bit 3 for a PCI memory **write**, which is a disk **read**. Leave start bit 0 clear. The command byte is now 08h.
2. Clear old interrupt and error indications by writing ones to status bits 2 and 1 while preserving the writable drive capability bits.
3. Load the ATA task file for eight sectors and issue Read DMA, C8h. Write 09h to the bus master command to start.
4. On completion, capture the bus master status, stop the engine, and read the drive's regular Status. Check both sets of errors and clear the latched controller indications.

In a matching successful transfer the bus master interrupt bit is set and active bit 0 has cleared. A PCI transfer fault sets error bit 1. If the table is too short the engine can exhaust its regions while the drive is still waiting to transfer more. If the table is longer than the request, the disk can interrupt while the engine still appears active. These are separate state machines. Checking only the disk status cannot establish that the intended bytes reached their intended memory locations.

---

[← Floppy disks and the diskette controller](PC-Hardware-Guide-16) · [Contents](PC-Hardware-Guide) · [SCSI, CD-ROM, and removable storage →](PC-Hardware-Guide-18)
