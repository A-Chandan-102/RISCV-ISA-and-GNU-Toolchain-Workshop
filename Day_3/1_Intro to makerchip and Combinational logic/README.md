# Combinational Logic with TL-Verilog and Makerchip

This class covered logic gates, boolean operators, adders and multiplexers, and then built the same ideas in TL-Verilog on the online Makerchip IDE. It ended with labs on combinational logic, vectors and muxes, and a combinational calculator.

---

## Table of Contents
- [1. Getting started](#1-getting-started)
- [2. Logic gates and boolean operators](#2-logic-gates-and-boolean-operators)
- [3. Full adder and multi-bit adders](#3-full-adder-and-multi-bit-adders)
- [4. Multiplexers and the ternary operator](#4-multiplexers-and-the-ternary-operator)
- [5. Introduction to Makerchip](#5-introduction-to-makerchip)
- [6. Lab: combinational logic, vectors and mux](#6-lab-combinational-logic-vectors-and-mux)
- [7. Lab: combinational calculator](#7-lab-combinational-calculator)
- [Key Points Learnt](#key-points-learnt)

---

## 1. Getting started

![Opened github](Opened%20github.png)

- Started with an overview of what we will cover in the day.
- Opened the workshop repository on GitHub: `stevehoover/RISC-V_MYTH_Workshop`. It is the "Microprocessor for You in Thirty Hours" (MYTH) workshop, offered by Redwood EDA, VLSI System Design (VSD) and The EEView.
- The repository is 100% TL-Verilog (TL-V). Its files include `calculator_shell.tlv`, `risc-v_shell.tlv`, `reference_solutions.tlv`, a `solutions` folder and a `tlv_lib` library folder.
- The README explains how to use the labs: the intro labs need no starter code and are done directly on Makerchip, while the calculator labs begin from a starter file.

---

## 2. Logic gates and boolean operators

![Boolean operators](Boolean%20operators.png)

- Each operation can be written in boolean arithmetic, boolean calculus, Verilog, or as a gate symbol.
- **NOT** is `~A` (or `!A`) and inverts the input.
- **AND** is `A & B` (or `&&`): the output is 1 only when both inputs are 1.
- **OR** is `A | B` (or `||`): the output is 1 when at least one input is 1.
- **XOR** is `A ^ B`: the output is 1 when the inputs are different.
- **NAND, NOR and XNOR** are AND, OR and XOR followed by an inversion, written with `!` in front of the expression.
- NAND and NOR are drawn as the AND and OR gate symbols with a small circle (bubble) on the output.

---

## 3. Full adder and multi-bit adders

![Full adder](Full%20adder.png)

- A **combinational circuit** is a circuit made of gates whose output depends only on its current inputs.
- A **full adder** adds three single bits: `A`, `B` and the carry-in `Cin`. It gives a sum `S` and a carry-out `Cout`.
- **Sum:** `A` and `B` go through the first XOR, and its output goes through a second XOR with `Cin`.
- **Carry-out:** two AND gates (one on `A XOR B` with `Cin`, one on `A` with `B`) feed an OR gate.
- Chaining the carry-out of one full adder into the carry-in of the next gives a **ripple-carry adder**. For example, three full adders make a 3-bit adder.
- The carry ripples from the least significant bit to the most significant bit.

---

## 4. Multiplexers and the ternary operator

![Mux](Mux.png)

- A **multiplexer (mux)** selects one of several inputs using a select signal.
- In Verilog it is written with the **ternary operator**: a condition, then the value if it is true, then the value if it is false.
- A 4-input mux (inputs `a`, `b`, `c`, `d`) is written by **chaining** ternary operators, one for each select bit.
- The chain is checked in order: if `sel[0]` is set the output is `a`, otherwise `sel[1]` is checked for `b`, then `sel[2]` for `c`, and `d` is the default.
- This means the **highest priority goes to the first condition**.
- In hardware, the chained ternary becomes a chain of 2-input muxes (the lower diagram) which behaves like the single 4-input mux with a decoded select.

---

## 5. Introduction to Makerchip

![Intro to makerchip](Intro%20to%20makerchip.png)

- **Makerchip** (makerchip.com/ide) is a free, browser-based IDE for writing and simulating TL-Verilog, with nothing to install.
- Panes: **Editor**, **NAV-TLV** (code navigation), **Diagram**, **Viz** (visualization), **Waveform**, **Log** and a **TLV Macros Tutorial**.
- On compile, **SandPiper** (from Redwood EDA) translates the TL-Verilog into SystemVerilog. The log lists the generated files, and then the design is simulated.
- The example code defines a reusable `full_adder` macro and a `ripple_carry_adder` that repeats it for each bit position (`/slice`), with the width as a parameter.
- The diagram shows the slices connected in a chain, and the waveform shows the two operands and the result. For example, `0x4a + 0x8f = 0xd9`.
- **TL-Verilog basics:** signals start with `$`, hierarchy uses `/`, and plain Verilog signals such as `*reset` start with `*`.

---

## 6. Lab: combinational logic, vectors and mux

![Labs makerchip1](Labs_makerchip1.png)

We wrote one design that combines the earlier ideas:
- **Inverter:** `out1` is the inverse of `in1`.
- **Boolean expressions:** AND, OR and XOR of `in1` and `in2` give `out2`, `out3` and `out4`.
- **Vectors:** two 4-bit values (`in3` and `in4`) are added into a 5-bit result (`out5`) so the carry is not lost.
- **Multiplexers:** a single `sel` signal chooses between two single-bit inputs (`out6`) and between two 4-bit vectors (`out7`).
- The inputs are never assigned in the code, so Makerchip drives them with **random values**.
- The simulation is stopped after 40 clock cycles.
- In the waveform, `out1` is always the opposite of `in1`, the AND output is high only when both inputs are high, and the mux outputs follow one input or the other depending on `sel`.

---

## 7. Lab: combinational calculator

![Labs Combinational Calculator](Labs_Combinational%20Calculator.png)

- Two random values (`rand1` and `rand2`) are taken as the operands `val1` and `val2`, using only their lower 4 bits.
- The **sum, difference, product and quotient** are all calculated at the same time, as separate signals.
- A 2-bit operation signal `op` chooses which result is the output, using a chained ternary operator: **0 = sum, 1 = difference, 2 = product, 3 = quotient**.
- The diagram shows the two inputs and `op` feeding the four operations, which then feed the output.
- In the waveform the output changes in the same cycle as the inputs and operation change, because there is no clocked storage. This is the key property of combinational logic.
- Division is slower and larger in hardware than addition, but here it simply appears as another parallel block.

---

## Key Points Learnt

1. **Combinational logic depends only on the current inputs** and has no memory.
2. **Gates map directly to Verilog operators:** `~`, `&`, `|` and `^`. NAND, NOR and XNOR are the same operators with the result inverted using `!`.
3. **A full adder adds `A`, `B` and `Cin`** using two XORs (sum) and two ANDs plus an OR (carry-out).
4. **A ripple-carry adder chains full adders,** passing each carry-out to the next carry-in, and works for any width.
5. **A mux picks one input with a select signal** and is written in Verilog with the ternary operator.
6. **Chaining the ternary operator builds a multi-input mux** where the first condition has the highest priority and the last input is the default.
7. **Makerchip is a browser IDE** with editor, diagram, waveform and log panes, and it needs no installation.
8. **SandPiper converts TL-Verilog into SystemVerilog** before simulation.
9. **TL-Verilog conventions:** `$` for signals, `/` for hierarchy, `*` for plain Verilog signals, and unassigned inputs get random values.
10. **Vector results need extra bits:** adding two 4-bit values needs a 5-bit output to hold the carry.
11. **The calculator lab computes all operations in parallel** and uses a chained ternary on `op` to pick one result.
12. **Waveforms and diagrams are used to verify the design:** the outputs must match the expected logic for every input combination.
