# Validity, Clock Gating and Calculator Labs in TL-Verilog

This class introduces validity in TL-Verilog, which tells the design when the values in a pipeline are meaningful, and shows how it leads to clock gating and power saving. We went through a Makerchip tutorial that builds a distance accumulator from the Pythagoras pipeline. Then two labs on the calculator were solved: a 2-cycle calculator with validity, and a calculator with single-value memory.

## Table of Contents

1. [Validity](#1-validity)
2. [Clock gating](#2-clock-gating)
3. [Distance accumulator: the design](#3-distance-accumulator-the-design)
4. [Distance accumulator: code and waveform](#4-distance-accumulator-code-and-waveform)
5. [Lab: 2-cycle calculator with validity](#5-lab-2-cycle-calculator-with-validity)
6. [Calculator with validity: code and waveform](#6-calculator-with-validity-code-and-waveform)
7. [Lab: calculator with single-value memory](#7-lab-calculator-with-single-value-memory)
8. [Calculator with memory: code and waveform](#8-calculator-with-memory-code-and-waveform)
9. [Key Points Learnt](#key-points-learnt)

---

## 1. Validity

![Validity slide](Validity.png)

Validity means that the values in a pipeline are meaningful at a given moment. In a pipeline, a stage may be holding old or unused data, and a valid signal marks the cycles when the data really is a transaction we care about.

- In the slide, the highlighted `$valid = ...;` line creates the valid signal, and `?$valid` is a "when condition". Everything written below it is only active when `$valid` is true.
- The calculation is still the same Pythagoras pipeline from before, split across `@1`, `@2` and `@3`. Validity only adds the condition around it.
- The slide lists what validity provides: easier debug, cleaner design, better error checking and automated clock gating.
- In the waveform on the slide, the values only appear in the stage where a valid transaction currently is, and the other signals show unknown values (`xxx`). So we can see at a glance which stage is doing real work.

---

## 2. Clock gating

![Clock gating slide](Clock%20gating.png)

Clock gating is a power-saving feature. It stops the clock from reaching parts of the circuit when they are not doing anything meaningful.

- **The problem:** clock signals are distributed to every flip-flop, and a clock toggles twice per cycle. All this toggling consumes power, even when the data in the flip-flops is not useful.
- **The solution:** clock gating avoids toggling the clock signals. In the diagram, the blue boxes are the gates on the clock lines, and the small pulse drawn next to each shows that the clock only passes through at certain times.
- TL-Verilog can produce fine-grained gating (or enables) for us. This is where validity helps: the `?$valid` when condition tells the tool when the logic does not matter, so the gating can be generated automatically instead of being written by hand.

---

## 3. Distance accumulator: the design

![Distance accumulator figure](Distance%20accumilator.png)

This is from a tutorial inside Makerchip (the "TUTORIAL-ALIGN" tab). We build a distance accumulator on top of the Pythagoras pipeline, which gives a running total distance. The text of the tutorial says the new logic is shown in purple in the figure.

- The pipeline from the earlier classes computes `$cc` (the distance for one pair of `$aa` and `$bb`) in `|calc`. The accumulator adds each new `$cc` to the running total `$tot_dist`.
- Because `$tot_dist` holds state, it needs a feedback path. The loop at the bottom of the figure carries the old total back to the adder, which is why the tutorial text says a reset value must be supplied. The `$reset` signal comes from a separate `|default` pipeline and sets the total back to 0.
- The mux decides what the total becomes. With reset it becomes 0, when `$valid` is true it becomes the old total plus the new `$cc`, and otherwise it keeps the old total.
- The screenshot is part of a video, and the end of the tutorial text is cut off, so we only describe what is visible.

---

## 4. Distance accumulator: code and waveform

![Distance accumulator code and waveform](Distance%20accumilator%20code%20and%20graph.png)

This is the solution, implemented in Makerchip. Only part of the code is visible in the screenshot (the lower part of the squares and the new stage).

The Pythagoras code is changed in two steps:

1. **Add `?$valid` at the beginning of the pipeline code.** This puts the whole calculation under the when condition, so the logic only matters for valid cycles.
2. **Add the stage 4 code for the total distance.** `$tot_dist` is a 64-bit signal, so the total has room to grow. It is made with a mux that has three cases:
   - **reset:** the total is cleared to 0. The `*reset` uses the star notation to reach the reset from the SystemVerilog side.
   - **valid:** the total becomes the previous cycle's total (`>>1$tot_dist`) plus the new `$cc`.
   - **invalid:** the total keeps its previous value.

About the inputs: `$aa` and `$bb` are never assigned in the code. Makerchip gives such unassigned signals random values, so we get different test inputs every cycle.

In the waveform, `$valid` goes high and low, and `$tot_dist` only changes in the valid cycles. For example, the first total is `f`, the next valid `$cc` is `a`, and the total becomes `19` (hex), which is `f + a`. During invalid cycles it holds its value. The diagram at the top shows the new stage added to the pipeline.

---

## 5. Lab: 2-cycle calculator with validity

![2-cycle calculator with validity slide](Lab%20Calculator%20with%20validity.png)

This is the lab question. It reuses the 2-cycle calculator from the last class, but now we use validity instead of zeroing the output.

1. **Use `$valid_or_reset` as a when condition.** It is made by ORing `$valid` and `$reset`, and it is used as a when condition for the calculation instead of zeroing `$out`. In the diagram, the dashed box shows the logic that is now under the when condition, and the red cross marks the gate that used to zero the output, which we no longer need. We include `$reset` in the condition so the logic is also active during reset and the reset can still clear the output.
2. **Verify the behavior in the waveform.**

The small code box on the slide is for reference. It shows how `?$valid` is written above the logic it controls.

---

## 6. Calculator with validity: code and waveform

![Calculator with validity code and waveform](lab%20Calculator%20with%20validity%20code%20and%20waveform.png)

This is the solution to the lab. First come the notes about the file structure and the notations in the code.

| Item | What it means |
|------|---------------|
| `1d:` in the first line | The version of the TL-Verilog syntax. `1d` is the latest version |
| `tl-x.org` in the first line | The URL of the TL-Verilog documentation |
| `m4_makerchip_module` | `m4_` means macro preprocessing is enabled. This macro expands into the module setup (clock, reset, cycle count and so on), and we can see the full expansion, with its inputs and outputs, in the Nav-TLV tab |
| `\SV` and `\TLV` | `\SV` marks SystemVerilog code, which TL-Verilog just passes along as it is. `\TLV` marks the beginning of the TL-Verilog part |
| Star notation (`*reset`, `*passed`, `*failed`, `*cyc_cnt`) | A `*` means we are using a SystemVerilog signal from the module, rather than a TL-Verilog `$` signal |
| `*passed` line | The simulation ends when the cycle count passes 40, so this line sets the number of cycles we use |
| `*failed` line | Held at 0, which means the test never reports a failure |

The calculator code is the 2-cycle calculator with these changes:

- `$valid` is the 1-bit counter that toggles every cycle, so it is high every other cycle.
- `$valid_or_reset` is `$valid` ORed with `$reset`, and `?$valid_or_reset` above the stage `@1` logic is the when condition.
- `$val1` comes from `>>2$out`, and `$val2` and `$op` come from random inputs. The four operations are calculated in `@1`.
- In `@2`, the output mux still outputs 0 for reset and otherwise selects by `$op`. It no longer needs the `$valid` check, because the when condition takes care of the invalid cycles.

In the waveform, the calculation signals only show real values in the valid cycles, and in the alternate cycles they appear dimmed, which is how the waveform shows that the when condition is off. The result is still a calculation every other cycle, as in the 2-cycle lab. The diagram shows the `$valid_or_reset` box in `@1` feeding the logic.

---

## 7. Lab: calculator with single-value memory

![Calculator with single-value memory slide](Lab%20calculator%20with%20memory.png)

This is the lab question. Calculators have "mem" and "recall" operations to remember a value and bring it back later. The slide has four steps:

1. **Extend `$op` to 3 bits.** With only 2 bits we could only choose 4 operations (sum, difference, product, quotient). Memory and recall are 2 more, so we need 3 bits. In the diagram, recall is input 4 and mem is 5.
2. **Add a memory mux.** The red path in the diagram shows `$mem`. Its mux either stores a new value (when the operation is mem) or keeps the old one, which is fed back with `>>2`, the same two-cycle feedback as `$out`.
3. **Select the recall value in the output mux.** The output mux gets one more input, the stored `$mem`, which is selected by the recall operation.
4. **Verify the behavior in the waveform.**

---

## 8. Calculator with memory: code and waveform

![Calculator with memory code and waveform](lab%20calculator%20with%20memory%20waveform%20and%20code.png)

This is the solution to the lab, built on the calculator with validity.

- `$op` is now 3 bits wide, taken from a 3-bit random input. The valid and when-condition logic is the same as in the previous lab.
- **Memory mux (in `@2`).** `$mem` is 0 during reset. If `$op` is binary `101` (5, the mem operation), it stores `$val1`. Otherwise it keeps its earlier value, which is `>>2$mem`.
- **Output mux (in `@2`).** `$out` is 0 during reset. Operations 0 to 3 select sum, difference, product and quotient, as before. Operation 4 (binary `100`, the recall) outputs the stored `>>2$mem`. For any other operation code, the output keeps its earlier value from two cycles ago (`>>2$out`).

In the waveform, `$mem` stays at 0 until a mem operation (`$op` = 5) happens, and after that it holds the stored value (`f_fff1` in hex) while other operations run. The `$out` row shows results only in the valid cycles. The diagram has the `$mem` and `$out` muxes in `@2`, followed by the `@3` and `@4` boxes.

---

## Key Points Learnt

1. Validity means the values in a pipeline are meaningful, and a `$valid` signal marks the cycles in which they are.
2. `?$valid` is a when condition, and everything below it is only active when it is true. This gives easier debug, a cleaner design, better error checking and automated clock gating.
3. Clock gating saves power by stopping the clock from toggling in flip-flops that are not doing anything meaningful, and TL-Verilog can generate fine-grained gating from validity.
4. Unassigned signals such as `$aa` and `$bb` get random values from Makerchip, which gives us test inputs for free.
5. The first line `\m4_TLV_version 1d: tl-x.org` gives the latest syntax version and the documentation URL, and `m4_` enables macro preprocessing, which we can see expanded in the Nav-TLV tab.
6. `\SV` marks SystemVerilog code that is passed along as it is, and the star notation (`*`) refers to SystemVerilog signals, for example `*passed` (which sets the number of cycles we use) and `*reset`.
7. A distance accumulator is built from the Pythagoras code by adding `?$valid` at the beginning and a total-distance stage with a mux for the reset, valid and invalid cases.
8. State needs a reset value and a feedback path, so `$tot_dist` uses its previous value (`>>1`) and is cleared by reset.
9. In the calculator with validity, `$valid_or_reset` as the when condition replaces zeroing `$out`.
10. For the calculator with memory, `$op` is extended to 3 bits, a memory mux stores `$val1` on the mem operation, and the output mux gets a recall input.
