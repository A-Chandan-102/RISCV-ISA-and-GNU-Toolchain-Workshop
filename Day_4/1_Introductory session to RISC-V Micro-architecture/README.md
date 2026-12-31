# Introduction to a Simple RISC-V Micro-architecture

This is an introductory class on the micro-architecture of a simple single-cycle RISC-V CPU. We went through its block diagram, saw how its implementation is planned as a TL-Verilog `|cpu` pipeline, and then used the RISC-V workshop repository on GitHub to explore the labs in Makerchip. This included the starting shell code, and the reference solutions that let us see a complete working CPU.

## Table of Contents

1. [Example RISC-V block diagram](#1-example-risc-v-block-diagram)
2. [Implementation plan](#2-implementation-plan)
3. [Starting point code: the RISC-V shell in Makerchip](#3-starting-point-code-the-risc-v-shell-in-makerchip)
4. [Reference solution: code and visualization](#4-reference-solution-code-and-visualization)
5. [Reference solution: log and diagram](#5-reference-solution-log-and-diagram)
6. [Key Points Learnt](#key-points-learnt)

---

## 1. Example RISC-V block diagram

![Example RISC-V block diagram](architecture%20of%20RISCV.png)

RISC-V is an ISA (instruction set architecture), which defines the instructions a processor understands. The block diagram shows one simple way of building a CPU that executes them, and we follow an instruction through it.

1. **Program counter (PC).** The PC holds the address of the instruction to run. The `+1` block next to it gives the address of the next instruction, so the PC normally just steps forward. The mux at the PC chooses between this next address and a branch target.
2. **Instruction memory (IMem Rd).** The PC is sent to the instruction memory, which reads out the instruction stored at that address.
3. **Decode (Dec).** The instruction goes to the decode logic. It works out what kind of instruction it is, and picks out the source registers, the destination register and any immediate or offset value that is in the instruction.
4. **Register file read (RF Rd).** The source register numbers from the decoder are used to read two register values.
5. **ALU.** The two values go into the ALU, which does the operation chosen by the decoder. Most instructions are arithmetic instructions, so this is the path most of them follow.
6. **Register file write (RF Wr).** The result is written into the destination register that the decoder found. The small mux in front of RF Wr chooses whether the result comes from the ALU or from the data memory (see load and store below).
7. **Branches.** A branch instruction carries an offset value. The adder at the top of the diagram adds this offset to the PC to produce the branch target (`br. target`), which is fed back to the PC mux, so the next instruction can come from somewhere other than the next address.
8. **Load and store (DMem Rd/Wr).** For these instructions, the small adder below the register file adds a register value and the offset from the decoder, which gives the address in the data memory. A store writes a register value into the data memory, and a load reads a value from it. This read value (`ld data`) goes back through the mux to RF Wr.

The small triangles drawn on the PC, the memories and RF Wr mark the clocked elements, which are the same flip-flop symbol we saw in the pipelining classes.

---

## 2. Implementation plan

![Implementation plan slide](Standard%20stucture.png)

This slide is from the workshop slides (opened in Google Slides). It takes the same block diagram and places it inside a TL-Verilog pipeline named `|cpu`.

- The green vertical lines cut the CPU into the stages `@0`, `@1` and `@2`, so this is the pipeline view of the same diagram that we learned in the earlier classes.
- The circled numbers from 1 to 7 mark the parts of the plan, starting at the PC (1) and going through the instruction memory, decode, register file read, ALU and register file write to the branch adder (7). These are built one at a time in the labs.
- The data memory is greyed out, so it is not part of this first implementation plan.
- The slide thumbnails on the left show that more slides follow, but they are too small to read in the screenshot.

---

## 3. Starting point code: the RISC-V shell in Makerchip

![RISC-V shell code in Makerchip](Screenshot%202026-12-31%20110438.png)

The workshop labs are in the GitHub repository [RISC-V_MYTH_Workshop](https://github.com/stevehoover/RISC-V_MYTH_Workshop). We use the repository to explore the RISC-V labs in the Makerchip IDE at myth.makerchip.com. The link below loads the repository's `risc-v_shell.tlv` file straight into the editor (the file location is passed in the `code_url` part of the link):

[Open the RISC-V shell in Makerchip](https://myth.makerchip.com/ide?code_url=https:%2F%2Fraw.githubusercontent.com%2Fstevehoover%2FRISC-V_MYTH_Workshop%2Fmaster%2Frisc-v_shell.tlv)

This is the starting point code, and the screenshot has the editor on the left and the diagram on the right.

- **Header.** The file starts with the TL-Verilog version (`1d`) and the documentation URL, as before. A comment says that the code can be found in the GitHub repository.
- **Library.** The `m4_include_lib` line pulls in the workshop's shell library from GitHub, which provides the macros used by the labs.
- **Module.** `\SV` with `m4_makerchip_module` creates the top-level module (it is expanded in the Nav-TLV pane), and `\TLV` begins the TL-Verilog code.
- **Test program.** The comments describe a "Sum 1 to 9" program, which is the same program as the first class: it adds 1, 2, 3 up to 9. It is written as a list of `m4_asm` macro calls, one per instruction, using `ADD`, `ADDI` and `BLT` like our assembly loop earlier. The comments also say which register does what: `r10` (`a0`) holds the input 0 and the final sum, `r12` (`a2`) holds the count of 10, `r13` (`a3`) is the loop counter and `r14` (`a4`) is the running sum. The branch offset is written in binary. A final jump instruction to loop forever is commented out, because it is optional.
- **Instruction memory.** `m4_define_hier` creates the instruction memory as a hierarchy whose size is the number of instructions in the program (`M4_NUM_INSTRS`), which uses the hierarchy idea from the last class.
- **The CPU.** Below that comes the `|cpu` pipeline in stage `@0`. Only `$reset` is defined so far, and a comment marks where our code goes ("YOUR CODE HERE"). The labs fill in the rest.

The diagram shows only `/top` and `|cpu` with `@0` holding `$reset`, along with the four star-notation boxes `*reset`, `*passed`, `*failed` and `*cyc_cnt`, which come from the SystemVerilog side.

---

## 4. Reference solution: code and visualization

![Reference solution code and visualization](Starting%20point%20code.png)

The workshop also provides reference solutions for the labs. This screenshot is from the class video, showing the reference solution file loaded in Makerchip. It is useful when we get stuck on a lab, because we can see how a correct solution behaves.

The instructions in the comments say:

- When stuck on a lab, give the slide number of that lab as the parameter to the `m4+solution` macro, then compile and simulate.
- The reference solution builds and runs, but its source code is hidden, so we cannot read the answer directly.
- Instead, we use the waveforms, the diagram and the visualization to understand the circuit and come up with the code ourselves. Hovering over a signal assignment in the diagram shows its logic expression syntax.
- The README in the GitHub repository has updated information and live support links.

The code is a short template. The solutions come from a hidden file (`m4_include_makerchip_hidden`), `m4_makerchip_module` is the same top module as before, and then `m4+solution(100)` selects which solution to build. Here the parameter is 100. The `m4+cpu_viz(@4)` line turns on the CPU visualization.

The VIZ tab on the right shows that visualization. It has a cycle box (cycle 21 here) to step through the simulation, the list of instructions in binary, the register file with its 32 registers, a small data memory ("Mini DMem") and the currently decoded instruction. So we can see the program run on the CPU cycle by cycle.

---

## 5. Reference solution: log and diagram

![Reference solution log and diagram](Sample%20code%20block%20diagram.png)

This screenshot is also from the class video, and shows the reference solution with the LOG tab on the left and the DIAGRAM tab on the right.

**The log.** It shows what SandPiper, the tool that compiles TL-Verilog, did:

- It reports the SandPiper version from Redwood EDA, and that it is licensed to Redwood EDA (full edition).
- It lists the files it reads and produces: the input `top.m4` is translated into `top.sv`, and `top_gen.sv` is the generated HDL file. It also produces an HTML file, a visualization file (`top_viz.json`) and a statistics directory.
- There are warnings, including an error about writing the statistics HTML file. The message is cut off in the screenshot, so we do not read more into it.
- The statistics say SandPiper generated 99% of the HDL code. The design has 351 signal declarations, 115 flops and latches, and 11 conditional clock signals. This shows how much code TL-Verilog writes for us. The conditional clock signals are the clock gating we learned earlier.

**The diagram.** The diagram on the right is the complete CPU, drawn automatically from the code. It has many stage boxes and signals, so it is too dense to read at this size. But it is the full version of the block diagram from the start of the class, and it can be zoomed in the Makerchip diagram tab.

---

## Key Points Learnt

1. RISC-V is an ISA. In the simple CPU, the PC is sent to the instruction memory, and the instruction goes to the decode logic.
2. The decoder finds the source registers, the destination register and any immediate or offset value in the instruction.
3. The register file read gives two values to the ALU, and most instructions are arithmetic instructions that follow this path. The result goes back through RF Wr to the destination register.
4. For branches, the offset from the decoder is added to the PC to produce the branch target, which is fed back to the PC mux.
5. Load and store instructions add a register value and an offset to get the data memory address, and the loaded data goes through the mux back to RF Wr.
6. The implementation plan puts the block diagram in a `|cpu` pipeline with stages `@0` to `@2`, and builds its parts in the order 1 to 7, with the data memory left out at first.
7. The workshop labs are in the GitHub repository `stevehoover/RISC-V_MYTH_Workshop`, and the shell file can be opened directly in myth.makerchip.com with the `code_url` link.
8. The shell has a "Sum 1 to 9" test program written with `m4_asm` macros, an instruction memory sized to the program, and only `$reset` defined in `|cpu`, with the labs filling in the rest.
9. The reference solutions are used by giving the lab's slide number to `m4+solution`. The source is hidden, so we study the waveform, diagram and `m4+cpu_viz` visualization to understand the behavior.
10. SandPiper's log shows it generated 99% of the HDL (351 signals, 115 flops and latches, 11 conditional clock signals), which shows the benefit of TL-Verilog.
