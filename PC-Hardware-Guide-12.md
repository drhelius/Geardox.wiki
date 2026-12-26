# 12. Interval timers and the calendar clock

Leave an AT running for a minute with ordinary interrupts disabled. The calendar clock still advances. The periodic timer still generates pulses. When the CPU finally accepts interrupts, it cannot recover a minute's worth of pulses from one pending bit. A PC keeps time in several places, and they answer different questions.

## The interval timer

The **programmable interval timer** (PIT) on these boards behaves much like an 8254. It has three independent counters. A common reference is 14.31818 MHz divided by twelve, approximately 1,193,182 Hz. One input period is about 838.1 ns. Upgrading the CPU does not change this frequency on a correctly timed board.

Each channel takes a clock, a gate input and a programmed count. The gate can enable counting or trigger a new sequence, depending on mode. The output is a wire that can go to another device. No CPU instruction is required for it to change.

| Channel | Data port | Traditional connection |
| --- | --- | --- |
| 0 | 40h | OUT0 to IRQ0 for the system tick |
| 1 | 41h | Refresh timing on early boards |
| 2 | 42h | OUT2 to the speaker path and a readable status bit |

The control port at 43h selects a channel and a mode. Bits 7…6 select channel 0, 1 or 2. Code 11 in binary selects an 8254 read-back command. In an ordinary control word bits 5…4 select the access format. In binary, 00 latches the count, 01 selects the low byte, 10 selects the high byte, and 11 selects the low byte followed by the high byte. Bits 3…1 select the mode. Bit 0 selects binary or **binary-coded decimal** (BCD), where each group of four bits represents one decimal digit.

For example, 36h selects counter 0, low then high, mode 3 and binary counting. Two writes of 00h to 40h program the full binary modulus of 65,536. In four-digit BCD the all-zero encoding represents 10,000. The incoming bytes fill a count register. A separate counting element takes the new value at the point specified by the mode. The last port write and the first decrement can be several edges apart.

### Six ways to count

| Mode | Output behavior | Gate behavior |
| ---: | --- | --- |
| 0 | Starts low and goes high at terminal count | Low pauses counting |
| 1 | A trigger produces a low pulse lasting the count | A new rising edge retriggers the one-shot |
| 2 | A one-clock low pulse repeats every N clocks | Low forces high output. A rise restarts the period. |
| 3 | Alternating high and low intervals total N clocks | Low forces high output. A rise restarts the waveform. |
| 4 | A count write starts a delay followed by a one-clock low strobe | Low pauses counting |
| 5 | A trigger starts a delay followed by a one-clock low strobe | A new rising edge retriggers the delay |

A **one-shot** generates one pulse per trigger unless retriggered. A **strobe** here marks the end of a delay. Modes 6 and 7 in the control field are alternate encodings of 2 and 3. Use a divisor of at least two for the periodic modes.

For timing, think of a rising clock edge sampling the gate and a falling edge advancing the count. In mode 0, with the gate already high, the first complete clock pulse after programming loads N. It does not decrement. After N more pulses the output rises. Counting N pulses from the port write would put the transition one pulse early even with perfect alignment.

### Why the square wave has two different halves

Mode 2 holds its output low for one input clock and high for the remaining N − 1 clocks. Mode 3 divides the period as evenly as possible. For an even divisor, each half lasts N/2 clocks. For an odd divisor, the high part gets the extra clock. A divisor of five gives three high and two low.

![Comparison of counter modes 2 and 3 with divisors five and six](https://raw.githubusercontent.com/wiki/drhelius/Geardox/pc-hardware/figures/pit.svg)

*Figure 12.1. Steady operation with gate high. Each numbered mark is a falling input edge. The outputs are drawn without propagation delay. An upward transition on channel 0 can request an interrupt whether the preceding low interval lasted one clock or several.*

In mode 3 the 8254 counts in steps of two. For an odd N it loads N − 1 and allows an extra clock in the high half. It reloads for the low half and changes back to high when that half expires. This is why a sampled count alone can be ambiguous. The same value can occur in two parts of one period. The output state distinguishes them.

A fresh count written during a running mode 2 sequence normally takes effect at the next reload. In mode 3 the current half finishes first. A new gate trigger can bring the new count into use earlier. Writing a fresh mode control word has a more immediate effect on output and internal state. It can itself make an edge visible to the interrupt controller.

## Reading a moving counter

Suppose a live counter passes from 0100h to 00FFh between two byte reads. Taking the old low byte and the new high byte would give 0000h. A **count latch** freezes a copy for software while the counting element keeps running. Write 00h to 43h to latch counter 0, then read 40h according to its programmed access format. In low-then-high format finish both reads. A second latch command while the first copy remains unread does not replace that copy.

The 8254 read-back command can latch status as well. In this command bits 5 and 4 request count and status respectively when clear. Bits 3, 2 and 1 select channels 2, 1 and 0 respectively when set. Bit 0 is zero. C2h latches both count and status for channel 0. Read status first and then the count. Status bit 7 gives OUT and bit 6 is **null count**, indicating that the most recently programmed count has yet to reach the counting element. The lower bits report the format and mode.

For a mode 2 counter reloading at 1,000, a first sample of 30 and a second of 980 imply 50 input clocks if fewer than 1,000 elapsed. A longer interval could contain any number of additional full periods. Measuring with a wrapping counter requires an independent bound on elapsed time.

## Board connections

At the traditional channel 0 divisor, `1,193,182 / 65,536 ≈ 18.2065` rising edges arrive per second. The period is about 54.925 ms. The conventional BIOS timer handler increments a 32-bit tick count at physical 046Ch. Dividing a change of 182 ticks by 18.2065 gives just under ten seconds, provided no ticks were lost and the count did not roll over at midnight. A program that changes the divisor and still needs the old time base can accumulate the number of input clocks represented by each new tick and service the old tick each time the accumulator reaches or exceeds 65,536, subtracting 65,536 and keeping the remainder. This works only if it accounts for partial periods at reprogramming and keeps up with the new interrupts.

Early refresh logic uses a channel 1 divider of 18 for a request roughly every 15.09 µs. A later chipset may run DRAM refresh from an independent generator while preserving a traditional refresh indication on port 61h bit 4. A bit changing there proves that the visible logic is advancing. It does not identify which memory row the controller restored.

On a conventional AT, bit 0 of port 61h drives the gate for counter 2 and bit 1 enables the speaker data path. Bit 5 reports OUT2. This gives software a timer it can observe without an interrupt. With bit 1 clear, counter 2 can run silently. With the path enabled it can drive a transducer, as Chapter 22 explains.

## A clock that survives power loss

The **real-time clock** (RTC) uses a separate time base. Fifteen successive divide-by-two stages turn the signal from a 32,768 Hz crystal into a one-second time base. A small backup supply maintains the oscillator, calendar and a little static memory. The name **CMOS setup** comes from the low-power semiconductor technology used for this store.

The AT interface is indexed. A write to 70h selects a register, and a read or write at 71h exchanges its contents. Bit 7 of the index write also controls the board's NMI mask. Software needs to preserve the intended mask and serialize the index/data pair with other users. A read of the index port is not a portable way of discovering the previous mask.

| Index | Contents |
| --- | --- |
| 00h, 02h, 04h | Seconds, minutes and hours |
| 01h, 03h, 05h | Corresponding alarm fields |
| 06h–09h | Day of week, day of month, month and two-digit year |
| 0Ah | Update in progress, divider selection and periodic rate |
| 0Bh | Update control, interrupt enables and time formats |
| 0Ch | Interrupt summary and event flags, cleared by reading |
| 0Dh | Valid RAM and time indication in bit 7 |

Register B bit 2 selects binary when set and BCD when clear. In BCD, 42h means forty-two. In binary it means sixty-six. Bit 1 selects 24-hour mode when set. In 12-hour mode bit 7 of the hour carries the afternoon flag. A century byte, where present, belongs to the board's storage convention. The basic clock has only a two-digit year.

### Reading across midnight

The calendar updates several fields at once from the reader's point of view. Reading seconds just before midnight and the date just after can produce a plausible but false result. Bit 7 of register A is **update in progress** (UIP). On the original MC146818A with a 32.768 kHz time base it rises about 244 µs before the update and stays high through a roughly 1,984 µs update. Compatible chips can use a different internal sequence.

One approach waits for UIP to clear, collects all fields promptly, and checks for a consistent second snapshot with UIP clear. If the reader can be delayed, it has to retry on disagreement. Another approach takes the update-ended interrupt and reads the fields early in the new second. Setting bit 7 of register B inhibits calendar updates for setting the clock. Leaving it set can make a healthy oscillator appear to have stopped.

### Three causes behind IRQ8

The RTC can report a periodic event, a matching alarm or an update just completed. Register B bits 6, 5 and 4 enable the corresponding interrupts. Register C bits 6, 5 and 4 record the events. Bit 7 summarizes an enabled pending cause. With the standard 32,768 Hz time base and rate code 6, periodic events occur at 1,024 Hz, one every 976.5625 µs. An alarm field with both high bits set can match any value in that position.

Reading C clears the recorded flags and releases the RTC interrupt condition. Save that single read and examine all causes. For example, C0h means a periodic event has requested service. D0h also records an update, even if the update interrupt itself was disabled. A second read may show none of the events the first one consumed. A normal handler then ends service on the secondary and primary PICs. A handler that sends both EOIs but never reads C can leave the clock's request stuck active.

The calendar, periodic divider, PIT and processor clock are four useful witnesses to elapsed time. If the calendar advances correctly and software time loses a second during a long operation, count serviced ticks before blaming the crystal.

---

[← Direct memory access on the AT](PC-Hardware-Guide-11) · [Contents](PC-Hardware-Guide) · [From power to the first sector →](PC-Hardware-Guide-13)
