# Application Binary Interface (ABI)

This class introduces the Application Binary Interface (ABI), the interface between an application and the system. To the processor it means the registers and instruction encoding, and to the user it means the register names and usage rules. It then covers how data is stored in memory, how load, add and store instructions work, and the instruction formats they use.

---

## Table of Contents
- [1. Introduction and ABI flow](#1-introduction-and-abi-flow)
- [2. Memory allocation](#2-memory-allocation)
- [3. Load, add and store instructions](#3-load-add-and-store-instructions)
- [4. I, R and S type instructions](#4-i-r-and-s-type-instructions)
- [5. ABI names and usage](#5-abi-names-and-usage)
- [Key Points Learnt](#key-points-learnt)

---

## 1. Introduction and ABI flow

![ABI representation](ABI%20representation.png)

The idea of an interface can be understood with a building. The **building** has details such as bricks and a plumbing system, but its **users** only care about its appearance. The line between them is the **interface**. In the same way, an application (the user) only needs the interface to the system, not the hardware details.

![ABI flow](ABI%20flow.png)

The ABI sits between an application and the hardware, as the layers below show:

```
Application Program (e.g. Email)
        │   uses the API (application programming interface)
        │   e.g. java.text (Java), stdio.h (C), std::array (C++)
        ▼
Standard Libraries
        │   system call
        ▼
══ ABI: Application Binary Interface (System Call Interface) ══
        ▼
Operating System (Linux, Windows 7, macOS)
        │   User & system ISA (RISC-V, ARM, x86)
        ▼
Hardware (RTL → chip layout)
```

- The **API** is used in the source code through libraries.
- The **ABI** is the binary-level system call interface between the application and the operating system.
- Below the OS, the **ISA** connects the software to the hardware, which is implemented in RTL.

---

## 2. Memory allocation

![Little endian memory addressing](little%20endian%20memory%20addressing.png)

A 64-bit value is held in a 64-bit register (`x0` – `x31`, `XLEN` = 64 for RV64) and stored in memory one byte at a time. For example, the 64-bit number `01110010 00011111 01001001 01001100 01011000 10001100 10111101 10111111` is split into 8 bytes, one per memory address. **RISC-V uses the little-endian memory addressing system.**

![Double words](Double%20words.png)

The byte addresses are labelled `m[0]` to `m[7]`:

| Address | Content |
|---------|---------|
| `m[7]` | `01110010` (most significant byte) |
| `m[6]` | `00011111` |
| `m[5]` | `01001001` |
| `m[4]` | `01001100` |
| `m[3]` | `01011000` |
| `m[2]` | `10001100` |
| `m[1]` | `10111101` |
| `m[0]` | `10111111` (least significant byte) |

- The **least significant byte is stored at the lowest address**.
- Each doubleword takes 8 byte addresses: the 1st doubleword is at `m[0]`, the 2nd at `m[8]`, the 3rd at `m[16]` and so on.

---

## 3. Load, add and store instructions

The example uses three instructions on an array `M` of 3 doublewords, with `x23` holding the base address (`x23` contains `0`):

```asm
ld   x8, 16(x23)
add  x8, x24, x8
sd   x8, 8(x23)
```

**Load doubleword (`ld`)**

![Example Array M](Example%20Array%20M.png)

`ld x8, 16(x23)` loads the doubleword at byte addresses 16 – 23 of array `M` into register `x8`.

| Part | Meaning |
|------|---------|
| `ld` | Load doubleword |
| `x8` | Destination register `rd` |
| `16` | Offset `imm` |
| `x23` | Source (base) register `rs1` |

![Array M riscv representation](Array%20M%20riscv%20representation.png)

`ld` is encoded as a 32-bit instruction with the fields `immediate`, `rs1`, `funct3`, `rd` and `opcode`.

**Add (`add`)**

![Add command](Add%20command.png)

`add x8, x24, x8` adds `x24` and `x8` and writes the result to `x8`: `rd` = `x8`, `rs1` = `x24`, `rs2` = `x8`. It is encoded with the fields `funct7`, `rs2`, `rs1`, `funct3`, `rd` and `opcode`.

**Store doubleword (`sd`)**

![Store command](Store%20command.png)

`sd x8, 8(x23)` stores the doubleword in `x8` (the data register `rs2`) at offset `8` from the address in `x23` (`rs1`). Its encoding splits the offset into `imm[11:5]` and `imm[4:0]`.

---

## 4. I, R and S type instructions

![I, R and S type instructions](I%20R%20and%20S%20type%20instructions.png)

The three formats are shown together here. They are part of the **base integer instructions (RV64I)**, and the arrows show which fields of `sd` are constants and which are source registers.

| Type | Example | Fields (bit positions) |
|------|---------|------------------------|
| **I-type** | `ld` | `immediate` [31:20], `rs1` [19:15], `funct3` [14:12], `rd` [11:7], `opcode` [6:0] |
| **R-type** | `add` | `funct7` [31:25], `rs2` [24:20], `rs1` [19:15], `funct3` [14:12], `rd` [11:7], `opcode` [6:0] |
| **S-type** | `sd` | `imm[11:5]` [31:25], `rs2` [24:20], `rs1` [19:15], `funct3` [14:12], `imm[4:0]` [11:7], `opcode` [6:0] |

- **I-type** has a constant and a destination register.
- **R-type** uses only registers.
- **S-type** has a constant and only source registers, with no `rd`.

---

## 5. ABI names and usage

![ABI names and usage](ABI%20names%20and%20usage.png)

Each of the 32 registers has an ABI name and a usage rule, including who saves it: the **caller** (the function making the call) or the **callee** (the function being called).

| Register | ABI name | Usage | Saver |
|----------|----------|-------|-------|
| `x0` | `zero` | Hard-wired zero | – |
| `x1` | `ra` | Return address | Caller |
| `x2` | `sp` | Stack pointer | Callee |
| `x3` | `gp` | Global pointer | – |
| `x4` | `tp` | Thread pointer | – |
| `x5` – `x7` | `t0` – `t2` | Temporaries | Caller |
| `x8` | `s0` / `fp` | Saved register / frame pointer | Callee |
| `x9` | `s1` | Saved register | Callee |
| `x10` – `x11` | `a0` – `a1` | Function arguments / return values | Caller |
| `x12` – `x17` | `a2` – `a7` | Function arguments | Caller |
| `x18` – `x27` | `s2` – `s11` | Saved registers | Callee |
| `x28` – `x31` | `t3` – `t6` | Temporaries | Caller |

---

## Key Points Learnt

1. **The ABI is the interface between an application and the system.** The application uses it (through system calls) without needing the hardware details.
2. **The API is used in source code, while the ABI works at the binary level** between the application and the operating system.
3. **RV64 has 32 registers of 64 bits (`x0` – `x31`).** RISC-V is little-endian, so the least significant byte is stored at the lowest address and each doubleword takes 8 byte addresses.
4. **`ld`, `add` and `sd` load a doubleword, add registers and store a doubleword.**
5. **`ld` is I-type, `add` is R-type and `sd` is S-type** (RV64I base integer instructions).
6. **Every register has an ABI name and usage** (`sp`, `ra`, `a0` – `a7`, `s0` – `s11`, `t0` – `t6`), and each is saved by either the caller or the callee.
