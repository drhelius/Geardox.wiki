# 18. SCSI, CD-ROM, and removable storage

Two CD-ROM drives may accept the same ten-byte request to read a block. One plugs into a dedicated SCSI host adapter. The other shares an ATA cable with a hard disk. The request names the operation and the block. The interface determines how the request travels. The medium determines what the block contains.

We will follow a request for block 16 of a data CD. This block has a special role on many discs. It is the first place a reader looks for the volume descriptors that lead to the files.

## The parallel SCSI bus

The **Small Computer System Interface**, SCSI, connects a host adapter and several devices to a shared bus. The unit starting an operation is the **initiator**. The unit that receives the request is the **target**. In a PC the host adapter usually acts as initiator and a disk, tape unit, scanner, or CD-ROM drive as target. A target can expose several logical units, each identified by a logical unit number, or LUN.

An eight-bit **narrow** SCSI bus has eight IDs, 0 through 7. The host adapter occupies one, often ID 7. A drive at ID 3, LUN 0, and a scanner at ID 5, LUN 0, can coexist. Two separate drives responding to ID 3 on the same bus cannot. The ID has no fixed relationship to the position of a connector along the cable.

```text
   Internal ribbon                                External cable
   <-------------------------------->             <--------------->
   [T]---disk-------------CD-ROM--------host adapter--------scanner---[T]
         ID 0             ID 3             ID 7             ID 5
      termination       terminator      terminator       termination
          on                off             off               on
```

*Figure 18.1. One continuous electrical bus with two terminated ends. The host adapter sits in the middle.*

A fast edge travels down a cable as a wave. An abrupt change in impedance reflects part of it. A reflection arriving near a sampling instant can look like another edge. Termination absorbs much of the incident wave and establishes a defined idle level. A common passive single-ended network uses 220 Ω to terminator power and 330 Ω to ground on each signal. With a 5 V supply the unloaded junction sits at 5 × 330 / 550 = 3 V. The parallel resistance seen by a small change is 132 Ω. Active terminators use a regulated reference for more stable levels.

In the drawing, unplugging the external cable moves one end to the host adapter. Termination there must now be enabled. Leaving a third terminator in the middle presents an extra load. Long branches also introduce reflections. Count the internal and external lengths together and keep branches short. A conventional narrow internal single-ended cable uses 50 conductors. TERMPWR distributes power for the terminators along this cable. Differential signaling uses a different electrical interface. Matching connector shapes alone do not establish compatibility.

## Winning the bus and selecting a target

Single-ended SCSI uses many active-low signals. In the following discussion **asserted** means the logical function is active. For example, an asserted BSY# line measures low. A data bit asserted during arbitration represents a one in the ID mask.

When BSY# and SEL# both remain released for the bus settle interval, a station can recognize Bus Free. SCSI-2 specifies 400 ns for settling. A contender then waits at least another 800 ns, the bus free delay, before asserting BSY# and its own ID bit. Suppose ID 7 and ID 3 contend at nearly the same instant. The asserted data bits now form 88h. After waiting at least the 2.4 µs arbitration delay each checks for higher-priority contenders. On a narrow bus bit 7 wins over bit 3.

The winner asserts SEL# and allows at least a bus clear delay plus a bus settle delay, 800 + 400 = 1,200 ns, for the other contenders to release their signals before selection. To select target 3 the host presents its own ID and the target's ID together, again 88h in this example. The phase explains the meaning of the pattern. During arbitration it represented two independent contenders. During selection a single winner names both participants. The host releases BSY# and waits for the selected target to assert it. Selection has a timeout so an absent target cannot hold up the system forever.

The target now controls the information phases. Three signals identify each phase. MSG# distinguishes messages, C/D# separates control from data, and I/O# gives the direction relative to the initiator. In the table a one means asserted.

| MSG# | C/D# | I/O# | Phase | Sender |
| ---: | ---: | ---: | --- | --- |
| 0 | 1 | 0 | Command | Initiator |
| 0 | 0 | 0 | Data Out | Initiator |
| 0 | 0 | 1 | Data In | Target |
| 0 | 1 | 1 | Status | Target |
| 1 | 1 | 0 | Message Out | Initiator |
| 1 | 1 | 1 | Message In | Target |

The initiator can assert ATN# to request a Message Out phase. An Identify message can name the LUN and permit disconnection. A command then follows as a **command descriptor block**, or CDB. A read normally leads to Data In, followed by a status byte and a Command Complete message. A command such as Test Unit Ready can go directly from Command to Status.

## Moving one byte and then many

In asynchronous transfer the target controls REQ# and the initiator controls ACK#, whatever the data direction. For Data In, the target establishes data and parity, asserts REQ#, and waits. The initiator samples and asserts ACK#. The target releases REQ#, then the initiator releases ACK#. Only then can another cycle start.

```text
   Data from target   ------<========== valid =========>--------
   REQ#               ---------+_____________+------------------
   ACK#               ----------------+_____________+-----------
                               A      B      C      D
   A  target requests                 C  target releases request
   B  initiator accepts               D  initiator releases acknowledgment
```

*Figure 18.2. Asynchronous Data In at the cable. The target holds its data stable until the initiator acknowledges it.*

For Data Out the target first requests a byte. The initiator supplies data and asserts ACK# after the data settles. The target accepts the byte and releases REQ#. The handshake ownership stays the same even though the data drivers reverse direction. Narrow SCSI provides a parity line for odd parity across each byte.

A full round trip for every byte places a premium on cable delay and response time. In **synchronous** data transfer the two participants negotiate a transfer period and a maximum number of outstanding requests, the REQ/ACK offset. With an offset of eight, the target can issue up to eight requests ahead of the acknowledgments. An offset of zero selects asynchronous operation. Each pair of devices negotiates its own parameters.

At a period of 100 ns the bus can transfer ten million units per second in a sustained burst. Fast narrow SCSI moves one byte per unit for 10 MB/s. A negotiated 16-bit wide path doubles the payload per transfer to 20 MB/s. Arbitration, command, status, and device latency all reduce application throughput.

The largest gain for a busy system can come from releasing the bus entirely. A target seeking a disk block can send a Disconnect message if permitted. Another target can transfer while the first moves its heads. When ready, the original target arbitrates and **reselects** the initiator. Messages identify the suspended operation so that the host can restore the appropriate buffer position. Tagged command queuing extends this mechanism to several outstanding commands for one logical unit.

```text
   Time       ------------------------------------------------------->
   CD-ROM     select, command |........ seek ........| reselect, data
   Disk                        select, command, data
   Bus        [      CD      ][        disk         ][      CD      ]
```

*Figure 18.3. Disconnection overlaps mechanical work with another device's bus transfer.*

PC SCSI host adapters vary considerably on the CPU side. A simple card can expose bus signals and a data register. A more capable bus master accepts command blocks in RAM, performs selection and transfer, and interrupts on completion. Its option ROM may supply BIOS disk services before an operating system driver takes over. The standardized request on the cable leaves room for very different host register layouts.

## Reading block 16

A SCSI Read(10) request occupies ten bytes. The number in parentheses is the CDB length. The multibyte fields put the most significant byte first.

```text
   Byte offset    0    1    2    3    4    5    6    7    8    9
   CDB           28h  00h  00h  00h  00h  10h  00h  00h  01h  00h
                            |<--- LBA 16 --->|       |< 1 >|
```

*Figure 18.4. Read one logical block starting at address 16. The length field counts blocks.*

A disk reporting 512-byte blocks returns 512 bytes. A CD-ROM drive configured for 2,048-byte blocks returns 2,048. Read Capacity(10), opcode 25h, returns the **last** logical block address followed by the block length. A last address of 299,999 and length 2,048 means 300,000 blocks, or 614,400,000 bytes. A zero transfer length in Read(10) requests zero blocks. The older Read(6) interprets its zero length byte as 256 blocks.

A target can finish with Good status, 00h, or Check Condition, 02h. Following Check Condition, Request Sense, opcode 03h, obtains the details unless the adapter has already fetched them automatically. In fixed-format sense data the low nibble of byte 2 is the sense key. Bytes 12 and 13 are the additional sense code and qualifier.

| Key | Additional bytes | Typical meaning and response |
| --- | --- | --- |
| 02h | 3Ah 00h | Medium absent. Wait for insertion. |
| 02h | 04h 01h | Becoming ready. Allow spin-up time. |
| 05h | 21h 00h | Logical address out of range. Check the requested extent. |
| 06h | 28h 00h | Medium may have changed. Discard old volume information. |

A device that fails to answer selection has supplied no status byte at all. The host adapter reports this separately. Repeating Request Sense to a nonexistent target cannot diagnose the cable.

## The optical pickup

A pressed compact disc contains a spiral of microscopic pits and intervening lands in a reflective layer. A near-infrared laser, typically around 780 nm, shines through the transparent substrate. An objective lens concentrates the beam into a small spot. Light returning from regions of different depth combines with a phase difference. As the spot crosses edges, diffraction and interference change the light reaching the detector.

![Laser, beam splitter, lens and detector below the reflective layer of a disc](https://raw.githubusercontent.com/wiki/drhelius/Geardox/pc-hardware/figures/optics.svg)

*Figure 18.5. The objective focuses the outgoing light. The beam splitter separates the return light for the detector. The focus and tracking circuits use signals from the detector.*

A focus servo moves the lens toward and away from the surface to follow vertical runout. A tracking servo moves the spot sideways to stay on the spiral, whose turns are about 1.6 µm apart. A coarse sled carries the pickup over larger distances. The decoder uses the intervals between pit and land transitions. One pit can extend over several channel bit times.

The spiral starts near the center and runs outward. At normal playback speed the drive maintains approximately constant linear velocity, or CLV. At 1.2 m/s and radius 25 mm the required rate is 60 × 1.2 / (2π × 0.025), about 458 rpm. At 58 mm it falls to about 198 rpm. A long seek can require a substantial spindle speed change as well as a sled movement. Later high-speed drives can hold angular velocity constant over part or all of the disc. Their highest quoted data rate may occur only near the outer edge.

## Frames, sectors, and protection

A CD carries more physical information than the bytes returned by a block read. **Eight-to-fourteen modulation**, or EFM, maps a byte to fourteen channel bits. Three merging bits join successive symbols while keeping transitions within allowed spacing. This helps the clock recovery circuit and controls low-frequency content.

A channel frame contains 24 bytes' worth of main information, eight correction bytes, and one control symbol after accounting for the coding stages. At the physical level it uses a 24-bit sync pattern, three merging bits, and 33 groups of 14 + 3 bits. That gives 588 channel bits. At 98 frames per sector and 75 sectors per second the channel rate is 588 × 98 × 75 = 4,321,800 bits/s.

The **cross-interleaved Reed-Solomon code**, CIRC, spreads related bytes over time and supplies redundancy. A scratch spoiling a run of successive channel symbols can turn into several smaller errors after deinterleaving. The decoder can often repair them. After this stage, 98 × 24 = 2,352 main bytes belong to one sector. Software that asks for a raw 2,352-byte sector ordinarily receives data that has already passed through this optical decoding process.

Digital audio uses all 2,352 bytes for samples. With two channels and 16 bits per channel that is 588 stereo sample pairs per sector. Multiplying by 75 gives 44,100 pairs/s. A computer data sector needs more protection because a single wrong bit in an instruction can change a program's behavior.

```text
   Mode 1 sector                 Offset       Bytes
   Synchronization                 0             12
   Minute, second, frame, mode    12              4
   User data                      16          2,048
   Error detection code        2,064              4
   Reserved zeros              2,068              8
   P and Q error correction    2,076            276
                                               -----
                                               2,352
```

*Figure 18.6. Mode 1 adds another layer of detection and correction inside the main channel.*

A single-speed drive delivers 75 × 2,048 = 153,600 data bytes/s, or 150 KiB/s. A 4× drive ideally delivers 600 KiB/s in a sequential read. Even a fast ATA interface spends most of its time waiting for that drive. Random file access also includes positioning and speed adjustment.

Plain Mode 2 has 2,336 bytes after sync and header. CD-ROM XA divides that space differently. It adds an eight-byte subheader with fields such as file number, channel, and submode. Form 1 retains 2,048 user bytes and additional error protection. Form 2 devotes 2,324 bytes to payload and leaves four trailing bytes. The format allows interleaved streams so a reader can select related sectors while the pickup continues along the spiral.

## Finding a sector by time

The control symbols carry subchannels P through W. Two frame positions in each group of 98 serve synchronization. The remaining 96 provide one bit each to the Q subchannel, which can carry track and index numbers, relative time, absolute time, and a check value. The lead-in supplies a table of contents, or TOC. It identifies track starts and the lead-out. One physical spiral can contain several numbered tracks, including both data and audio.

CD addresses often appear as minutes, seconds, and frames (**MSF**). Here one frame means a whole 1/75-second sector interval. The smaller 588-bit channel frame belongs to the lower coding layer. On a conventional data CD, LBA 0 corresponds to absolute MSF 00:02:00. The offset is 150 sectors.

```text
   absolute frames = (minutes × 60 + seconds) × 75 + frames
   LBA             = absolute frames − 150
   00:02:16        = 166 − 150 = block 16
   01:00:00        = 4,500 − 150 = block 4,350
```

*Figure 18.7. Converting absolute disc time to a logical block address on a data CD.*

An absolute time and a track-relative time can differ by many minutes. Physical header values use binary-coded decimal, so a frame number of decimal 16 appears as 16h. Many command interfaces return binary fields, where the same frame number appears as 10h. Applying the offset twice or decoding the wrong number format can yield plausible data from the wrong location.

Read TOC, opcode 43h, can return track addresses. The lead-out entry uses track identifier AAh. Play Audio MSF, 47h, asks a supporting drive to play a range through its audio path. Many drives have an internal analog cable to the sound card. Playback can continue with very little traffic on the data cable. Reading audio samples into RAM instead requires a drive and command that support digital audio extraction.

## Carrying the request over ATA

Early PC CD-ROM kits sometimes connected to a proprietary interface on a sound card. Similar ribbon cables could lead to different register layouts and incompatible command sets. The **ATA Packet Interface**, ATAPI, uses ATA registers to carry packets containing commands from the SCSI family. This allowed a motherboard IDE channel to operate a CD-ROM drive.

After reset a typical packet device presents 01h in Sector Count, 01h in Sector Number, and 14h and EBh in Cylinder Low and High. Identify Packet Device, A1h, returns information including packet length and how the first packet request is signaled. A conventional disk Identify Device command, ECh, can abort on this drive. Waiting for the exact disk-ready pattern used for a hard disk can also prevent discovery.

Suppose the drive is device 0 on the secondary channel and uses twelve-byte packets. Select it, wait for the interface to become idle, and write 00h to Features at 171h for PIO. Write 00h and 08h to 174h and 175h to set a transfer limit of 0800h bytes. Issue Packet, A0h, to 177h.

The drive reuses offset 2 as Interrupt Reason. Bit 0 distinguishes command or status from data. Bit 1 indicates transfer toward the host when set. With BSY clear, DRQ and these two bits identify the phase in this simple nonoverlapped operation.

| DRQ | Reason bits 1–0 | Host action |
| ---: | --- | --- |
| 1 | 01 | Write the command packet |
| 1 | 10 | Read the announced data |
| 1 | 00 | Write the requested data |
| 0 | 11 | Check completion status |

For the first phase, poll or wait for an interrupt according to the device's packet request behavior. Write the ten-byte Read(10) request and two padding bytes to 170h as six words. On a little-endian PC the low byte of each word goes first.

```text
   Packet bytes    28 00   00 00   00 10   00 00   01 00   00 00
   OUT words       0028h   0000h   1000h   0000h   0001h   0000h
   Data phase      DRQ = 1    reason = 02h    byte count = 0800h
   IN words        1,024 words from 170h
   Completion      DRQ = 0    reason = 03h    check error indication
```

*Figure 18.8. ATAPI exchange for block 16. The packet bytes are hexadecimal. The address and length inside the CDB remain big-endian.*

In PIO mode, read the two byte-count registers before the first data word of each data phase. The device can replace the host's limit with a smaller actual count and may update the registers once transfer begins. A longer request can require several data phases. An odd final byte count still occupies a final whole word on the port. Retain only the valid byte. When DMA carries the payload, the host still sends the command packet through the data register. The PIO byte count no longer governs the DMA transfer.

On completion, a set CHECK indication calls for a Request Sense packet. A successful command tells us that block 16 arrived. Its contents determine the next operation.

## From block 16 to a file

For an ordinary single-session ISO 9660 volume with 2,048-byte logical blocks, the first 16 sectors form the system area. The volume descriptor sequence starts at offset 16 × 2,048 = 32,768 bytes. A descriptor begins with a type byte, the five characters CD001, and a version byte. A type 1 primary volume descriptor supplies the volume size, logical block size, and a root directory record beginning at byte offset 156. A boot record can precede it, so examine the sequence through its type 255 terminator.

The root record points to an **extent**, a run of blocks containing directory records. Each record gives its own length, the extent address, the file length, flags, and an identifier. Several numeric fields are stored twice in opposite byte orders. A zero record length in the padding at the end of a directory sector tells the reader to advance to the next sector if directory data remains.

Suppose a single-extent file starts at block 900 and contains 5,000 bytes. Read blocks 900 through 902, yielding 6,144 bytes, and keep only 5,000. The final 1,144 bytes are outside the file. A DOS CD-ROM device driver handles the hardware commands while the MSCDEX extension interprets the volume and presents a drive letter. A working hardware read and an unrecognized file system can therefore occur together.

## Other removable media

A removable magnetic cartridge such as a Zip disk uses a flexible recording surface and a matched mechanism. A SCSI version can present direct-access blocks. An ATAPI version accepts packets, and an external parallel version relies on its own adapter protocol. A removable hard disk cartridge instead carries rigid platters. A magneto-optical unit combines a laser and magnetic field during writing and senses a change in the polarization of reflected light on readback.

Tape makes a useful contrast with these block devices. A backup program writes a sequence of records and filemarks. Reaching an earlier record can require rewinding or spacing over many intervening records. A streaming tape drive benefits from a steady supply of buffered data because repeated stopping and repositioning cost time.

Removable storage gives software one more responsibility. Target ID, cable address, and even drive model can stay constant while the entire set of valid blocks changes. Before ejecting a writable cartridge, finish pending writes and flush supported caches. After insertion, handle any change indication, check readiness, and read capacity and volume information again. A perfectly executed write to a remembered block number can otherwise land on the wrong volume.

---

[← Hard disks, IDE, and ATA](PC-Hardware-Guide-17) · [Contents](PC-Hardware-Guide) · [The raster and the first PC display adapters →](PC-Hardware-Guide-19)
