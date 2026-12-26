# 28. New connections on late boards

A late Pentium PC can accept a keyboard through either a PS/2 socket or a **Universal Serial Bus** (USB) port. A PS/2 keyboard generates a clock and sends bytes as keys change. On USB, a host controller repeatedly asks whether a report is waiting.

Each of the new interfaces on late boards divides the work of timing transfers differently. USB lets one host build a schedule. A small management bus allows simple register exchanges. A multimedia cable can reserve recurring time for a stream. A dedicated graphics connection can accept another memory request before the first result has returned.

## USB at the wire

The original cable carries a nominal 5 V supply, a return and a differential data pair, D+ and D−. The two data wires normally carry opposite levels. A device signals its presence with a pull-up on D+ for **full speed**, 12 Mbit/s, or D− for **low speed**, 1.5 Mbit/s. A **hub** is a branching point with downstream ports facing the devices. Pull-downs on each downstream port hold both lines low when the port is empty. The hub can therefore detect a connection and determine the speed before the first packet arrives. An external hub also has an upstream port facing the host. The **root hub** is part of the host system itself.

The idle differential state is called J and the opposite state K. In J, D+ is high at full speed and D− is high at low speed. In **non-return-to-zero inverted** (NRZI) coding, a zero changes state and a one keeps the current state. A long string of ones would starve the receiver of timing information. The transmitter inserts a zero after six consecutive ones, and the receiver removes the extra bit. This rule begins in the synchronization pattern at the front of the packet.

```text
Starting state     J
Original bits          0   1   1   1   1   1   1       0   1
Bits on wire           0   1   1   1   1   1   1   0   0   1
Line state             K   K   K   K   K   K   K   J   K   K
                                                   ^
                                              inserted zero
```

*Figure 28.1. An isolated piece of a packet. Two consecutive zero bits produce two transitions. The second zero belongs to the original data.*

One full-speed bit lasts about 83.3 ns. A low-speed bit lasts about 667 ns. A normal packet ends with both wires low, called **single-ended zero**, for two bit times followed by J for one bit time. The same both-low condition held much longer by a downstream port can reset a device. A differential probe alone loses the distinction between some common-mode states, so it helps to examine both wire levels.

### A transaction in three packets

An **endpoint** is a numbered source or sink inside a USB device. Direction is relative to the host. IN means data comes to the host. OUT means it goes to the device. Endpoint zero supports the control exchanges needed to set the device up.

A typical IN transaction starts with a **token** from the host. After synchronization come a packet identifier, seven device address bits, four endpoint bits and a five-bit cyclic redundancy check (CRC) covering the address and endpoint fields. The identifier has four bits followed by their complements. A responding device can send a data packet with a 16-bit CRC over its payload. The host can then acknowledge the data with an ACK handshake.

| Response to an ordinary IN token | Meaning | Next action |
| --- | --- | --- |
| DATA0 or DATA1 | A packet is ready | Host checks the packet and acknowledges acceptable data |
| NAK | Temporarily no data | Host may try again at a later opportunity |
| STALL | The endpoint cannot complete this request normally | Software determines how to recover the endpoint |
| No valid response | Timeout or transmission problem | Apply the error policy for this transfer |

DATA0 and DATA1 distinguish successive packets for transfers that use a **data toggle**. Suppose a device sends DATA0 and the host receives it, but the ACK is lost. The device repeats DATA0 on the next attempt. The host expects DATA1, so it recognizes the duplicate DATA0, acknowledges it again and discards the repeated payload.

When a new device connects, the host resets the port, talks to address zero, obtains identifying data and assigns a unique address. A **descriptor** is a record supplied by the device describing a function, configuration or endpoint. After reading the available choices the host selects a configuration. Resetting and addressing new devices one at a time prevents two newcomers from answering together at address zero.

### What an interrupt means on USB

USB 1.x divides full-speed traffic into frames with a nominal duration of 1 ms. A **start-of-frame** packet identifies the frame. The host schedules all ordinary transactions. Four transfer types serve different needs.

- **Control** transfers begin with a setup packet, optionally carry data, and finish with a status stage. Enumeration uses these transfers.
- **Interrupt** transfers give devices such as keyboards periodic service opportunities. An idle keyboard can answer NAK. It cannot place an interrupt packet on the cable whenever it wishes.
- **Bulk** transfers use available time for reliable data movement. They can tolerate variable delay.
- **Isochronous** transfers reserve recurring bandwidth for time-sensitive data. These transactions omit the acknowledgment and retry mechanism. A late replacement would often be useless.

Consider the control transfer that assigns address 5 to a newly reset device. The host sends a SETUP token and a DATA0 packet with eight request bytes. Request code 05h means Set Address. The two bytes following it hold the desired address, low byte first.

```text
Stage     Host to device                  Device to host
Setup     SETUP, address 0, endpoint 0
          DATA0  00 05 05 00 00 00 00 00
                                          ACK
Status    IN, address 0, endpoint 0
                                          DATA1, zero payload bytes
          ACK
```

*Figure 28.2. Set Address on the default control endpoint. The eight request bytes are in hexadecimal. The last two specify a data stage of length zero.*

The device adopts address 5 only after the status stage succeeds. It must still answer the IN token at address zero. A host that changed the address one transaction early would see a timeout despite a perfectly transmitted request.

Low-speed devices support control and interrupt transfers. A full-speed audio device carrying stereo 16-bit frames at 44,100 Hz needs an average of 44.1 sample frames per USB frame. One nominal pattern sends 44 sample frames nine times and 45 once. That gives 441 in 10 ms. Real hardware also has to accommodate the difference between the converter clock and the host clock.

## The host controller reads a timetable

The PIIX4 southbridge includes a two-port root hub and a controller implementing the **Universal Host Controller Interface** (UHCI). It uses a 48 MHz input and appears as PCI function 2 on the chip. CPU software builds a schedule in ordinary memory. The controller reads the schedule by bus mastering and updates completion records. The CPU need not time the individual transitions on D+ and D−.

The schedule begins with a **frame list** of 1,024 four-byte pointers. The list starts on a 4 KiB boundary. The controller has an eleven-bit frame number. Its low ten bits select a list entry. A **transfer descriptor** in host memory gives the controller the requested token, a buffer address, maximum length, status and a link to further work. A **queue head** allows several frame entries to reach the same queue. These are host data structures, separate from the descriptive records the USB device returns.

![A UHCI frame list selecting work in memory before a host issues a token](https://raw.githubusercontent.com/wiki/drhelius/Geardox/pc-hardware/figures/usb.svg)

*Figure 28.3. The low ten bits of frame 0405h select entry 5. The host controller visits the scheduled queue even when the keyboard has nothing new to report.*

With a list starting at physical 00120000h, frame 0405h selects byte displacement `5 × 4 = 14h`, so the controller reads a pointer at 00120014h. The same list position returns every 1.024 seconds. The full frame number wraps every 2.048 seconds. A queue linked from every eighth entry can receive an opportunity every 8 ms. The processor interrupt about a completed report is a separate event on the PCI side.

In a firmware compatibility mode, PIIX4 can trap reads and writes at ports 60h and 64h and generate a system management interrupt. Its firmware handler can present keyboard data collected from USB. This can let startup software use an old keyboard interface before a USB driver takes ownership. An unexpected pause in a port access on such a board may include system management activity. The old port numbers say little about the cable beyond the board.

## A slower bus inside the case

The **System Management Bus** (SMBus) connects small devices such as a temperature sensor, a battery gauge or a memory module's identification store. Two pulled-up lines carry clock and data. A participant drives a low level or releases the wire. The pull-up and total bus capacitance determine how quickly a released line rises. A long rising edge can consume a substantial part of a clock period.

A falling data edge with clock high marks **START**. A rising data edge with clock high marks **STOP**. In the intervening data bits, the sender changes data while clock is low and the receiver samples during high. Eight bits travel most significant first. On the ninth clock the sender releases data so the receiver can acknowledge by pulling it low.

For a byte-data read from a hypothetical seven-bit address 50h, command 02h, the controller sends this sequence. A repeated START changes direction without surrendering the bus.

```text
START   A0h   ACK   02h   ACK   repeated START   A1h   ACK   byte   NACK   STOP
        write       index                        read        from device
```

*Figure 28.4. The low bit of each address byte selects direction. On the final byte the host leaves the acknowledgment bit high to end the read.*

Four groups of nine clocks take 360 µs at an assumed 100 kHz before start and stop overhead or stretching. A peripheral that holds the clock low delays the next bit. A controller can report a timeout if the low interval exceeds its limit. A memory controller that needs module information at startup can spend far longer collecting those bytes than it will spend reading the same number of bytes from initialized DRAM.

On PIIX4, software first checks that the SMBus host is idle and clears any pending completion or error indications. For this read it loads A1h at SMBus base + 04h and 02h at base + 03h. A write of 48h at base + 02h selects the byte-data protocol in bits 4–2 and sets START in bit 6, with interrupts disabled. START asks the controller to generate the entire wire sequence, including the initial address with the write bit. Software leaves the command and data registers alone while HOST_BUSY is set. When the controller finishes, a clear busy bit proves only that the transaction has ended. Check the status at base + 00h for successful completion before reading the result at base + 05h.

## A peer connection for digital media

An IEEE 1394 cable links nodes that can initiate transfers to one another. A physical interface arbitrates for cable use. A link controller assembles packets and checks them. In the original cable signaling one differential pair conveys data and the other a strobe. The strobe changes when the data does not, so exactly one of the two changes at a bit boundary. Combining them with exclusive OR recovers a timing signal. The S100 signaling rate is 98.304 Mbit/s. S200 and S400 double and quadruple that rate.

A bus reset starts discovery of the connection tree and assignment of node identities. During normal operation a cycle master issues cycle-start packets at nominal 125 µs intervals. **Isochronous** traffic can use reserved channel bandwidth first. **Asynchronous** requests and responses use the remaining time. An asynchronous transaction already under way can delay a cycle start. The schedule reserves recurring transmission opportunities. Individual packets can still experience different delays.

Consider a video stream delivering 25 Mbit/s of payload. At 8,000 cycles per second it averages 390.625 bytes per cycle. The actual packetizer has to choose whole packet sizes and allow for headers and arbitration. This is a different constraint from the time needed to finish a large file copy. A PCI adapter can buffer the packets and use a DMA engine to deliver them to memory in larger groups.

## An independent path for graphics

The **Accelerated Graphics Port** (AGP) began to appear on Pentium II boards with chipsets such as the 440LX. A dedicated connection links the graphics controller to the host chipset. The ordinary PCI devices can continue to use their own bus. Memory bandwidth remains shared.

The first version uses a 32-bit path with a nominal 66 MHz clock. In 1× operation it can carry one four-byte unit per period. In 2× operation data strobes permit two units per period. At 66⅔ MHz the corresponding peak rates are about 267 and 533 MB/s. The latter figure describes the data phases. It does not promise that DRAM can sustain that rate while the CPU is also busy.

**Pipelined requests** let the card submit more memory reads before previous results return. With optional **sideband addressing**, a separate group of wires can carry requests while the main pins carry data. This helps a graphics engine that knows which texture blocks it will need several accesses in advance.

An **aperture** is a contiguous address window. A **graphics address remapping table** (GART) lets the chipset translate successive pages of that window into scattered physical pages. For a 4 KiB mapping, aperture offset 12345h selects entry 12h and byte 345h within the chosen page. If the entry identifies physical base 007A0000h, that byte comes from 007A0345h. The CPU's ordinary page tables describe its own mappings. A graphics request uses the chipset's translation path.

The card may keep the front and back images in local memory and fetch selected textures through the aperture. A high transfer rate helps only when enough requests are in flight and memory can serve them. There is a practical reason to keep scanout local. The display has to fetch its next line on time even while the CPU is filling memory and the graphics engine is waiting for texture data. A separate graphics bus removes one source of contention, but the memory controller still has to arbitrate requests to DRAM.

---

[← Compatible processors and CPU upgrades](PC-Hardware-Guide-27) · [Contents](PC-Hardware-Guide) · [One machine, several deadlines →](PC-Hardware-Guide-29)
