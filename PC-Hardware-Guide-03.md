# 3. Executing x86 instructions

The name **x86** refers to the instruction set family shared by the processors in this book. Suppose a program has a table of 32-bit measurements and wants to increase the fourth entry by five. One instruction can locate the entry, read it, add five, put the result back, and record whether the sum overflowed. On a 386SX even a well-aligned entry takes two reads and two writes on the processor bus. On a Pentium the same operation can finish entirely inside the chip.

To understand both cases we need a way to describe what the instruction does independently of how long it takes. The **instruction set architecture** specifies the registers a program can use, the meaning of instruction bytes, the rules for addressing memory, and what happens when an operation cannot complete.

## A small working store

The 386 introduced eight 32-bit general-purpose registers to PC software. The 486 and Pentium kept this organization. The shorter names inherited from earlier machines still select parts of the same physical registers.

```text
bit  31                            16 15            8 7             0
     +-------------------------------+---------------+---------------+
EAX  |                               |      AH       |      AL       |
     +-------------------------------+---------------+---------------+
                                     |<------------ AX ------------->|
     |<----------------------------- EAX --------------------------->|
```

*Figure 3.1. Three views of one register. A write to AL replaces just the low eight bits.*

A register name in an instruction tells the processor how many bits to use. For example, a **move** copies a value from a source to a destination. We write the instruction name first, then the destination, then the source. In `MOV AL,35h` the destination is AL and the source is the constant 35h.

If EAX contains 12345678h, AX reads as 5678h, AH as 56h, and AL as 78h. Loading 00h into AH leaves EAX equal to 12340078h. A subsequent 32-bit calculation will include the old high half. In the assembly notation used here, the destination comes first. To promote an unsigned byte to a full doubleword, `MOVZX EAX,AL` copies the byte and fills the remaining bits with zeros. `MOVSX` copies the sign bit into those positions instead. Applied to 80h, the two instructions produce 00000080h and FFFFFF80h respectively.

| Register | Word | Bytes | Uses built into particular instructions |
|---|---|---|---|
| EAX | AX | AH, AL | Accumulator, multiply, divide, port data |
| EBX | BX | BH, BL | Table base for byte translation |
| ECX | CX | CH, CL | Repeat count, loop count, shifts by CL |
| EDX | DX | DH, DL | High part of products and dividends, port number in DX |
| ESI | SI | — | String source index |
| EDI | DI | — | String destination index |
| EBP | BP | — | Stack frame addressing |
| ESP | SP | — | Top of the stack |

Most arithmetic instructions work with any of the eight registers. Some have **implicit operands** fixed by the instruction. For example, `MUL EBX` multiplies unsigned EAX by EBX and writes the 64-bit product into EDX and EAX, high half first in this notation. `DIV EBX` divides that combined dividend by EBX, returning the quotient in EAX and the remainder in EDX. An old value left in EDX can make the quotient too large to fit. This produces the same divide error as a zero divisor.

A **segment** is a region of addresses with a base and a limit. The distance from its base is an **offset**. One such region holds the **stack**, a last-in, first-out store for saved values and return addresses. Three more kinds of state connect a calculation to the rest of the program.

- **CS** selects the code segment and **SS** selects the stack. **DS** and **ES** select data segments. **FS** and **GS** give two more choices for data. Each segment register has a visible 16-bit value and internal state that includes the region's base address and limit.
- **EIP**, the instruction pointer, gives the offset in the current code segment. IP names its low word. Control transfers such as jumps change it.
- **EFLAGS** holds individual status and control bits. Its low word is FLAGS. Some bits report results, others control operations such as interrupt acceptance and single stepping.

## What an addition leaves behind

The arithmetic logic unit (ALU) produces a fixed-width result and several indications about it. At a width of eight bits, FFh plus 01h gives 00h with a carry out of bit 7. Read as signed two's complement numbers, the same operands are −1 and +1. Their signed sum fits perfectly.

**CF** records unsigned carry, or a borrow on subtraction. **OF** records signed overflow. **SF** copies the high bit of the result, and **ZF** reports an all-zero result. The auxiliary carry flag AF concerns the carry or borrow between bits 3 and 4. The parity flag PF reports an even number of one bits in the low byte, even for a 32-bit result.

| Eight-bit addition | Result | CF | OF | SF | ZF |
|---|---|---|---|---|---|
| FFh + 01h | 00h | 1 | 0 | 0 | 1 |
| 7Fh + 01h | 80h | 0 | 1 | 1 | 0 |
| 80h + 80h | 00h | 1 | 1 | 0 | 1 |
| 81h + 01h | 82h | 0 | 0 | 1 | 0 |

`CMP AL,BL` sets flags as if it had subtracted BL from AL and discards the difference. With AL equal to FFh and BL equal to 01h, the difference is FEh. There was no borrow, the result has its sign bit set, and there was no signed overflow. An unsigned branch `JA` takes the jump because CF and ZF are both clear. A signed branch `JL` also takes the jump because SF differs from OF. Both answers are useful. The comparison is 255 against 1 in the first case and −1 against 1 in the second.

Flags can also connect calculations. To add two 64-bit quantities held in pairs of registers, add the low halves with `ADD EAX,EBX` and the high halves with `ADC EDX,ECX`. The latter adds CF as a third input. A `MOV` between the instructions leaves the carry intact. An `XOR` clears it. `INC` and `DEC` preserve CF while updating several other flags.

## From a segment and an offset to a byte

After reset the processor runs in **real-address mode**, usually called real mode. For an ordinary real-mode segment load, it takes the 16-bit value, shifts it left by four bits, and uses that as the base. Offsets select bytes within the segment. The usual limit is FFFFh, inclusive.

A **logical address** is a segment and offset pair. Adding the offset to the segment base yields a **linear address**. The final address used to select memory is the **physical address**. A mechanism called **paging** can translate linear addresses to physical ones in fixed-size blocks. It is off in real mode, so the linear address passes straight through. Pin width and board logic can still affect which device responds.

```text
                   segment     offset
logical address     1234h   :   0056h

base               12340h       1234h times 16
offset           + 00056h
                   ------
linear address     12396h
```

*Figure 3.2. The segment moves the origin in steps of 16 bytes. The offset selects an individual byte.*

Segments overlap. Both `1234h:0056h` and `1239h:0006h` name the same byte. At the top of the range, `FFFFh:FFFFh` gives 10FFEFh, nearly 64 KiB above 1 MiB. The earliest PC address bus could carry only bits 0 through 19. It lost bit 20 of this sum. Later machines provided a compatibility control called the **A20 gate**. With A20 forced low, `FFFFh:0010h` reaches address zero. With A20 passed through, it reaches 100000h. Forcing one address bit low also affects addresses higher up. For example, 300000h aliases 200000h.

An offset calculation can wrap at its own width before the segment base is added. In 16-bit addressing, adding 4 to FFFEh gives offset 0002h. There is a separate check on the whole operand. A word beginning at offset FFFFh would extend past the ordinary segment limit. The processor responds with an **exception**, an internal event that transfers control to a handler. It does not fetch the second byte from offset zero.

### The first fetch after reset

At reset CS reads F000h and EIP contains 0000FFF0h. The internal CS base has a special initial value of FFFF0000h. Their sum is FFFFFFF0h, sixteen bytes below the end of the 32-bit address space. A 386SX presents only 24 address bits and therefore fetches at FFFFF0h. The board must arrange for firmware to answer at the appropriate high address.

A jump replaces the instruction pointer. A **far jump** also reloads the code segment. It is a common first instruction. If its destination is `F000h:E000h`, loading CS establishes the ordinary real-mode base F0000h, and the next fetch comes from FE000h. The visible CS value stayed the same throughout. The hidden base changed. A board can map the same ROM at both locations, making this transition possible with one chip.

## Reading an instruction one field at a time

Machine instructions have variable length. The processor starts at the current instruction boundary and consumes the fields defined by the bytes it has already read. A byte that selects an operation at one boundary can be part of a number at another. The longest permitted instruction on these processors is 15 bytes including prefixes. A prefix is a byte that changes how the processor interprets the instruction that follows.

```text
   optional        operation        optional addressing       optional data
+-----------+   +-------------+   +--------+-----+--------+   +-----------+
| prefixes  |-->| opcode      |-->| ModR/M | SIB | disp.  |-->| immediate |
+-----------+   +-------------+   +--------+-----+--------+   +-----------+

                                bit   7 6   5 4 3   2 1 0
                             ModR/M   mod    reg     r/m
                                SIB   ss    index   base
```

*Figure 3.3. Common instruction fields. The two rows of bit names describe separate bytes. Some opcodes need no addressing byte at all.*

The **opcode** selects a family of operations. Many use a single byte. The escape byte 0Fh introduces a second opcode byte. A **ModR/M** byte can select two registers, or a register and a memory operand. Its three middle bits can also extend the opcode. A **displacement** is a constant used to form an address. An **immediate** is a value supplied by the instruction itself.

Consider our table update in a code segment with 32-bit defaults. The scale-index-base (SIB) byte describes how to combine two registers to form an address. Brackets mean the data is in memory at the enclosed address.

```text
83 44 8B 10 05       ADD DWORD PTR [EBX + ECX*4 + 10h],5

83h                  arithmetic with sign-extended immediate byte
44h   01 000 100     disp8, ADD, scale-index-base byte follows
8Bh   10 001 011     scale by 4, index ECX, base EBX
10h                  displacement of 16 bytes
05h                  immediate value of 5
```

*Figure 3.4. Decoding five bytes into one read, one calculation, and one write.*

Suppose EBX holds 00002000h, the address of a record with a 16-byte header. ECX holds 3, the index of the fourth entry when counting from zero. The effective address is 2000h + 3 × 4 + 10h = 201Ch. With DS based at 10000h, the linear address is 1201Ch. If the four bytes there are FEh FFh FFh FFh, the old value is FFFFFFFEh. Adding 5 leaves 00000003h. The processor writes 03h 00h 00h 00h and sets CF. Storing the least significant byte at the lowest address is the **little-endian** convention.

![A record beginning at 2000h and six entries starting after its 16-byte header](https://raw.githubusercontent.com/wiki/drhelius/Geardox/pc-hardware/figures/operand.svg)

*Figure 3.5. The first entry begins at 2010h. An index of three advances twelve more bytes to the fourth entry.*

This instruction performs a **read-modify-write** operation. Another bus master could intervene between the read and the write. A valid `LOCK` prefix on this memory addition makes the update indivisible to cooperating masters. Arbitrary instructions cannot be locked. A register-only addition with `LOCK` is invalid.

### Building other effective addresses

The two high ModR/M bits select the addressing form. Binary 11 selects a register directly. For memory, 00 normally means no displacement, 01 adds a signed byte, and 10 adds a displacement the width of the address. Special encodings provide a constant address or omit a base register.

| r/m bits | 16-bit addressing | 32-bit addressing |
|---|---|---|
| 000 | BX + SI | EAX |
| 001 | BX + DI | ECX |
| 010 | BP + SI | EDX |
| 011 | BP + DI | EBX |
| 100 | SI | SIB follows |
| 101 | DI | EBP, or disp32 with mod 00 |
| 110 | BP, or disp16 with mod 00 | ESI |
| 111 | BX | EDI |

In the scale-index-base byte, the scale bits select 1, 2, 4, or 8. Index code 100 omits the index. Base code 101 with mod 00 omits the base and requires a 32-bit displacement. These rules explain two peculiarities of 32-bit machine code. ESP can be a base but cannot be an index. A simple `[EBP]` needs an explicit displacement of zero.

A base of BP, EBP, or ESP normally selects SS. Other ordinary data references use DS. In a scaled expression it matters which register occupies the base field. A segment override prefix can select another segment, including FS or GS. `LEA` stops after the effective address calculation. For example, `LEA EAX,[EBX+EBX*4]` computes five times EBX without reading memory or disturbing the arithmetic flags.

### Three independent size choices

Real mode starts with 16-bit operand and address defaults. Protected-mode code can have 16-bit or 32-bit defaults. Prefix 66h selects the other operand size for instructions that offer the choice. Prefix 67h changes the address size. These prefixes apply to one instruction.

| Bytes under 16-bit defaults | Meaning |
|---|---|
| `8B 07` | Load AX from the word at DS and offset BX |
| `66 8B 07` | Load EAX from the doubleword at DS and offset BX |
| `67 8B 07` | Load AX from the word at DS and offset EDI |
| `66 67 8B 07` | Load EAX from the doubleword at DS and offset EDI |

The 67h prefix changes the interpretation of the same three r/m bits. It does not enlarge the segment limit. A third choice, the stack address size, selects SP or ESP for implicit stack operations. It comes from the stack segment. A 32-bit push on a 16-bit stack decrements SP by four.

## Branches, calls, and the stack

Ordinary execution continues at the byte after the instruction. Relative branch displacements use that next address as their origin. For example, `75 FA` at offset 0104h encodes `JNZ` with displacement −6. The next offset is 0106h, so a clear ZF sends execution to 0100h. A set ZF leaves it at 0106h.

The stack stores the most recently pushed value at its top. A push decreases the pointer before storing a value. A pop reads that value and increases the pointer.

A near `CALL` saves the next offset on the stack and branches within the current code segment. A near `RET` takes that offset back. A far call also saves CS and can enter another segment. A far return restores both parts. Consider a real-mode 16-bit near call at 0100h encoded as `E8 0D 00`. It targets 0110h and saves 0103h.

```text
SS = 2000h       SP before CALL = 1000h       SP after CALL = 0FFEh

physical byte          after CALL
21000h                 old top of stack
20FFFh                 01h    high byte of return offset
20FFEh  <-- SS:SP      03h    low byte of return offset
20FFDh                 free for further stack growth
```

*Figure 3.6. The stack grows toward lower addresses. A word on the stack keeps the usual little-endian layout.*

A procedure can push BP and copy SP to BP. BP then gives it a stable reference while further pushes change SP. In this example the old BP is at `[BP]`, the return offset is at `[BP+2]`, and the first word pushed by the caller immediately before the call is at `[BP+4]`. The choice of which registers to preserve and who removes arguments belongs to the calling convention shared by the two pieces of software.

## Moving a block and talking to a port

String instructions perform a small operation and update one or two indexes. `MOVSB` reads a byte from DS using SI and writes it through ES using DI under 16-bit addressing. The direction flag DF selects increasing or decreasing indexes. `CLD` clears DF for forward motion and `STD` sets it for backward motion. A segment override can change the source of `MOVS`. The destination stays in ES.

Add the repeat prefix `REP` and the processor checks the count before the first transfer. After each successful element it advances the indexes by the element size in the selected direction and decrements the count. Address size selects CX, SI, DI or ECX, ESI, EDI. Operand size distinguishes a word movement from a doubleword movement.

For example, start with CX equal to 4, SI equal to 0100h, DI equal to 0200h, and DF clear. After two iterations of `REP MOVSW`, SI is 0104h, DI is 0204h, and CX is 2. An interrupt can occur at that point. The saved instruction address allows the processor to resume the repeat with just two words left. An initial count of zero transfers nothing. Repeated comparisons can also stop on equality or inequality, so the remaining count can reveal where a search ended.

The port instructions use a separate I/O address space. `IN AL,60h` supplies an eight-bit port number inside the instruction. To reach 3F8h, load DX with 03F8h and use `IN AL,DX`. `OUT DX,AL` writes to the selected port. The width of the accumulator operand selects a byte, word, or doubleword transfer. A device can assign different functions to adjacent byte ports, so replacing two byte operations with one word operation requires knowledge of the device.

`REP INSW` reads successive words from the same port in DX into consecutive locations in ES. The memory index changes while the port number remains fixed. For a device ready to deliver a 512-byte block through a 16-bit data register, the count is 256. The processor participates in every word transfer. A direct memory access controller takes a different path to memory, a distinction that becomes visible when we examine bus ownership.

---

[← Reading a clock diagram](PC-Hardware-Guide-02) · [Contents](PC-Hardware-Guide) · [Protection, paging, and interrupt delivery →](PC-Hardware-Guide-04)
