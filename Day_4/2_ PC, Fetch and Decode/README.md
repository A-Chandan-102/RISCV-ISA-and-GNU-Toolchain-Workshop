# Fetch and Decode Logic for a RISC-V CPU

This class builds the first half of the RISC-V CPU pipeline (`|cpu`) from the previous class, one lab at a time. We implemented the next PC, then the instruction fetch in two steps, and then the instruction decode in five labs: instruction types, immediates, the other fields, field validity, and individual instructions. Each lab has a question slide followed by its solution in Makerchip, so the sections below go in pairs.

## Table of Contents

1. [Lab 1, Next PC: question](#1-lab-1-next-pc-question)
2. [Lab 1, Next PC: solution](#2-lab-1-next-pc-solution)
3. [Lab 2, Fetch part 1: question](#3-lab-2-fetch-part-1-question)
4. [Lab 2, Fetch part 2: question](#4-lab-2-fetch-part-2-question)
5. [Lab 2, Fetch: solution](#5-lab-2-fetch-solution)
6. [Lab 3, Instruction types decode: question](#6-lab-3-instruction-types-decode-question)
7. [Lab 3, Instruction types decode: solution](#7-lab-3-instruction-types-decode-solution)
8. [Lab 4, Immediate decode: question](#8-lab-4-immediate-decode-question)
9. [Lab 4, Immediate decode: solution](#9-lab-4-immediate-decode-solution)
10. [Lab 5, Other fields decode: question](#10-lab-5-other-fields-decode-question)
11. [Lab 5, Other fields decode: solution](#11-lab-5-other-fields-decode-solution)
12. [Lab 6, Field decode with validity: question](#12-lab-6-field-decode-with-validity-question)
13. [Lab 6, Field decode with validity: solution](#13-lab-6-field-decode-with-validity-solution)
14. [Lab 7, Individual instruction decode: question](#14-lab-7-individual-instruction-decode-question)
15. [Lab 7, Individual instruction decode: solution](#15-lab-7-individual-instruction-decode-solution)
16. [RV32I CPU labs summary](#16-rv32i-cpu-labs-summary)
17. [Key Points Learnt](#key-points-learnt)

---

## 1. Lab 1, Next PC: question

![Lab next PC slide](Lab1%20PC%20ques.png)

The first lab is the program counter (PC) logic of the CPU.

- The PC (`$pc`) must be reset to 0 if the previous instruction was a "reset instruction", which is checked with `>>1$reset` (the reset value from one cycle earlier).
- After that, it increments by 1 instruction, which is 4 bytes (`32'd4`), because each RISC-V instruction is 32 bits. Branch support is added later.
- In the diagram, the PC mux is in `@0`, and the `+1` block that makes `$inc_pc` is in `@1`. The `>>1` arrow feeds `$inc_pc` back to the PC.
- To check, we look at the PC in the simulation. After reset it should be 0, 4, and so on.

---

## 2. Lab 1, Next PC: solution

![Next PC solution in Makerchip](Lab1%20PC%20ans.png)

This is the solution to the lab.

- In `@0`, `$pc` is set to 0 if `>>1$reset` is true, and otherwise it takes `>>1$inc_pc`.
- In `@1`, `$inc_pc` is `$pc` plus 4.
- Checking `>>1$reset` (the previous cycle's reset) makes the first instruction after reset start at 0 and not at 4. Adding 4 moves ahead by one 32-bit instruction. Feeding `>>1$inc_pc` back also sets up a clean mux, so branches can be added later.

In the waveform, `$pc` goes 0, 4, 8, c, 10, 14 and so on in hex, after reset is released. The `$inc_pc` row is the same value plus 4, since it is calculated from `$pc`. The diagram shows `$reset` and `$pc` in `@0` and `$inc_pc` in `@1`, with `$inc_pc` feeding back to `$pc`.

---

## 3. Lab 2, Fetch part 1: question

![Lab fetch part 1 slide](Lab2%20fetch1%20ques.png)

The fetch lab adds the instruction memory that holds the program, which is provided. In the diagram, the `IMem Rd` block is highlighted, and it is read using the PC.

We were asked to uncomment two macro lines in the starter file: `m4+imem(@1)`, which instantiates the instruction memory in stage `@1`, and `m4+cpu_viz(@4)`, which turns on the CPU visualization. Then we compile and observe the log errors. The errors are expected at this point, because the memory ports are not connected yet.

---

## 4. Lab 2, Fetch part 2: question

![Lab fetch part 2 slide](Lab2%20fetch2%20ques.png)

The second part connects the instruction memory, which is named `imem`. It expects:

- **Inputs:** `$imem_rd_en` is the read enable, and `$imem_rd_addr` is the address, as many bits wide as the program needs (`M4_IMEM_INDEX_CNT`).
- **Output:** `$imem_rd_data[31:0]` is the instruction that was read.

We were asked to connect this interface to read into `$instr[31:0]`. The address comes from the PC bits `[M4_IMEM_INDEX_CNT+1:2]`, and the read is enabled every cycle after reset. Then we check `$instr` in the simulation. In the diagram, the inverse of `$reset` goes to `en`, the PC goes to `addr`, and `data` goes out as `$instr` to the decoder (`Dec`).

---

## 5. Lab 2, Fetch: solution

![Fetch solution in Makerchip](Lab2%20Fetch%20ans.png)

This is the solution to both parts of the fetch lab.

- In `@0`, `$imem_rd_en` is `!$reset`, which disables the reads during reset.
- In `@0`, `$imem_rd_addr` takes the PC bits from `M4_IMEM_INDEX_CNT+1` down to 2. Slicing from bit 2 drops the byte-offset bits `[1:0]`, which are always `00` for a 4-byte aligned address, so the byte address becomes a word index.
- In `@1`, `$instr` captures `$imem_rd_data`.
- In the macro section, `m4+imem(@1)` and `m4+cpu_viz(@4)` are now uncommented. The register file and data memory lines are still commented.

The VIZ tab now lists the program's instructions in binary and steps through the cycles with a slider. The diagram shows `$imem_rd_en`, `$imem_rd_addr`, `$imem_rd_data` and `$instr`, along with `/imem[7:0]`, the instruction memory with 8 entries.

---

## 6. Lab 3, Instruction types decode: question

![Lab instruction types decode slide](Lab3%20Instruction%20Decode.png)

Decoding starts by finding the instruction type. We were asked to find it from bits `instr[6:2]` of the instruction, which determine the type: I, R, S, B, J or U.

- The table has `instr[6:5]` down the side and `instr[4:2]` across the top. Each cell is a type. The shaded cells are the I-type.
- A dash marks an unused combination, and `R4` marks the rows for a different instruction format that the base set does not use.
- The example shows `$is_i_instr` as several `$instr[6:2]` patterns joined with `||`. The operator `==?` compares with don't-care bits, so an `x` matches 0 or 1. For example, a pattern ending in `x` covers two neighboring cells in the table at once.

We write the flag for each type in the same way and check the behavior in the simulation.

---

## 7. Lab 3, Instruction types decode: solution

![Instruction types decode solution](Lab3%20Instruction%20Decode%20ans.png)

This is the solution to the lab, in stage `@1`. Six flags are made, `$is_u_instr`, `$is_i_instr`, `$is_s_instr`, `$is_r_instr`, `$is_b_instr` and `$is_j_instr`, by matching `$instr[6:2]` with `==?`.

- Opcode bits `[6:2]` identify the base format, and the `x` in a pattern combines neighboring entries of the table, so each flag needs only a few patterns.
- The unused cells and the `R4` slots are left out.
- The S, B, J and U types each need a single pattern. I and R need a few, since their cells are spread across the table.

The diagram shows the six `$is_..._instr` flags, all calculated from `$instr`.

---

## 8. Lab 4, Immediate decode: question

![Lab immediate decode slide](Lab4%20Immediate%20decode.png)

This lab forms the 32-bit immediate, `$imm[31:0]`, based on the instruction type. The table shows where each bit of the immediate comes from, for I, S, B, U and J.

- Each format scrambles the immediate bits differently, because the instruction formats keep the other fields (such as registers) in fixed places.
- For I, S, B and J, the upper bits are filled with copies of the sign bit, `inst[31]` (sign extension).
- For B and J, a `0` is added at the end, because branch and jump targets are always even.
- For U, the bits come from `inst[31:12]` and the lower 12 bits are 0.

We were given the I-type case as an example, and the rest is left as `...`. A chain of `?` conditions chooses the right case for each type.

---

## 9. Lab 4, Immediate decode: solution

![Immediate decode solution](Lab4%20Immediate%20decode%20ans.png)

This is the solution to the lab. `$imm[31:0]` is a mux over the type flags from the last lab, in the order I, S, B, U and J, and it defaults to `32'b0`.

- Each case is built from the pieces in the table we were given: sign-extension copies of `$instr[31]` (for I, S, B and J), the scrambled instruction bits in the order shown, a trailing `1'b0` for B and J, and 12 zeros at the bottom for U.
- The pieces of each case add up to exactly 32 bits. For example, the I-type has 21 copies of the sign bit and 11 instruction bits.
- The R-type has no immediate, so it falls through to 0.

The diagram shows `$imm` built from `$instr` and the type flags.

---

## 10. Lab 5, Other fields decode: question

![Lab other fields decode slide](Lab5%20Other%20instruction%20decode.png)

We were asked to extract the other instruction fields: `$funct7`, `$funct3`, `$rs1`, `$rs2`, `$rd` and `$opcode`.

- The table shows that each field sits at the same bit positions in every format that has it: the opcode is in bits 6:0, `rd` in 11:7, `funct3` in 14:12, `rs1` in 19:15, `rs2` in 24:20 and `funct7` in 31:25.
- This makes the decode hardware simple, because each field is just a fixed slice of `$instr`.
- The example shows the first one, `$rs2[4:0] = $instr[24:20]`, and the rest follow in the same way. We check the behavior in the simulation.

---

## 11. Lab 5, Other fields decode: solution

![Other fields decode solution](Lab5%20Other%20instruction%20decode%20ans.png)

This is the solution to the lab. In `@1`, `$funct7[6:0]`, `$funct3[2:0]`, `$rs1[4:0]`, `$rs2[4:0]`, `$rd[4:0]` and `$opcode[6:0]` are each taken from their bit slice in `$instr`.

In the waveform, `$funct3` and `$funct7` now always show values, even for formats that do not have these fields. In those instructions, the bits actually belong to an immediate, so the values are not meaningful. The next lab fixes this. The diagram shows the new field signals in `@1`.

---

## 12. Lab 6, Field decode with validity: question

![Lab field decode with validity slide](Lab6%20Field%20decode.png)

We were asked to use when conditions. The same format table is shown again, to see which formats have which fields. The example is `$rs2`:

- `$rs2_valid` is true for the R, S and B types, which are the formats with an `rs2` field.
- `?$rs2_valid` is a when condition, and the `$rs2` slice is written under it, so it is only valid when the format has that field.

We do the same for the other fields, and check the behavior in the simulation.

---

## 13. Lab 6, Field decode with validity: solution

![Field decode with validity solution](Lab6%20Field%20decode%20ans.png)

This is the solution to the lab. Each field is guarded by a `?$..._valid` when condition, based on the instruction type flags:

| Field | Valid for |
|-------|-----------|
| `$rs2` | R, S, B |
| `$rs1` | R, I, S, B |
| `$funct3` | R, I, S, B |
| `$funct7` | R |
| `$rd` | R, I, U, J |

`$opcode` is not guarded, because every instruction has an opcode.

This stops immediate bits from looking like valid fields in formats that do not have them (for example, no `rs2` or `funct7` in the I-type, and no `rd` in the S and B types). In the waveform, the `_valid` signals are shown, and invalid cycles of the field signals are dimmed (grayed out).

---

## 14. Lab 7, Individual instruction decode: question

![Lab individual instruction decode slide](Lab7%20Decode%20induvisual%20instructions.png)

We were asked to decode individual instructions. We were given the RV32I base instruction set (except `FENCE`, `ECALL` and `EBREAK`) in two tables, with the opcode and `funct3` for each instruction. The instructions circled in red are the ones we were asked to complete: `BEQ`, `BNE`, `BLT`, `BGE`, `BLTU`, `BGEU`, `ADDI` and `ADD`.

- `$dec_bits[10:0]` joins `$funct7[5]`, `$funct3` and `$opcode`, which are 11 bits that uniquely tell these instructions apart.
- Each `$is_..._` flag compares `$dec_bits` with `==?` against the instruction's pattern. An `x` is used where a bit does not matter, and the underscores in the pattern only make it easier to read.
- Until the instructions are used in the CPU, the compiler warns about unused signals. We were asked to quiet the warnings with `` `BOGUS_USE`` and the signal names inside, with no comma between the names.

---

## 15. Lab 7, Individual instruction decode: solution

![Individual instruction decode solution](Lab7%20Decode%20induvisual%20instructions%20ans.png)

This is the solution to the lab, in stage `@1`.

- `$dec_bits` is made from `$funct7[5]`, `$funct3` and `$opcode`.
- The six branches, `$is_beq`, `$is_bne`, `$is_blt`, `$is_bge`, `$is_bltu` and `$is_bgeu`, all share the branch opcode, and are told apart by `$funct3` (000, 001, 100, 101, 110 and 111). `$funct7[5]` is `x` for them, because branches have no `funct7`.
- `$is_addi` has the I-type opcode and `$funct3` of 000, with `x` for `$funct7[5]`, since `ADDI` has no `funct7` either.
- `$is_add` has the R-type opcode, `$funct3` of 000, and `$funct7[5]` must be 0. This separates it from `SUB`, which has it as 1.
- `` `BOGUS_USE`` is called with all eight flags, separated by spaces, to silence the unused-signal warnings until the execution logic is added.

The waveform and the diagram now include the new `$is_...` signals.

---

## 16. RV32I CPU labs summary

(`|cpu`)

We implemented PC, then fetch (2 steps), then decode (7 steps).

1. **Next PC (`@0` / `@1`)**
   * **What:** Added `$pc[31:0] = >>1$reset ? 32'd0 : >>1$inc_pc[31:0];` in `@0` and `$inc_pc[31:0] = $pc + 32'd4;` in `@1`.
   * **Why:** Checking `>>1$reset` ensures the first instruction after reset starts at `0` (not `4`). Adding `4` advances by one 32-bit instruction, and feeding `>>1$inc_pc` back sets up a clean mux for branches later.
2. **Fetch – Part 1 (macro setup)**
   * **What:** Uncommented `m4+imem(@1)` (inside the second `|cpu` block) and `m4+cpu_viz(@4)` (outside `|cpu`).
   * **Why:** Instantiates the instruction memory with your `Sum 1 to 9` program and turns on visualization. Initial log errors are expected until the ports are wired.
3. **Fetch – Part 2 (wiring `imem`)**
   * **What:** In `@0`, added `$imem_rd_en = !$reset;` and `$imem_rd_addr[M4_IMEM_INDEX_CNT-1:0] = $pc[M4_IMEM_INDEX_CNT+1:2];`. In `@1`, added `$instr[31:0] = $imem_rd_data[31:0];`.
   * **Why:** Disables reads during reset and captures the fetched instruction in `@1`. Slicing from bit `2` drops the byte-offset bits (`[1:0]`, always `00`) to convert the byte address into a word index.
4. **Instruction Types Decode (`@1`)**
   * **What:** Added `$is_u_instr`, `$is_i_instr`, `$is_s_instr`, `$is_r_instr`, `$is_b_instr`, and `$is_j_instr` by matching `$instr[6:2]` with `==?`.
   * **Why:** Opcode bits `[6:2]` identify the base format, and `==?` uses `x` as a don't-care bit to collapse adjacent table entries cleanly (excluding unused and `R4` slots).
5. **Instruction Immediate Decode (`@1`)**
   * **What:** Built `$imm[31:0]` with a mux over the I, S, B, U, and J type flags, defaulting to `32'b0`.
   * **Why:** Each format scrambles immediate bits differently and needs sign extension (`$instr[31]` replication for I/S/B/J), a trailing `1'b0` (B/J), or lower `12'b0` padding (U). R-type has no immediate, so it falls through to `0`.
6. **Instruction Field Extraction (`@1`)**
   * **What:** Extracted `$funct7[6:0]`, `$funct3[2:0]`, `$rs1[4:0]`, `$rs2[4:0]`, `$rd[4:0]`, and `$opcode[6:0]` from their bit slices in `$instr`.
   * **Why:** RV32I keeps these fields at fixed bit positions across formats, simplifying decode hardware.
7. **Field Validity Gating (`@1`)**
   * **What:** Guarded `$rs2`, `$rs1`, `$funct3`, `$funct7`, and `$rd` under `?$..._valid` conditions based on instruction type; left `$opcode` unguarded.
   * **Why:** Stops immediate bits from looking like valid fields in formats that omit them (e.g., no `rs2`/`funct7` in I-type; no `rd` in S/B-type) and grays out invalid signals in the waveform. Every instruction has an `opcode`.
8. **Individual Instruction Decode (`@1`)**
   * **What:** Created `$dec_bits[10:0] = {$funct7[5], $funct3, $opcode};`, decoded `BEQ`, `BNE`, `BLT`, `BGE`, `BLTU`, `BGEU`, `ADDI`, and `ADD` using `==?`, and added `` `BOGUS_USE(...) `` with space-separated names.
   * **Why:** Those 11 bits uniquely distinguish each instruction (`$funct7[5]` is `x` for branches/`ADDI` and `0` for `ADD` to separate it from `SUB`). `` `BOGUS_USE `` silences unused-signal warnings until execution logic is added.

---

## Key Points Learnt

1. The next PC resets to 0 when the previous cycle's reset was active (`>>1$reset`), and otherwise takes the incremented PC, which adds 4 bytes for each 32-bit instruction.
2. The fetch needs the `imem` macro (`m4+imem(@1)`) and the visualization macro (`m4+cpu_viz(@4)`), and the log errors are expected until the ports are connected.
3. The instruction memory is read with `$imem_rd_en` (off during reset) and an address made from PC bits `[M4_IMEM_INDEX_CNT+1:2]`, which drops the byte offset to give a word index.
4. Opcode bits `[6:2]` of the instruction decide its type (I, R, S, B, J or U), and `==?` with `x` don't-care bits combines neighboring table entries.
5. The immediate is built differently for each type: sign extension from `$instr[31]` for I, S, B and J, a trailing 0 for B and J, and 12 zeros at the bottom for U. R-types have no immediate, so it is 0.
6. The fields `$funct7`, `$funct3`, `$rs1`, `$rs2`, `$rd` and `$opcode` are at fixed bit positions, so the decode is just slicing `$instr`.
7. Only some formats have each field, so when conditions (`?$rs2_valid` and the like) keep immediate bits from looking like valid fields, and invalid signals are dimmed in the waveform.
8. `$opcode` is never gated, because every instruction has one.
9. An individual instruction is identified by `$dec_bits`, which joins `$funct7[5]`, `$funct3` and `$opcode` into 11 bits, with `x` for bits that do not matter. `$funct7[5]` separates `ADD` (0) from `SUB` (1).
10. `` `BOGUS_USE`` quiets the unused-signal warnings until the decoded instructions are used in the execution logic.
