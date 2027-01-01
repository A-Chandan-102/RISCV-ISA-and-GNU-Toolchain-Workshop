# RISCV-ISA-and-GNU-Toolchain-Workshop

Welcome to my day-to-day documentation of my learning journey through the **RISC-V Instruction Set Architecture (ISA)** and **GNU Compiler Toolchain** workshop. This repository holds my class notes, hands-on labs, code, screenshots and the key concepts I pick up along the way.

---

## Introduction

RISC-V is an open-source instruction set architecture (ISA). This workshop starts from the RISC-V ISA and the GNU toolchain, and, as outlined in the Day 1 introduction, is expected to go on towards the RTL, synthesis and physical design of the `picorv32` RISC-V core.

This repository is a running log, so it only contains what I have actually covered so far. It is updated as the workshop moves forward.

**Tools used so far:** `riscv64-unknown-elf-gcc`, `riscv64-unknown-elf-objdump`, `spike` (RISC-V ISA simulator), the `picorv32` core with its Verilog testbench (on an Ubuntu VM in Oracle VirtualBox), and, from Day 3, **TL-Verilog on the online [Makerchip](https://www.makerchip.com/) IDE**.

> From Day 3 onwards all labs are done in Makerchip, and the lab code carries my name and roll number stamp. See the [Day 3 README](Day_3/README.md) for an example.

---

## What I have covered so far

### Day 1: [Day_1](Day_1)
Got the big picture of the journey from a C program to a chip, and the three parts of the workshop. Compiled a sum of 1 to N program with the RISC-V GNU toolchain, disassembled it and stepped through it on `spike`. Learnt how 64-bit signed and unsigned integers are represented (two's complement) and verified the highest and lowest values with C programs.

### Day 2: [Day_2](Day_2)
Learnt the Application Binary Interface (ABI): little-endian memory, the `ld`, `add` and `sd` instructions with their I, R and S type formats, and the register ABI names. In the lab, wrote the sum loop by hand in assembly, called it from C, ran it on `spike`, and then ran it on the `picorv32` CPU using a Verilog testbench and a hex file.

### Day 3: [Day_3](Day_3)
Moved to TL-Verilog on Makerchip. Covered combinational logic (gates, adders, muxes, a combinational calculator), then sequential logic (counter, Fibonacci series, sequential calculator). Went on to pipelining and retiming with the Pythagoras example, identifiers and error conditions, a 2-cycle calculator, validity and clock gating (calculator with validity and with single-value memory), and finally hierarchy using Conway's Game of Life.

### Day 4: [Day_4](Day_4)
Started building a simple single-cycle RISC-V CPU (RV32I) in TL-Verilog, beginning with its micro-architecture and block diagram. Implemented the next PC, instruction fetch and instruction decode (types, immediates, fields and individual instructions), then the register file read and write, the ALU for `ADD` and `ADDI`, and the branch instructions. Ended with a testbench that checks the "sum of 1 to 9" program.

---

## Progress

| Day | Topics | Status |
|-----|--------|--------|
| Day 1 | Intro, toolchain and Spike, signed and unsigned numbers | Done |
| Day 2 | ABI, custom sum1ton algorithm, running on `picorv32` | Done |
| Day 3 | Makerchip, combinational, sequential and pipelined logic, validity, hierarchy | Done |
| Day 4 | RISC-V micro-architecture, PC, fetch, decode, register file, ALU, branches, testbench | Done |

---

## Repository structure

Every file and folder below is a link.

<pre>
RISCV-ISA-and-GNU-Toolchain-Workshop
├── <a href="Day_1">Day_1/</a>
│   ├── <a href="Day_1/1_Introduction%20to%20RISCV">1_Introduction to RISCV/</a>
│   │   ├── <a href="Day_1/1_Introduction%20to%20RISCV/basic%20components%20of%20riscv%20code.png">basic components of riscv code.png</a>
│   │   ├── <a href="Day_1/1_Introduction%20to%20RISCV/intro.png">intro.png</a>
│   │   ├── <a href="Day_1/1_Introduction%20to%20RISCV/README.md">README.md</a>
│   │   ├── <a href="Day_1/1_Introduction%20to%20RISCV/simple%20stop%20watch%20wrt%20riscv%20.png">simple stop watch wrt riscv .png</a>
│   │   └── <a href="Day_1/1_Introduction%20to%20RISCV/Workshop%20outcome.png">Workshop outcome.png</a>
│   ├── <a href="Day_1/2_Lab%20for%20understanding%20RISCV%20toolchain%20and%20Spike">2_Lab for understanding RISCV toolchain and Spike/</a>
│   │   ├── <a href="Day_1/2_Lab%20for%20understanding%20RISCV%20toolchain%20and%20Spike/README.md">README.md</a>
│   │   ├── <a href="Day_1/2_Lab%20for%20understanding%20RISCV%20toolchain%20and%20Spike/Riscv%20compiler%20sum1ton.png">Riscv compiler sum1ton.png</a>
│   │   ├── <a href="Day_1/2_Lab%20for%20understanding%20RISCV%20toolchain%20and%20Spike/Sum%20of%20numbers%201%20to%20n.png">Sum of numbers 1 to n.png</a>
│   │   └── <a href="Day_1/2_Lab%20for%20understanding%20RISCV%20toolchain%20and%20Spike/using%20spike.png">using spike.png</a>
│   ├── <a href="Day_1/3_Integer%20number%20representation">3_Integer number representation/</a>
│   │   ├── <a href="Day_1/3_Integer%20number%20representation/Bit%20representation%20in%20RISCV.png">Bit representation in RISCV.png</a>
│   │   ├── <a href="Day_1/3_Integer%20number%20representation/Range%20of%20negative%20numbers.png">Range of negative numbers.png</a>
│   │   ├── <a href="Day_1/3_Integer%20number%20representation/Range%20of%20RISCV64.png">Range of RISCV64.png</a>
│   │   └── <a href="Day_1/3_Integer%20number%20representation/README.md">README.md</a>
│   └── <a href="Day_1/4_Lab%20for%20Signed%20and%20unsigned%20numbers">4_Lab for Signed and unsigned numbers/</a>
│       ├── <a href="Day_1/4_Lab%20for%20Signed%20and%20unsigned%20numbers/Format%20specifier.png">Format specifier.png</a>
│       ├── <a href="Day_1/4_Lab%20for%20Signed%20and%20unsigned%20numbers/Highest%20unsigned%20int.png">Highest unsigned int.png</a>
│       ├── <a href="Day_1/4_Lab%20for%20Signed%20and%20unsigned%20numbers/Multiply%20with%20-1.png">Multiply with -1.png</a>
│       ├── <a href="Day_1/4_Lab%20for%20Signed%20and%20unsigned%20numbers/README.md">README.md</a>
│       └── <a href="Day_1/4_Lab%20for%20Signed%20and%20unsigned%20numbers/Signed%20lowest%20number.png">Signed lowest number.png</a>
├── <a href="Day_2">Day_2/</a>
│   ├── <a href="Day_2/1_Application%20Binary%20Interface">1_Application Binary Interface/</a>
│   │   ├── <a href="Day_2/1_Application%20Binary%20Interface/ABI%20flow.png">ABI flow.png</a>
│   │   ├── <a href="Day_2/1_Application%20Binary%20Interface/ABI%20names%20and%20usage.png">ABI names and usage.png</a>
│   │   ├── <a href="Day_2/1_Application%20Binary%20Interface/ABI%20representation.png">ABI representation.png</a>
│   │   ├── <a href="Day_2/1_Application%20Binary%20Interface/Add%20command.png">Add command.png</a>
│   │   ├── <a href="Day_2/1_Application%20Binary%20Interface/Array%20M%20riscv%20representation.png">Array M riscv representation.png</a>
│   │   ├── <a href="Day_2/1_Application%20Binary%20Interface/Double%20words.png">Double words.png</a>
│   │   ├── <a href="Day_2/1_Application%20Binary%20Interface/Example%20Array%20M.png">Example Array M.png</a>
│   │   ├── <a href="Day_2/1_Application%20Binary%20Interface/I%20R%20and%20S%20type%20instructions.png">I R and S type instructions.png</a>
│   │   ├── <a href="Day_2/1_Application%20Binary%20Interface/little%20endian%20memory%20addressing.png">little endian memory addressing.png</a>
│   │   ├── <a href="Day_2/1_Application%20Binary%20Interface/README.md">README.md</a>
│   │   └── <a href="Day_2/1_Application%20Binary%20Interface/Store%20command.png">Store command.png</a>
│   └── <a href="Day_2/2_Lab%20for%20new%20sum1ton%20algorithm">2_Lab for new sum1ton algorithm/</a>
│       ├── <a href="Day_2/2_Lab%20for%20new%20sum1ton%20algorithm/1to9%20custom%20code.png">1to9 custom code.png</a>
│       ├── <a href="Day_2/2_Lab%20for%20new%20sum1ton%20algorithm/chmod%20and%20hex%20file.png">chmod and hex file.png</a>
│       ├── <a href="Day_2/2_Lab%20for%20new%20sum1ton%20algorithm/Compile%20and%20disassembled%20code.png">Compile and disassembled code.png</a>
│       ├── <a href="Day_2/2_Lab%20for%20new%20sum1ton%20algorithm/picorv32%20and%20testbench.png">picorv32 and testbench.png</a>
│       ├── <a href="Day_2/2_Lab%20for%20new%20sum1ton%20algorithm/README.md">README.md</a>
│       ├── <a href="Day_2/2_Lab%20for%20new%20sum1ton%20algorithm/Screenshot%202026-12-15%20221447.png">Screenshot 2026-12-15 221447.png</a>
│       └── <a href="Day_2/2_Lab%20for%20new%20sum1ton%20algorithm/Sum1ton%20new%20algorithm.png">Sum1ton new algorithm.png</a>
├── <a href="Day_3">Day_3/</a>
│   ├── <a href="Day_3/1_Intro%20to%20makerchip%20and%20Combinational%20logic">1_Intro to makerchip and Combinational logic/</a>
│   │   ├── <a href="Day_3/1_Intro%20to%20makerchip%20and%20Combinational%20logic/Boolean%20operators.png">Boolean operators.png</a>
│   │   ├── <a href="Day_3/1_Intro%20to%20makerchip%20and%20Combinational%20logic/Full%20adder.png">Full adder.png</a>
│   │   ├── <a href="Day_3/1_Intro%20to%20makerchip%20and%20Combinational%20logic/Intro%20to%20makerchip.png">Intro to makerchip.png</a>
│   │   ├── <a href="Day_3/1_Intro%20to%20makerchip%20and%20Combinational%20logic/Labs_Combinational%20Calculator.png">Labs_Combinational Calculator.png</a>
│   │   ├── <a href="Day_3/1_Intro%20to%20makerchip%20and%20Combinational%20logic/Labs_makerchip1.png">Labs_makerchip1.png</a>
│   │   ├── <a href="Day_3/1_Intro%20to%20makerchip%20and%20Combinational%20logic/Mux.png">Mux.png</a>
│   │   ├── <a href="Day_3/1_Intro%20to%20makerchip%20and%20Combinational%20logic/Opened%20github.png">Opened github.png</a>
│   │   └── <a href="Day_3/1_Intro%20to%20makerchip%20and%20Combinational%20logic/README.md">README.md</a>
│   ├── <a href="Day_3/2_Sequential%20Logic">2_Sequential Logic/</a>
│   │   ├── <a href="Day_3/2_Sequential%20Logic/Fibonacci%20series.png">Fibonacci series.png</a>
│   │   ├── <a href="Day_3/2_Sequential%20Logic/lab%20fib%20and%20counter.png">lab fib and counter.png</a>
│   │   ├── <a href="Day_3/2_Sequential%20Logic/Lab%20fibonaaci%20and%20counter.png">Lab fibonaaci and counter.png</a>
│   │   ├── <a href="Day_3/2_Sequential%20Logic/Lab%20Seq%20Calc.png">Lab Seq Calc.png</a>
│   │   ├── <a href="Day_3/2_Sequential%20Logic/README.md">README.md</a>
│   │   ├── <a href="Day_3/2_Sequential%20Logic/Sequential%20calculator.png">Sequential calculator.png</a>
│   │   ├── <a href="Day_3/2_Sequential%20Logic/Sequential%20logic.png">Sequential logic.png</a>
│   │   └── <a href="Day_3/2_Sequential%20Logic/Verilog%20syntax.png">Verilog syntax.png</a>
│   ├── <a href="Day_3/3_Pipeline%20logic">3_Pipeline logic/</a>
│   │   ├── <a href="Day_3/3_Pipeline%20logic/Comparision.png">Comparision.png</a>
│   │   ├── <a href="Day_3/3_Pipeline%20logic/Frequency%20changes.png">Frequency changes.png</a>
│   │   ├── <a href="Day_3/3_Pipeline%20logic/Implying%20flipflops%20and%20feedback.png">Implying flipflops and feedback.png</a>
│   │   ├── <a href="Day_3/3_Pipeline%20logic/Non%20pipelined.png">Non pipelined.png</a>
│   │   ├── <a href="Day_3/3_Pipeline%20logic/Pipelined.png">Pipelined.png</a>
│   │   ├── <a href="Day_3/3_Pipeline%20logic/README.md">README.md</a>
│   │   ├── <a href="Day_3/3_Pipeline%20logic/Retiming.png">Retiming.png</a>
│   │   └── <a href="Day_3/3_Pipeline%20logic/Simple%20pipeling.png">Simple pipeling.png</a>
│   ├── <a href="Day_3/4_Pipelineing%20Problems">4_Pipelineing Problems/</a>
│   │   ├── <a href="Day_3/4_Pipelineing%20Problems/Counter%20and%20calculator%20in%20pipeline.png">Counter and calculator in pipeline.png</a>
│   │   ├── <a href="Day_3/4_Pipelineing%20Problems/Error%20condition%20assignment.png">Error condition assignment.png</a>
│   │   ├── <a href="Day_3/4_Pipelineing%20Problems/Exercise%202.png">Exercise 2.png</a>
│   │   ├── <a href="Day_3/4_Pipelineing%20Problems/Exercise1.png">Exercise1.png</a>
│   │   ├── <a href="Day_3/4_Pipelineing%20Problems/exercise2.png">exercise2.png</a>
│   │   ├── <a href="Day_3/4_Pipelineing%20Problems/Identifiers%20in%20TL-verilog.png">Identifiers in TL-verilog.png</a>
│   │   ├── <a href="Day_3/4_Pipelineing%20Problems/Lab%20pipeline%20assignment.png">Lab pipeline assignment.png</a>
│   │   └── <a href="Day_3/4_Pipelineing%20Problems/README.md">README.md</a>
│   ├── <a href="Day_3/5_Hierarchy">5_Hierarchy/</a>
│   │   └── <a href="Day_3/5_Hierarchy/README.md">README.md</a>
│   ├── <a href="Day_3/5_Validity">5_Validity/</a>
│   │   ├── <a href="Day_3/5_Validity/Clock%20gating.png">Clock gating.png</a>
│   │   ├── <a href="Day_3/5_Validity/Distance%20accumilator%20code%20and%20graph.png">Distance accumilator code and graph.png</a>
│   │   ├── <a href="Day_3/5_Validity/Distance%20accumilator.png">Distance accumilator.png</a>
│   │   ├── <a href="Day_3/5_Validity/lab%20calculator%20with%20memory%20waveform%20and%20code.png">lab calculator with memory waveform and code.png</a>
│   │   ├── <a href="Day_3/5_Validity/Lab%20calculator%20with%20memory.png">Lab calculator with memory.png</a>
│   │   ├── <a href="Day_3/5_Validity/lab%20Calculator%20with%20validity%20code%20and%20waveform.png">lab Calculator with validity code and waveform.png</a>
│   │   ├── <a href="Day_3/5_Validity/Lab%20Calculator%20with%20validity.png">Lab Calculator with validity.png</a>
│   │   ├── <a href="Day_3/5_Validity/README.md">README.md</a>
│   │   └── <a href="Day_3/5_Validity/Validity.png">Validity.png</a>
│   ├── <a href="Day_3/6_Hierarchy">6_Hierarchy/</a>
│   │   ├── <a href="Day_3/6_Hierarchy/Hierarchy%20using%20conways%20game%20of%20life.png">Hierarchy using conways game of life.png</a>
│   │   ├── <a href="Day_3/6_Hierarchy/Lab%20Hierarchy%20waveform%20and%20diagram.png">Lab Hierarchy waveform and diagram.png</a>
│   │   ├── <a href="Day_3/6_Hierarchy/Lab%20Hierarchy.png">Lab Hierarchy.png</a>
│   │   └── <a href="Day_3/6_Hierarchy/README.md">README.md</a>
│   ├── <a href="Day_3/Name%20and%20roll%20number%20stamp%20example.png">Name and roll number stamp example.png</a>
│   └── <a href="Day_3/README.md">README.md</a>
├── <a href="Day_4">Day_4/</a>
│   ├── <a href="Day_4/1_Introductory%20session%20to%20RISC-V%20Micro-architecture">1_Introductory session to RISC-V Micro-architecture/</a>
│   │   ├── <a href="Day_4/1_Introductory%20session%20to%20RISC-V%20Micro-architecture/architecture%20of%20RISCV.png">architecture of RISCV.png</a>
│   │   ├── <a href="Day_4/1_Introductory%20session%20to%20RISC-V%20Micro-architecture/README.md">README.md</a>
│   │   ├── <a href="Day_4/1_Introductory%20session%20to%20RISC-V%20Micro-architecture/Sample%20code%20block%20diagram.png">Sample code block diagram.png</a>
│   │   ├── <a href="Day_4/1_Introductory%20session%20to%20RISC-V%20Micro-architecture/Screenshot%202026-12-31%20110438.png">Screenshot 2026-12-31 110438.png</a>
│   │   ├── <a href="Day_4/1_Introductory%20session%20to%20RISC-V%20Micro-architecture/Standard%20stucture.png">Standard stucture.png</a>
│   │   └── <a href="Day_4/1_Introductory%20session%20to%20RISC-V%20Micro-architecture/Starting%20point%20code.png">Starting point code.png</a>
│   ├── <a href="Day_4/2_%20PC%2C%20Fetch%20and%20Decode">2_ PC, Fetch and Decode/</a>
│   │   ├── <a href="Day_4/2_%20PC%2C%20Fetch%20and%20Decode/Lab1%20PC%20ans.png">Lab1 PC ans.png</a>
│   │   ├── <a href="Day_4/2_%20PC%2C%20Fetch%20and%20Decode/Lab1%20PC%20ques.png">Lab1 PC ques.png</a>
│   │   ├── <a href="Day_4/2_%20PC%2C%20Fetch%20and%20Decode/Lab2%20Fetch%20ans.png">Lab2 Fetch ans.png</a>
│   │   ├── <a href="Day_4/2_%20PC%2C%20Fetch%20and%20Decode/Lab2%20fetch1%20ques.png">Lab2 fetch1 ques.png</a>
│   │   ├── <a href="Day_4/2_%20PC%2C%20Fetch%20and%20Decode/Lab2%20fetch2%20ques.png">Lab2 fetch2 ques.png</a>
│   │   ├── <a href="Day_4/2_%20PC%2C%20Fetch%20and%20Decode/Lab3%20Instruction%20Decode%20ans.png">Lab3 Instruction Decode ans.png</a>
│   │   ├── <a href="Day_4/2_%20PC%2C%20Fetch%20and%20Decode/Lab3%20Instruction%20Decode.png">Lab3 Instruction Decode.png</a>
│   │   ├── <a href="Day_4/2_%20PC%2C%20Fetch%20and%20Decode/Lab4%20Immediate%20decode%20ans.png">Lab4 Immediate decode ans.png</a>
│   │   ├── <a href="Day_4/2_%20PC%2C%20Fetch%20and%20Decode/Lab4%20Immediate%20decode.png">Lab4 Immediate decode.png</a>
│   │   ├── <a href="Day_4/2_%20PC%2C%20Fetch%20and%20Decode/Lab5%20Other%20instruction%20decode%20ans.png">Lab5 Other instruction decode ans.png</a>
│   │   ├── <a href="Day_4/2_%20PC%2C%20Fetch%20and%20Decode/Lab5%20Other%20instruction%20decode.png">Lab5 Other instruction decode.png</a>
│   │   ├── <a href="Day_4/2_%20PC%2C%20Fetch%20and%20Decode/Lab6%20Field%20decode%20ans.png">Lab6 Field decode ans.png</a>
│   │   ├── <a href="Day_4/2_%20PC%2C%20Fetch%20and%20Decode/Lab6%20Field%20decode.png">Lab6 Field decode.png</a>
│   │   ├── <a href="Day_4/2_%20PC%2C%20Fetch%20and%20Decode/Lab7%20Decode%20induvisual%20instructions%20ans.png">Lab7 Decode induvisual instructions ans.png</a>
│   │   ├── <a href="Day_4/2_%20PC%2C%20Fetch%20and%20Decode/Lab7%20Decode%20induvisual%20instructions.png">Lab7 Decode induvisual instructions.png</a>
│   │   └── <a href="Day_4/2_%20PC%2C%20Fetch%20and%20Decode/README.md">README.md</a>
│   └── <a href="Day_4/3_Register%2C%20ALU%2C%20Branches%20and%20Testbench">3_Register, ALU, Branches and Testbench/</a>
│       ├── <a href="Day_4/3_Register%2C%20ALU%2C%20Branches%20and%20Testbench/Lab%20ALU%20ans.png">Lab ALU ans.png</a>
│       ├── <a href="Day_4/3_Register%2C%20ALU%2C%20Branches%20and%20Testbench/Lab%20ALU.png">Lab ALU.png</a>
│       ├── <a href="Day_4/3_Register%2C%20ALU%2C%20Branches%20and%20Testbench/Lab%20Branches%20ans.png">Lab Branches ans.png</a>
│       ├── <a href="Day_4/3_Register%2C%20ALU%2C%20Branches%20and%20Testbench/Lab%20Branches%20locations%20ans.png">Lab Branches locations ans.png</a>
│       ├── <a href="Day_4/3_Register%2C%20ALU%2C%20Branches%20and%20Testbench/Lab%20Branches%20locations.png">Lab Branches locations.png</a>
│       ├── <a href="Day_4/3_Register%2C%20ALU%2C%20Branches%20and%20Testbench/Lab%20Branches.png">Lab Branches.png</a>
│       ├── <a href="Day_4/3_Register%2C%20ALU%2C%20Branches%20and%20Testbench/Lab%20register%20file%20read%20ans.png">Lab register file read ans.png</a>
│       ├── <a href="Day_4/3_Register%2C%20ALU%2C%20Branches%20and%20Testbench/Lab%20register%20file%20read.png">Lab register file read.png</a>
│       ├── <a href="Day_4/3_Register%2C%20ALU%2C%20Branches%20and%20Testbench/Lab%20register%20file%20read2%20ans.png">Lab register file read2 ans.png</a>
│       ├── <a href="Day_4/3_Register%2C%20ALU%2C%20Branches%20and%20Testbench/Lab%20register%20file%20read2.png">Lab register file read2.png</a>
│       ├── <a href="Day_4/3_Register%2C%20ALU%2C%20Branches%20and%20Testbench/Lab%20register%20file%20write%20ans.png">Lab register file write ans.png</a>
│       ├── <a href="Day_4/3_Register%2C%20ALU%2C%20Branches%20and%20Testbench/Lab%20register%20file%20write.png">Lab register file write.png</a>
│       ├── <a href="Day_4/3_Register%2C%20ALU%2C%20Branches%20and%20Testbench/Lab%20Testbench%20ans.png">Lab Testbench ans.png</a>
│       ├── <a href="Day_4/3_Register%2C%20ALU%2C%20Branches%20and%20Testbench/Lab%20Testbench.png">Lab Testbench.png</a>
│       ├── <a href="Day_4/3_Register%2C%20ALU%2C%20Branches%20and%20Testbench/README.md">README.md</a>
│       └── <a href="Day_4/3_Register%2C%20ALU%2C%20Branches%20and%20Testbench/What%20is%20an%20array.png">What is an array.png</a>
└── <a href="README.md">README.md</a>
</pre>
