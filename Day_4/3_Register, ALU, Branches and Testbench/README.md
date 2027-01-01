# RV32I CPU labs (`|cpu`) — Register File to Testbench

In this part of the lab we completed the CPU pipeline step by step in Makerchip. We connected the register file read and write ports, added the ALU for `ADD` and `ADDI`, implemented the branch instructions, and finally added a testbench that checks the result of the "sum of 1 to 9" program. For each lab, the first image is the task and the second image is our result in Makerchip. A summary of what was changed and why is at the end.

---

## Table of Contents
- [1. Register File Read – Part 1](#1-register-file-read--part-1)
- [2. Register File Read – Part 2](#2-register-file-read--part-2)
- [3. ALU](#3-alu)
- [4. Register File Write](#4-register-file-write)
- [5. Branches – Part 1](#5-branches--part-1)
- [6. Branches – Part 2](#6-branches--part-2)
- [7. Testbench](#7-testbench)
- [Summary: What and Why](#summary-what-and-why)
- [Key Points Learnt](#key-points-learnt)

---

## 1. Register File Read – Part 1

**The task**

![Lab register file read](Lab%20register%20file%20read.png)

- The lab has three steps: uncomment the register file instantiation `m4+rf(@1, @1)` (its inputs already have default values), give the correct input assignments so the register file can be **read** for `$rs1` and `$rs2` when they are valid, and debug in simulation.
- The block diagram on the right shows a **2-read, 1-write register file** named `rf`. Its inputs are `$reset`, the write port (`$rf_wr_en`, `$rf_wr_index[4:0]`, `$rf_wr_data[31:0]`) and two read ports (`$rf_rd_en1`, `$rf_rd_index1[4:0]` and `$rf_rd_en2`, `$rf_rd_index2[4:0]`). Its outputs are `$rf_rd_data1` and `$rf_rd_data2`.
- A hint is given for debugging: on reset, every register is set to its own index (for example `x5 = 32'd5`), so the values we read are easy to recognise in the simulation.

**Our result**

![Lab register file read ans](Lab%20register%20file%20read%20ans.png)

- **Editor:** the `m4+rf(@1, @1)` line is now uncommented, and the four read assignments are added in `@1`: the enable signals come from `$rs1_valid` and `$rs2_valid`, and the index signals come from `$rs1` and `$rs2`.
- **Waveform:** the read signals `$rf_rd_en1/2`, `$rf_rd_index1/2` and `$rf_rd_data1/2` are visible. The data read from each register matches the register index (for example, index `a` returns data `a`), which confirms the reset initialization. The write signals `$rf_wr_en`, `$rf_wr_index` and `$rf_wr_data` stay at 0 because the write inputs were left at their defaults.
- **Diagram:** a new `/xreg[31:0]` block (the register file) now appears below the main `@1` logic, next to the `/imem[7:0]` instruction memory.

---

## 2. Register File Read – Part 2

**The task**

![Lab register file read2](Lab%20register%20file%20read2.png)

- The diagram shows the CPU pipeline with its blocks in order: the program counter (PC) with its `+1` incrementer, instruction memory read (`IMem Rd`), the decoder (`Dec`), register file read (`RF Rd`), the `ALU`, and register file write (`RF Wr`). The stages are marked `@0`, `@1` and `@2`.
- The register file read block outputs `$src1_value` and `$src2_value`, which feed the ALU. The `>>1` arrow at the top is the path that carries a value to the next cycle.
- The task is to assign `$src1_value[31:0]` and `$src2_value[31:0]` to the **register file outputs**.

**Our result**

![Lab register file read2 ans](Lab%20register%20file%20read2%20ans.png)

- **Editor:** two new lines at the end of the read assignments: `$src1_value` takes the value of `$rf_rd_data1`, and `$src2_value` takes `$rf_rd_data2`.
- **Waveform:** `$src1_value` and `$src2_value` are now listed and follow `$rf_rd_data1/2` exactly, so the register file outputs are reaching the ALU input signals.

---

## 3. ALU

**The task**

![Lab ALU](Lab%20ALU.png)

- The same pipeline diagram is used, now highlighting the `ALU` between the two source values and register file write.
- The task is to assign the ALU `$result` for the `ADD` and `ADDI` instructions. The other instructions are filled in later.
- The hint shows the pattern: a ternary expression that starts with `$is_addi` selecting `$src1_value + $imm`, continues for other instructions, and ends with the default `32'bx`.

**Our result**

![Lab ALU ans](Lab%20ALU%20ans.png)

- **Editor:** a new `$result[31:0]` assignment: `ADDI` gives `$src1_value + $imm`, `ADD` gives `$src1_value + $src2_value`, and everything else gives `32'bx`.
- **Waveform:** the new `$result` signal is now shown along with `$opcode`, `$pc`, `$rd` and `$rd_valid`, and it changes as each instruction is executed.
- **Diagram:** `$result` now appears in the `@1` logic block.

---

## 4. Register File Write

**The task**

![Lab register file write](Lab%20register%20file%20write.png)

- The lab has four steps:
  1. Give the register file write inputs the correct values, so the ALU `$result` is written to the destination register `$rd` when `$rd_valid` is true.
  2. Debug in simulation. We should now see registers being written and read.
  3. In RISC-V, `x0` is always zero, so writes to it must be ignored. Add logic to disable the write when `$rd` is 0.
  4. Save the code outside Makerchip.
- The register file diagram is the same 2-read, 1-write block as before, with the write port (`$rf_wr_en`, `$rf_wr_index` and `$rf_wr_data`) now in use.

**Our result**

![Lab register file write ans](Lab%20register%20file%20write%20ans.png)

- **Editor:** three assignments are added: the write enable is `$rd_valid` and `$rd` is not zero, the write index is `$rd`, and the write data is `$result`.
- **Waveform:** the write signals (`$rf_wr_en`, `$rf_wr_index` and `$rf_wr_data`) are no longer flat at 0. The write data follows `$result`, and the write index follows the destination register.
- **Diagram:** the zoomed view shows the `/xreg[31:0]` block with its `$wr` and `$value` signals. `$rf_wr_index` is highlighted and connects to the register file, with the written value appearing one stage later at `@2`.

**Background: what is inside the register file**

![What is an array](What%20is%20an%20array.png)

- The register file is a low-level array. This image shows a **1-read, 1-write array** with the inputs `$reset`, `$wr_en`, `$wr_index`, `$wr_data`, `$rd_en` and `$rd_index`, and the output `$rd_data`.
- Each entry of the array is a stored `$value` with a feedback path. It loads 0 on reset, loads new data when `$wr_en` is high and the entry's index matches `$wr_index` (an equality compare `==` and an AND gate), and otherwise keeps its old value.
- A read mux at the output picks the entry selected by `$rd_index` and gives `$rd_data`.

---

## 5. Branches – Part 1

**The task**

![Lab Branches](Lab%20Branches.png)

- The pipeline diagram now includes the branch hardware: an adder that produces `$br_tgt_pc`, the comparison block that produces `$taken_br`, and the path back to the PC mux (marked `>>1`).
- **Step 1:** determine `$taken_br` as a ternary expression based on `$is_bxx` (the decoded branch type), defaulting to `1'b0`. **Step 2:** confirm it is saved.
- The box on the right lists the condition for each branch:

| Branch | Condition |
|--------|-----------|
| `BEQ` | `==` |
| `BNE` | `!=` |
| `BLT` | `(x1 < x2) ^ (x1[31] != x2[31])` |
| `BGE` | `(x1 >= x2) ^ (x1[31] != x2[31])` |
| `BLTU` | `<` |
| `BGEU` | `>=` |

**Our result**

![Lab Branches ans](Lab%20Branches%20ans.png)

- **Editor:** a new `$taken_br` assignment is a chain of ternary operators, one per branch type, using `$src1_value` and `$src2_value`, and ending with `1'b0`. The `BOGUS_USE` line is now commented out.
- **Waveform:** `$taken_br` is highlighted and appears as pulses, high only in the cycles where a branch instruction's condition is true.
- **Diagram:** `$taken_br` is now part of the `@1` logic block.

---

## 6. Branches – Part 2

**The task**

![Lab Branches locations](Lab%20Branches%20locations.png)

- The same diagram is used to show where the branch target goes: the computed branch target `$br_tgt_pc` feeds the PC mux, and `$taken_br` selects it.
- The steps are:
  1. Compute `$br_tgt_pc` as PC + `imm`.
  2. Change the `$pc` mux to use the **previous** `$br_tgt_pc` when the **previous** instruction was `$taken_br`.
  3. Check the behaviour in simulation. The program should now sum the values 1 to 9.
  4. Debug if needed, and save outside Makerchip.

**Our result**

![Lab Branches locations ans](Lab%20Branches%20locations%20ans.png)

- **Editor:** the `@0` section now has the updated `$pc` mux: reset gives 0, a taken branch in the previous cycle gives the previous `$br_tgt_pc`, and otherwise the previous `$inc_pc` is used. The `@1` section holds `$inc_pc` and the instruction decode.
- **Waveform:** `$pc` starts at `0, 4, 8, ...` and then keeps repeating `0x10, 0x14, 0x18`. This is the loop: each time the branch is taken, the PC jumps back to `0x10`. The `$result` and `$rd` signals show the loop values being calculated and written.

---

## 7. Testbench

**The task**

![Lab Testbench](Lab%20Testbench.png)

- The task is to tell Makerchip when the simulation has passed, by monitoring register `x10`, which holds the sum. The check is written inside `@1`.
- The given line compares `x10` in the register file (`|cpu/xreg[10]`, read 5 cycles back) to `1+2+3+4+5+6+7+8+9`. We then check the log for the passed message.

**Our result**

![Lab Testbench ans](Lab%20Testbench%20ans.png)

- **Editor:** the new `*passed` check is added in `@1`, and the old line that passed after 40 cycles is commented out. `*failed` stays at `1'b0`.
- **Viz:** the visualization pane now shows the CPU view, with the instruction memory and the register file contents, and a playback slider to step through the execution.
- **Diagram:** the `/xreg[31:0]` block now extends out to `@6`, because the check looks 5 cycles back to read the final value.

---

## Summary: What and Why

### 1. Register File Read – Part 1 (`@1`)
* **What:** Uncommented `m4+rf(@1, @1)` (inside the second `|cpu` block) and connected `$rf_rd_en1 = $rs1_valid;`, `$rf_rd_index1[4:0] = $rs1;`, `$rf_rd_en2 = $rs2_valid;`, and `$rf_rd_index2[4:0] = $rs2;` in `@1`. Left write inputs at their default values.
* **Why:** Instantiates the 2-read, 1-write register file and gates each read port so it only activates when `$rs1` or `$rs2` is valid for the current instruction. On reset, the macro initializes each register to its own index (e.g., `x5 = 32'd5`), allowing you to verify reads produce meaningful values before writes are wired up.

### 2. Register File Read – Part 2 (`@1`)
* **What:** Added `$src1_value[31:0] = $rf_rd_data1;` and `$src2_value[31:0] = $rf_rd_data2;` in `@1`.
* **Why:** Routes register file outputs into dedicated ALU source operand signals. Keeping these separate from `$rf_rd_data1/2` lets you insert forwarding/bypass muxing later (shown by the `>>1` arrow in the diagram) without touching the register file port wiring.

### 3. ALU (`@1`)
* **What:** Added the `$result[31:0]` mux for `$is_addi` (`$src1_value + $imm`) and `$is_add` (`$src1_value + $src2_value`), defaulting to `32'bx;`, and dropped `$is_addi` and `$is_add` from `` `BOGUS_USE(...) ``.
* **Why:** Executes the arithmetic for `ADDI` and `ADD`. Defaulting unimplemented instructions (like branches) to `32'bx` marks `$result` as don't-care so synthesis can optimize unused cases.

### 4. Register File Write (`@1`)
* **What:** Added `$rf_wr_en = $rd_valid && ($rd != 5'b0);`, `$rf_wr_index[4:0] = $rd;`, and `$rf_wr_data[31:0] = $result;` in `@1`.
* **Why:** Writes ALU results back to `$rd` whenever the instruction has a valid destination register. Adding `($rd != 5'b0)` enforces the RV32I rule that `x0` is hardwired to `0` by ignoring writes targeting `r0`.

### 5. Branches – Part 1 (`@1`)
* **What:** Added `$taken_br` as a ternary mux over `$is_beq` (`==`), `$is_bne` (`!=`), `$is_blt` (`(x1 < x2) ^ (x1[31] != x2[31])`), `$is_bge` (`(x1 >= x2) ^ (x1[31] != x2[31])`), `$is_bltu` (`<`), and `$is_bgeu` (`>=`), defaulting to `1'b0;`. Removed the remaining `` `BOGUS_USE(...) `` line.
* **Why:** Evaluates all six RV32I branch conditions from `$src1_value` and `$src2_value`. Because Verilog's `<` and `>=` are unsigned, XORing with `($src1_value[31] != $src2_value[31])` flips the result when signs differ so `BLT` and `BGE` behave as signed two's-complement comparisons. All decoded flags are now consumed, so `` `BOGUS_USE `` is no longer needed.

### 6. Branches – Part 2 (`@1` / `@0`)
* **What:** Added `$br_tgt_pc[31:0] = $pc + $imm;` in `@1`, and updated the `@0` `$pc[31:0]` mux to select `>>1$br_tgt_pc` when `>>1$taken_br` is high (between `>>1$reset ? 32'd0` and `>>1$inc_pc`).
* **Why:** Computes the PC-relative branch target and redirects the next cycle's fetch when the previous instruction took a branch. This closes the loop in `Sum 1 to 9` so `BLT` jumps back to `0x10` nine times, exits when `r13 = 10`, and writes `45` (`0x2d`) into `r10`.

### 7. Testbench (`@1`)
* **What:** Added `*passed = |cpu/xreg[10]>>5$value == (1+2+3+4+5+6+7+8+9);` inside `@1` and commented out the earlier `*passed = *cyc_cnt > 40;` line (keeping `*failed = 1'b0;`).
* **Why:** Replaces the arbitrary cycle-count stop condition with an automated check confirming `x10` equals `45`. Looking back 5 cycles (`>>5`) lets the simulation run briefly past completion so you can inspect the final state in Waveform/Viz; placing it inside `@1` aligns the right-hand side to the proper pipeline stage, and commenting out the old line prevents a multiple-assignment error.

---

## Key Points Learnt

1. **The register file is a 2-read, 1-write array.** Each read port is enabled only when `$rs1` or `$rs2` is valid, and on reset each register holds its own index.
2. **`$src1_value` and `$src2_value` separate the register file outputs from the ALU inputs,** which makes it easy to add bypass logic later.
3. **The ALU result is a ternary mux** with `ADDI` and `ADD` implemented and `32'bx` (don't-care) as the default.
4. **Register writes use `$rd_valid` and `($rd != 5'b0)`,** so writes to `x0` are ignored and it stays hardwired to 0.
5. **All six branch conditions are evaluated in `$taken_br`.** `BLT` and `BGE` are made signed by XORing with the check for different sign bits.
6. **`$br_tgt_pc = $pc + $imm` and the `$pc` mux close the loop:** a taken branch redirects the next fetch, so the program runs the sum loop and ends with `45` in `x10`.
7. **`` `BOGUS_USE `` is only a placeholder** that keeps unused decoded signals from being flagged, and it is removed once they are all used.
8. **The testbench checks `x10 == 45` automatically** (looking back 5 cycles with `>>5`), replacing the fixed cycle-count stop condition.
