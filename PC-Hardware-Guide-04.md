# 4. Protection, paging, and interrupt delivery

Two programs can use the same numerical address for different data. A third program, the operating system, can inspect both sets of data and still keep them private from each other. The 386 gives software two ways to arrange this. In **protected mode**, the processor checks memory references against rules set by the operating system. **Segmentation** assigns a base, a size, and access rights to each region of a program. **Paging** maps small pieces of the resulting linear address space to physical memory.

The processor must also have somewhere safe to go when a check fails. The machinery for entering an error handler shares much of its design with the machinery for responding to a timer tick or a keystroke. We will follow a memory reference first, then trace the route into a handler and back.

## Where the checks occur

```text
instruction bytes and registers
             |
             v
     effective offset       selected segment register
             |                    | cached base, limit, rights
             +-----------+--------+
                         v
                  segment checks  ----> segment exception
                         |
                  add segment base
                         |
                  linear address
                         |
            +------------+------------+
            |                         |
        paging off                 paging on
            |                         |
            |                translate and check ----> page fault
            |                         |
            +------------+------------+
                         v
                  physical address
```

*Figure 4.1. One data reference. Instruction fetches also pass through segmentation and, when enabled, paging.*

A segment can begin in the middle of a page. A page can contain parts of several segments. The processor first checks that the segment permits the operation and covers all bytes of the operand. If that check fails, a missing page at the proposed destination is immaterial. If the check succeeds and the operand crosses a page boundary, the processor needs two page translations.

## Entering protected mode

Control registers hold settings that govern the processor as a whole. They are named CR0, CR2, CR3, and, on the Pentium, CR4. In CR0, bit 0 is **PE**, protection enable. Bit 31 is **PG**, paging enable. A system can run protected mode with paging off, which is convenient while it builds the page tables. Paging requires PE set.

A **descriptor** is a record holding the base, limit and attributes of a segment or another system object. A **selector** identifies a descriptor in a table. During the transition the processor must change how it interprets its segment registers and the table used to deliver interrupts. The interrupt enable flag, IF, can block ordinary **maskable interrupts**. A **nonmaskable interrupt** (NMI) can still arrive through a separate input.

A typical transition starts with code and a stack that already work in real mode. Firmware or a program taking control of the machine prepares tables in RAM. The **global descriptor table** (GDT) holds descriptors shared by the system. The **interrupt descriptor table** or IDT describes entry points for interruptions. The GDTR and IDTR registers each contain a linear table base and a limit in bytes measured to the last legal byte.

1. Arrange for the required memory to be accessible, including enabling A20 if the new addresses need it. Disable maskable interrupts and arrange for nonmaskable events to be handled safely during the transition.
2. Build the GDT, including descriptors for the code, data, and stack to be used next. Load GDTR with `LGDT`. Prepare a protected-mode IDT and schedule `LIDT` so the change of table format leaves as short a vulnerable interval as possible.
3. Read CR0, set PE while preserving the other defined settings, and write CR0. Follow immediately with a far jump to the new code selector and entry offset.
4. Load the data and stack selectors and establish the stack pointer. Install any remaining system state and interrupt routing before permitting interrupts.

The far jump loads the new code descriptor and starts instruction decoding with its defaults. Instructions immediately before the jump still have to be encoded for the old defaults. A 16-bit far jump can reach a 32-bit code segment if the entry offset fits in 16 bits. A wider entry offset needs the corresponding operand size.

Clearing PE later does not rebuild every cached segment field. A controlled return to real mode first arranges suitable limits and attributes, turns paging off while executing from a safe mapping, then clears PE, reloads CS by a far transfer, and restores the real-mode segments and interrupt table. Software that deliberately retains a large data limit across the transition can reach beyond the normal 64 KiB window with 32-bit offsets. This practice is often called **unreal mode**. Code that reloads segment registers or switches modes can disturb the assumptions on which it depends.

## Reading a selector and a descriptor

The visible part of a protected-mode segment register holds a **selector**. The high 13 bits identify an entry in a table of eight-byte descriptors. The table indicator TI selects the GDT or the current **local descriptor table** (LDT). The low two bits are the requested privilege level, RPL.

```text
 15                                      3  2  1   0
+-----------------------------------------+---+-----+
|               entry index               |TI | RPL |
+-----------------------------------------+---+-----+
                 3                          0    3     = 001Bh

GDTR.base = 00008000h
entry address = 00008000h + 3 x 8 = 00008018h
last byte     = 0000801Fh           GDTR.limit must be at least 001Fh
```

*Figure 4.2. Decoding selector 001Bh. The privilege bits do not contribute to the descriptor address.*

The local table has its own cached base and limit in LDTR, the local descriptor table register. Loading LDTR selects an LDT descriptor in the GDT. This permits different tasks to use the same local selector values with different meanings. Index zero in the GDT is reserved. A null selector can mark DS, ES, FS, or GS as unusable. A reference through such a register faults.

An ordinary code or data descriptor splits its base and limit across several fields. Here is a data descriptor as it appears in memory, lowest address first.

```text
byte number       0   1   2   3   4   5   6   7
byte value       FF  FF  00  00  01  F2  40  00

base             byte 7 | byte 4 | bytes 3,2       00010000h
limit            low nibble of byte 6 | bytes 1,0  0000FFFFh
access           byte 5                            F2h
flags            high nibble of byte 6             4h
```

*Figure 4.3. An upward-growing, writable data segment covering linear addresses 00010000h through 0001FFFFh.*

In F2h, bit 7 marks the segment present. Bits 6 and 5 give descriptor privilege level 3. Bit 4 identifies a code or data descriptor. The low nibble specifies ordinary writable data with the accessed bit initially clear. The processor can write the accessed bit when it loads the descriptor. Tables that appear to be read-only inputs to the processor can therefore cause writes.

The four high bits of byte 6 include two important controls.

- **G**, granularity, selects bytes when clear and 4 KiB units when set. With G set, shift the 20-bit limit left by 12 and fill the low 12 bits with ones. A stored limit of FFFFFh then becomes FFFFFFFFh.
- **D/B** selects default operand and address sizes in code, and the stack pointer width for a stack segment. Set means 32 bits. For an expand-down data segment it also selects the upper bound.

In the example, G is clear. The 40h byte sets D/B, which would select ESP if the descriptor were used for SS. For an ordinary data reference through DS, the instruction gets its address size from the code default and any prefix.

An ordinary segment accepts offsets from zero through its limit. An expand-down segment accepts offsets above the limit through FFFFh or FFFFFFFFh. With a 16-bit upper bound and a limit of EFFFh, offsets F000h through FFFFh provide 4096 bytes of stack space. A word push with SP equal to F000h would attempt to write at EFFEh and cause a stack fault.

Loading a selector fetches and checks the descriptor, then caches its fields inside the processor. A later store to the GDT changes the table in memory. An already loaded DS keeps its cached base and limit until reloaded. This is why a change to an address map can appear to take effect at a far jump or segment load several instructions after the table edit.

## Who may use a segment

Privilege levels run from 0, the most privileged, through 3, the least privileged. The current privilege level **CPL** is reflected in the low two bits of CS. Many operating systems run their kernel at level 0 and applications at level 3.

For ordinary data, compare the larger numerical value of CPL and RPL with the descriptor privilege level **DPL**. The result must be less than or equal to DPL. A level 3 program can load the data descriptor above. It cannot reach a level 0 data segment by setting RPL to zero. A level 0 routine can deliberately use RPL 3 to limit access when checking a selector supplied by an application.

SS has stricter rules. It must name writable data and its RPL and DPL must both equal CPL. Code also has distinct rules. A direct far transfer to ordinary, nonconforming code requires a matching DPL and an RPL numerically less than or equal to CPL. A conforming code segment permits entry from numerically equal or higher CPL values while the caller retains its own privilege. It can hold shared routines without granting callers extra rights.

A **call gate** provides a controlled entry to a procedure at a more privileged level. The gate specifies the destination selector and offset. The caller must pass the gate's privilege check and cannot supply an arbitrary offset inside the privileged procedure. On an inward transition the processor obtains a new stack, saves the old stack information, can copy a specified number of parameter units, and saves the return address. A far return can reverse the transition.

A common **flat** layout gives code and data descriptors base zero and limit FFFFFFFFh. The effective offset then equals the linear address. Descriptor checks still distinguish executable code, writable data, and privilege levels. Paging can supply the fine divisions between programs.

## Translating a 4 KiB page

A **page frame** is a page-sized region of physical memory aligned to its own size. The low 12 bits of a linear address give the byte offset in a 4096-byte page. The high 20 bits select the translation. A complete flat table would need 1,048,576 entries, or 4 MiB at four bytes each. The 386 divides the lookup into two levels so an unused 4 MiB region can be left without a second-level table.

```text
linear address
31                    22 21                    12 11                   0
+-----------------------+------------------------+----------------------+
| directory index       | table index            | byte offset          |
+-----------------------+------------------------+----------------------+
            |                        |                        |
          x 4                      x 4                       unchanged
            |                        |                        |
CR3 base -> + -> directory entry     |                        |
                    table base ----> + -> page table entry    |
                                             frame base ----> + -> byte
```

*Figure 4.4. The two table accesses use physical addresses. They do not recursively require another page translation.*

CR3 supplies the physical base of the 4 KiB page directory. Each directory entry points to a 4 KiB page table containing 1024 page table entries. Each of these points to a frame. In each present entry the high bits give an aligned physical base, leaving the low bits available for status and permissions.

Return to the table update in Chapter 3. DS has base 00010000h and the offset is 201Ch, giving linear address 0001201Ch. Suppose CR3 holds 00100000h and the operating system mapped this page into a frame beginning at 00345000h.

| Step | Calculation | Result |
|---|---|---|
| Directory index | Linear address shifted right by 22 | 0 |
| Directory entry address | 00100000h + 0 × 4 | 00100000h |
| Value read there | Table base plus flags | 00200007h |
| Table index | Bits 21 through 12 | 012h |
| Page table entry address | 00200000h + 012h × 4 | 00200048h |
| Value read there | Frame base plus flags | 00345007h |
| Physical operand address | 00345000h + 01Ch | 0034501Ch |

The low value 007h sets P, R/W, and U/S. The entry is present, permits writes, and permits user access. Both levels grant these rights. For a user write, set the permissions at both levels. To restrict an individual page in a user-writable region, clear the necessary permission in its page table entry. For a region reserved entirely to the supervisor, mark both levels accordingly. Levels 0 through 2 count as supervisor for paging.

![Directory index zero, page index 012h and offset 01Ch resolve to 0034501Ch](https://raw.githubusercontent.com/wiki/drhelius/Geardox/pc-hardware/figures/walk.svg)

*Figure 4.5. The first two addresses locate four-byte entries. The last locates the operand itself.*

On the 386, supervisor writes can pass a page's read-only protection. The 486 adds CR0.WP, which lets the system enforce write protection for supervisor accesses as well. This matters when two tasks share a read-only page until one writes it. With WP enabled, a kernel routine writing on behalf of a task can trigger the same copy-on-write handling as the task itself. These page formats have no separate execute-disable bit.

### Translations have a lifetime

The processor sets the accessed bit A, bit 5, in the entries used for translation. For a write it sets the dirty bit D, bit 6, in the final page entry. In the example the directory entry can become 00200027h and the page entry 00345067h. Software can use the bits to estimate which pages have been used and which may need to be written back to storage.

A **translation lookaside buffer** (TLB) remembers recently used mappings and their permissions. A TLB hit avoids the table walk. A miss can be satisfied by two present entries with no intervention from software. A **page fault** occurs when the translation or requested access cannot be completed under the current page rules.

Changing an entry in RAM does not automatically discard an old TLB translation. On the 386, reloading CR3 discards cached page translations. The 486 adds `INVLPG` to invalidate the translation for a specified linear address. Software also needs to account for cached state when it clears A or D to start a new observation interval. A processor that still remembers a bit as set may have no reason to write it again. In a multiprocessor system each processor using the mapping needs its own invalidation.

Pentiums that support page size extensions can enable CR4.PSE and set PS in an individual directory entry. That entry then supplies a 4 MiB frame directly. The low 22 bits pass through unchanged. Mapping linear addresses 00800000h through 00BFFFFFh to physical 01000000h through 013FFFFFh takes one such entry. The gain is a shorter walk and fewer tables. The cost is a contiguous, aligned frame and one set of permissions for the full 4 MiB.

## From an event to a handler

A **vector** is an eight-bit number selecting an entry in the interrupt table. A hardware interrupt controller supplies a vector in response to an acknowledged maskable interrupt. A software instruction such as `INT 21h` supplies its own. Processor exceptions have assigned vectors. No external acknowledge cycle is needed to discover the vector for a divide error.

In real mode each table entry is a four-byte far pointer, offset first and segment second. With the usual IDTR base of zero, vector 21h begins at 0084h. Bytes 34h 12h 00h F0h select `F000h:1234h`. Ordinary 16-bit entry pushes FLAGS, CS, and the return IP, clears the interrupt enable flag IF and the single-step flag TF for the handler, and loads the destination. `IRET` takes the saved state back in reverse order.

In protected mode the IDT contains eight-byte gates. Vector 21h now selects the entry at IDTR.base + 108h. A 32-bit interrupt or trap gate contains the low and high halves of the handler offset, a code selector, and access information. Type Eh selects a 32-bit interrupt gate and Fh a 32-bit trap gate. An interrupt gate clears IF on entry. A trap gate leaves IF as it was. Both save the old flags and clear the live single-step flag TF.

Gate privilege controls intentional software entry. At CPL 3, `INT 21h` needs a gate accessible at level 3. An external device interrupt or a processor-detected fault can use a level 0 gate while the same application is running. Otherwise a faulty application could prevent the kernel from receiving its faults.

### Changing stacks on entry

The **task state segment** (TSS) is a memory structure selected through the task register TR. A 32-bit TSS contains SS and ESP pairs for entry to levels 0, 1, and 2. `LTR` loads TR from a TSS descriptor in the GDT. Even a system that switches programs entirely in software can use this hardware stack selection.

Assume a level 3 program faults on a write to a present read-only page. Vector 14 (0Eh) selects a 32-bit interrupt gate leading to ordinary level 0 code. The processor takes SS0 and ESP0 from the current TSS, checks the new stack, and builds an **interrupt frame**, the saved values needed for a return plus any error code. The example uses a flat new stack with ESP0 equal to 00009000h.

```text
address          contents of four-byte slot          push order
00009000h        initial top, outside frame
00008FFCh        old SS selector                          1
00008FF8h        old ESP                                  2
00008FF4h        old EFLAGS                               3
00008FF0h        old CS selector                          4
00008FECh        EIP of faulting instruction              5
00008FE8h        page-fault error code 00000007h          6  <-- new ESP
```

*Figure 4.6. Level 3 to level 0 page fault through a 32-bit gate. Only the low 16 bits of each saved selector are needed.*

A same-level entry omits old SS and ESP. An ordinary hardware interrupt also omits the error code. The processor does not push a vector number or a full set of general registers in this frame. Handlers often add these in software. Before a 32-bit `IRET` the handler must undo its own pushes and remove any hardware error code. The return instruction restores EIP, CS, and EFLAGS and, on this outward return, restores the old ESP and SS.

A **task gate** takes another route. It selects a TSS for a hardware task switch. The processor saves execution state in the old TSS and loads the new task, including its page directory and segment state. A nested switch can record the previous task in the backlink and set NT, the nested task flag, so `IRET` can return by switching tasks. A dedicated task for a double fault can provide an independent stack even when the ordinary kernel stack has failed.

## Interpreting exceptions

A **fault** ordinarily saves the address of the instruction to retry. A **trap** reports an event after execution and normally saves the next instruction address. An **abort** signals a condition for which a reliable restart may be impossible. These terms describe restart behavior. The choice of an interrupt gate or a trap gate separately controls IF.

| Vector (decimal) | Name | Typical cause | Hardware error code in protected mode |
|---|---|---|---|
| 0 | #DE | Zero divisor or quotient too large | None |
| 1 | #DB | Single step or hardware breakpoint | None |
| 2 | NMI | Nonmaskable interrupt input | None |
| 3 | #BP | One-byte breakpoint instruction | None |
| 4 | #OF | `INTO` with OF set | None |
| 5 | #BR | `BOUND` outside its bounds | None |
| 6 | #UD | Invalid opcode or prohibited encoding | None |
| 7 | #NM | Numeric unit unavailable to this task | None |
| 8 | #DF | Failure during delivery of certain faults | Zero |
| 9 | Coprocessor segment overrun | Legacy 386 coprocessor operand overrun | None |
| 10 | #TS | Invalid task state during a transition | Selector information |
| 11 | #NP | Required segment or gate absent | Selector information |
| 12 | #SS | Stack segment limit or presence failure | Selector information or zero |
| 13 | #GP | Privilege, type, or other protection failure | Selector information or zero |
| 14 | #PF | Page absent or access denied | Access information |
| 16 | #MF | Numeric error reported internally | None |
| 17 | #AC | Enabled user alignment check on 486 and later | Zero |
| 18 | #MC | Enabled machine check on supporting Pentiums | None |

The 486 adds optional alignment checking for level 3 accesses. With CR0.AM and EFLAGS.AC both set, an ordinary word read at an odd address or a doubleword read at an address not divisible by four can raise #AC. With checking off the hardware can split an unaligned operand into separate transfers.

A selector-related error code uses bits 15 through 3 for a table index. Bit 1 indicates an IDT reference. Otherwise bit 2 distinguishes LDT from GDT. Bit 0 indicates an external origin where applicable. For instance, an error code of 010Ah with bit 1 set directs attention to IDT entry 21h. The low bits have a different meaning from the RPL bits of a selector.

For a page fault, read **CR2** promptly. It holds the faulting linear address, and another page fault can replace it. The basic error-code bits are P in bit 0, W/R in bit 1, and U/S in bit 2. Code 7 means a protection violation on a user write. Code 6 means a nonpresent translation on a user write. Neither code gives the physical frame. A handler can allocate a frame, update the mapping, invalidate any stale translation, and retry the instruction. A doubleword beginning at linear 00012FFEh spans two pages. If the second page is absent, CR2 can point to 00013000h, two bytes beyond the operand's starting address.

On a 486, a second contributory fault during delivery of a contributory fault produces #DF. The contributory group includes #DE, #TS, #NP, #SS, and #GP. A page fault during entry to a contributory fault can be handled in sequence. Reversing the order can produce #DF, as can another page fault during page-fault delivery. An exception after the handler has started executing is a separate matter. Failure to enter the double-fault handler can put the processor into shutdown. A PC board may respond by resetting it. This sequence explains how a single invalid stack descriptor can make a machine appear to restart without an error message.

### Interrupt windows and debugging

IF controls ordinary maskable interrupt acceptance. `CLI` clears it when permitted. When `STI` enables interrupts from a disabled state, the processor defers maskable interrupt recognition through the following instruction. This makes `STI` followed immediately by `HLT` useful for waiting. An already pending interrupt can wake the halted processor without slipping into the gap before the halt. NMI has its own blocking and return rules and ignores IF.

Loading SS with `MOV SS` or `POP SS` also protects the following instruction from interrupts and certain debug events, so software can update the stack pointer. A fault in that following instruction remains possible. `LSS` can load the selector and pointer together.

The debug registers DR0 through DR3 hold four linear breakpoint addresses. DR7 enables the slots and chooses execution, data write, or data read/write conditions. Data watch lengths include one, two, and four bytes, with matching alignment required. DR6 reports which conditions occurred. Pentium debugging extensions can add I/O breakpoints when CR4.DE is enabled.

An instruction breakpoint generally faults before execution. The resume flag RF allows the instruction to run once without immediately taking the same instruction breakpoint. A data write breakpoint generally traps after the write, so the new value is already visible. TF requests a debug trap after a single instruction. The byte CCh, `INT3`, gives software a different way to set a breakpoint by replacing just the first byte of an instruction. Its saved return address points beyond that byte. A debugger restoring the old instruction must adjust that address before continuing.

## Running real-mode software under protection

With PE set, the VM bit in EFLAGS selects **virtual 8086 mode**. Segment values once again give bases by multiplication by 16, with 64 KiB limits. Paging can make address zero refer to a different physical page in each task. Code runs with the restrictions of level 3. A protected-mode monitor receives exceptions through the IDT and can arrange the behavior expected by the program.

On a transition from virtual 8086 mode to a level 0 handler through a 32-bit gate, the processor also saves GS, FS, DS, and ES on the new stack before the old SS and ESP. The handler gains its own protected environment. A privileged 32-bit interrupt return can restore the virtual-mode context, including these segment values.

The **I/O privilege level**, IOPL, occupies EFLAGS bits 13 and 12. In ordinary protected mode a program with CPL numerically greater than IOPL needs individual port permission. In virtual 8086 mode the processor checks the TSS I/O permission bitmap for port transfers regardless of IOPL. Each bit covers one byte port. Zero grants permission and one denies it. Missing bits deny access. A terminating FFh byte inside the TSS limit accommodates checks that read beyond the final bitmap byte.

Port 3F8h uses bit 0 of bitmap byte 7Fh. A word access there also needs bit 1 for 3F9h. With byte FEh, the program can read the first port as a byte and faults on a word read. The monitor can decide what to do before the prohibited transfer reaches the pins.

Interrupt control needs separate handling. With IOPL below 3, ordinary virtual-mode attempts to change IF with `CLI` or `STI` can fault to the monitor. Supporting Pentiums add virtual mode extensions through CR4.VME. A virtual interrupt flag VIF can record the program's interrupt state separately from the real IF. A pending indication VIP lets the monitor regain control when the program tries to enable a waiting virtual interrupt.

## System management mode

Some low-power 386 and 486 models and the Pentium family provide a separate firmware environment called **system management mode** (SMM). A system management interrupt, SMI#, can divert execution even with IF clear. It does not depend on the operating system having a valid gate in its IDT.

On a Pentium, the processor completes the required bus activity, signals entry through SMIACT#, and saves state in system management RAM, or SMRAM. Board logic can use SMIACT# to select memory hidden from ordinary accesses. The default SMBASE is 30000h. State is saved near the top of the region ending at 3FFFFh and execution begins at SMBASE + 8000h, or 38000h. Firmware can relocate the region.

The handler might change a power setting and acknowledge the hardware source. `RSM` restores the saved environment and resumes interrupted work. An ordinary interrupt handler would leave a frame on a program or kernel stack. SMM can consume a measurable interval without leaving such a frame. To account for a pause observed on the bus, the state of SMIACT# can be as useful as the address being transferred.

---

[← Executing x86 instructions](PC-Hardware-Guide-03) · [Contents](PC-Hardware-Guide) · [Inside the 386, 486, and Pentium →](PC-Hardware-Guide-05)
