# Identifiers, Error Conditions and 2-Cycle Calculator Labs in TL-Verilog

This class is a follow-up of the pipelined logic class, but with more focus on labs. We learned how TL-Verilog identifiers are named and typed, then answered an assignment question on ORing error conditions across a pipeline. After that, we put a calculator and a counter into a pipeline in Makerchip and changed it into a 2-cycle calculator that produces a result every other cycle.

## Table of Contents

1. [Identifiers and types in TL-Verilog](#1-identifiers-and-types-in-tl-verilog)
2. [Lab pipeline: the assignment question](#2-lab-pipeline-the-assignment-question)
3. [Error condition assignment: solution](#3-error-condition-assignment-solution)
4. [Counter and calculator in a pipeline](#4-counter-and-calculator-in-a-pipeline)
5. [Exercise 1: calculator and counter in Makerchip](#5-exercise-1-calculator-and-counter-in-makerchip)
6. [Lab: 2-cycle calculator](#6-lab-2-cycle-calculator)
7. [Exercise 2: 2-cycle calculator in Makerchip](#7-exercise-2-2-cycle-calculator-in-makerchip)
8. [Key Points Learnt](#key-points-learnt)

---

## 1. Identifiers and types in TL-Verilog

![Identifiers and types slide](Identifiers%20in%20TL-verilog.png)

In TL-Verilog, the type of an identifier is decided by its symbol prefix and by its case and delimitation style. An identifier such as `$pipe_signal` is built from a symbol prefix (`$`), a delimitation style (here the underscore) and tokens (the words between the delimiters).

- The first token must start with two alphabetic characters. These two characters decide which delimitation style the name uses.
- `$lower_case` is a pipe signal, `$CamelCase` is a state signal (technically this is "Pascal case"), and `$UPPER_CASE` is a keyword signal. The red box on the slide marks the first characters that decide the type.
- Numbers end tokens, and they may only come after the alphabetic characters. So `$base64_value` is good, but `$bad_name_5` is bad, because the number alone makes up the last token.
- Numeric identifiers are different from names. The slide shows `>>1`, which means "ahead by 1". We use this in the counter labs to read a signal's value from another cycle.
- The slide is cut off below this point, so we only note what is visible.

---

## 2. Lab pipeline: the assignment question

![Lab pipeline assignment question](Lab%20pipeline%20assignment.png)

This slide is the assignment question: "See if you can produce this". We have to build a pipeline named `|comp`, and the legend on the slide tells us how to read the diagram.

- The red circles are error conditions that we leave unassigned. They are `$bad_input` and `$illegal_op` in stage `@1`, `$over_flow` in stage `@3` and `$div_by_zero` in stage `@6`.
- The blue circles are the ORs. We have to create `$err1` in `@1`, `$err2` in `@3` and `$err3` in `@6`.
- Each OR combines the error conditions of its own stage with the error from the previous OR, so one signal collects all the errors that can happen in a computation pipeline.
- The stages in between (`@2`, `@4` and `@5`) have no logic of their own. The slide also links to this sandbox in Makerchip.

---

## 3. Error condition assignment: solution

![Error condition assignment in Makerchip](Error%20condition%20assignment.png)

This is the solution to the question, written in Makerchip. Each part of the code is explained in words.

| Part of the code | What it does |
|------------------|--------------|
| `\|comp` | Starts the pipeline named `comp` |
| `@1` and the `$err1` line | In stage 1, ORs `$bad_input` and `$illegal_op` into `$err1` |
| `@3` and the `$err2` line | In stage 3, ORs `$err1` with `$over_flow` into `$err2` |
| `@6` and the `$err3` line | In stage 6, ORs `$err2` with `$div_by_zero` into `$err3` |
| `\|\|` | The logical OR, which is 1 if any one of its inputs is 1 |
| `*passed` and `*failed` | Makerchip's control signals. The simulation passes (ends) after more than 40 cycles, and `*failed` is held at 0 |

- The error conditions (`$bad_input`, `$illegal_op`, `$over_flow` and `$div_by_zero`) are never assigned, exactly as the question says. In the diagram they appear as inputs (the `$r_` boxes) in the stage before they are used.
- `$err1` is calculated in `@1` but used in `@3`, so it has to wait for two stages. Nothing extra needs to be written for this. The empty `@2` box in the diagram carries it with a flip-flop, which is the implied flip-flop idea from the last class. The same happens for `$err2`, which passes through the empty `@4` and `@5` boxes before reaching `@6`.
- The diagram matches the one in the question, so the answer is correct.

---

## 4. Counter and calculator in a pipeline

![Counter and calculator in a pipeline slide](Exercise1.png)

This is the instruction slide for the first exercise. It has three steps: put the calculator and the counter in stage `@1` of a `|calc` pipeline, check the log, the diagram and the waveform, and confirm the save.

- The calculator in the diagram does four operations (add, subtract, multiply and divide) on `$val1` and `$val2` at the same time. A 4-to-1 multiplexer then selects one result as `$out`, controlled by `$op`.
- When `$reset` is high, the output is forced to 32 bits of zero (`32'b0` on the slide).
- The counter is a feedback loop: it adds 1 to its own previous value, and reset sets it back to 0.
- Everything sits in the same stage (`@1`), so there are no flip-flops between the calculator and the counter yet.

---

## 5. Exercise 1: calculator and counter in Makerchip

![Exercise 1 in Makerchip](Counter%20and%20calculator%20in%20pipeline.png)

Here the slide is implemented in Makerchip, so the code is the solution to exercise 1.

- `$reset = *reset` connects Makerchip's reset signal to a TL-Verilog signal. Everything in stage `@1` runs inside the `|calc` pipeline.
- `$val1`, `$val2` and `$op` are our inputs. They are taken from the random signals Makerchip provides (`$rand1`, `$rand2` and `$rand3`), which gives us a different test input every cycle. The random values are narrow (4 bits for the values and 2 bits for the operation), so the upper bits of the 32-bit values are zero.
- `$sum`, `$diff`, `$prod` and `$quot` are the four calculator operations (`+`, `-`, `*` and `/`) on `$val1` and `$val2`. All four are calculated every cycle.
- `$out` is the 4-to-1 multiplexer. It is built from nested `? :` conditions: if reset is high the output is 0, and otherwise `$op` of 0, 1, 2 or 3 picks sum, difference, product or quotient.
- `$count` is the resettable counter. It is 0 during reset, and otherwise it takes its value from the previous cycle (`>>1$count`) and adds 1.
- As before, `*passed` ends the simulation after 40 cycles.

In the waveform, we can see that the counter goes up by one each cycle after reset is released. At the cursor, `$rand3` = 1 so `$op` selects the difference, and `$out` equals `$diff` (the value ends in `f7`, which is the 32-bit form of 3 − 12 = −9). Negative differences show up as large numbers because of this two's complement form.

---

## 6. Lab: 2-cycle calculator

![2-cycle calculator slide](exercise2.png)

The slide explains why we need this: at high frequency, one calculation may not fit in a single cycle, so we might need to calculate only every other cycle. The numbered circles in the diagram match the numbered steps, so we explain each step.

1. **Change the alignment of `$out`.** We feed `$out` back to the input with a `>>2` (two cycles earlier). This gives the calculation two cycles to finish before its result is reused, so `$out` is calculated every other cycle.
2. **Change the counter to single-bit.** A 1-bit counter flips between 0 and 1, which indicates every other cycle.
3. **Connect `$valid`.** `$valid` clears the output in the alternate cycles, so we only see results in the cycles when it is high.
4. **Retime the mux to `@2`.** The mux is moved one stage later to ease timing. As we learned with retiming, this is only a physical change and has no functional change.
5. **Verify the behavior in the waveform.**
6. **Save.**

---

## 7. Exercise 2: 2-cycle calculator in Makerchip

![Exercise 2 in Makerchip](Exercise%202.png)

This is the solution to the 2-cycle calculator lab. It starts from exercise 1, with the changes from the slide marked as comments in the code.

- **Feedback from 2 cycles earlier.** `$val1` now comes from `>>2$out` instead of a random input. So the output of one calculation becomes the first operand of the next one, two cycles later. `$val2` and `$op` still come from random inputs.
- **Same four operations.** `$sum`, `$diff`, `$prod` and `$quot` are unchanged.
- **Single-bit counter.** The counter is replaced with `$valid`, which is a 1-bit signal that is 0 in reset and otherwise adds 1 to its previous value (`>>1$valid`). With only one bit, it wraps around and toggles every cycle, so it is high every other cycle.
- **Mux retimed to `@2`.** The `$out` mux is now under the `@2` stage marker. It outputs 0 when reset is high or `$valid` is low (`$reset || !$valid`), and otherwise selects the result by `$op` as before.

In the waveform, `$valid` toggles every cycle and `@2$out` has a result only in the alternate cycles, with 0 in between. The diagram has the logic in `@1`, the mux in `@2` and the output going to `@3`, which matches the retimed design from the slide.

---

## Key Points Learnt

1. A TL-Verilog identifier has a symbol prefix, a delimitation style and tokens, and its type is decided by the case style: `$lower_case` is a pipe signal, `$CamelCase` is a state signal and `$UPPER_CASE` is a keyword signal.
2. The first token must start with two alphabetic characters, and numbers can only end a token, so `$base64_value` is good but `$bad_name_5` is bad.
3. `>>1` and `>>2` are numeric identifiers that refer to a signal's value from earlier cycles, which is how we build counters and feedback.
4. The logical OR (`||`) combines error conditions, and chaining `$err1`, `$err2` and `$err3` across stages collects every error in a pipeline into one signal.
5. A signal used in a later stage than where it was calculated is carried automatically, so empty stage boxes with implied flip-flops appear in the diagram.
6. The calculator calculates all four operations in parallel, and `$op` selects one result through a 4-to-1 mux built from `? :` conditions.
7. A resettable counter is written by adding 1 to its own previous value (`>>1`), and reset sets it to 0.
8. At high frequency we may need a result only every other cycle, so we feed `$out` back with `>>2`, use a 1-bit `$valid` counter and clear the output when it is low.
9. Retiming the mux to `@2` eases timing without changing the function, because staging is only a physical attribute.
10. The log, diagram and waveform together verify the design, and the diagram should match the one given in the question.
