# 16. Floppy disks and the diskette controller

A floppy drive can move its heads by a specified number of steps. It can select a side, turn a spindle, and report a pulse once per revolution. The drive has no sensor that identifies sector 7 as it passes. A separate floppy disk controller, or **FDC**, identifies the sector by reading its recorded label.

## The mechanism and its cable

Inside both the flexible 5¼-inch jacket and the rigid 3½-inch shell is a flexible magnetic disk. The spindle rotates it while a carriage moves a pair of heads together along a radius. The circular path under one head is a **track**. The tracks at a common carriage position form a **cylinder**. Changing heads selects the opposite surface without moving the carriage.

During operation the heads touch the spinning disk. A stepper motor moves the carriage in small increments. A track-zero sensor marks the outer limit, giving the controller a reference from which to count steps. An index sensor signals one angular position each revolution. The usual PC disk is **soft sectored**. The division into sectors is recorded magnetically, so the drive needs only the one index indication.

```text
   Host                         FDC and support logic              Drive
   ----                         ---------------------              -----
   I/O 3F2h ------------------> drive and motor latches --------> select, motor
   I/O 3F4h, 3F5h <-----------> command sequencer -------------> step, direction
                                   |         ^                  head select
                                   |         +----------------- index, track 0
                                   v
   DMA channel 2 <------------> byte buffer <--- separator <---- read pulses
                                   |        \-> encoder ------> write pulses
   IRQ6 <----------------------- completion                     write gate
```

*Figure 16.1. Principal paths in an AT diskette subsystem. A later integrated FDC includes most of the support logic.*

The 34-conductor ribbon cable on many PCs has a twist in wires 10 through 16 between the two drive connectors. It exchanges drive selections and motor controls. Two mechanisms can have the same drive-select jumper setting. The one after the twist is normally A and the one before it B. Other wires, including STEP#, direction, and read data, continue straight through. Only the selected drive should respond to the shared controls.

On a 5¼-inch disk a covered write-enable notch protects the medium. On a 3½-inch disk an open write-protect window does so. A separate hole on a high-density 3½-inch shell identifies the density class to a suitably equipped drive. A hole says nothing about the format currently recorded. The controller must still find readable address marks at the selected rate.

## Capacity and speed

The following common formats have two surfaces and 512 bytes per sector. The spindle speed is the speed of the usual matching drive.

| Disk and customary label | Cylinders | Sectors per track | rpm | Data rate | Formatted bytes |
| --- | ---: | ---: | ---: | ---: | ---: |
| 5¼-inch 360K | 40 | 9 | 300 | 250 kbit/s | 368,640 |
| 5¼-inch 1.2M | 80 | 15 | 360 | 500 kbit/s | 1,228,800 |
| 3½-inch 720K | 80 | 9 | 300 | 250 kbit/s | 737,280 |
| 3½-inch 1.44M | 80 | 18 | 300 | 500 kbit/s | 1,474,560 |
| 3½-inch 2.88M | 80 | 36 | 300 | 1,000 kbit/s | 2,949,120 |

The familiar 1.44M label means 1,440 KiB. Multiplying 80 × 2 × 18 × 512 gives the exact byte count before allocating any space to a file system. The 2.88M format requires special media and a drive capable of perpendicular recording. The magnetic orientation in the barium ferrite coating is perpendicular to the surface, allowing closer transitions. Its controller also needs the higher rate and appropriate write timing.

At 300 rpm the disk makes five turns per second. A track takes 200 ms to pass under the head. If the starting angle is random, the average wait for a particular sector after a seek is 100 ms. At 500 kbit/s one revolution holds 100,000 data bit times, equivalent to 12,500 bytes. Only 18 × 512 = 9,216 are sector payload. Headers, synchronization, check bytes, and gaps occupy the remaining 3,284 byte times. Even with perfect scheduling the payload rate on these tracks is only 46,080 bytes/s before allowing for seeks and head changes.

Now place a 360K disk in a 1.2M drive running at 360 rpm. Every recorded interval passes the head 20% faster, so select 300 kbit/s. The drive also has twice as many carriage positions over the same distance. To find recorded cylinder 12, seek to physical step position 24 and still ask for cylinder 12 in the sector header. This is **double stepping**. A narrow high-density head rewriting a wide track can leave remnants at the edges. A wide 360K head may later pick up both the old and new recordings.

## How transitions become bytes

A writing head reverses the magnetization of small regions along the track. A reading head detects changes, producing pulses whose spacing carries the information. The controller must recover a clock from imperfectly timed pulses. A data separator uses a tracking oscillator, commonly in a phase-locked loop, to place a timing window around each expected position.

In **frequency modulation** (FM), a data bit cell always has a clock transition and may have a second transition for a one. **Modified frequency modulation** (MFM) removes the clock transition unless the preceding and current data bits are both zero. This maintains timing information in a long string of zeros while separating the closest transitions sufficiently to shorten the data bit cell.

![Clock and data transitions for data bits 00101100 in FM and MFM](https://raw.githubusercontent.com/wiki/drhelius/Geardox/pc-hardware/figures/mfm.svg)

*Figure 16.2. A spike marks a magnetic transition. Orange spikes supply timing. Green spikes mark data ones.*

At 500 kbit/s an MFM data cell lasts 2 µs and each half-cell lasts 1 µs. Ordinary transitions occur at intervals of 2, 3, or 4 µs. The special synchronization patterns used in address marks deliberately omit a clock transition. The controller can distinguish them from identical byte values embedded in ordinary data.

A conventional MFM track begins with a gap and an index address mark. Repeated sector records follow. Here is one of them.

```text
   Field               Contents in order
   Synchronization     12 zero bytes
   ID address mark     A1h* A1h* A1h* FEh
   Sector identity     C  H  R  N
   ID check            two CRC bytes
   Gap 2               22 copies of 4Eh
   Synchronization     12 zero bytes
   Data address mark   A1h* A1h* A1h* FBh
   Payload             512 bytes for N = 2
   Data check          two CRC bytes
   Gap 3               fill bytes up to the next sector
```

*Figure 16.3. Typical double- or high-density sector. An asterisk marks an A1h recorded with a missing clock.*

C is the cylinder, H the head, R the record number, and N the size code. The nominal byte count is 128 × 2^N. PC formats usually start C and H at zero and R at one. With N = 2, even a file containing one byte needs a complete 512-byte sector transfer. A deleted-data address mark uses F8h in place of FBh. This physical mark is independent of deleting a file in a directory.

Each cyclic redundancy check, or CRC, tests its own field. The controller can therefore recognize the right sector number and still report corrupt data. Gaps give the separator time to lock and allow for variations in speed when a new data field is spliced into an existing track. A sector write replaces the data field and its check while retaining the ID. A track format lays down both kinds of fields.

## Talking to the controller

The classic command set came from the µPD765 and 8272 family. The 82077 family adds a programmable FIFO and integrated support circuits. The following ports are common to an AT-style primary interface.

| Port | Read | Write |
| --- | --- | --- |
| 3F2h | Latch readback on some parts | Digital output register, DOR |
| 3F4h | Main status register, MSR | Data rate and reset on later parts |
| 3F5h | Data or result byte | Command, parameter, or data byte |
| 3F7h | Digital input register, DIR | Data rate selection |

The apparent gap at 3F6h matters when a hard disk interface shares the board. The primary ATA channel uses that address for alternate status and device control.

In the DOR, bits 1–0 select a drive, bit 2 releases reset, bit 3 enables the AT DMA and interrupt path, and bits 7–4 control individual motors. Writing 1Ch selects drive 0 with its motor on and the controller enabled. A transfer command includes a drive number of its own. Keep it consistent with the physical selection. Allow time for spin-up, often several hundred milliseconds. A controller ready to accept commands cannot establish that the spindle has reached operating speed.

The low two rate bits at 3F7h select 500, 300, 250, and 1,000 kbit/s for values 0 through 3 respectively where supported. Reading 3F7h instead reports disk change in bit 7 on a typical AT drive. A change indication can remain latched until the selected drive steps with a disk present. Invalidate cached geometry and data before clearing it. A newly inserted disk may have the same format as the previous one and entirely different contents.

An FDC command passes through up to three phases.

1. In the **command phase**, the CPU writes the opcode and its parameters to 3F5h.
2. In the **execution phase**, the controller moves a head, searches a track, or transfers data. DMA can carry the payload.
3. In the **result phase**, the CPU reads a command-specific number of bytes from 3F5h.

Before each command or result byte, check the MSR. Bit 7 is request for master, RQM. Wait for it to be one. Bit 6, DIO, is zero for a CPU write and one for a CPU read. In binary, 10 in bits 7–6 permits a write and 11 permits a read. Bit 5 indicates non-DMA execution, bit 4 indicates command busy, and bits 3–0 indicate drive seek activity. A 16-byte FIFO on a later controller helps during data execution. Command and result bytes still use individual handshakes.

## Reading one sector from a known position

Consider drive 0 with a 1.44M disk. We want cylinder 10, head 1, sector 5. Suppose the controller was just reset. On an 82077 with drive polling enabled, the initial interrupt calls for four Sense Interrupt Status commands, opcode 08h, to clear the four logical drive indications. Program the rate and use Specify, opcode 03h, to set step and head timing and select DMA operation.

Recalibrate with 07h 00h. The controller steps outward until it sees track zero or reaches its step limit. When IRQ6 arrives, send 08h to obtain status ST0 and the present cylinder number. Check for successful seek completion and cylinder zero. Send Seek, 0Fh 04h 0Ah, to move ten cylinders with head 1 selected. Again wait for IRQ6 and obtain position with 08h. Allow the head to settle. Seek and Recalibrate have no immediate result bytes of their own.

Set up DMA channel 2 for a peripheral-to-memory transfer to physical address 12340h. The DMA controller calls this a memory write. With the channel masked, set the page to 01h, the address to 2340h, and the count to 01FFh for 512 bytes. Clear the byte flip-flop before each low/high pair. Set single-transfer mode with incrementing addresses and unmask the channel. The last byte goes to 1253Fh.

The Read Data command combines an operation code with option bits. Bit 6 selects MFM. Leaving bit 7 clear confines this operation to one head. With readiness checks between writes, send the following nine bytes to 3F5h.

```text
   Byte     Meaning
   46h      Read Data, MFM, single head, ordinary mark handling
   04h      drive 0 and physical head 1
   0Ah      C = 10
   01h      H = 1
   05h      R = 5
   02h      N = 2, 512 bytes
   12h      EOT = 18, last sector number on the track
   1Bh      read/write gap parameter
   FFh      data length parameter unused for this N
```

*Figure 16.4. One-sector DMA read. The command carries the last sector number on the track even though the transfer is shorter.*

The controller selects the head, finds a valid matching ID, and recovers data. It requests DMA service on DRQ2. The DMA controller acknowledges with DACK2# and transfers the bytes. On the final transfer it also asserts terminal count, TC.

```text
   Disk          ... data byte 511 | data byte 512 | CRC | gap ...
   DRQ2          ____/----\_________/----\________________________
   DACK2#        ------\__/-----------\__/------------------------
   TC            _____________________/--\________________________
   IRQ6          ______________________________________/----------
   CPU           waiting                               read results
```

*Figure 16.5. End of a read in byte service mode. TC must coincide with the final DMA acknowledgment. The drawing omits bus delays.*

The controller checks the CRC before giving its verdict. On IRQ6, read seven result bytes directly, ST0, ST1, ST2, C, H, R, N. A normal 82077 result here can be 04h 00h 00h 0Ah 01h 06h 02h. The sector field has advanced to 6. Only sector 5 was transferred. Issuing Sense Interrupt Status at this point would be an attempt to write a command while the FDC is trying to return results.

If the starting address had been 1FF00h, only 256 bytes would fit before the DMA address counter wrapped. The page register would remain 01h, placing the second half at 10000h. Use a buffer wholly inside one 64 KiB window or stage the transfer in a suitable temporary buffer.

## Telling media errors from service errors

A short DMA count and an excessive one fail in different ways. If TC arrives early on a read, the controller can finish checking the current sector even though only part reached memory. If DMA still wants bytes when the controller runs past EOT in this single-head example, the 82077 reports abnormal termination and sets ST1 bit 7, end of cylinder. EOT is a bound on the search and transfer sequence. The DMA count determines the requested payload length.

At 500 kbit/s a new byte arrives every 16 µs during the data field. Slow DMA service can cause an overrun on read or underrun on write, recorded in ST1 bit 4. A FIFO absorbs short delays. A write underrun is particularly troublesome because an 82077 can fill the rest of the sector with zeros and generate a valid CRC. A subsequent read can verify that field perfectly. The original write error is the evidence that the sector contents are wrong.

ST1 bit 5 indicates a CRC error. If ST2 bit 5 is also set, the bad check belongs to the data field. ST1 bit 2 indicates that the requested sector could not be found. Try Read ID at the selected rate to see which headers pass under the head. If they consistently report the wrong cylinder, examine stepping and calibration. If no address marks appear, check rate, format, motor, and medium. ST1 bit 1 on a write reports write protection. Repeated recalibration cannot fix a protected disk.

Finally, Format Track shows how much freedom soft sectoring gives the host. For 18 sectors it supplies 18 four-byte C, H, R, N entries, just 72 bytes of DMA data. The FDC generates the marks, fill pattern, and checks. The host can arrange the record numbers in a different physical order to give a slow system time between successive logical records. A file system format then writes structures such as a boot sector and allocation tables. These two operations work at different levels and can be performed separately.

---

[← Serial and parallel ports](PC-Hardware-Guide-15) · [Contents](PC-Hardware-Guide) · [Hard disks, IDE, and ATA →](PC-Hardware-Guide-17)
