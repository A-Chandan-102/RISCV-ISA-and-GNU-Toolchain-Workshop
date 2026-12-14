# Introduction to RISC-V Basic Keywords

This class gives an overview of the complete journey from a high-level application to a chip. It covers how a C program is compiled into RISC-V assembly, the role of system software, the three parts of the workshop (RISC-V ISA, RTL and synthesis of the `picorv32` core, and physical design), and the basic building blocks of RISC-V code: pseudo instructions, the base integer and extension instruction sets, the ABI, and the stack pointer.

---

## Table of Contents
- [1. Introduction – the big picture](#1-introduction--the-big-picture)
- [2. From Apps to Hardware](#2-from-apps-to-hardware)
- [3. Workshop outcome – the three parts](#3-workshop-outcome--the-three-parts)
- [4. Basic components of RISC-V code](#4-basic-components-of-risc-v-code)
- [Key Points Learnt](#key-points-learnt)

---

## 1. Introduction – the big picture

![Introduction](intro.png)

The first slide shows the complete flow the workshop will cover, from a C program all the way down to a chip layout.

| Stage | What the slide shows |
|-------|----------------------|
| **C program** | `swap.c`, a simple function that swaps two adjacent elements of an array |
| **RISC-V architecture** | The disassembled output of the compiled program (`swap.o`) |
| **Implementation** | The RTL of the `picorv32` CPU core, a RISC-V core written in Verilog |
| **Layout (qflow)** | The physical layout of the implemented core, produced with the open-source `qflow` flow |

**C source (`swap.c`)**
```c
#include <stdio.h>
swap (size_t my[], size_t s)
{
    size_t temp;
    temp = my[s];
    my[s] = my[s+1];
    my[s+1] = temp;
}
```

**Command used to disassemble the object file**
```bash
cat swap.c
riscv64-unknown-elf-objdump -d swap.o
```
The output reports `file format elf64-littleriscv`, i.e. a 64-bit little-endian RISC-V ELF object.

**Start of the disassembly of `<swap>`** (address, machine code, instruction)
```
 1:  7179     addi  sp,sp,-48
 3:  f422     sd    s0,40(sp)
 5:  1800     addi  s0,sp,48
 7:  fca43c23 sd    a0,-40(s0)
 b:  fcb43823 sd    a1,-48(s0)
 f:  fd043783 ld    a5,-48(s0)
13:  078e     slli  a5,a5,0x3
...
```

**`picorv32` RTL (parameters visible on the slide)**
`ENABLE_COUNTERS`, `ENABLE_COUNTERS64`, `ENABLE_REGS_...`, `LATCHED_MEM_RDATA`, `TWO_STAGE_SHIFT`, `BARREL_SHIFTER`, `TWO_CYCLE_COMPARE`, `TWO_CYCLE_ALU`, `COMPRESSED_ISA`, `CATCH_MISALIGN`, `CATCH_ILLINSN`

The slide also shows the instruction-decode logic, where the core recognises opcodes such as `instr_lui`, `instr_auipc`, `instr_jal` and `instr_jalr` from `mem_rdata_latched[6:0]`.

---

## 2. From Apps to Hardware

![Stopwatch app to hardware](simple%20stop%20watch%20wrt%20riscv%20.png)

This slide uses a **stopwatch app** as an example to show how a high-level application eventually runs on hardware.

**Flow**
```
Application (Stopwatch app)
        │  written as a 'C' function
        ▼
System Software (OS)  ── Apple / Windows 7 / Linux
        │
        ▼
Compiler  ──►  Instr1, Instr2, ...  ──►  *.exe file
        │
        ▼
Compiler and assembler output:
a RISC-V assembly language program
        │
        ▼
Hardware (chip layout)
```

**Role of system software (the OS)**
- Handles IO operations
- Allocates memory
- Performs low-level system functions

**Compiler input:** a C function for the stopwatch. It keeps `hour`, `minute` and `second` counters and loops forever:
1. Clears the screen with `system("clear")`.
2. Prints the time in `HH : MM : SS` format.
3. Flushes the output buffer with `fflush(stdout)`.
4. Increments `second` and rolls over at 60 to `minute`, and at 60 to `hour`. `hour` resets at 24.
5. Waits one second with `sleep(1)`.

**Compiler output:** a RISC-V assembly program for `<main>`. Instructions seen on the slide include `addi`, `sd`, `lui`, `mv`, `auipc`, `jalr` and `li`.

---

## 3. Workshop outcome – the three parts

![Workshop outcome](Workshop%20outcome.png)

The assembler converts an assembly instruction such as `add x6, x10, x6` into binary. The workshop is split into three parts that follow this path to silicon.

| Part | Topic | Description |
|------|-------|-------------|
| **Part 1** | RISC-V Instruction Set Architecture | The "architecture" of the computer, i.e. the abstract instructions the hardware must understand |
| **Part 2** | RTL and Synthesis of the RISC-V based CPU core – `picorv32` | RTL describes hardware that understands instructions like `add x6, x10, x6`. Synthesis turns it into a gate-level netlist |
| **Part 3** | Physical design – implementation of `picorv32` | The synthesized netlist is turned into a physical layout (floorplan, placement, routing) |

**Details from the slide**
- The synthesized netlist shown is built from standard cells such as `INVX1`, `NAND2X1`, `NOR2X1`, `OAI21X1`, `AOI21X1` and `DFFPOSX1` (D flip-flop).
- The physical design view shows a layout with I/O pins (`Din`, `Dout1`–`Dout4`) and a decap cell (`DECAP1`).

---

## 4. Basic components of RISC-V code

![Basic components of RISC-V code](basic%20components%20of%20riscv%20code.png)

The lecture starts from the basics, using a **floating-point addition** program as the example. Its assembly listing is used to introduce the topics the course will cover.

| Topic | Notes |
|-------|-------|
| **Pseudo instructions** | Convenient assembly shorthand that maps onto real instructions, e.g. `mv`, `li`, `ret` |
| **Base integer instructions – RV64I** | The core 64-bit integer instruction set, e.g. `addi`, `lui`, `auipc`, `ld`, `sd`, `jalr` |
| **Multiply extension – RV64M** | Integer multiply and divide instructions |
| **Single and double precision floating-point extension – RV64F & RV64D** | Floating-point instructions, e.g. `flw`, `fld`, `fsd`, `fadd.s`, `fmul.s`, `fdiv.s`, `fcvt.d.s`, `fmv.x.d` |
| **Application Binary Interface (ABI)** | Rules for how registers and function calls are used between compiled code and the system |
| **Memory allocation and stack pointer** | How memory is allocated and how `sp` is adjusted, e.g. `addi sp,sp,-32` at function entry and `addi sp,sp,32` before `ret` |

**Instructions seen in the listings**

| Instruction | Meaning (brief) |
|-------------|-----------------|
| `lui` | Load upper immediate |
| `auipc` | Add upper immediate to PC |
| `addi` | Add immediate |
| `mv` | Move register (pseudo instruction) |
| `li` | Load immediate (pseudo instruction) |
| `ld` / `sd` | Load / store doubleword |
| `lw` / `flw` / `fld` / `fsd` | Load word / floating-point load and store |
| `jalr` | Jump and link register |
| `ret` | Return from function (pseudo instruction) |
| `fadd.s`, `fmul.s`, `fdiv.s` | Single-precision floating-point add / multiply / divide |
| `fcvt.d.s` | Convert single to double precision |
| `fmv.x.d` | Move floating-point register to an integer register |

---

## Key Points Learnt

1. **Apps → hardware pipeline:** an application written in C is compiled into assembly, assembled into binary machine code, and executed by hardware that implements an instruction set.
2. **The OS (system software) sits between the application and the hardware.** It handles IO, memory allocation and low-level system functions.
3. **The ISA is the "architecture" of the computer.** It is the contract between software and hardware. RISC-V is an open-source ISA.
4. **The workshop has three parts:** (1) RISC-V ISA, (2) RTL and synthesis of the `picorv32` core, (3) physical design of `picorv32`.
5. **RTL is a hardware description** of a circuit that understands instructions. **Synthesis** converts it into a gate-level netlist of standard cells. **Physical design** converts the netlist into a layout.
6. **The GNU RISC-V toolchain** lets us compile C code (`riscv64-unknown-elf-gcc`) and inspect the result with `riscv64-unknown-elf-objdump -d`.
7. **RV64I is the base integer instruction set.** The M, F and D extensions add multiply/divide and single/double-precision floating point.
8. **Pseudo instructions** such as `mv`, `li` and `ret` make assembly easier to write. They map onto real base instructions.
9. **The ABI** defines how registers and function calls are used. It is the link between compiled code and the system.
10. **The stack pointer (`sp`)** is adjusted on function entry and exit (e.g. `addi sp,sp,-48`) to allocate and free stack memory.
