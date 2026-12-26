# 15. Serial and parallel ports

A CPU can finish a write to a serial port while the first bit of the preceding character is still on the cable. It can write a byte to an early parallel port and leave it there forever without sending it to the printer. The difference lies in who generates the signals that move data across the connector.

Early PCs used separate interface cards. A 486 or Pentium motherboard often puts two serial ports, a parallel port, and a floppy controller into a single **Super I/O** chip. Its configuration selects addresses, interrupt lines, and sometimes DMA channels. The programming interfaces still resemble those of the separate cards.

The BIOS records serial base addresses starting at 0040h:0000h and parallel base addresses at 0040h:0008h. Each entry is a word, with zero indicating an unused slot. COM1 and LPT1 are logical names. A machine with only a printer adapter at 278h can call that adapter LPT1.

## Serial transmission without a clock wire

A **universal asynchronous receiver/transmitter**, or UART, converts parallel bytes to serial frames and back. Asynchronous transmission lets a sender pause between characters for any length of time. The receiver synchronizes afresh on the start of each character. Both ends must agree on bit rate, number of data bits, parity, and stop interval.

```text
                               UART
                   +---------------------------+
   CPU writes ---> | Holding FIFO --> shifter  | --> driver   --> TxD
                   |                           |
   CPU reads  <--- | Receive FIFO <-- shifter  | <-- receiver <-- RxD
                   |            ^              |
   Crystal ------> | divider ---+-- bit timing |
                   +---------------------------+
                           |          |
                          IRQ     modem control
```

*Figure 15.1. The two shifters operate independently. The first-in, first-out buffers shown here belong to a later UART.*

Consider **8N1**, eight data bits, no parity, one stop bit. At the logic side of the transmitter the idle level is high. A low start bit announces a character. Next come the eight data bits, least significant first, and a high stop bit. On the PC cable the RS-232 interface represents a one with a negative voltage and a zero with a positive voltage. Here is the letter S, 53h.

```text
   Interval    idle   start   d0   d1   d2   d3   d4   d5   d6   d7   stop
   Logic         1      0      1    1    0    0    1    0    1    0     1
   RS-232        -      +      -    -    +    +    -    +    -    +     -
   Sample               ^      ^    ^    ^    ^    ^    ^    ^    ^     ^

   One bit       |-------------------------------|
   16x clock     0   2   4   6   8  10  12  14  16
                                 ^
                              midpoint
```

*Figure 15.2. Frame values and a magnified bit cell. The signs indicate cable voltage relative to signal ground.*

The receiving UART typically runs a clock at 16 times the bit rate. This clock supplies many possible sampling instants within each bit, a technique called **oversampling**. It detects the falling edge, checks near the middle of the start bit, and samples subsequent bits roughly 16 ticks apart. A short noise pulse may disappear before the start check. Clock error accumulates until the end of the frame. If the receiver's bit period is 2% longer than the sender's, its stop sample at 9.5 periods arrives 0.19 bit late. At 6% the error reaches 0.57 bit, enough to land inside the next start bit for back-to-back characters. Edge detection uncertainty and cable distortion consume some of that timing margin too.

![Serial waveform for 53h before and after the RS-232 line driver](https://raw.githubusercontent.com/wiki/drhelius/Geardox/pc-hardware/figures/uart.svg)

*Figure 15.3. The first dot checks the start bit. The last checks the stop bit. A positive voltage on the data cable represents a logic zero.*

At 9,600 bits/s one bit lasts about 104.17 µs. Ten intervals take 1.042 ms, giving 960 characters/s. Adding even parity makes eleven intervals and reduces the rate to about 873 characters/s. Parity detects an odd number of changed bits in the protected field. Two changed bits can pass the check.

## What appears at the connector

An RS-232 line driver translates the logic levels into these cable voltages. The negative data state is called **mark** and the positive state **space**. A receiver must recognize levels beyond −3 V and +3 V respectively. The intervening region allows for the transition. A control signal such as clear to send (CTS) is asserted at a positive voltage and released at a negative voltage. A logic-level serial header and a PC serial connector therefore require a level converter between them. The voltage inversion also explains why the idle trace looks low on the cable.

The PC commonly acts as data terminal equipment, abbreviated DTE. The following pin numbers apply at the PC end of the nine-pin DE-9 connector and its older 25-pin counterpart.

| Signal | DE-9 | DB-25 | Direction at PC | Function |
| --- | --- | --- | --- | --- |
| DCD | 1 | 8 | In | Carrier detected |
| RxD | 2 | 3 | In | Received data |
| TxD | 3 | 2 | Out | Transmitted data |
| DTR | 4 | 20 | Out | Terminal ready |
| Signal ground | 5 | 7 | Common | Voltage reference |
| DSR | 6 | 6 | In | Data set ready |
| RTS | 7 | 4 | Out | Request to send |
| CTS | 8 | 5 | In | Clear to send |
| RI | 9 | 22 | In | Ring indicator |

A modem, the usual data circuit-terminating equipment or DCE, has complementary directions. A straight-through cable between matching connectors joins the corresponding signals. To link two PCs, a **null modem** cable instead crosses TxD to RxD in both directions and joins signal grounds. For hardware flow control it can cross each RTS output to the other CTS input. Some applications also expect the other station's DTR to drive DSR and DCD.

A receiver in danger of running out of space can drop its ready signal. On a classic 16550A the software driver at the transmitting end must observe CTS and stop feeding the UART when CTS drops. Bytes already queued may still go out. Leaving space for these bytes is part of flow control. Software flow control uses characters such as XOFF (13h) and XON (11h) on the return data path. A binary file may contain both values, so both ends must agree on how to carry them.

## Programming a COM port

Traditional assignments are 3F8h and IRQ4 for COM1, 2F8h and IRQ3 for COM2. COM3 at 3E8h and COM4 at 2E8h often reuse those interrupts in pairs. Two distinct port ranges solve address decoding. They do nothing to make independent ISA output drivers safe to tie together. Check the adapter's interrupt routing before using both members of a pair.

The 8250 family fits eight offsets into its address range. Bit 7 of the line control register is the **divisor latch access bit**, DLAB. Setting it replaces the first two offsets with the baud rate divisor.

| Offset | Read with DLAB clear | Write with DLAB clear |
| --- | --- | --- |
| +0 | Receive buffer, RBR | Transmit holding register, THR |
| +1 | Interrupt enable, IER | Interrupt enable |
| +2 | Interrupt identification, IIR | FIFO control on equipped parts, FCR |
| +3 | Line control, LCR | Line control |
| +4 | Modem control, MCR | Modem control |
| +5 | Line status, LSR | Reserved |
| +6 | Modem status, MSR | Reserved |
| +7 | Scratch byte on equipped parts | Scratch byte |

A common 1.8432 MHz clock divided by 16 gives 115,200. Divide again by a positive integer to obtain the bit rate. For 9,600 bits/s use 12. For 38,400 use 3. A requested rate of 50,000 would need a divisor of 2.304. Choosing 2 yields 57,600, a 15.2% error and an unusable match to a sender running at exactly 50,000.

A cold initialization of a known 16550A at COM1 might look like this. The port is idle, DLAB is initially clear, and no handler can access the registers during setup.

```text
   Write     Byte     Effect
   3F9h      00h      disable UART interrupt sources
   3FBh      83h      select divisor and 8N1
   3F8h      0Ch      low divisor byte
   3F9h      00h      high divisor byte
   3FBh      03h      expose data and interrupt enable registers
   3FAh      87h      enable FIFOs, clear both, receive trigger 8
   3FCh      0Bh      assert DTR, RTS, and OUT2
   3F9h      05h      enable received data and receiver line status
```

*Figure 15.4. COM1 at 9,600 bits/s. The interrupt handler must be ready before the interrupt path opens.*

On conventional PC adapters OUT2 gates the UART interrupt onto the bus. The programmable interrupt controller must also allow IRQ4 through. A frequent failure has perfectly readable data at 3F8h when polled and no interrupts because one of these gates remains closed. Another occurs if an interrupt routine writes a character while DLAB is set. Its write changes the divisor, and every following character may be garbled.

The modem status register provides both a snapshot and a short history. Bits 4 through 7 give the current CTS, DSR, RI, and DCD states. Bits 0, 1, and 3 record changes in CTS, DSR, and DCD since the last read. Bit 2 records the trailing edge of the ring indication. Reading the register clears these four history bits. A program that needs to know whether a call arrived between two polls can detect the end of a ring even if RI is already inactive.

Setting MCR bit 4 on a 16550A selects internal loopback. The transmitter feeds the receiver, and RTS, DTR, OUT1, and OUT2 feed CTS, DSR, RI, and DCD respectively. A successful loopback proves that the internal paths work at the programmed settings. An open cable or a failed external line driver can still prevent communication.

## How long can the processor stay away?

The 8250 and 16450 have room for one received character waiting for software, plus the character in progress. At 115,200 bits/s with 8N1 a stream delivers a complete byte every 86.8 µs. If software leaves a byte unread for another full character time, it risks overrun. The improved 16550A provides two 16-byte FIFOs. Early 16550 parts have defective FIFO operation. On the original family, enable the FIFOs and check that IIR bits 7 and 6 both read one before relying on them. Changing FIFO enable clears the queues, so perform this check during initialization.

The receive trigger can be 1, 4, 8, or 14 bytes. At 115,200 bits/s with a trigger of 14, the fifteenth and sixteenth bytes use the two free slots over 174 µs. The next completion at about 260 µs loses data if service has yet to begin. A trigger of eight leaves eight free slots, roughly 694 µs until full. A lower trigger buys time at the cost of more interrupts.

What if a sender stops after five bytes with the trigger set to eight? A character timeout requests service when the FIFO contains data and more than four character times have passed since both the last reception and the last FIFO read. At 9,600 bits/s with 8N1 this takes about 4.17 ms. The timeout delivers a short tail without requiring the program to predict message length.

An interrupt routine reads the low nibble of IIR and works down the pending causes. Bit 0 has inverted sense. A one means no interrupt is pending.

| IIR low nibble | Cause | Typical service |
| --- | --- | --- |
| 6h | Receiver line status | Read LSR and save the error indications |
| 4h | Receive trigger reached | Drain available characters |
| Ch | Receive timeout | Read queued characters |
| 2h | Transmit holding register empty | Refill or disable empty interrupts |
| 0h | Modem input change | Read MSR and process changes |
| 1h | None | Finish servicing this UART |

Check LSR before taking each byte. Bit 0 indicates available data. Bit 1 records overrun, evidence that the stream has a gap. Bits 2, 3, and 4 indicate parity error, framing error, and break. A framing error means the receiver found a low level at the stop sample. A break holds the line at space longer than a character. FIFO hardware associates these last three indications with the character at the head of the queue. Reading status can clear error indications, so a second diagnostic read may miss the original evidence.

On transmit, LSR bit 5 means the holding register or transmit FIFO is empty. The shifter may still have almost a full character to send. Bit 6 means both stages are empty. Use bit 5 to refill and bit 6 before changing speed or disconnecting a line driver. Reading IIR when it reports the transmit-empty interrupt can clear that request. Service each reported cause and check again until none remain before completing the interrupt.

## Eight data wires and a strobe

A standard parallel port, or SPP, presents eight output bits at once. The common PC connector is a female DB-25. Pins 2 through 9 carry D0 through D7, pin 1 carries STROBE#, pin 10 carries ACK#, and pin 11 carries BUSY. Pins 18 through 25 provide ground returns. The matching printer end often uses a 36-contact connector.

Three registers at base, base + 1, and base + 2 control the transfer. Usual bases are 3BCh, 378h, and 278h. A write to the data register changes a latch. The printer waits for the strobe before taking the byte. Several signals are inverted between the connector and the register.

| Register | Bit | Meaning of a register one |
| --- | --- | --- |
| Status | 7 | BUSY pin low, ready for data |
| Status | 6 | ACK# pin high, acknowledgment inactive |
| Status | 5 | Paper end high |
| Status | 4 | Printer selected |
| Status | 3 | ERROR# high, no error signaled |
| Control | 0 | STROBE# low |
| Control | 1 | AUTOFEED# low |
| Control | 2 | INIT# high, reset released |
| Control | 3 | SELECTIN# low |
| Control | 4 | Enable acknowledgment interrupt on equipped ports |
| Control | 5 | Release data drivers on bidirectional ports |

Consider sending 41h at base 378h. With control initially 0Ch, poll 379h until bit 7 is one, with a timeout. Write 41h to 378h, allow the data to settle, write 0Dh to 37Ah, hold for about 1 µs, then restore 0Ch. Keep the data steady through the required hold interval. A typical printer requires at least 0.5 µs of setup and hold on either side of the strobe.

```text
   Data      -----<============ 41h =====================>-----
   STROBE#   ------------+____+--------------------------------
   BUSY      ______________+------------------------+__________
   ACK#      ----------------------------------+________+------
                 setup    pulse    hold          reply
   Time      ------------------------------------------------->
```

*Figure 15.5. One possible printer handshake at the connector. The order and spacing of the final BUSY and ACK# edges vary by peripheral.*

A status value of D8h in the high five bits indicates ready, acknowledgment inactive, selected, paper present, and no error. While BUSY is high, the same other inputs give 58h. A polling loop looking for bit 7 to clear before sending has reversed the handshake. INT 17h adds another layer. The conventional BIOS flips bits 6 and 3 when constructing its returned status and can report a software timeout in bit 0.

A program can read back a byte from the original output latch with the printer unplugged. This tests the port hardware on the computer side. To receive a byte from the cable the output drivers must release the lines and input circuitry must sample the pins.

## Reverse transfers and faster modes

IEEE 1284 defines ways to negotiate a mode using the original control and status wires. The host offers a request and observes the peripheral's response before changing the interpretation of the lines. A setup menu that selects enhanced hardware support supplies only one end of the agreement.

**Nibble mode** works with an output-only data latch. The peripheral returns four bits at a time on status inputs, using another line to handshake. Software compensates for inverted inputs and combines two transfers per byte. **Byte mode** uses a bidirectional data path. After a turnaround handshake the host releases the eight drivers and the peripheral drives a complete byte. Enabling both sets of drivers at once can cause electrical contention.

**Enhanced Parallel Port**, or EPP, lets a CPU I/O operation start an entire external handshake. On a common implementation base + 3 performs an address cycle and base + 4 performs a data cycle. For a device with internal registers, a write to 37Bh can select register 12h and a read from 37Ch can fetch its contents. The adapter generates the proper address or data strobe and waits for the peripheral. It can stretch the ISA cycle via IOCHRDY. On an adapter with a 10 µs watchdog, expiration of that timer ends a stalled cycle and sets status bit 0. Blindly accepting the returned byte would hide a failed transfer.

**Extended Capabilities Port**, or ECP, suits long streams. A FIFO separates host accesses from the handshakes on the cable. With base 378h a typical implementation places the data FIFO at 778h and extended control at 77Ah. Mode bits 7–5 set to binary 011 select the ECP transfer mode. The controller can request DMA to refill or drain the FIFO. Address and command cycles allow multiple logical channels on one peripheral.

In negotiated run-length compression a count of 7Fh followed by a data byte 00h can represent 128 zero bytes. The count encodes one less than the run length. An image with long blank areas can benefit, while a stream of unrelated values gains little. After a forward DMA transfer reaches terminal count, bytes can remain in the FIFO. Drain it and finish the peripheral handshake before reversing direction. The same distinction arose at the serial port when the holding register emptied before the final stop bit reached the cable.

---

[← Keyboards, mice, and the game port](PC-Hardware-Guide-14) · [Contents](PC-Hardware-Guide) · [Floppy disks and the diskette controller →](PC-Hardware-Guide-16)
