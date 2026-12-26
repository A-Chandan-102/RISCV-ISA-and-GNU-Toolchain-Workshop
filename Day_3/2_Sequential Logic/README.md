# Sequential Logic and the Sequential Calculator

This class introduced sequential logic using the Fibonacci series as an example, followed by a lab on a free-running counter and the Fibonacci series in Makerchip. It then covered how values are written in Verilog and ended with a lab on a sequential calculator.

---

## Table of Contents
- [1. Sequential logic](#1-sequential-logic)
- [2. Fibonacci series as a sequential circuit](#2-fibonacci-series-as-a-sequential-circuit)
- [3. Lab: counter and Fibonacci series](#3-lab-counter-and-fibonacci-series)
- [4. Verilog syntax: values](#4-verilog-syntax-values)
- [5. Lab: sequential calculator](#5-lab-sequential-calculator)
- [Key Points Learnt](#key-points-learnt)

---

## 1. Sequential logic

![Sequential logic](Sequential%20logic.png)

- Unlike combinational logic, **sequential logic is sequenced by a clock signal** and can remember a state.
- The basic storage element is the **D flip-flop**. On every **rising clock edge** it moves its input (the *next state*) into its output (the *current state*).
- Between clock edges the state does not change, so the circuit updates once per clock cycle.
- The circuit is built to enter a **known state in response to a reset signal**. Reset is held high for the first few cycles and then released.

---

## 2. Fibonacci series as a sequential circuit

![Fibonacci series](Fibonacci%20series.png)

- The Fibonacci series is a good example because each value depends on earlier values: **the next value is the sum of the previous two** (1, 1, 2, 3, 5, 8, 13, ...).
- The circuit uses an **adder** and **flip-flops** connected in a chain. The adder adds the previous value and the one before that, and its result is stored in the flip-flop on the next clock edge.
- Each flip-flop in the chain holds the value from one more cycle ago, which is how the circuit "remembers" the last two numbers.
- The waveform shows the signal `$num` changing once per clock cycle: 1, 2, 3, 5, 8, ...

---

## 3. Lab: counter and Fibonacci series

![Lab fibonaaci and counter](Lab%20fibonaaci%20and%20counter.png)

The lab has two parts:
- **Free-running counter:** a flip-flop holds `$cnt`. Its output goes through an adder (+1) and a mux controlled by `$reset`. When reset is high the counter loads 0, otherwise it loads the incremented value.
- **Fibonacci series:** the same structure, but on reset the value is 1, and otherwise it is the sum of the value from one cycle ago and the value from two cycles ago.
- The code is added to the saved sandbox in Makerchip, and we confirm that it auto-saves.
- TL-Verilog needs **3-space indentation, with no tabs**.

![lab fib and counter](lab%20fib%20and%20counter.png)

Results in Makerchip:
- **Editor:** one line each for the Fibonacci series (`$num`) and the free-running counter (`$count`), both 32 bits wide and both using `$reset` to choose the starting value.
- **Waveform (values in hexadecimal):**
  - `$count` goes `0, 1, 2, 3 ... a, b, c ...`, increasing by 1 every cycle after reset is released.
  - `$num` goes `1, 2, 3, 5, 8, d, 15, 22, 37, 59, 90, e9, ...`, which is 1, 2, 3, 5, 8, 13, 21, 34, 55, 89, 144, 233 in decimal, so it matches the Fibonacci series.
- **Diagram:** the `@0` stage holds the logic, and the `@1` and `@2` blocks show the same signal being used again one and two cycles later. This is where "the value from 1 cycle ago" and "2 cycles ago" come from.

---

## 4. Verilog syntax: values

![Verilog syntax](Verilog%20syntax.png)

- A Verilog value is written as **width, base, value**. For example, a 16-bit hexadecimal value is written with the size, then `'h`, then the digits.
- Base letters: `h` for hexadecimal, `d` for decimal and `b` for binary.
- `'0` means all zeros (the width comes from the context), and `'X` means all **don't-care** bits.
- A decimal value can be sized, for example a 16-bit decimal 5, and a binary value can contain don't-care bits, for example a 5-bit value with some bits marked `X`.
- A plain `1` is a **32-bit signed** value.
- The **simulator used in this class**:
  - zero-extends or truncates when widths do not match, without any warning.
  - uses 2-state simulation, so there are no `X` values.

---

## 5. Lab: sequential calculator

![Sequential calculator](Sequential%20calculator.png)

- A real calculator **remembers the last result and uses it for the next calculation**. We change the earlier combinational calculator so that it does this.
- Steps for the lab:
  1. Return to the calculator code.
  2. Update it to perform a new calculation every cycle, where the first operand `$val1` is the **result of the previous calculation**.
  3. Reset `$out` to zero.
  4. Copy the code and save it outside Makerchip, to be safe.
- The diagram shows `$val1` and `$val2` feeding four operations (sum, difference, product and quotient). The operation select `$op` picks one of them, a mux with `$reset` forces the output to zero, and `$out` is stored in a flip-flop whose output goes back to `$val1`.

![Lab Seq Calc](Lab%20Seq%20Calc.png)

Results in Makerchip:
- **Inputs:** `$val2` is a random 4-bit value, and the first operand `$val` is `0` on reset and otherwise the previous cycle's `$out`.
- **Operations:** sum, difference, product and quotient are all calculated each cycle. The quotient has a check for a zero divisor, so it returns 0 instead of dividing by zero.
- **Output:** a chained ternary on `$op` selects sum, difference, product or quotient, and `$out` is 0 during reset.
- **Waveform:** the value of `$out` in one cycle shows up as `$val` in the next cycle, which confirms the feedback through the flip-flop. The simulation stops after 40 cycles.
- **Diagram:** the random inputs are generated one stage earlier (`@-1`), the calculation happens in `@0`, and the result is stored for the next cycle (`@1`).

---

## Key Points Learnt

1. **Sequential logic is driven by a clock,** and its outputs depend on both the current inputs and the stored state.
2. **A D flip-flop copies its input to its output on the rising clock edge** and holds it until the next edge.
3. **Reset puts the circuit into a known starting state.**
4. **The Fibonacci series needs memory:** each value is the sum of the previous two, so flip-flops hold the older values.
5. **A free-running counter is a flip-flop, an adder (+1) and a reset mux** feeding back to itself.
6. **In TL-Verilog, `>>1` and `>>2` refer to a signal's value one and two cycles ago,** which is how feedback and the Fibonacci series are written.
7. **TL-Verilog needs 3-space indentation (no tabs),** and Makerchip sandboxes should be saved or copied outside to be safe.
8. **Verilog values are written as width, base and value** (`h` hex, `d` decimal, `b` binary), with `'0` for all zeros and `X` for don't-care.
9. **Our simulator zero-extends or truncates mismatched widths without warning** and is 2-state (no `X`), so widths must be checked carefully.
10. **The sequential calculator feeds the previous output back as the first operand,** so each result is used in the next calculation.
11. **A zero-divisor check keeps the quotient safe** when the second operand is 0.
12. **Waveforms confirm the behaviour:** the counter increments every cycle, `$num` follows the Fibonacci series, and the calculator's `$out` becomes the next `$val`.
