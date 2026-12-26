# 14. Keyboards, mice, and the game port

Hold down the A key, move the mouse a short distance, and leave the joystick tilted. Three very different things happen. The keyboard sends a code and may start repeating it. The mouse reports the distance traveled and then goes quiet. The joystick continues to present a resistance that a program can measure whenever it wishes. To predict what a program will see, begin by asking where each device keeps its state.

The **AT keyboard interface** connects a keyboard to a controller on the system board. Its later **PS/2** form commonly uses a smaller round connector and provides a second connection for a mouse. The two ports share a host interface. Start at the other end of the cable, inside the keyboard.

## From a switch to a key number

A keyboard with a hundred switches would need a large cable if it brought each switch out separately. Inside the keyboard, the switches form a matrix. A small processor selects one row at a time and reads the columns. For example, each column can have a resistor pulling it up to the supply voltage. When a selected row goes low, any closed switch on that row pulls its column low.

```text
                   Column 0     Column 1     Column 2
                      |            |            |
   Row 0  ------------o------------o------------o
                      |            |            |
   Row 1  ------------o------------X------------o    selected low
                      |            |            |
   Row 2  ------------o------------o------------o
                      |            |            |
   Column reading     1            0            1

   o   open switch at a crossing      X   closed switch
```

*Figure 14.1. One sample of a three-row matrix. The other row drivers are in a high-impedance state.*

A mechanical contact may open and close several times as it settles. The processor debounces the switch by checking for a stable change over successive scans. It also remembers the previous state. A transition to closed produces a **make** code. A transition to open produces a **break** code.

Start with the closed switch shown above. Close row 0, column 1 and row 0, column 0 as well. Current can now pass through three switches and an unselected row. With row 1 selected, column 0 now also reads low. The switch at row 1, column 0 appears closed. This is **ghosting**. Diodes in series with the switches can block the unwanted path. A less expensive keyboard can suppress ambiguous combinations in firmware. This explains why one combination of three keys works and another loses a keystroke. The host has no independent way to recover a key the keyboard suppressed.

A key held down can generate additional makes after a delay. This is **typematic** operation. On an AT keyboard, command F3h and a parameter select both the delay and the repeat rate. With parameter 2Ch, bits 6–5 contain binary 01, giving a delay of (1 + 1) × 250 ms, or 500 ms. Bits 2–0 give A = 4 and bits 4–3 give B = 1. The nominal period is (8 + A) × 2^B × 4.17 ms, about 100 ms. Expect a make immediately, another half a second later, and then about ten per second until release. A program tracking held keys can ignore repeated makes for a key already down.

## Two wires and a clock

The AT keyboard uses a five-pin DIN plug. The smaller six-pin mini-DIN keyboard connector became common on PS/2 systems and later motherboards. Both carry power, ground, clock, and data. A passive plug adapter works when the electrical interface and protocol agree. An older XT keyboard can have the same large plug as an AT keyboard and still speak a different protocol.

Clock and data use open-collector drivers. A driver can pull a line low or release it. A pull-up resistor makes the released line high when both sides let go. Both lines idle high. The host can inhibit transmission by holding clock low, even while the device is ready to send.

The device supplies the clock in **both** directions. On a device-to-host transfer the host samples data on falling clock edges. A frame carries a low start bit, eight data bits with the least significant first, an odd parity bit, and a high stop bit. The parity bit makes the total number of ones in data and parity odd.

```text
   Sample       S   0   1   2   3   4   5   6   7   P   T
                v   v   v   v   v   v   v   v   v   v   v
   Clock     ---+_--+_--+_--+_--+_--+_--+_--+_--+_--+_--+_--
   Data         0   0   0   1   1   1   0   0   0   0   1
                    |<--------- 1Ch ----------->|
```

*Figure 14.2. Received frame for 1Ch. Three data bits are high, so parity is zero. Each + marks a falling edge.*

With low and high times of 40 µs each, the clock runs at 12.5 kHz and the eleven bit times occupy 880 µs. A three-byte sequence already needs about 2.64 ms before any pauses between bytes. A CPU can visit its I/O ports many times in that interval.

To send a command, the host holds clock low, draws data low, then releases clock. The device sees the request and starts clocking. The host supplies data during the low parts of the clock. The device samples on rising edges and takes over the data line to acknowledge receipt at the end. This low acknowledgment bit completes the electrical transfer. A later byte such as FAh carries the device's response to the command. A logic analyzer can show a perfectly good acknowledgment bit followed by a missing response byte.

## The two sides of the 8042

There are two processors in this path before the main CPU gets involved. One scans the keyboard. The other runs the system board keyboard interface. The latter is often called the **8042**, even on boards that integrate its functions into a larger chip. Its firmware gives meaning to the commands sent by the CPU.

```text
    Keyboard  <-- clock, data --> +--------------------+      IRQ1
                                  | System controller  |---------->
    Mouse     <-- clock, data --> |                    |      IRQ12
                                  |   Output buffer    |---------->
                                  |   Input buffer     |
                                  +---------+----------+
                                            |
                                  I/O ports 60h and 64h
                                            |
                                           CPU
```

*Figure 14.3. PS/2-style two-port controller. The original AT lacked the auxiliary mouse channel.*

The names of the buffers follow the controller's point of view. A CPU write fills its input buffer. A CPU read takes a byte from its output buffer.

| Port | CPU read | CPU write |
| --- | --- | --- |
| 60h | Next output byte | Keyboard byte or pending controller parameter |
| 64h | Controller status | Controller command |

On a common two-port controller, read 64h first. Bit 0, output buffer full, says that 60h holds a byte. When bit 0 is set, bit 5 identifies an auxiliary byte. A clear bit 5 leaves two possibilities, keyboard traffic and a controller reply. Bits 7 and 6 report parity and timeout errors. Bit 1, input buffer full, means the controller has yet to accept the preceding write. These meanings depend on the controller generation. An early single-port AT uses bit 5 for a timeout indication.

Read the status and its associated byte together. Reading 60h consumes the byte, clears the corresponding interrupt request, and lets the controller present the next byte. An interrupt handler that reads 60h first and inspects 64h afterward may assign a mouse byte to the keyboard. Sending an end-of-interrupt command to the interrupt controller is a separate step.

For a command transaction, give one routine ownership of both ports. Before each write, service any pending output and check that both buffer-full bits are clear. Set a time limit on each wait. On a PS/2 Type 1 controller, a polling routine must wait 7 µs after it sees the output-buffer-full indication before it reads 60h. For commands that generate controller replies, quiet both interfaces and drain pending bytes first. Otherwise a delayed scan code can look like the answer.

Command 20h to port 64h reads the controller's configuration byte through 60h. Command 60h to 64h makes the next write to 60h replace that configuration byte. Bits 0 and 1 enable keyboard and auxiliary interrupts. Bits 4 and 5 inhibit the respective interfaces when set. Bit 6 enables keyboard translation on controllers that support it. Changing an interrupt enable leaves the physical clock under separate control.

The board also gave the controller duties outside the keyboard. Commands D0h and D1h read and write its output port. On the AT, output bit 1 controls the A20 gate and bit 0 drives processor reset active low. Writing 02h to turn on A20 would also assert reset. Updating a single output requires preserving the others.

## Scan codes and characters

The usual enhanced keyboard starts with scan code set 2. A translating controller makes this stream look much like the older set 1. The change affects both key numbers and the encoding of releases.

| Physical key | Set 2 make | Set 2 break | Translated make | Translated break |
| --- | --- | --- | --- | --- |
| A on a US layout | 1Ch | F0h 1Ch | 1Eh | 9Eh |
| Left Shift | 12h | F0h 12h | 2Ah | AAh |
| Main Enter | 5Ah | F0h 5Ah | 1Ch | 9Ch |
| Keypad Enter | E0h 5Ah | E0h F0h 5Ah | E0h 1Ch | E0h 9Ch |

The same 1Ch byte can mean two different keys on opposite sides of the controller. A decoder must know where the capture was made. It must also remember extended prefixes across interrupts. Pause has an especially long make sequence, normally E1h 1Dh 45h E1h 9Dh C5h after translation, with no ordinary release. Treating every high bit as a release without decoding the sequence would change the apparent state of other keys.

Suppose the translated bytes are 2Ah 1Eh 9Eh AAh. The BIOS keyboard handler records Shift down, looks up the letter with that modifier, queues an uppercase A, and clears the Shift flag when it sees AAh. In the conventional BIOS keyboard buffer the word for the letter is 1E41h, with the scan value in the high byte and the character code in the low byte. INT 16h can deliver this word long after the physical switches have opened. A different layout or modifier state can produce a different character from 1Eh.

Lock lights illustrate the return path. Software keeps the logical lock state and tells the keyboard which lamps to light. A typical exchange to light only Caps Lock follows.

```text
   CPU operation        Recipient or source       Meaning
   OUT 60h, EDh         keyboard                  set indicators
   IN  60h -> FAh       keyboard                  command accepted
   OUT 60h, 04h         keyboard                  Caps Lock bit set
   IN  60h -> FAh       keyboard                  parameter accepted
```

*Figure 14.4. Logical I/O trace with readiness checks omitted. The values denote bytes transferred.*

A reply of FEh asks for the last byte again. If it follows the parameter, repeat the parameter. Limit the number of retries. Command state also resolves ambiguities such as AAh, which can mean a successful keyboard self-test or a translated left Shift release.

## Following a mouse report

In a ball mouse, two rollers turn slotted wheels. Two light sensors on each wheel produce signals offset by a quarter cycle. In one direction their states follow 00, 01, 11, 10, 00. Reverse the wheel and the order reverses. Counting transitions gives distance. Reading their order gives direction. This method is called **quadrature**. A skipped transition from 00 straight to 11 leaves the direction ambiguous.

![A roller and slotted wheel with two quadrature signals](https://raw.githubusercontent.com/wiki/drhelius/Geardox/pc-hardware/figures/mouse.svg)

*Figure 14.5. Each vertical transition changes one bit. Reading the state pairs from right to left gives the reverse direction.*

A PS/2 mouse accumulates signed motion counts. After reset a typical mouse uses linear scaling, four counts per millimeter, a sample rate of 100 per second, and data reporting disabled. A8h to port 64h enables the auxiliary interface. To enable the mouse itself, send D4h to 64h followed by F4h to 60h and look for the auxiliary FAh response. Each outgoing mouse byte needs its own D4h, including a parameter following a command. In stream mode the mouse sends changed motion or button state. In remote mode the host requests a report with EBh.

An ordinary three-byte report carries two nine-bit motion counts, two overflow flags, and three buttons. A fixed one occupies the remaining bit.

```text
   Bit          7       6       5       4       3       2       1       0
   Byte 1     Y ovf   X ovf   Y sign  X sign    1     middle  right   left
   Byte 2     X7      X6      X5      X4        X3    X2      X1      X0
   Byte 3     Y7      Y6      Y5      Y4        Y3    Y2      Y1      Y0
```

*Figure 14.6. Basic PS/2 motion packet. Positive X points right and positive Y points up.*

For 19h FCh 03h the left button is down. X has its sign bit set, so its value is 252 − 256 = −4. Y is +3. At four counts per millimeter the mouse moved 1 mm left and 0.75 mm up. A driver with screen Y increasing downward subtracts the Y displacement. Now try 08h FCh 03h. X is +252. Reading the second byte as a signed eight-bit integer would give the wrong direction. Overflow means motion exceeded the available count range and exact distance is lost.

Bit 3 of the header helps recover alignment after an error, although either motion byte can also contain a one there. Keep command responses out of the packet decoder and validate subsequent boundaries. Wheel extensions can change the packet length after negotiation. Assuming four bytes from a basic mouse would consume the start of the next report.

A serial mouse reaches the PC through a serial port. A common seven-bit format at 1,200 bits/s uses three characters. Bit 6 marks the first character, which also carries two buttons and the upper two bits of each signed eight-bit displacement. The next characters hold six low X bits and six low Y bits. Here Y increases downward. On a model sending a start bit and two stop bits, each character takes ten bit times, so one report occupies 25 ms. A bus mouse can move the quadrature counters onto its own expansion card. A DOS mouse driver hides these differences behind services such as INT 33h, function 03h, which returns buttons in BX and position in CX and DX.

## Measuring a joystick with time

The two-row, 15-pin game connector provides four resistance inputs and four switch inputs. One stick usually uses two of each. A potentiometer changes resistance as its shaft turns. The adapter uses each resistance to charge a capacitor toward a threshold. A one-shot timer produces a pulse whose duration depends on that charging time.

Writing any byte to 201h starts all four timers together. Read the same address repeatedly. Bits 0 through 3 are the X and Y pulses of stick A followed by those of stick B. Bits 4 through 7 are the corresponding pairs of buttons. A pressed button grounds its input and reads zero.

```text
   Time (µs)     0         244            574                   1124
   OUT 201h      |
   A X           +---------+______________________________________
   A Y           +------------------------+_______________________
   B X           +-----------------------------------------------+
   B Y open      +------------------------------------------------->
```

*Figure 14.7. One conversion with three connected axes. Horizontal spacing is approximate.*

For the original adapter the nominal width in microseconds is 24.2 + 0.011R with R in ohms. The first two falling edges correspond to about 20 kΩ and 50 kΩ. A 100 kΩ input gives about 1.124 ms. An open circuit may never reach threshold. A program waiting for all four bits to clear can hang with just one joystick attached.

Record the first low reading for each required axis and impose a timeout. Measure elapsed time with a timer or calibrate the polling loop on the running machine. An interrupt that spans two falling edges can make both axes appear to finish together. A faster CPU changes the number of loop iterations per pulse, and even two nominally identical sticks can have different center resistances. Measure the endpoints and center separately, allow a small dead zone around center, and scale each half of the travel independently. The final coordinate now reflects the physical stick across a useful range of machines.

---

[← From power to the first sector](PC-Hardware-Guide-13) · [Contents](PC-Hardware-Guide) · [Serial and parallel ports →](PC-Hardware-Guide-15)
