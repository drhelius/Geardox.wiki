# 24. Network adapters and modems

A PC receives a file over a network. Hundreds of bytes can arrive while the processor is servicing a disk interrupt. A slow peripheral on an ISA bus can stretch a transfer with IOCHRDY. An Ethernet receiver has no equivalent signal for stopping the sender halfway through a frame. The network adapter has to accept the signal at the speed of the cable, decide which bytes belong to this machine, and keep them somewhere until software catches up.

A modem solves a related problem on a telephone circuit. It also has two sides running at different speeds, but it can ask the local serial port to pause. We will follow both paths and find where the available time runs out.

## From the PC to the cable

A **local area network** (LAN) connects stations over a limited area, such as a room or a building. The **network interface controller** (NIC) is the station's hardware connection. The same abbreviation often refers to the entire network interface card.

```text
   Host                                      Network adapter
   ----                +-------------------------------------------------+
   CPU and RAM         | host         packet       medium       physical |
       <==============>| interface <-> buffer <-> access logic <-> layer |<--> cable
   ISA or PCI          |                 ^                               |
                       |                 |                               |
   interrupt <---------| status and control                              |
                       +-------------------------------------------------+
```

*Figure 24.1. Typical Ethernet data path. A bus master can keep most of its packet buffers in system RAM.*

A **frame** is the unit sent over the local link. The **physical layer** converts electrical signals to timed bits and back. The **medium access control** (MAC) logic determines when to transmit, recognizes addresses, and builds and checks frames. The host interface moves its bytes between the adapter and the computer. These functions can occupy several chips or share one.

An early Ethernet card may have a 15-pin **attachment unit interface** (AUI) connector. A cable runs from it to an external transmitter and receiver, together called a transceiver. Other cards put the transceiver on the adapter and offer a round BNC coaxial connector or an eight-contact modular jack. A combination card with three connectors often uses only one at a time. Choosing the wrong transceiver in setup can leave a perfectly responsive controller listening to an empty socket.

## One shared cable

In 10BASE5, the original thick coaxial Ethernet, a transceiver taps into a 50 Ω trunk up to 500 m long per segment. Thin Ethernet, 10BASE2, uses more flexible 50 Ω cable and segments up to 185 m. A BNC T fits directly on the adapter. Each side of the T continues the trunk, except at an end where one side takes a terminator.

```text
   50 Ω --+---------------+---------------+-- 50 Ω
          T               T               T
          |               |               |
        NIC A           NIC B           NIC C
```

*Figure 24.2. Three stations on one 10BASE2 segment. The short vertical lines represent the connections through the T fittings.*

A pulse traveling along a uniform cable encounters its characteristic impedance. A matched termination at the far end absorbs the wave. An open end reflects it. Removing the middle T along with its computer and leaving the two cable ends disconnected can therefore stop communication among other stations. With the segment isolated from equipment, two intact 50 Ω terminations appear in parallel to a resistance measurement between center and shield, giving about 25 Ω plus wire resistance. A reading near 50 Ω suggests that one termination is missing or unreachable. This simple DC check cannot establish the quality of the cable at signaling frequencies.

Twisted-pair **10BASE-T** gives each station its own link of up to 100 m to a central device. A conventional PC port transmits on contacts 1 and 2 and receives on 3 and 6. The hub uses complementary connections. Each pair carries a differential signal. Twisting helps the two conductors pick up similar interference, which the receiver rejects when taking their difference. Getting the right contact numbers while splitting a signal across two physical pairs can pass a continuity check and fail under traffic.

A **hub** repeats incoming signals to the other ports. Only one station can transmit successfully at a time. A **switch** learns which source addresses appear on which ports. For a frame addressed to one station, called a **unicast** frame, it looks up the destination. If it knows the outgoing port, it can forward the frame there alone. On a full-duplex link between a switch and a station, both ends can transmit simultaneously. Collision detection is disabled on such a link. A hub requires half-duplex operation. If only one end of a switch link uses full duplex, short tests may succeed while heavy two-way traffic produces errors.

## Recovering the bits

At 10 Mbit/s each bit lasts 100 ns. Manchester encoding divides it into two halves and puts a transition in the middle. In the polarity convention shown here, a falling transition represents zero and a rising transition represents one.

```text
   Bits             0           1           1           0
   Half cells    H     L     L     H     L     H     H     L
   Signal     ------+___________+-----+_____+-----------+_____
                    ^           ^           ^           ^
   Time (ns)  0    50    100   150   200   250   300   350   400
```

*Figure 24.3. Four Manchester bits. The extra transition at 200 ns falls between equal bits. The receiver decodes the middle transitions.*

A run of equal data still produces transitions, allowing the receiver to recover timing. An alternating preamble lets it settle before the frame begins. At the byte interface the normal preamble is seven copies of 55h, followed by a start frame delimiter of D5h. Ethernet sends the low bit of each of these octets first. The delimiter ends with two consecutive ones.

Fast Ethernet required a different approach. **100BASE-TX** maps each group of four data bits to a five-bit code, a scheme known as **4B5B**. This produces 125 million code bits per second. Special groups mark conditions such as idle and stream boundaries. After scrambling, the transmitter uses a three-level line code called MLT-3. Where a transition is required, the output advances through zero, positive, zero, negative, and back to zero. A sequence requesting a transition at every opportunity takes four intervals to complete one waveform cycle. At 125 million code bits per second, those four intervals take 32 ns. The resulting repetitive waveform has a fundamental frequency of 31.25 MHz.

## What occupies the wire

The following is an untagged Ethernet II frame. The first six bytes identify the receiving interface. The next six identify the sender. These 48-bit quantities are **MAC addresses**. A low bit of one in the first destination octet indicates a group address. Six FFh octets form the broadcast address.

```text
   Before frame       |<------------ 64 to 1,518 bytes ------------>|  After
   Preamble   Start   Destination   Source    Type   Data and pad  FCS    Gap
       7        1          6           6        2      46–1,500     4     12
```

*Figure 24.4. Lengths in byte times. The trailing interframe gap is an idle interval. The frame check sequence covers destination through padding.*

The type field identifies the protocol inside. Bytes 08h 00h indicate Internet Protocol version 4 (IPv4), 08h 06h identify the Address Resolution Protocol (ARP), and 81h 37h identify Internetwork Packet Exchange (IPX). Interpret the first of these two bytes as the more significant. A value of 1,500 or less in the same position indicates a length in the IEEE 802.3 format. A common arrangement then uses a logical link control header to identify the service. Values of 1,536 (0600h) and above designate types. The gap between 1,500 and 1,536 keeps the two interpretations separate.

Suppose a PC knows the IPv4 address of a neighbor on the same subnet and needs its MAC address. It broadcasts an ARP request. An ordinary Ethernet/IPv4 ARP message occupies 28 bytes. The sender adds 18 bytes of padding to reach the minimum data field of 46. The 14-byte Ethernet header brings the count to 60. The MAC appends the four-byte **frame check sequence** (FCS), a CRC used to detect damage. The neighbor can reply directly to the sender's MAC address. To reach a machine on another network, the PC normally resolves the address of the local router instead.

At 10 Mbit/s the minimum frame takes 51.2 µs from destination through FCS. Add 6.4 µs for preamble and delimiter and 9.6 µs for the minimum gap. A transmitter can start another minimum frame every 67.2 µs, about 14,881 frames/s. A maximum frame uses 1,538 byte times including the same overhead, or 1.2304 ms. Its 1,500 payload bytes give about 9.75 Mbit/s before higher-level headers and replies. Short frames put much greater pressure on a driver that interrupts for each arrival.

## When two stations start together

On a shared segment a station listens before transmitting. A distant station can also hear silence during the time it takes the first signal to reach it. If both begin, the signals overlap. Each transmitting station monitors for a collision and, on detecting one, sends a jam sequence so the event is unmistakable. The method is **carrier sense multiple access with collision detection**, CSMA/CD.

```text
   Station A                                           Station B
   starts  ---------------------------------------------------> arrives at t
           <--------------------------------------------------- starts just before t
   detects near 2t
```

*Figure 24.5. Worst-case reasoning for propagation time t in one direction. Detection and repeater delays also consume part of the timing budget.*

A transmitter must still be listening for a collision when the disturbance returns. Half-duplex Ethernet at 10 Mbit/s uses a **slot time** of 512 bit times, or 51.2 µs. All the stations that can collide form a **collision domain**. A minimum frame must occupy the wire long enough for a collision at the far end of that domain to reach the sender. At 100 Mbit/s the same 512 bit times occupy 5.12 µs, leaving much less room for propagation and repeaters.

After a collision the MAC chooses a random number of slots to wait before trying again, still observing the carrier rules. After collision number n the range is zero through 2^k − 1, with k equal to the smaller of n and 10. After three collisions a station choosing five waits 256 µs at 10 Mbit/s. A sixteenth collision ends the attempt with an error. A collision detected outside the normal window suggests a different problem, such as an excessive path delay or a duplex mismatch.

## An ISA adapter with its own RAM

A common NE2000-compatible board combines a DP8390-style controller, a 16-bit host data port, and 16 KiB of local packet RAM. On this design **local DMA** moves bytes between the MAC's FIFO and card RAM. **Remote DMA** moves bytes between card RAM and the host data port. During remote DMA the CPU still executes port instructions. No system 8237 channel is consumed.

```text
   PC memory <--> CPU <--> I/O 310h <--> remote DMA
                                              |
                                      card RAM 4000h–7FFFh
                                              |
                                          local DMA
                                              |
                                      FIFO and MAC <--> wire
```

*Figure 24.6. Representative board at I/O base 300h. The hexadecimal RAM addresses are local to the card.*

The controller has an eight-bit command register at the base address. Its top two bits select a register page, changing the functions of the next fifteen ports. Register pages and the 256-byte pages used to allocate packet RAM are separate concepts.

| Port | Page 0 function used here | Page 1 function |
| --- | --- | --- |
| 300h | Command | Command |
| 301h, 302h | Write receive start and stop pages | First two station address bytes |
| 303h | Receive boundary, BNRY | Third station address byte |
| 304h | Write transmit start page | Fourth station address byte |
| 305h, 306h | Write transmit byte count, low first | Last two station address bytes |
| 307h | Interrupt status, ISR | Current receive page, CURR |
| 308h, 309h | Write remote start address, low first | Multicast filter bytes |
| 30Ah, 30Bh | Write remote byte count, low first | Multicast filter bytes |
| 30Ch–30Fh | Write receive, transmit, data configuration, and interrupt mask | Multicast filter bytes |

After reset the driver stops the controller, establishes the transfer width, clears the remote byte count, and keeps normal reception and transmission quiet during setup. It obtains the station address from the board's address ROM and programs the six page 1 address registers. On some 16-bit boards each low byte of a ROM word carries one address byte. Reading six consecutive bytes without checking the layout can produce a plausible-looking but incorrect address.

Reserve pages 40h through 45h for transmission. They provide 1,536 bytes, enough for a full frame. Set PSTART to 46h and PSTOP to 80h. The receive **ring** now uses 58 pages, wrapping from 7Fh to 46h. PSTOP is the first page outside the ring. A convenient software convention starts BNRY at 46h and CURR at 47h. The driver looks for its next unread packet one page past BNRY, applying the wrap rule. When that position equals CURR the ring is empty.

The hardware checks incoming destination addresses against the programmed station address and the receive configuration. A driver wanting ARP requests must enable broadcast reception. The multicast filter uses six bits derived from the destination CRC to select one of 64 bits. Different group addresses can select the same bit. Software may need to reject unwanted frames that pass this hardware test.

### A receive packet across the wrap

Suppose the driver has consumed everything up to page 7Dh. BNRY is 7Dh and CURR is 7Eh. A correct unicast frame of 700 bytes including its FCS arrives. The controller reserves four bytes for a ring header and stores the frame beginning at 7E04h. The combined 704 bytes require three pages.

```text
   Page      Card addresses        Contents
   7Eh       7E00h–7E03h            01h 47h BCh 02h
             7E04h–7EFFh            first 252 frame bytes
   7Fh       7F00h–7FFFh            next 256
   46h       4600h–46BFh            last 192, including FCS
             46C0h–46FFh            unused tail
   47h       4700h                  next free page
```

*Figure 24.7. Header fields in order are receive status, next page, low count, and high count. The frame count is 02BCh.*

The NIC finishes the header, advances CURR to 47h, and sets packet received, PRX, in bit 0 of its interrupt status register (ISR). Bit 0 of the card's interrupt mask determines whether this cause requests service. A one in the NIC mask **enables** that cause. A one in the 8259A mask **blocks** its input. Confusing the two polarities produces a silent card with a perfectly valid packet in RAM.

![A frame extends through pages 7Eh, 7Fh and 46h of the adapter memory](https://raw.githubusercontent.com/wiki/drhelius/Geardox/pc-hardware/figures/network.svg)

*Figure 24.8. The four-byte header takes space in the first page. The next frame begins at 47h, leaving 64 bytes unused at the end of 46h.*

To read the header, assume word mode, an idle remote engine, and a running controller on page 0. The driver can perform these operations with exclusive access to the register page.

```text
   Port    Operation         Meaning
   307h    write 40h         clear previous remote completion
   30Ah    write 04h         four bytes to transfer
   30Bh    write 00h         high count
   308h    write 00h         low start address
   309h    write 7Eh         high start address
   300h    write 0Ah         start, page 0, remote read
   310h    read word         4701h
   310h    read word         02BCh
   307h    check bit 6       remote DMA complete, then clear with 40h
```

*Figure 24.9. Reading the four-byte header takes two word reads at the same port. The remote engine advances its own address.*

Check the count, status, and next page before accepting the packet. To omit the FCS, copy 696 bytes. The first 508 bytes run from 7E04h through 7FFFh. The next 188 start at 4600h. A driver can split the copy into 254 and 94 word inputs. On boards that wrap the remote address automatically at PSTOP, a single 348-word port transfer covers both parts. A driver accessing the same ring through a shared memory window must explicitly return to the start of the ring. Only after the copy can the driver move BNRY to 46h, one page before the recorded next page of 47h. When the next page is 46h, its predecessor is 7Fh.

For a card wired to IRQ5 with the usual BIOS vector base of 08h, the primary PIC supplies vector 0Dh. The handler must determine how much work is waiting. Two arrivals before service can still set only one PRX bit. A routine can capture the page 0 status, acknowledge handled causes by writing ones, drain the ring, and recheck status and CURR before finishing. Switching to page 1 to read CURR changes the meaning of 307h. An interrupt handler writing a status acknowledgment while page 1 is selected would corrupt the receive pointer. Serialize the page changes and return to page 0 before servicing page 0 causes. Once the device request has cleared, a conventional IRQ5 handler sends 20h to the primary PIC command port at 20h to end service.

The receiver stops short of overwriting unread storage when the next page reaches the boundary. An overwrite warning in ISR bit 4 calls for the controller's overflow recovery procedure. Acknowledging the bit alone cannot restore the lost frame. Each maximum frame with its ring header consumes six pages. Nine such frames occupy 54 pages, leaving too little room for a tenth in this layout. A driver unable to run for roughly 12 ms on a busy 10 Mbit/s link can already be in trouble.

### Sending a reply

For the small ARP reply the driver builds 60 bytes including padding and writes them into the transmit area by remote DMA through 310h. With word transfers, that is a byte count of 3Ch and thirty port writes.

Some DP8390 parts require a preliminary remote read before a remote write. Two internal state machines can otherwise disagree about whether the port is ready for the first transfer. The driver starts a read of more than one byte from a safe address in card RAM, waits for the current remote address to advance, then programs the actual write address and count. A fixed delay based on processor instructions can expire while the local DMA engine still has priority.

With the copy complete and the remote engine idle, write 40h to 304h for the starting page, 3Ch to 305h and 00h to 306h for the length. Command 26h at 300h requests transmission. The MAC supplies preamble, delimiter, and FCS. The DP8390 expects software to supply the padding.

The remote transfer and the wire transmission finish at different times. ISR bit 6 says the host copy finished. Bit 1 indicates successful transmission and bit 3 reports a transmit error. Reusing the buffer after the first indication can corrupt the outgoing frame. Even successful wire transmission gives no assurance that a remote application consumed the data.

## PCI changes the path through memory

At 100 Mbit/s the wire carries a nominal 12.5 million data bytes/s. A 16-bit ISA path delivering one word every 360 ns tops out near 5.56 MB/s before allowing for software. That interface cannot sustain a full-rate stream of long Fast Ethernet frames. A PCI card can retain the NE2000 register model, as the RTL8029AS does at 10 Mbit/s. A native PCI bus master can go further and remove the CPU copy.

An 82557 Fast Ethernet controller has a command unit and a receive unit. The driver builds lists in RAM. In its flexible memory model, a transmit command can point to several buffer descriptors so that headers and file data occupy separate memory areas. The card fetches these pieces over PCI and sends one frame. On receive, the driver supplies empty frame descriptors and storage. The controller fills buffers, records length and status, and signals completion.

```text
   Driver prepares        NIC owns             Driver reclaims
   buffer, address  --->  transfers data  --->  checks status
   size, next link        records result        returns buffer
          ^                                          |
          +------------------------------------------+
```

*Figure 24.10. Ownership of a receive buffer. The descriptor can return to service only after the previous contents are safe to replace.*

Publish a complete descriptor before letting the device use it. Keep the memory accessible at its DMA address until completion. If software falls behind, the receive unit can run out of available buffers even with plenty of free RAM elsewhere. An interrupt is a reason to check completed descriptors. The descriptor state identifies what actually finished.

## Other ways to share a LAN

A Token Ring LAN passes a short permission frame, the **token**, among stations in a defined order. An adapter with data to send captures the token and transmits. The destination can mark the frame as recognized and copied. The sender strips its returning frame from the ring. An active monitor can detect and remove a frame whose sender failed before stripping it. Common PC adapters operate at 4 or 16 Mbit/s.

Several cables can run to a central multistation access unit, making the wiring look like a star. Internally the unit connects the output of one station to the input of the next and can bypass a disconnected station. At light load a sender may still have to wait for the token. Under heavy load the access method avoids the collision and random retry sequence of shared Ethernet. Fiber Distributed Data Interface (FDDI) also uses a token and commonly provides a 100 Mbit/s dual optical ring. The second path permits reconfiguration around a break.

## A telephone line between two computers

A modem performs **modulation** on transmit and **demodulation** on receive. An external modem attaches to a UART by RS-232. A traditional internal modem puts the UART interface on an expansion card. Later host-assisted designs can move signal processing into software, making a suitable driver part of the data path.

```text
   Computer       Modem                                         Telephone
   UART <------> buffers <--> error control <--> symbol encoder       line
                                                 and decoder          |
                                                     |                |
                                              converters <--> hybrid -+
```

*Figure 24.11. The modem terminates the asynchronous character stream locally. Its line signaling has separate timing.*

A two-wire telephone circuit carries energy in both directions. A hybrid separates the transmit and receive paths inside the modem. Some of the local signal leaks back into the receiver. An echo canceller estimates this contribution from recently transmitted samples and subtracts it. During training the two modems exchange known signals, measure the channel, and adjust filters to reduce the way each symbol spreads into its neighbors.

A **symbol** is one choice from a set of possible signal states. The symbol rate in symbols per second is measured in baud. Quadrature amplitude modulation (QAM) combines two carriers of the same frequency a quarter cycle apart. Each can take several amplitudes. Four choices on each give 16 combinations. If all represent independent data, that is four bits per symbol. At 600 baud such a scheme carries 2,400 bits/s. More advanced modems use additional states and coding redundancy to improve detection in noise.

V.34 supports rates up to 33,600 bits/s on an ordinary voice circuit. V.90 exploits a different path in which the provider has a digital connection to the telephone network and the subscriber has an analog local loop. The downstream sender can choose digital sample values that the final network converter turns into analog levels. This permits up to 56,000 bits/s downstream while the upstream limit is 33,600 bits/s. Actual connections depend on the signal path and noise.

### Commands and flow control

In command state, a typical modem answers an `AT` line terminated by carriage return with `OK`. The command `ATDT` followed by a number requests tone dialing. The remote modem can answer automatically or on an `ATA` command. After negotiation, `CONNECT` reports entry to online data state. The same bytes that formerly formed commands now carry user data. To return to command processing without dropping the carrier, many modems recognize a pause, three plus signs, and another pause. These guard intervals help distinguish the escape sequence from ordinary text. In this online command state, `ATO` returns to data transfer and `ATH` can release the call.

Suppose the PC sends at 115,200 bits/s using 8N1. That delivers 11,520 characters/s to the modem. A 33,600 bit/s line ideally carries 4,200 eight-bit payload bytes/s before protocol overhead, assuming no compression. The excess is 7,320 bytes/s. A 2 KiB buffer would fill in about 280 ms. With hardware flow control enabled, the modem withdraws CTS early enough for the PC to stop sending before that happens. In the other direction the PC can use RTS to ask the modem to pause local delivery when its receive queue is nearly full.

Link error control such as V.42 can retransmit a damaged block. Compression such as V.42bis can reduce the number of line bits needed for repetitive text. Already compressed data may gain little. A long pause at the serial port can therefore reflect recovery on the telephone circuit, a full local buffer, or an application that has stopped draining its input. Checking carrier, flow-control signals, UART errors, and buffer occupancy separately locates the delay.

---

[← Synthesizers, sample voices and MIDI](PC-Hardware-Guide-23) · [Contents](PC-Hardware-Guide) · [Portable PCs and power management →](PC-Hardware-Guide-25)
