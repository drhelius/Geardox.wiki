# 23. Synthesizers, sample voices and MIDI

A single second of sixteen-bit stereo at 44.1 kHz occupies 176,400 bytes. A synthesizer can sustain a sound for that second, or for a minute, after receiving only a few control bytes. The missing information comes from the instrument itself. It may generate a waveform mathematically, read one from memory, or combine both methods.

Three terms help separate the parts of the system. A **voice** is one available sound-producing path. A **patch** is a set of parameters that gives a voice its character. An **event** tells the instrument when to start, change or release a sound. A patch can use several voices for one event, and a single voice can serve many events in succession.

## Building an oscillator

Imagine a table containing one cycle of a sine wave. An address counter that returns to the beginning after the last entry produces a repeating wave. Increasing the rate of address change raises the pitch. The table can stay exactly the same.

For finer control, store a fractional position in a **phase accumulator**. Let one full turn correspond to 65,536 counts. On each output tick, add a fixed increment and discard any carry beyond sixteen bits. The upper bits can select a table entry while the lower bits preserve the fractional progress.

```text
increment ----> adder ----> phase register ----> waveform table ----> scale ----> output
                  ^               |                                    ^
                  +---------------+                                    |
                                                               envelope generator
```

*Figure 23.1. A digital oscillator. Retaining the fractional phase permits an average step smaller than one table entry.*

With 48,000 output ticks per second and an increment of 600, the oscillator makes 48,000 × 600 / 65,536 = 439.45 turns per second. Increasing the increment to 601 adds about 0.73 Hz. A wider accumulator gives finer tuning without requiring a larger waveform table.

The **envelope** controls the level over time. During attack the sound rises toward its peak. During decay it falls toward a sustain level. The key can hold it there until release, when the sound dies away. A percussive sound can continue to fade even while the key remains down. A change in level at the beginning of a sound often conveys as much about the instrument as the repeating waveform does.

## FM on the AdLib and Sound Blaster

The YM3812, or OPL2, provides eighteen sound-producing units called **operators**. Each has a phase generator, a waveform generator and an envelope. In its normal melodic configuration the chip pairs them into nine channels.

In a common connection the first operator, the modulator, changes the phase used to read the second operator's waveform. The second operator, the carrier, supplies the audible result. Changing phase over time changes instantaneous frequency, which accounts for the familiar name **frequency modulation** (FM) synthesis.

```text
                       +------- feedback -------+
                       |                        |
                       v                        |
pitch ---> ratio M -> phase -> wave -> envelope +-----+
                                                      v
pitch ---> ratio C -> phase ------------------------> add -> wave -> envelope -> output
```

*Figure 23.2. A two-operator connection. The modulator envelope controls the amount of phase displacement applied to the carrier.*

For two sine waves a simplified expression is

```text
output = A(t) × sin(2π fc t + I(t) × sin(2π fm t))
```

Here fc and fm are the carrier and modulator frequencies. A controls the output level and I controls modulation depth. A constant nonzero I produces spectral components called sidebands at frequencies separated from the carrier by multiples of fm. Increasing the modulator level can therefore brighten the sound while the carrier envelope holds the overall level nearly steady. A strong modulator attack followed by a rapid decay gives a complex beginning and a simpler sustained tone.

![Three carrier waveforms with increasing phase displacement](https://raw.githubusercontent.com/wiki/drhelius/Geardox/pc-hardware/figures/fm.svg)

*Figure 23.3. The modulator runs at twice the carrier frequency here. Increasing the depth changes the spacing of the peaks even with constant amplitude.*

An alternative connection adds the two operator outputs. Both levels then directly affect the audible mix. Feedback routes part of the first operator's previous output back to its own phase input. With sufficiently strong feedback even a single operator can produce a rich spectrum.

### Following the OPL2 registers

A PC normally reaches the AdLib-compatible interface at 388h and 389h. Write the register number to 388h and its value to 389h. Reading 388h returns status. A driver generally keeps a copy of the parameters in RAM so it can change a field without losing the other settings in the same register.

The original YM3812 needs twelve master clocks after the address write before accepting data, then 84 clocks before another write. With a 3.579545 MHz clock allow at least 3.4 µs and 23.5 µs respectively, rounding the minima upward. A loop counted in processor instructions can give enough delay on one machine and fail on a faster one. These waits belong to the sound chip's clock domain.

Per-operator registers have gaps. Using channel numbers starting at zero, the modulator offsets are 00h, 01h, 02h, 08h, 09h, 0Ah, 10h, 11h and 12h. Add three for the corresponding second operator. Thus channel 3 uses offsets 08h and 0Bh. Its two total level registers are 48h and 4Bh.

| Register base plus operator offset | Main controls |
| --- | --- |
| 20h | Amplitude modulation, vibrato, envelope type, rate scaling, frequency multiplier |
| 40h | Key scaling of level and total attenuation |
| 60h | Attack rate in the upper nibble, decay rate in the lower |
| 80h | Sustain level in the upper nibble, release rate in the lower |
| E0h | Waveform selection when enabled |

The six-bit total level field is an attenuation. Raising it by eight steps reduces the operator by 8 × 0.75 = 6 dB, roughly halving its amplitude. Applied to the modulator in Figure 23.2 this reduces the modulation depth. Applied to the carrier it primarily reduces the volume. The envelope rates also depend on key scaling. A rate code alone does not specify a fixed number of milliseconds.

### Tuning a single channel

The chip shares arithmetic among its operators. With a nominal 3.579545 MHz master clock, a complete output interval takes 72 clocks, giving about 49,715.9 updates per second. The channel pitch uses a ten-bit **F-number** and a three-bit **block**. With the operator multiplier at unity, its frequency is

```text
f = (master clock / 72) × F-number × 2^block / 2^20
```

For a 440 Hz calibration tone and block 4, the nearest F-number is 580, or 244h. The result is about 439.99 Hz. Each increment of the block doubles the frequency for the same F-number. Each operator can further multiply that channel frequency. Multiplier code 1 means unity and code 0 means one half.

Assume channel 0 already holds a patch and its key is off. The following trace changes its pitch and starts the envelope. Each row represents an address and data transaction with the required waits.

```text
register   data     interpretation
A0h        44h      low eight bits of 244h
B0h        12h      block 4, upper F-number bits 10 binary, key off
B0h        32h      same pitch, key on
...                 elapsed time under control of the host
B0h        12h      key off, release begins
```

A driver changing the pitch of a sustained sound keeps the key bit set when updating the high bits. A key release usually leaves a tail. Reassigning that channel immediately can cut the tail short. **Voice allocation** must therefore consider the envelope state as well as which keys are held.

### Rhythm and the OPL3

Setting bit 5 of register BDh changes the last three melodic channels into five percussion functions. The remaining six two-operator channels continue to play independently. The bass drum uses a pair of operators. Other percussion paths share phase information and a noise source, so changing one operator's frequency can affect another percussion sound.

The YMF262, or OPL3, expands the design to 36 operators and two register arrays. A common interface gives the second array ports 38Ah and 38Bh. Bit 0 of register 05h in that array enables the extended mode. The channel connection registers then provide output routing, allowing a board to place sounds on the left, right or both sides.

A 14.31818 MHz master clock divided by 288 gives essentially the same output rate as the OPL2. The chip can run eighteen ordinary channels. Six pairing bits in the second array's register 04h can instead join designated pairs of channels. Pairing channels 0 and 3, for example, makes four operators available for one sound. With all six pairs enabled, six four-operator and six two-operator melodic voices remain. The extra operators can form a longer modulation chain or several branches that combine at the output.

## Playing stored instruments

A **wavetable** instrument on a PC often stores recordings of actual sounds. A short attack may lead into a repeating section, or loop, and a controlled release. A collection of recordings for different pitch ranges reduces the amount of transposition required. This matters because playing a recording twice as fast raises every spectral feature by an octave and halves the duration of its attack.

A sampler advances a position through recorded data in much the same way as the phase accumulator in Figure 23.1. Suppose a sound was recorded at 22,050 samples per second and the mixer produces 44,100 output frames per second. At its natural pitch the position advances by half a source sample on each output frame. To play an octave higher it advances by one.

At a position of 12.25, linear interpolation assigns three quarters of the weight to sample 12 and one quarter to sample 13. For values of 800 and 1,200 the result is 900. This reduces the steps produced by simply repeating samples. When the increment exceeds one, the player skips source samples. Linear interpolation alone cannot remove all the high frequencies that may alias under this form of downsampling.

### The Gravis UltraSound

The GF1 chip on the original Gravis UltraSound has its own sample memory. A base board with 256 KiB can be expanded to 1 MiB. The processor loads the sounds into that memory and programs the voices. Each voice maintains a current position, loop boundaries, frequency control, volume and stereo position.

```text
system RAM --- ISA DMA ----> local DRAM <----- voice address generator
                                 |                       ^
                                 v                       |
                         sample interpolation      position, step,
                                 |                 start, end, loop
                                 v
                           volume ramp
                                 |
                           stereo balance
                            /          \
                    left accumulator   right accumulator
                            |                  |
                          left DAC          right DAC
```

*Figure 23.4. Successive voices contribute to a pair of accumulators. The chip repeats the entire pass to produce the next stereo frame.*

The GF1 spends about 1.62 µs servicing each configured voice. A programmed count below fourteen is effectively fourteen. Increasing the count gives more simultaneous sounds but also increases the time between visits to any one voice.

| Configured voices | Approximate complete passes per second | Time per pass |
| --- | --- | --- |
| 14 | 44,100 | 22.68 µs |
| 21 | 29,400 | 34.01 µs |
| 28 | 22,050 | 45.35 µs |
| 32 | 19,294 | 51.83 µs |

A value of 0400h in the frequency control register advances by one source sample per visit. Bit 0 is unused, giving increments in steps of 1/512. For the 22,050 Hz recording, set 0200h with fourteen voices or 0400h with twenty-eight. Leaving the original 0200h in place after doubling the configured voice count would lower playback by an octave. Silencing an individual voice by reducing its volume does not shorten the programmed pass.

With a card base of 220h the voice select port is 322h, the register select port is 323h and a word data transfer uses 324h. Eight-bit register writes go to 325h. For an initialized chip with fourteen configured voices, the following transaction assigns the half-sample increment to voice 3.

```text
write byte   322h    03h      select voice 3
write byte   323h    01h      select frequency control
write word   324h    0200h    advance by 0.5
```

Protect the voice selection as well as the register selection from interrupt handlers. A volume-ramp interrupt routine could otherwise redirect the update to a different voice.

### Boundaries in sample memory

A sixteen-bit recording needs an even starting address. The GF1 keeps the two bank bits of a byte address and counts words within the selected 256 KiB bank. To encode byte address 42000h, retain bank base 40000h and halve the within-bank offset 2000h. The resulting integer sample address is 41000h. Halving the entire address would select the wrong bank. Keep each such recording within one bank and split DMA uploads at the required boundaries.

The current position can start before the loop start, allowing the attack to play once. A forward loop then returns from the end to the loop start. Choose endpoints with similar amplitude and slope. A large discontinuity becomes a click at the loop repetition rate. Interpolation can fetch beyond the nominal endpoint, so a few guard samples following the sound should contain suitable continuation data. A volume ramp can smooth a stop or a voice reassignment.

An instrument containing 88,200 sixteen-bit samples requires 176,400 bytes. That is two seconds at 44.1 kHz in mono and consumes most of a 256 KiB board. A short loop can sustain the same sound indefinitely. Local memory capacity, loop quality and the number of independent voices together determine how convincing the instrument will be.

## What travels on a MIDI cable

The Musical Instrument Digital Interface (MIDI) carries instructions for instruments. A receiver must supply a tone generator and patches to turn the instructions into audio. A MIDI connection and an analog audio return therefore serve different purposes.

The original five-pin DIN electrical interface uses a nominal 5 mA current loop. An optoisolator at the receiver transfers the signal across an insulating gap, reducing the chance of a ground loop between instruments. A logical zero turns the current on. The asynchronous serial rate is 31,250 bits per second. Each byte has a start bit, eight data bits sent least significant first, and a stop bit.

```text
byte 90h         start   D0   D1   D2   D3   D4   D5   D6   D7   stop
logical level      0      0    0    0    0    1    0    0    1     1
loop current      on     on   on   on   on   off  on   on   off   off
                 |<----------------- 320 µs ------------------------>|
```

*Figure 23.5. One MIDI byte occupies ten bit periods of 32 µs each.*

A status byte has bit 7 set. Channel messages use the low nibble to select one of sixteen channels, numbered 1 through 16 for the musician and encoded as 0 through 15. Data bytes have bit 7 clear. A Note On message contains a key number and a velocity. Velocity zero releases the key. A Program Change takes just one data byte and selects a patch.

Consider an isolated test on channel 1. The bytes `90h 45h 40h` request key 69 at velocity 64. Later, `45h 00h` can release it. The receiver remembers the previous channel status, a facility called **running status**. It can therefore interpret the second pair without another 90h. A real-time clock byte F8h may even arrive between the two data bytes. The parser handles the clock immediately and resumes the partial message with its stored status. A System Exclusive message beginning with F0h cancels running status and introduces device-specific data normally terminated by F7h.

The serial link itself introduces delay. Ten simultaneous three-byte events occupy 9.6 ms on the wire. With one shared channel status and twenty data bytes the time falls to 6.72 ms. A receiver that acts on complete messages will still start the last voice after the first. Delays in the host or tone generator add to this unavoidable serialization.

## The MPU-401 between PC and instrument

A common MPU-401 port assignment is 330h for data and 331h for status reads and command writes. Both ready indications are active low. When bit 6 of status is zero the host can write. When bit 7 is zero a byte is available to read. A driver uses timeouts and interprets incoming bytes in the context of the selected operating mode.

### UART mode

A universal asynchronous receiver/transmitter (UART) converts parallel bytes to serial frames and back. In this mode the host schedules the events. A typical entry sequence on a compatible interface is as follows.

```text
read   331h     wait for bit 6 clear
write  331h     3Fh, select UART operation
read   331h     wait for bit 7 clear
read   330h     FEh, acknowledgment
read   331h     wait for bit 6 clear before each outgoing byte
write  330h     one MIDI byte
```

An incoming message can precede the acknowledgment. The driver must process that input and continue waiting for FEh. The acknowledgment belongs to the host protocol. Sending FEh down the MIDI cable would instead mean Active Sensing. Command FFh at the command port resets the interface. In the original MPU-401, leaving UART mode with this reset is a special case that does not return the usual acknowledgment. A driver that waits forever for it can hang on exit.

### Intelligent mode

The original interface also contains a sequencer with eight playback tracks and a conductor for control events. The host stores the sequence in memory. The interface requests another timed event for a particular track, holds it until its counter expires, and then transmits it or performs a local action.

For instance, a request byte F0h from the interface asks for track 1 data. The host can reply with a timing byte followed by a channel message. With 120 ticks per quarter note and a tempo of 100 quarter notes per minute, each tick is 5 ms. A timing byte of 3Ch delays the event by 60 ticks, or 300 ms. A timing byte of zero requests immediate execution. An F8h sent alone in response to a track request consumes 240 ticks without sending a note.

The same F0h would begin System Exclusive on the external cable. The same F8h would mean Timing Clock there. A host driver must know which side of the interface it is parsing. A card offering only the MPU-compatible UART ports can work with software that performs its own scheduling and fail with software waiting for track requests.

## Why the same events can sound different

MIDI channels are logical destinations. They can share a pool of hardware voices. General MIDI Level 1 defines a common set of 128 program locations and assigns key-based percussion to channel 10. The wire encodes the first program as zero even when the instrument panel labels it 1. The mapping establishes an instrument category. It leaves the recordings, envelopes and effects to the sound generator.

An earlier module such as the MT-32 has its own patch organization and can receive custom timbres through System Exclusive transfers. Its sound generator combines building blocks called partials. A timbre that uses four of its 32 partials can exhaust the entire pool with eight sustained notes. Another timbre can support more simultaneous keys. A correctly delivered program number on a module with a different patch map may select an entirely different instrument.

The final signal path now has several independent clocks. The host decides when to request an event. The interface may schedule it and must serialize it. The synthesizer advances its voices at an internal rate. Its converters and the analog mixer determine what reaches the speaker. If a key arrives late, inspect the scheduling and the link. If it arrives on time at the wrong pitch, inspect the patch, phase increment or sample rate. If the instrument shows activity but the speaker is silent, follow the analog return through the mixer.

---

[← From the PC speaker to stereo digital audio](PC-Hardware-Guide-22) · [Contents](PC-Hardware-Guide) · [Network adapters and modems →](PC-Hardware-Guide-24)
