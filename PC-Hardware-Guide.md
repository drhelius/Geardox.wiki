# The 386, 486 and Pentium PC Hardware Guide

[Download the complete guide as a PDF](https://raw.githubusercontent.com/wiki/drhelius/Geardox/pc-hardware/PC-Hardware-Guide.pdf) · 216 pages · 5.2 MB

A key goes down. The computer is already drawing a picture, playing stereo sound and waiting for the disk. What keeps the sound steady? When can the new picture appear? How much time can pass before the machine loses the next keystroke?

This book follows those questions from the switches and connectors to the clock edges inside a PC. It begins with three desktop designs, takes their circuits apart one at a time and ends by putting several devices to work together. The main machines are AT-compatible PCs built around the 386, 486 and original Pentium families. The closing chapters also visit portable computers, two-processor boards and the first systems that followed the Pentium.

![Desktop computer, keyboard, mouse, monitor and speaker, with a pointer above the current scan line.](https://raw.githubusercontent.com/wiki/drhelius/Geardox/pc-hardware/figures/cover.svg)

*The pointer has just missed the moving line of light. Even if the computer has already changed the picture in memory, that line will have to come around again.*

[Start with Chapter 1](PC-Hardware-Guide-01) · [Subject index](PC-Hardware-Guide-Index) · [Port and interrupt tables](PC-Hardware-Guide-B) · [Timing reference](PC-Hardware-Guide-C)

## Reading the diagrams

A clock count belongs to a particular part and a particular operation. Each worked example fixes those conditions before counting. A table of zeros and ones gives the levels that matter at the sampling points. A waveform shows the order of edges. Unless a scale is given, its slopes and small offsets are illustrative. The board drawings group components by function. They are meant for following signals, and connector positions can vary.

The chapters assume a working knowledge of digital electronics. They introduce the PC conventions as they become useful. Read the first two chapters together before following a particular device through the rest of the book.

## Part I. The machine and its clocks

| Chapter | What you will learn |
| --- | --- |
| [1. Inside the PC](PC-Hardware-Guide-01) | Find the main circuits and follow a byte from the keyboard into memory. |
| [2. Reading a clock diagram](PC-Hardware-Guide-02) | Read a waveform, check timing margin and count accepted transfers. |

## Part II. Inside the processor

| Chapter | What you will learn |
| --- | --- |
| [3. Executing x86 instructions](PC-Hardware-Guide-03) | Decode an instruction and follow it through registers, arithmetic, addressing and the stack. |
| [4. Protection, paging, and interrupt delivery](PC-Hardware-Guide-04) | Translate one address, check permissions and enter an exception handler. |
| [5. Inside the 386, 486, and Pentium](PC-Hardware-Guide-05) | Compare instruction queues, pipelines, cache behavior, floating point and packed arithmetic. |
| [6. The processor bus](PC-Hardware-Guide-06) | Read the pins during a split operand, a burst, a bus grant and an interrupt acknowledgment. |

## Part III. Memory and expansion

| Chapter | What you will learn |
| --- | --- |
| [7. The memory system](PC-Hardware-Guide-07) | Build a memory bank and work out when a row, column or cached line can deliver data. |
| [8. Expansion from ISA to the local bus](PC-Hardware-Guide-08) | Follow a write through ISA, Micro Channel, EISA and VESA Local Bus designs. |
| [9. PCI and the chipset](PC-Hardware-Guide-09) | Decode a PCI transaction, size a card’s address window and route its interrupt. |

## Part IV. System control and startup

| Chapter | What you will learn |
| --- | --- |
| [10. From an interrupt pin to a handler](PC-Hardware-Guide-10) | Trace simultaneous requests through both interrupt controllers. |
| [11. Direct memory access on the AT](PC-Hardware-Guide-11) | Program a transfer and see why a correct byte count can still put data in the wrong place. |
| [12. Interval timers and the calendar clock](PC-Hardware-Guide-12) | Follow a timer one clock at a time and read the calendar safely across midnight. |
| [13. From power to the first sector](PC-Hardware-Guide-13) | Bring up the board, map the firmware, discover adapters and start a disk. |

## Part V. Input, ports and storage

| Chapter | What you will learn |
| --- | --- |
| [14. Keyboards, mice, and the game port](PC-Hardware-Guide-14) | Read a switch matrix, decode a mouse packet and measure a joystick by pulse width. |
| [15. Serial and parallel ports](PC-Hardware-Guide-15) | Recover a serial character and follow a printer handshake through the connector. |
| [16. Floppy disks and the diskette controller](PC-Hardware-Guide-16) | Find one sector by its magnetic transitions and move it into memory. |
| [17. Hard disks, IDE, and ATA](PC-Hardware-Guide-17) | Separate head motion, drive buffering, cable timing and bus mastering. |
| [18. SCSI, CD-ROM, and removable storage](PC-Hardware-Guide-18) | Follow a block request across a shared bus and down to the optical pickup. |

## Part VI. Pictures and sound

| Chapter | What you will learn |
| --- | --- |
| [19. The raster and the first PC display adapters](PC-Hardware-Guide-19) | Build a picture from dot clocks, character rows, color signals and retrace. |
| [20. VGA from memory access to monitor](PC-Hardware-Guide-20) | Use plane latches, write modes and display counters to change a picture. |
| [21. Super VGA and graphics acceleration](PC-Hardware-Guide-21) | Move a rectangle in video memory and follow a textured triangle to the screen. |
| [22. From the PC speaker to stereo digital audio](PC-Hardware-Guide-22) | Trace sample data through a circular buffer, a converter and an analog mixer. |
| [23. Synthesizers, sample voices and MIDI](PC-Hardware-Guide-23) | Build an instrument voice and distinguish the events on a cable from the waveform at the output. |

## Part VII. Connected and specialized systems

| Chapter | What you will learn |
| --- | --- |
| [24. Network adapters and modems](PC-Hardware-Guide-24) | Follow a frame from the cable into a receive ring and compare it with a modem link. |
| [25. Portable PCs and power management](PC-Hardware-Guide-25) | Account for energy in a notebook, drive a flat panel and connect removable cards. |
| [26. Two processors on one board](PC-Hardware-Guide-26) | Follow a modified cache line between sockets and deliver an interrupt to one CPU. |
| [27. Compatible processors and CPU upgrades](PC-Hardware-Guide-27) | Compare clock straps, voltages, caches and the limits of a socket upgrade. |
| [28. New connections on late boards](PC-Hardware-Guide-28) | Read a USB schedule and follow management, digital media and graphics transfers. |

## Part VIII. The complete machine

| Chapter | What you will learn |
| --- | --- |
| [29. One machine, several deadlines](PC-Hardware-Guide-29) | Find the first missed audio deadline while the display, disk and input devices keep running. |

## Reference

| Section | What you will learn |
| --- | --- |
| [Appendix A. Three boards on the bench](PC-Hardware-Guide-A) | Compare a 386SX, a 486DX and a Pentium using actual chipset controls. |
| [Appendix B. Ports, interrupt lines and transfer channels](PC-Hardware-Guide-B) | Look up conventional port, IRQ and DMA assignments and identify reads with side effects. |
| [Appendix C. Reading a trace by signal name](PC-Hardware-Guide-C) | Match signals to transfers, compare time scales and work backward from a symptom. |
| [Subject index](PC-Hardware-Guide-Index) | Jump directly to a topic, register family or worked example. |
