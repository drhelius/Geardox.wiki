# 25. Portable PCs and power management

A user closes the lid of a notebook with a document open, a modem card inserted, and the battery half full. The display goes dark and the disk stops. An hour later the user opens the lid. What must have remained powered for the document to reappear? What if the modem card was removed while the machine slept?

There are several possible answers even within one generation of PCs. They depend on where the machine keeps its state, how it detects a wake event, and which component takes responsibility for restoring each device. A notebook makes these dependencies particularly easy to see.

## A board divided into power domains

The processor, memory controller, display engine and peripheral buses perform familiar functions in a portable. Short traces, soldered components, compact memory modules and a small disk save space. A more significant change is the division of the board into **power domains**, groups of circuits whose supplies can be controlled independently.

```text
external DC ----+----> source selection ----+----> main DC bus
                |             ^             |          |
                v             |             |          +---> CPU regulator
             charger ----> battery          |          +---> logic and DRAM rails
                                            |          +---> disk and card switches
                                            |          +---> display supplies
                                            v
                                    standby regulator
                                            |
                                            v
lid, power key, alarm -------------> power controller ---> rails, reset and clocks
                                            ^
                                            |
                                battery and temperature data
```

*Figure 25.1. A possible notebook power tree. The standby supply must remain available from a suitable source whenever the machine is expected to respond to a wake event.*

A **rail** is a supply distributed at a particular voltage. Two rails can both be 3.3 V and still require separate names on a schematic because one stays live during sleep while the other turns off. An embedded controller, a small processor dedicated to board functions, may scan the keyboard, measure battery conditions, monitor the lid and control these rails. Some designs divide the same work among keyboard firmware, power management logic and the main processor's system management code.

The names on two 486 parts illustrate how much the board can change. The 486SL integrates a memory controller, bus control and power management with the processor. Its companion 82360SL I/O chip can request a system management interrupt. An SL Enhanced 486 retains system management mode and clock controls but relies on external logic for memory and bus control. On that board, system logic asserts SMI# and watches SMIACT# to recognize entry into the firmware environment. A similar firmware task can therefore involve quite different connections at the processor package.

When the user presses the power button, the standby circuit can enable a sequence of converters, wait for their outputs to settle, enable clocks and finally release reset. On power-down, it must prevent a live circuit from driving an unpowered input through its protection diodes. A bus switch or a high-impedance output state can isolate the two domains. A signal marked high on a logic diagram has little meaning until the receiving chip has a valid supply and a common voltage reference.

## Following energy from the battery

Nickel-cadmium, nickel-metal hydride and lithium-ion packs appeared in portable PCs of this period. Cells in series add their voltages. Equal strings in parallel add available charge capacity. A pack marked 12 V and 3 Ah has a nominal energy of about 36 Wh. The ampere-hour rating alone cannot predict runtime without a voltage and a load.

Suppose the logic and display draw 12 W from converters operating at a combined efficiency of 85 percent. The battery supplies approximately 12 / 0.85 = 14.12 W. About 2.12 W appears as heat in the conversion path. If 32 Wh of the nominal energy is usable under these conditions, runtime is about 2.27 hours. Reducing the display load by 3 W while keeping the same efficiency gives 32 × 0.85 / 9 = 3.02 hours.

As the pack voltage falls, the input current needed for constant output power rises. A 14.12 W load takes 1.18 A at 12 V and 1.41 A at 10 V. Internal resistance causes an additional drop when the disk spins up. A temporary increase of 1 A through 0.25 Ω lowers the terminal voltage by another 0.25 V. A weak pack can therefore trigger a low-voltage event during disk activity and recover much of its terminal voltage when the disk stops.

A fuel gauge can estimate the charge removed by integrating current over time. An average discharge of 1.2 A for fifteen minutes removes 0.30 Ah. To turn that into a useful percentage, the gauge needs an estimate of present full capacity, which changes with age and temperature. A battery controller may report this estimate, current, voltage and temperature over a two-wire System Management Bus (SMBus). Charging control depends on the battery chemistry and on information from the pack. The operating system can display a percentage without controlling the charger directly.

### A step-down converter

A linear regulator supplying 3.3 V at 2 A from 12 V would dissipate (12 − 3.3) × 2 = 17.4 W. Its load uses only 6.6 W. A **buck converter** instead switches the input onto an inductor for part of each cycle and gives the inductor current a return path for the rest.

```text
12 V ---- high-side switch ----+---- inductor ----+---- 3.3 V load
                               |                  |
                        low-side switch        capacitor
                               |                  |
ground ------------------------+------------------+---------------

time             0          0.917 µs             3.33 µs
high side        +----------+                    +----------
                 |          |                    |
              ---+          +--------------------+
inductor voltage |  +8.7 V  |       −3.3 V       |  +8.7 V
inductor current |  rising  |       falling      |  rising
```

*Figure 25.2. A synchronous buck stage uses a second switch for the return path. The current continues through the inductor when the high-side switch opens.*

With the high side on, the inductor sees approximately 12 − 3.3 = 8.7 V. With the low side on, it sees approximately −3.3 V. In steady continuous conduction the average voltage across the inductor is zero. Its current therefore rises as much as it falls in each period. Let D be the duty cycle, the fraction of a period for which the high-side switch conducts.

```text
8.7 × D − 3.3 × (1 − D) = 0
D = 3.3 / 12 = 0.275
```

At 300 kHz the period is 3.33 µs and the high-side interval is about 0.917 µs. A 10 µH inductor has a current rise of 8.7 × 0.917 µs / 10 µH = 0.80 A. Around a 2 A average, the ideal triangular current ranges from about 1.6 to 2.4 A. Whenever the inductor current exceeds the load current, the difference charges the output capacitor. When the current falls below 2 A, the capacitor supplies the difference. The controller adjusts the duty cycle as battery voltage and load change.

A sudden processor wake-up can demand more current before the inductor has time to respond. If the capacitor must supply an extra 1 A for 10 µs and the allowed drop is 0.1 V, the ideal minimum is 1 A × 10 µs / 0.1 V = 100 µF. Real components also have series resistance and inductance. Local bypass capacitors close to the processor handle the fastest edges.

## The flat panel

A liquid crystal display (LCD) has a physical matrix of picture elements. In a typical color notebook panel a backlight supplies white light. Polarizers and a layer of liquid crystal control the amount transmitted through red, green and blue filters. The applied electric field changes the orientation of the liquid crystal and therefore its effect on polarized light.

In a passive-matrix panel, row and column electrodes act directly on the material at their intersections. A selected row gets only a fraction of the frame time. Voltages applied for other rows also influence each intersection, which makes contrast and crosstalk difficult to control. Dual-scan designs address upper and lower halves in parallel, reducing the number of rows each drive section must multiplex.

An active-matrix panel adds a thin-film transistor (TFT) at each subpixel. A row driver turns on a row of transistors. Column drivers apply the desired voltages. When the row signal goes inactive, each transistor disconnects its pixel electrode from the column driver. The cell and its storage capacitor retain the charge until the next refresh.

```text
column voltage ----------------+
                               |
row select -----------------> TFT
                               |
                               +---- storage capacitor ----+
                               |                           |
                               +---- liquid crystal cell --+
                                                           |
                                                    common electrode
```

*Figure 25.3. Simplified electrical model of one TFT subpixel. The storage capacitance helps hold the voltage between row selections.*

An 800 × 600 color panel with one red, green and blue stripe per pixel has 2,400 subpixel columns. At 60 frames per second the upper limit on the time available per row is 1 / (600 × 60) = 27.78 µs. Blanking reduces that time. The column drivers must settle and charge the selected cells within it. The optical response of the liquid crystal can be much slower, causing a moving cursor to leave a visible trail.

![Active-matrix panel with one row and a group of three subpixels selected](https://raw.githubusercontent.com/wiki/drhelius/Geardox/pc-hardware/figures/lcd.svg)

*Figure 25.4. Each group of three stripes contributes one color pixel. Tiny squares represent the transistor switches.*

The display controller can drive a digital panel interface and a separate CRT output. A 640 × 480 image on an 800 × 600 panel can be centered with borders of 80 pixels on each side and 60 lines above and below. Stretching it to fill the panel requires a ratio of 5 to 4 in each direction. Repeating every fourth source pixel makes some columns wider. Filtering across adjacent pixels smooths the steps but softens text.

Many panels of the period use a cold-cathode fluorescent lamp (CCFL). An inverter produces the alternating voltage needed by the lamp from the notebook's DC supply. Lamp brightness, panel bias and the pixel stream follow different paths. Turning off the backlight can save several watts while the display controller continues fetching the same picture. A faint picture visible under strong ambient light is evidence that at least part of the panel drive still works.

## Stopping clocks while the machine runs

A CMOS circuit draws current as its internal nodes charge and discharge. The switching component of power is approximately proportional to the active fraction of the circuitry, its switched capacitance, the square of the supply voltage and the clock frequency. Suppressing clock edges in unused circuitry saves energy even if the supply remains present.

Consider a Pentium system with a PIIX4 peripheral controller. In a configured Stop Grant sequence the processor and chipset cooperate.

```text
power logic      assert STPCLK# ------------------------> release STPCLK#
processor             finish work -> Stop Grant cycle -----> resume work
host clock       continuous clock edges throughout this interval
cache snoops                         still possible
```

*Figure 25.5. Stop Grant preserves a live host bus. A deeper state that stops external clocks requires additional coordination.*

The processor completes the required internal work, drains pending writes and signals agreement with a special bus cycle. It can then suppress internal activity while still observing bus transactions that affect its cache. This matters when another device transfers data into RAM. Simply removing the processor clock while a bus master is active could leave the cache and memory with different views of the same line.

The chipset can also request Stop Grant periodically to limit heat. On PIIX4 the throttle period is about 244 µs. If a selected duty cycle permits useful execution for half the period, a processor-bound loop may take roughly twice as long. A timer or serial clock supplied independently continues at its usual rate. A program that estimates elapsed time by counting loop iterations will drift.

## APM and the firmware conversation

Advanced Power Management (APM) divides work between a BIOS that knows the board and an operating system driver that knows what programs and devices are doing. In real mode the interface uses INT 15h with AH = 53h. The following calls illustrate an APM 1.2 session. Each call checks carry for an error before interpreting the other results.

```text
AX      BX      CX      purpose
5300h   0000h   ----    installation check, expect BX = 504Dh and version in AX
5301h   0000h   ----    connect real-mode driver
530Eh   0000h   0102h   negotiate version 1.2, check returned version
530Ah   0001h   ----    obtain overall power status
530Bh   ----    ----    obtain the next pending event
```

The two signature bytes in BX are the letters P and M. The installation flags in CX also describe the protected-mode interfaces and indicate whether a CPU Idle call that slows the clock must be paired with CPU Busy. A driver can notify the BIOS of idle periods while the rest of the system remains usable.

For the status call, BH reports external power and CL normally gives remaining charge as a percentage. DX encodes a remaining time. If DX = 801Eh, bit 15 selects minutes and the remaining bits give 30. A value of FFFFh means the estimate is unknown. APM 1.2 also allows the driver to ask about individual batteries.

An APM 1.2 driver polls for events at least once per second. Carry set with AH = 80h means the queue is empty. A successful call returning BX = 0002h asks the operating system to prepare for suspend. The driver can notify applications, finish disk writes and quiesce devices. While handling an ordinary request it reports progress at least every five seconds with AX = 5307h, BX = 0001h and CX = 0004h. It can reject that request with CX = 0005h or authorize suspend with CX = 0002h. A critical suspend notification leaves far less room for negotiation.

The BIOS then carries out the board-specific sequence. APM standby is intended for fast recovery. Suspend allows a greater reduction in power and a longer recovery. Those names alone do not describe the electrical state of every rail. On a normal resume event the APM 1.2 interface returns BX = 0003h. A one in CX bit 0 indicates that the PC Card socket lost power. That information will matter when the modem is reexamined.

## Early ACPI and operating system control

The Advanced Configuration and Power Interface (ACPI) gives the operating system a description of the machine and a larger role in selecting power states. Early PC firmware supplies a Root System Description Pointer leading to a Root System Description Table. A Fixed ACPI Description Table identifies the power management register blocks and points to further structures. The Differentiated System Description Table contains device descriptions and methods encoded in ACPI Machine Language (AML). An interpreter in the operating system executes these methods to perform board-specific operations.

A **system control interrupt** (SCI) can report enabled events such as a button press. Status bits record what happened, and separate enable bits determine which events can interrupt. On PIIX4 the power button sets bit 8 of the power management status word after debounce. Software acknowledges that status by writing a one to bit 8. Writing back an entire word just read from this register could also clear unrelated events.

ACPI distinguishes the state of the complete system from the idle state of a processor and the power state of an individual device. A processor can enter an idle C-state while the system remains in S0. A disk controller can enter a lower device D-state while the processor runs.

| System state | What remains available |
| --- | --- |
| S0 | The system is working, with individual components free to idle |
| S1 | Processor and chipset context are retained for rapid return |
| S2 | Processor and cache context must be restored, memory remains powered |
| S3 | RAM retains the operating state, much of the board needs reinitialization |
| S4 | A nonvolatile image permits restoration after main memory power is removed |
| S5 | Soft off, with a new boot required to start work |

A particular notebook may implement only a subset. For S3, the operating system prepares devices, arranges a waking vector and leaves memory in a state the board can preserve. DRAM still needs refresh. Self-refresh lets suitable memory maintain its contents with the external controller largely inactive. The wake logic remains powered so it can observe an enabled event.

The value written to select sleep is specific to the chipset. On PIIX4, bits 12–10 of the control word at power management base + 04h use 001 binary for suspend to RAM. Setting bit 13 starts the transition. These two fields together contribute 2400h to the word. Software obtains the applicable sleep type from the platform description and preserves other required control bits. Writing the number 3 into the type field merely because the desired state is S3 would select the wrong operation.

## PC Cards and a changing bus

The Personal Computer Memory Card International Association (PCMCIA) developed a removable card interface that grew from memory expansion to include modems, network adapters and disk controllers. A traditional 16-bit PC Card uses a 68-contact connector. The socket controller manages power, reset, card detection, address mapping and interrupt routing.

A card can expose **common memory** for its ordinary contents, **attribute memory** for identification and configuration, and an I/O space for device registers. A Card Information Structure (CIS) describes the device using small records called tuples. A configuration tuple can offer several acceptable combinations of I/O ranges and interrupt resources.

```text
card inserted
     |
     v
detect contacts and voltage sense ---> select socket supply, apply reset
                                                     |
                                                     v
host memory window <----------------------- read attribute memory
                                                     |
                                                     v
resource manager -------------------------> choose a configuration
                                                     |
                                                     v
host I/O window and IRQ route ------------> enable the device driver
```

*Figure 25.6. Insertion connects a device electrically before it acquires a usable place in the PC address map.*

A controller compatible with the 82365 family can provide five memory windows and two I/O windows per socket. Suppose an unused 4 KiB region at D0000h is mapped to the beginning of card attribute memory. The host can inspect the identification bytes there, normally using even byte addresses on this interface. For instance, consecutive identification bytes can appear at D0000h, D0002h, and D0004h. A 4 KiB window then exposes 2,048 such bytes. The socket hardware can later map the same host window onto another part of the card. The host address alone does not identify a permanent block of RAM.

Assume the modem advertises an acceptable eight-port range at 2F8h through 2FFh. The controller's first I/O window can use F8h and 02h as the low and high start bytes and FFh and 02h as the stop bytes. The resource manager must also verify that no built-in serial controller already decodes those ports and that an acceptable interrupt is free. Socket Services handles the controller-specific operations. Card Services coordinates allocations among clients.

**CardBus** uses a related connector with a 32-bit PCI-style interface. A bridge can support both the older card protocol and CardBus, detecting the interface and voltage requirements before enabling the socket. A CardBus device can be a bus master. At 33 MHz its four-byte data path has a theoretical rate of about 132 MB/s before arbitration and protocol overhead. Configuration now includes PCI resources and bridge windows. A socket built only for the earlier 16-bit protocol cannot acquire CardBus capability through a driver update.

Return to the machine with the closed lid. After a wake event the power controller restores the required rails and clocks. On return from S3 the firmware must regain access to retained memory without destroying it, then transfer control to the waking vector. The operating system restores device state and checks removable hardware again. Even a socket that still reports a card present could contain a different card. Restoring the previous modem's I/O mapping before establishing its identity could direct writes into an unrelated device. A successful resume preserves the document in memory while rebuilding the parts of the machine that may have changed.

---

[← Network adapters and modems](PC-Hardware-Guide-24) · [Contents](PC-Hardware-Guide) · [Two processors on one board →](PC-Hardware-Guide-26)
