# Appendix B. Ports, interrupt lines and transfer channels

A trace records a read at 3F7h. On an early AT-compatible system, two disk interfaces can contribute different bits to that single byte. To interpret it, identify the bits each interface drives and examine the preceding commands. The same method works for an indexed port such as 3C0h or a shared interrupt line.

These are common AT-compatible assignments. Address ranges include both endpoints. All addresses here are **I/O port numbers** unless a table says otherwise. Alternative adapter settings, legacy aliases and PCI resource assignment can change the map. A row identifying a range does not imply that every offset accepts both reads and writes.

## The system board

| Ports | Function | Detail that changes the interpretation |
| --- | --- | --- |
| 000h–00Fh | [Byte DMA](PC-Hardware-Guide-11) | Address and count ports share a byte selector. Reading status clears terminal indications. |
| 020h, 021h | [Primary PIC](PC-Hardware-Guide-10) | The command port can return requests or service state. The data port normally holds the mask. |
| 022h, 024h | [Indexed chipset setup on the 82C283](PC-Hardware-Guide-A) | Other chips use different ports and index protocols. |
| 040h–042h | [PIT counters](PC-Hardware-Guide-12) | A read can return a latched status or count, depending on preceding commands. |
| 043h | PIT control | Select a channel, access format and mode, or request a snapshot. |
| 060h | [Keyboard controller data](PC-Hardware-Guide-14) | Keyboard, mouse and controller replies can share the output port. |
| 061h | [System control and speaker](PC-Hardware-Guide-22) | Gate, speaker enable, timer output and board status share this byte. |
| 064h | Keyboard controller | Read status or write a controller command. |
| 070h, 071h | [RTC and setup RAM](PC-Hardware-Guide-12) | The index write also sets the conventional NMI mask. |
| 080h | [Startup checkpoint](PC-Hardware-Guide-13) | A diagnostic card can observe writes. Some software also uses the access for delay. |
| 081h–08Fh | DMA page registers and other board latches | Channel numbers are out of numerical order. See the channel table below. |
| 092h | System control on many later boards | Fast A20 and reset can share the same register. |
| 0A0h, 0A1h | Secondary PIC | Local input 0 corresponds to IRQ8. |
| 0C0h–0DEh, even | Word DMA and cascade | The channel number in the mode byte is local to this controller. |
| 4D0h, 4D1h | Interrupt trigger selection on supporting boards | Only programmable inputs can be changed to level sensing. |
| CF8h–CFBh | [PCI configuration selector](PC-Hardware-Guide-09) | Mechanism 1 uses a full doubleword access. |
| CFCh–CFFh | PCI configuration data | Byte position and access width select fields in the current doubleword. |

## Storage and communication

| Ports | Common assignment | Diagnostic distinction |
| --- | --- | --- |
| 170h–177h, 376h | [Secondary ATA channel](PC-Hardware-Guide-17) | Traditional compatibility address. A native PCI channel can have assigned bases. |
| 1F0h–1F7h, 3F6h | Primary ATA channel | Data at 1F0h is normally word-wide. Reading 1F7h can clear the pending interrupt. Reading alternate status at 3F6h preserves it. |
| 201h | [Game port](PC-Hardware-Guide-14) | A write starts timing. A read samples the timers and buttons. |
| 278h–27Ah, 378h–37Ah, 3BCh–3BEh | [Parallel port alternatives](PC-Hardware-Guide-15) | Data, status and control in that order. The BIOS can assign LPT1 to any of these bases. |
| 279h, A79h | [ISA Plug and Play](PC-Hardware-Guide-08) | Address and write-data ports. The read-data port is selected separately. |
| 2E8h, 2F8h, 3E8h, 3F8h | [Serial port bases](PC-Hardware-Guide-15) | Eight consecutive positions at each base. The divisor latch access bit changes the first two. |
| 300h–31Fh | [One NE2000 configuration](PC-Hardware-Guide-24) | 310h transfers packet data on the example card. Other ISA devices can be configured at this base. |
| 3F0h–3F5h, 3F7h | [Primary floppy controller](PC-Hardware-Guide-16) | 3F2h controls drives and reset. 3F4h reports controller state and 3F5h exchanges command, data and result bytes. |
| 778h–77Ah | ECP extension for a base of 378h | Operating mode determines the meaning of the FIFO offset. |

At 3F7h a conventional AT floppy interface reports disk change in bit 7 on a read and accepts a data rate selection on a write. An early ATA interface could drive read bits 6 through 0 with active-low write gate, head select, and drive select indications, leaving bit 7 free. Later designs can omit this drive-address register. For example, the PIIX forwards accesses to 3F7h to ISA, where the floppy controller can respond.

## Display and audio

| Ports | Common assignment | How to follow a trace |
| --- | --- | --- |
| 220h–22Fh | [Sound Blaster example](PC-Hardware-Guide-22) | Distinguish mixer index/data at 224h/225h from DSP reset at 226h and command writes at 22Ch. |
| 330h, 331h | [MPU-401 example](PC-Hardware-Guide-23) | The first transfers data. The second returns status or accepts commands. |
| 388h, 389h | FM synthesizer | Match each address write with its data write and check the delay between them. |
| 3B4h, 3B5h, 3BAh | [Monochrome display path](PC-Hardware-Guide-19) | The controller index and data ports are distinct from status. VGA can select this address family. |
| 3C0h, 3C1h | [VGA attribute controller](PC-Hardware-Guide-20) | Writes to 3C0h alternate between index and data. A read of the active input status 1 port resets the phase to index. |
| 3C2h, 3CCh | VGA miscellaneous output | Write at 3C2h and read back at 3CCh. A read at 3C2h has a different function. |
| 3C4h, 3C5h | VGA sequencer | Index followed by data. Map Mask at index 02h controls plane writes. |
| 3C6h–3C9h | VGA palette converter | Pixel mask, read index, write index and component data. Three component writes advance the write index. |
| 3CEh, 3CFh | VGA graphics controller | The selected register can change the meaning of subsequent memory reads and writes. |
| 3D4h, 3D5h, 3DAh | Color display path | On color-addressed VGA, reading 3DAh for retrace also resets the attribute controller's write phase. |

The Gravis UltraSound illustrates a card that can decode more than one region. At base 240h its synthesizer interface includes offsets 102h through 105h, hence ports 342h through 345h. Checking only the first sixteen ports above the base can miss the part that programs individual voices.

## The interrupt map

The vector columns assume a primary base of 08h and a secondary base of 70h for traditional firmware, then 20h and 28h for a common remapped pair. A board can route several sources differently. Fixed priority follows the cascade as described in [Chapter 10](PC-Hardware-Guide-10).

| IRQ | Firmware vector | Remapped vector | Typical connection or use |
| ---: | --- | --- | --- |
| 0 | 08h | 20h | Interval timer |
| 1 | 09h | 21h | Keyboard |
| 2 | — | — | Cascade carrying the secondary controller's vectors |
| 3 | 0Bh | 23h | Second serial port |
| 4 | 0Ch | 24h | First serial port |
| 5 | 0Dh | 25h | Audio, network or second parallel port |
| 6 | 0Eh | 26h | Floppy controller |
| 7 | 0Fh | 27h | First parallel port, sometimes audio |
| 8 | 70h | 28h | Real-time clock |
| 9 | 71h | 29h | Former expansion IRQ2 position, adapter or PCI route |
| 10 | 72h | 2Ah | Adapter or PCI route |
| 11 | 73h | 2Bh | Adapter or PCI route |
| 12 | 74h | 2Ch | Auxiliary mouse on equipped machines |
| 13 | 75h | 2Dh | Legacy numeric error path |
| 14 | 76h | 2Eh | First fixed-disk channel |
| 15 | 77h | 2Fh | Second fixed-disk channel |

On the AT the old slot connection for IRQ2 reaches IRQ9. Traditional firmware can dispatch the secondary vector 71h to the old software entry 0Ah for compatibility. A logic trace showing activity on the secondary and a program installing a handler for 0Ah can therefore describe the same adapter.

## The DMA map

| System channel | Local number | Address | Count | Page | Unit | Nonwrapping window |
| ---: | ---: | --- | --- | --- | --- | ---: |
| 0 | 0 | 00h | 01h | 87h | Byte | 64 KiB |
| 1 | 1 | 02h | 03h | 83h | Byte | 64 KiB |
| 2 | 2 | 04h | 05h | 81h | Byte | 64 KiB |
| 3 | 3 | 06h | 07h | 82h | Byte | 64 KiB |
| 4 | 0 | C0h | C2h | — | Cascade | — |
| 5 | 1 | C4h | C6h | 8Bh | Word | 128 KiB |
| 6 | 2 | C8h | CAh | 89h | Word | 128 KiB |
| 7 | 3 | CCh | CEh | 8Ah | Word | 128 KiB |

Channel 4 has register positions at C0h and C2h, but cascade mode leaves address and count generation to the first controller. These positions provide no additional data channel.

For an ascending transfer of L bytes starting at physical address P, the last byte is at P + L − 1. Divide the first and last byte addresses by the window size and discard each remainder. Equal quotients mean the two ends lie in the same window. Check the physical address limit independently. For a word channel both P and L must be even. A controller or driver can impose a smaller buffer limit.

## Reads that change the evidence

| Read | Possible effect |
| --- | --- |
| DMA status | Clears recorded terminal counts on that controller |
| RTC register C | Clears event flags and releases the interrupt |
| Keyboard data | Removes the waiting byte |
| Serial receive register with divisor access off | Removes a character from the receive path |
| ATA regular status | Acknowledges the device interrupt |
| VGA input status 1 | Restarts the attribute write sequence at the index phase |
| VGA planar memory | Loads the four graphics latches for a later write |
| Sound Blaster 16 base + 0Eh | Reads DSP data availability and acknowledges the 8-bit audio interrupt |
| Sound Blaster 16 base + 0Fh | Acknowledges the 16-bit audio interrupt |

When one routine must inspect several bits in a register that clears on read, take one snapshot and distribute that byte to the code that interprets it. Successive reads answer different questions.

---

[← Three boards on the bench](PC-Hardware-Guide-A) · [Contents](PC-Hardware-Guide) · [Reading a trace by signal name →](PC-Hardware-Guide-C)
