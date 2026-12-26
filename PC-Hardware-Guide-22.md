# 22. From the PC speaker to stereo digital audio

A loudspeaker moves air by moving a diaphragm. In a moving-coil speaker, current in a coil placed in a magnetic field produces a force. The suspension pulls the diaphragm back toward its resting position. Its mass, the suspension and the air around it limit how quickly it can move. Even a simple electrical pulse therefore produces a complicated pressure wave.

The original PC exploits this behavior with a switch and a timer. A sound card gives the programmer much finer control over the current waveform. Both arrangements depend on delivering changes at the right instants.

## Two bits and a timer

Channel 2 of the programmable interval timer (PIT) supplies a periodic waveform. On the AT, bit 0 of port 61h controls the channel's gate input. Bit 1 enables the speaker drive path. Bit 5 reports the timer output. The other bits have system functions, so software changes the low bits with a read, a mask and a write.

```text
1.193182 MHz ---> PIT channel 2 ---- OUT2 ----+----> port 61h bit 5
                       ^                      |
port 61h bit 0 --------+ GATE2                v
                                            AND ---> driver ---> speaker
port 61h bit 1 ------------------------------^
```

*Figure 22.1. Logical speaker control on an AT. The driver supplies the current that the timer output alone could not deliver.*

For a tone near 440 Hz, divide the timer clock by the desired frequency. The nearest integer is 2,712, or 0A98h. A mode 3 square wave with this even divisor spends 1,356 input clocks in each half of the cycle.

```text
write 43h    B6h       channel 2, low then high, mode 3, binary
write 42h    98h       low byte of divisor
write 42h    0Ah       high byte of divisor
read  61h    value     retain the other control bits
write 61h    value OR 03h
```

The actual frequency is about 439.96 Hz. No further processor activity is needed to sustain it. To end the tone, read port 61h again and clear bits 0 and 1 while preserving the other bits. On an odd divisor, mode 3 spends one extra input clock high. This small departure from equal halves matters more as the divisor gets smaller.

A second technique uses the speaker as a crude amplitude converter. With the mode 3 gate low, OUT2 is held high. Software can pulse bit 1 directly. Alternatively it can arrange timed pulses with the counter. If a sequence of pulses comes quickly enough that the diaphragm cannot follow each edge, the average drive depends on the fraction of time spent high. This is **pulse-width modulation**.

At 8,000 updates per second each interval lasts 125 µs, about 149 PIT input clocks. Even a perfectly timed counter has only about 150 possible pulse widths within the interval. Doubling the update rate halves the width resolution. Interrupt latency changes the pulse placement and sometimes the width itself. The speaker's uneven frequency response and residual pulse noise further limit the result.

## Storing a waveform

An analog-to-digital converter (ADC) measures a voltage at regular intervals. It represents each measurement by one of a finite set of codes, a process called **quantization**. Storing a sequence of such amplitudes gives pulse-code modulation (PCM). A digital-to-analog converter (DAC) turns the codes back into levels at the playback rate.

The sample rate limits which frequencies can be distinguished. At 8,000 samples per second a 5 kHz sine wave produces the same samples as a 3 kHz sine wave with a suitable phase. This **aliasing** happens during sampling. A low-pass filter ahead of the converter must attenuate frequencies at and above half the sample rate enough to keep their aliases out of the useful band. A real filter needs a transition band, so the useful upper frequency is lower still.

At playback a simple DAC holds each level until the next sample arrives. Its stepped output contains extra spectral components around multiples of the sample rate. A reconstruction filter reduces those components. A converter can also interpolate to a higher internal rate, placing the unwanted images farther from the audio band and easing the analog filter requirements.

The number format matters as much as the rate. Unsigned eight-bit PCM centers silence at 80h. Signed sixteen-bit PCM centers it at 0000h and extends from −32,768 to +32,767. Filling an unsigned eight-bit buffer with zeros creates a large constant offset. A coupling capacitor may remove the steady component, but the jump into or out of that buffer can still produce a loud click.

A **sample frame** contains one sample for each channel at a single time. For signed sixteen-bit stereo on a PC, the first two frames could look like this.

```text
offset       0    1    2    3       4    5    6    7
bytes       00   10   00   F0      00   00   FF   FF
channel     left      right        left      right
value       +4096     −4096         0         −1
time        frame 0                frame 1
```

*Figure 22.2. The low byte comes first within each word. The left word comes first within each frame.*

At 44,100 frames per second, the converters update every 22.68 µs. The data stream contains 88,200 words or 176,400 bytes per second. A driver that interprets a frame count as a byte count supplies only a quarter of the intended duration.

## The Sound Blaster interface

A Sound Blaster combines several functions on one card. The digital signal processor (DSP) accepts recording and playback commands. A separate frequency modulation (FM) synthesizer can generate tones. A mixer combines audio paths, and an interface to the ISA bus handles data transfers and interrupts. The model determines which of these facilities are present.

```text
processor <----> command ports <----> DSP
                                       |
system RAM <----> ISA DMA <----> bus interface ----> DAC ----+
                                       ^                     |
                                       |                     v
FM synthesizer ------------------------|-------------> output mixer ---> amplifier
                                       |                     ^
CD and line inputs --------+-----------|---------------------+
                           |           |
                           v           |
microphone ----------> input mixer -> ADC
```

*Figure 22.3. Digital sample transfers and analog signal routing are separate operations. Mixer settings determine which analog sources reach each destination.*

A DOS configuration such as `BLASTER=A220 I5 D1 H5 P330` tells an application to expect base port 220h, IRQ5, eight-bit DMA channel 1, sixteen-bit DMA channel 5 and a Musical Instrument Digital Interface (MIDI) at 330h. It describes the intended configuration. The jumpers or configuration registers on the actual card must agree.

| Port at base 220h | Operation |
| --- | --- |
| 224h, 225h | Select a mixer register, then read or write its data |
| 226h | Write the DSP reset signal |
| 22Ah | Read a byte returned by the DSP |
| 22Ch | Read write-buffer status or write a command or parameter |
| 22Eh | Read data-available status and acknowledge an eight-bit DMA interrupt |
| 22Fh | Acknowledge a sixteen-bit DMA interrupt on Sound Blaster 16 |

Reset the DSP by writing 1 to 226h, waiting at least 3 µs, and writing 0. Wait for bit 7 of 22Eh to become one, then read 22Ah. A successful reset returns AAh. Use a timeout and check the returned value. A vacant port can read as FFh, which would pass the status test.

Before sending **each** command or parameter byte, wait for bit 7 of 22Ch to clear. Command E1h returns the DSP version as two bytes, major first. Wait for data availability before each read. Version 1 supports single-cycle eight-bit playback. Version 2 adds automatic block repetition. The Pro generation with version 3 provides eight-bit stereo. Version 4 on the Sound Blaster 16 adds the commands for sixteen-bit PCM and explicit rates.

### Early playback commands

Command 10h followed by an unsigned byte updates the DAC directly. Every variation in the delay between commands becomes a variation in sample timing. DMA playback moves this repetitive timing task to the card.

Early DSPs use command 40h followed by a one-byte time constant. In the nominal timing model the interval between transferred eight-bit samples is 256 minus the constant, in microseconds. A constant of 9Ch gives 256 − 156 = 100 µs, or 10,000 mono samples per second. Interleaving two channels at the same byte rate halves the rate per channel. A Sound Blaster Pro stereo setup must account for this and enable stereo in its mixer.

For a 1,000-byte mono sound, arm the DMA controller for 1,000 bytes and enable the early card's output with D1h. Send `40h 9Ch` and then `14h E7h 03h`. Command 14h starts single-cycle playback. The length field is 999, low byte first. The card requests bytes over about 100 ms and interrupts at the end of the block. The next block needs another command. Any delay in restarting can leave an audible gap.

Version 2 and later support an eight-bit automatic mode. Command 48h sets the block length minus one, and 1Ch starts repeated output. The host DMA channel must also be programmed for automatic initialization. These two repetitions have distinct purposes, as the following stereo example shows.

## An 8 KiB stereo ring on a Sound Blaster 16

Let a physically contiguous buffer begin at 24000h and end at 25FFFh. It lies below the 16 MiB ISA limit, begins on a word boundary and stays within a single 64 KiB region. It also satisfies the AT word DMA controller's 128 KiB boundary constraint. Fill both halves with valid audio before enabling playback.

```text
physical address       24000h                25000h                26000h
                       |                     |                     |
memory                 [       half A        )[       half B        )
bytes                          4096                  4096
16-bit words                   2048                  2048
stereo frames                  1024                  1024
nominal time                   23.22 ms              23.22 ms
```

*Figure 22.4. The DMA channel spans the entire ring. The card requests an interrupt after each half.*

Install the interrupt handler and arrange for IRQ5 to reach it. DMA channel 5 is local channel 1 on the second AT controller. Its address register counts words. Divide physical address 24000h by two to obtain word address 12000h. Its low sixteen bits are 2000h. The high bit of the word address supplies physical bit 16. The upper seven bits of the page register supply physical bits 23 through 17. The following trace programs a single-transfer, auto-initializing memory read.

```text
port    bytes       action
D4h     05          mask local channel 1
D8h     00          reset the low/high byte flip-flop
C4h     00 20       word address 2000h
8Bh     02          page for channel 5
C6h     FF 0F       4096 words minus one
D6h     59          single transfer, auto-init, memory read, channel 1
D4h     01          unmask local channel 1
```

Protect this sequence against another routine using the same controller. Its byte flip-flop is shared. The 8237 calls playback a read because the transfer reads memory. For recording the controller writes memory.

Now issue the following DSP bytes through 22Ch, with a ready check before every byte.

```text
41h  ACh 44h         output rate 44100 Hz, high byte first
B6h  30h  FFh 07h    16-bit auto-init output with FIFO, signed stereo,
                     2048 individual words minus one, low byte first
```

The rate is per channel. The DSP block length counts individual channel samples. The DMA terminal count covers twice that block length. Notice also the different byte orders used for the rate and length.

When the card needs data it asserts DRQ5. The DMA controller obtains the bus, drives the memory address and asserts DACK5# for the selected channel. MEMR# enables the RAM output while IOW# makes the card accept the word. The DMA address increments and the current count decreases. A FIFO lets these bus transactions occur in short groups while the DAC continues at regular intervals.

```text
time              ----->

DMA progress      |---- read A ----|---- read B ----|---- read A ----|
DSP block end                      IRQ5             IRQ5             IRQ5
DMA terminal count                                  TC, reload
CPU refill                         |---- fill A ----|---- fill B ----|
```

*Figure 22.5. Idealized buffer ownership. FIFO occupancy can shift interrupt timing relative to the sound at the jack.*

After the first 2,048 words, the DSP interrupts while DMA continues into B. Select mixer register 82h through port 224h and read 225h. Bit 1 identifies a sixteen-bit digital audio interrupt. Read 22Fh to acknowledge it. For the eight-bit source in bit 0 the acknowledgment is a read of 22Eh. Bit 2 identifies the card's MPU-401-compatible MIDI interface and requires servicing its data port. Handle the active sources before sending the end-of-interrupt command to the interrupt controller. For IRQ5 a write of 20h to port 20h suffices.

The handler can mark A free and let the main mixing routine refill it. After the next 2,048 words the DSP interrupts again and the DMA controller reloads the base address and count. B is now available. The program has roughly 23.22 ms per half, less interrupt latency and scheduling overhead. If it misses this deadline, DMA may replay old samples or encounter a partially updated block. The card can continue to interrupt at exactly the expected rate while the sound stutters.

![Playback reads half A while software refills B, then the roles reverse](https://raw.githubusercontent.com/wiki/drhelius/Geardox/pc-hardware/figures/sound.svg)

*Figure 22.6. In steady playback the CPU works on the half that DMA has left behind. The halves do not move in memory.*

To stop at a block boundary, command D9h requests exit from sixteen-bit auto-initialize mode. Allow the last block to complete, acknowledge the interrupt, mask the DMA channel and restore the previous interrupt setup. An immediate pause uses D5h, with D6h to continue. Pause preserves a transfer that can resume.

## Following the analog path

A program can receive every expected interrupt and still produce silence. On the CT1745 mixer, registers 32h and 33h control left and right PCM levels. Registers 30h and 31h control the master pair. Each uses the upper five bits. Voltage gain in decibels (dB) is 20 times the base-ten logarithm of the output-to-input voltage ratio. Code 31 gives 0 dB attenuation, and each step down reduces the level by 2 dB. Writing C0h gives code 24, or −14 dB. Applying that setting at both the PCM and master stages gives −28 dB, about 4 percent of the original voltage amplitude.

Separate controls govern the synthesizer, CD audio, microphone and line input. A drive playing an audio CD through an internal analog cable can reach the output mixer without transferring any PCM through the DSP. A functioning data cable alone does not establish that analog route. Recording also has its own source switches. For mono capture on this mixer the ADC takes the left input mix. Both channels of a stereo source must be routed there if both should be heard.

When two sources are summed, their peaks can coincide. Two signals each reaching 0.7 of full scale can demand 1.4 times the available range. The resulting clipping flattens peaks. Lowering a later volume control makes the distortion quieter but cannot recover the missing shape. Leave room at the summing stage.

## A codec with its own clock system

A **codec** combines analog-to-digital and digital-to-analog conversion. The CS4231A illustrates the register-oriented design used in the Windows Sound System family of audio interfaces. Its index port selects internal registers and carries a Mode Change Enable bit. A data port accesses the selected register. Status and programmed data transfers have separate ports.

Two oscillators make several standard sample rates possible with integer division.

```text
24.5760 MHz --- divide by 512 ---> 48,000 Hz
            +-- divide by 768 ---> 32,000 Hz

16.9344 MHz --- divide by 384 ---> 44,100 Hz
            +-- divide by 768 ---> 22,050 Hz
```

*Figure 22.7. Two clock families avoid the large rounding errors of a single coarse time constant.*

Indirect register 8 selects the clock, divider and playback data format. Changing the clock requires entering mode change, programming the register and leaving mode change. The selected calibration sequence can then run. Software observes the initialization and calibration status before resuming normal transfers. In the expanded mode playback and capture can use separate formats and DMA paths, but they share the sample clock.

The codec's PCM playback count has a different unit from the Sound Blaster command. It decrements once per sample frame. For the same 4,096-byte half of signed sixteen-bit stereo, program 1,024 − 1 = 03FFh. Write FFh to indirect register 15 first and 03h to register 14 last. Writing the upper byte loads the current count from the pair.

| Counter | Coverage | Unit | Initial value |
| --- | --- | --- | --- |
| AT DMA channel 5 | Whole 8 KiB ring | Word | 0FFFh |
| Sound Blaster 16 DSP | One 4 KiB half | Channel sample | 07FFh |
| CS4231A PCM playback | One 4 KiB half | Stereo frame | 03FFh |

These values describe two alternative sound cards and the host transfer in the worked example. Before diagnosing a periodic click, convert every counter back to elapsed time. A factor of two often reveals a missing channel or a byte count used where a word count belonged.

---

[← Super VGA and graphics acceleration](PC-Hardware-Guide-21) · [Contents](PC-Hardware-Guide) · [Synthesizers, sample voices and MIDI →](PC-Hardware-Guide-23)
