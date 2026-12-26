# Combinational Logic with TL-Verilog and Makerchip

This class covered logic gates, adders and multiplexers, and then built the same ideas in TL-Verilog on the online Makerchip IDE, ending with a combinational calculator.

---

## Table of Contents
- [1. Getting started](#1-getting-started)
- [2. Logic gates and adders](#2-logic-gates-and-adders)
- [3. Multiplexers](#3-multiplexers)
- [4. Makerchip and labs](#4-makerchip-and-labs)
- [Key Points Learnt](#key-points-learnt)

---

## 1. Getting started

![Opened github](Opened%20github.png)

- Overview of what we will cover in the day.
- Opened the workshop repository on GitHub: `stevehoover/RISC-V_MYTH_Workshop` (the MYTH workshop by Redwood EDA and VSD).
- The repository is 100% TL-Verilog and contains the calculator shell, the RISC-V shell, reference solutions and a library folder.
- Intro labs need no starter code and can be done directly on Makerchip.

---

## 2. Logic gates and adders

![Boolean operators](Boolean%20operators.png)

- Basic gates and their Verilog operators: NOT `~`, AND `&`, OR `|`, XOR `^`.
- NAND, NOR and XNOR are AND, OR and XOR with the output inverted using `!`.

![Full adder](Full%20adder.png)

- A **full adder** adds `A`, `B` and a carry-in `Cin`.
- Sum `S`: two XOR gates.
- Carry-out `Cout`: two AND gates feeding an OR gate.
- Chaining full adders (carry-out into the next carry-in) gives a multi-bit adder, such as a 3-bit adder.

---

## 3. Multiplexers

![Mux](Mux.png)

- A mux selects one of several inputs using a select signal.
- It is written with the **ternary operator**: condition ? value if true : value if false.
- For many inputs the ternary operator is **chained**, which is the same as a chain of 2-input muxes.
- The first condition has the highest priority, and the last input is the default.

---

## 4. Makerchip and labs

![Intro to makerchip](Intro%20to%20makerchip.png)

- Makerchip (makerchip.com) is a browser IDE for TL-Verilog.
- Panes: editor, diagram, waveform, log and visualization.
- The code is translated to SystemVerilog and simulated.
- Example opened: a ripple-carry adder built from full adder slices, with the waveform showing the operands and the result.
- In TL-Verilog, signals start with `$` and hierarchy uses `/`.

![Labs makerchip1](Labs%20makerchip1.png)

- **Lab 1** covered an inverter, boolean expressions (AND, OR, XOR), a vector addition (5-bit result to hold the carry) and muxes for a single bit and a 4-bit vector.
- Inputs are not assigned, so Makerchip drives them with random values.
- The waveform and diagram were used to verify each output.

![Labs Combinational Calculator](Labs%20Combinational%20Calculator.png)

- **Combinational calculator:** sum, difference, product and quotient of two random 4-bit values are computed at the same time.
- A 2-bit operation signal selects the output through a chained ternary: 0 sum, 1 difference, 2 product, 3 quotient.
- The output changes in the same cycle as the inputs, which shows the circuit is combinational.

---

## Key Points Learnt

1. **Combinational logic depends only on the current inputs,** with no memory.
2. **Gates map to Verilog operators:** `~`, `&`, `|`, `^`, and NAND, NOR and XNOR use `!`.
3. **A full adder** uses two XORs, two ANDs and an OR, and chaining them gives a ripple-carry adder.
4. **A mux uses the ternary operator,** and chaining it gives a multi-input mux with the first condition as the highest priority.
5. **Makerchip compiles and simulates TL-Verilog** and shows the code, diagram and waveform together.
6. **The calculator lab computes all operations in parallel** and selects one result with a chained ternary.
