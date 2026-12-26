# 2. Reading a clock diagram

Start with two chips and one wire. The first chip changes its output after a rising clock edge. The second samples the wire on the next rising edge. If the clock period is 30 ns, the wire does not have the full 30 ns to settle. Both chips take part of that budget.

## Which clock?

For clock frequencies in MHz, a convenient conversion is `period in ns = 1,000 / frequency in MHz`. A 25 MHz clock allows 40 ns between rising edges. At 33⅓ MHz the interval is 30 ns. At 66⅔ MHz it is 15 ns. Markings such as 33 and 66 often round the actual frequency. We use exact ratios in the examples.

The **core clock** advances the internal processor circuits. The **host clock** times the processor's external transfers in the examples below. A **clock domain** is a group of circuits that share a timing reference and known edge relationships. Two clocks with the same nominal frequency can still drift relative to each other.

![Clock edges at a 2 to 1 core ratio and a 4 to 1 expansion divider](https://raw.githubusercontent.com/wiki/drhelius/Geardox/pc-hardware/figures/clocks.svg)

*Figure 2.1. One possible clock tree for a 486DX2. Count the intervals between the vertical lines. Relative phases are chosen for the drawing.*

A 486DX2 with a 33⅓ MHz external clock runs its core at 66⅔ MHz. A chipset that divides the external clock by four supplies an 8⅓ MHz expansion clock. In 120 ns the core advances eight periods, the processor bus four and the expansion channel one. A three-period expansion transfer takes 360 ns, or 24 core periods, before any cost of getting to and from that bus.

There is a trap on earlier boards. The 386 takes a clock input named CLK2 at twice its internal frequency. A 50 MHz signal there can belong to a 25 MHz processor. A clock-doubled 486 takes a slower external clock and makes a faster one inside. Read the direction of the ratio from the part in front of you.

A **phase-locked loop** compares a reference with a divided version of an oscillator's output and adjusts the oscillator until the two agree in phase and frequency. The divider allows multiplication. Lock takes time, which is one reason the first useful edge after power is applied comes well after a crystal begins to oscillate.

## A budget in nanoseconds

The source needs a **clock-to-output delay** before its value appears. Copper traces, connectors and buffers add propagation delay. The destination requires a stable input for a **setup time** before the sampling edge and a **hold time** after it. Different arrival times of the clock at the two chips produce **skew**. Variation of an edge from its expected instant is **jitter**.

Take a hypothetical 30 ns path. The source needs at most 9 ns, the board and buffer 8 ns, and the receiver 5 ns of setup. Allow 2 ns for adverse clock uncertainty. The margin is `30 − 9 − 8 − 5 − 2 = 6 ns`. Changing only the clock to 40 MHz leaves 1 ns. A test on a cool board with one card may pass even though a hot, fully populated board fails.

The hold check uses the *earliest* arrival of the next value. Suppose the minimum source delay is 2 ns and the shortest board path is 1 ns. If the receiver sees its clock 2 ns later than the source and needs 2 ns of hold, it needs the old value for 4 ns from the source edge. It gets only 3. Slowing the clock does little for this same-edge failure.

![The 30 ns period divided into source delay, board delay, margin and timing reserve](https://raw.githubusercontent.com/wiki/drhelius/Geardox/pc-hardware/figures/setup.svg)

*Figure 2.2. In the setup example the latest data arrives at 17 ns. Reserving 5 ns for setup and 2 ns for uncertainty puts the design deadline at 23 ns. The hold example in the text is a separate path.*

The connection also behaves as a transmission line when the travel time along it is appreciable compared with the time a signal takes to rise or fall. A slot adds capacitance and a branch that can reflect part of the edge. A reflection can make a signal cross the input threshold twice. A series resistor near a driver can slow the edge and absorb the returning wave. A board can have trouble at a modest clock rate if the drivers switch very quickly. This is one practical limit on a long processor bus with several plug-in cards.

## A transfer with one extra clock

A **transaction** is a complete request and its response. A transaction can include an address phase and several data transfers. Each accepted group of data is a **beat**. A **bus cycle** often means the entire transaction, while a **clock cycle** means exactly one period. The word *cycle* by itself can be ambiguous.

Consider a teaching bus with an address strobe called START# and a response called READY#. A strobe marks the time when other signals carry meaning. The bus samples on rising edges. The requester drives an address in the first interval. The receiver can answer in the second. It needs one more period in this example.

![Rising edges and the extra interval needed for a delayed read](https://raw.githubusercontent.com/wiki/drhelius/Geardox/pc-hardware/figures/read.svg)

*Figure 2.3. START# marks the request. The high READY# level at edge 2 extends the read. The low level at edge 3 accepts the data. The shaded band marks the extra period.*

| Rising edge | Event at the edge | Work in the following interval |
| --- | --- | --- |
| 0 | Request starts | Source drives address and START# |
| 1 | Target recognizes address | Target looks up data |
| 2 | READY# sampled high | Address stays valid and target finishes |
| 3 | READY# sampled low | Requester has the byte and the target can release the bus after hold time |

The extra interval is a **wait state**. A zero-wait read on this bus still takes two clocks. For a real bus, first identify the earliest edge on which completion is legal. The number of waits counts later opportunities that had to be used. The pulse width of the address strobe alone cannot tell you that number.

When two chips take turns driving the same wires, the old driver must turn off before the new one turns on. A driver in its high-impedance state is often marked **Z**. A **turnaround** interval allows both to be off. A high level during that interval might come from a pull-up or charge on the line. It carries no data unless the protocol says it does.

## Crossing to another clock

A slowly changing status level can pass through two successive flip-flops clocked by the receiver. The first might enter **metastability**, a temporary state in which the circuit has yet to resolve to a valid logic level. The second gives it time to settle before the signal fans out. This reduces the probability of failure. It does nothing to make a short pulse last long enough to be sampled.

A **handshake** solves the pulse problem. The sender places a byte in a holding register, asserts a request and keeps both stable. The receiver synchronizes the request, takes the byte and returns an acknowledgment. The sender synchronizes the acknowledgment to its own clock and drops the request. The receiver then drops its acknowledgment. Each side can wait as long as it needs. Synchronizing the eight data bits separately would risk building a byte out of two successive values.

For a continuous stream, a first-in, first-out queue (**FIFO**) can store several items. A dual-clock FIFO writes under one clock and reads under another. Each side needs reliable information about the other side's progress so that it can tell when to stop. A common design passes pointers in **Gray code**, an encoding in which only one bit changes per increment. Synchronization delay can make space appear late. Good full and empty logic errs on the side of waiting.

### Latency, throughput and a deadline

**Latency** measures the time from a request to a result. **Throughput** measures results per unit time. A **burst** pays an initial cost and then transfers several related beats. The notation `3-1-1-1` means three clocks to the first beat and one more to each of three further beats. At 33⅓ MHz and four bytes per beat, that is 16 bytes in 180 ns, or 88.9 MB/s. Four isolated three-clock reads take 360 ns. The first byte takes the same 90 ns in both cases.

A **posted write** finishes at the sending side when a bridge has accepted the data into a buffer. The receiving device may see the write later. A dependent read may force the bridge to drain earlier writes first. For a port with side effects, the bridge must also preserve the number and order of operations required by the device. Memory regions and device regions therefore have different buffering rules.

Suppose a converter consumes 48,000 stereo frames per second. A frame here consists of one left and one right sample. A queue of 16 frames buys about 333 µs when full. If the request for service goes out with four frames left, the remaining time is only 83.3 µs. A bus that can transfer a whole second of sound in a few milliseconds can still miss that deadline if another master holds it for too long.

When reading a trace, mark each accepted beat first. Then mark the time from the request to the first beat, the gaps between beats and the position of the last beat relative to the deadline. Those three measurements will explain most of the timing puzzles that follow.

---

[← Inside the PC](PC-Hardware-Guide-01) · [Contents](PC-Hardware-Guide) · [Executing x86 instructions →](PC-Hardware-Guide-03)
