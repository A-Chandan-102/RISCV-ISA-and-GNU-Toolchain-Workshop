# RISCV-ISA-and-GNU-Toolchain-Workshop

Welcome to my day-to-day documentation of my learning journey through the **RISC-V Instruction Set Architecture (ISA)** and **GNU Compiler Toolchain** workshop. This repository holds my class notes, hands-on labs, code, terminal screenshots and the key concepts I pick up along the way.

---

## Introduction

RISC-V is an open-source instruction set architecture (ISA). This workshop starts from the RISC-V ISA and the GNU toolchain, and, as outlined in the Day 1 introduction, is expected to go on towards the RTL, synthesis and physical design of the `picorv32` RISC-V core.

This repository is a running log, so it only contains what I have actually covered so far. It is updated as the workshop moves forward.

**Tools used so far:** `riscv64-unknown-elf-gcc`, `riscv64-unknown-elf-objdump`, `spike` (RISC-V ISA simulator), and the `picorv32` core with its Verilog testbench, on an Ubuntu VM (Oracle VirtualBox).

---

## What I have covered so far

### Day 1: [Day_1](Day_1)
Got the big picture of the journey from a C program to a chip, and the three parts of the workshop. Compiled a sum of 1 to N program with the RISC-V GNU toolchain, disassembled it and stepped through it on `spike`. Learnt how 64-bit signed and unsigned integers are represented (two's complement) and verified the highest and lowest values with C programs.

### Day 2: [Day_2](Day_2)
Learnt the Application Binary Interface (ABI): little-endian memory, the `ld`, `add` and `sd` instructions with their I, R and S type formats, and the register ABI names. In the lab, wrote the sum loop by hand in assembly, called it from C, ran it on `spike`, and then ran it on the `picorv32` CPU using a Verilog testbench and a hex file.

---

## Progress

| Day | Topics | Status |
|-----|--------|--------|
| Day 1 | Intro, toolchain and Spike, signed and unsigned numbers | Done |
| Day 2 | ABI, custom sum1ton algorithm, running on `picorv32` | Done |

---

## Repository structure

```text
RISCV-ISA-and-GNU-Toolchain-Workshop
├── README.md
├── Day_1
│   ├── 1_Introduction to RISCV
│   │   ├── README.md
│   │   ├── Workshop outcome.png
│   │   ├── basic components of riscv code.png
│   │   ├── intro.png
│   │   └── simple stop watch wrt riscv .png
│   ├── 2_Lab for understanding RISCV toolchain and Spike
│   │   ├── README.md
│   │   ├── Riscv compiler sum1ton.png
│   │   ├── Sum of numbers 1 to n.png
│   │   └── using spike.png
│   ├── 3_Integer number representation
│   │   ├── README.md
│   │   ├── Bit representation in RISCV.png
│   │   ├── Range of RISCV64.png
│   │   └── Range of negative numbers.png
│   └── 4_Lab for Signed and unsigned numbers
│       ├── README.md
│       ├── Format specifier.png
│       ├── Highest unsigned int.png
│       ├── Multiply with -1.png
│       └── Signed lowest number.png
└── Day_2
    ├── 1_Application Binary Interface
    │   ├── README.md
    │   ├── ABI flow.png
    │   ├── ABI names and usage.png
    │   ├── ABI representation.png
    │   ├── Add command.png
    │   ├── Array M riscv representation.png
    │   ├── Double words.png
    │   ├── Example Array M.png
    │   ├── I R and S type instructions.png
    │   ├── Store command.png
    │   └── little endian memory addressing.png
    └── 2_Lab for new sum1ton algorithm
        ├── README.md
        ├── 1to9 custom code.png
        ├── Compile and disassembled code.png
        ├── Screenshot 2026-12-15 221447.png
        ├── Sum1ton new algorithm.png
        ├── chmod and hex file.png
        └── picorv32 and testbench.png
```
