# Pipelined Logic and Re-Timing in TL-Verilog

This class covers pipelining, using Pythagoras' theorem as the example circuit. We looked at how a calculation can be split across clock cycles, how TL-Verilog (Transaction-Level Verilog) describes that with timing stages instead of hand-written flip-flops, and how it compares with SystemVerilog. We then used Makerchip to run the circuit without and with pipelining, and changed the stages to see flip-flops and feedback paths in the diagram.

## Table of Contents

1. [A simple pipeline: Pythagoras in hardware](#1-a-simple-pipeline-pythagoras-in-hardware)
2. [SystemVerilog vs. TL-Verilog](#2-systemverilog-vs-tl-verilog)
3. [Retiming: easy and safe](#3-retiming-easy-and-safe)
4. [High frequency with a pipeline](#4-high-frequency-with-a-pipeline)
5. [Non-pipelined Pythagoras in Makerchip](#5-non-pipelined-pythagoras-in-makerchip)
6. [Pipelined Pythagoras in Makerchip](#6-pipelined-pythagoras-in-makerchip)
7. [Implying flip-flops and feedback loops](#7-implying-flip-flops-and-feedback-loops)
8. [Key Points Learnt](#key-points-learnt)

---

## 1. A simple pipeline: Pythagoras in hardware

![A simple pipeline slide](Simple%20pipeling.png)

We compute Pythagoras' theorem in hardware, `c = sqrt(a^2 + b^2)`.

- The first diagram is purely combinational: the whole calculation happens in one go.
- In the second diagram we distribute the calculation over three cycles by adding flip-flops after the squares and before `sqrt`.
- Each cycle then does one piece of the work: squares, then sum, then square root.

---

## 2. SystemVerilog vs. TL-Verilog

![SystemVerilog vs TL-Verilog slide](Comparision.png)

The slide shows the same three-stage pipeline in both languages.

- In SystemVerilog, every signal is repeated for each stage, and the flip-flops are written by hand with `always_ff`. This makes the code long and bug prone.
- In TL-Verilog, each signal is written once, and the stage markers `@1`, `@2` and `@3` imply the flip-flops.
- So in TL-Verilog the function performed and its timing are visible in the same few lines, and the code is much shorter (the slide marks about 3.5x).

---

## 3. Retiming: easy and safe

![Retiming slide](Retiming.png)

Both versions on the slide are the same logic, and the "==" sign means they behave identically.

- Only the stage numbers differ between the two. Changing them moves the flip-flops in the diagram.
- Nothing in the logic is rewritten, so retiming is easy and safe.
- As the slide says, staging is a physical attribute and has no impact on behavior.

---

## 4. High frequency with a pipeline

![High frequency slide](Frequency%20changes.png)

This slide is from the lecture on the advantages of pipelined logic.

- The top circuit has flip-flops only at the input and output, so one long path must finish within one clock period. This limits it to a slow clock.
- The bottom circuit has extra flip-flops, so each piece of logic between them is shorter. The clock can run faster, as the extra cycles in its waveform show.
- A faster clock means more data processed in the same time.

---

## 5. Non-pipelined Pythagoras in Makerchip

![Non-pipelined Makerchip screenshot](Non%20pipelined.png)

This is the first Makerchip run, with all the calculation in a single stage.

- The code includes `sqrt32.v` for the square root, and the simulation stops after 40 cycles.
- The signal widths are kept small, so the squares, the sum and the root only need as many bits as their values.
- In the waveform, all the signals change in the same cycle. For example, the cursor shows `$aa` = `f` and `$bb` = `9` (hex) giving `$cc` = `11`, which matches 15² + 9² = 306 and sqrt(306) ≈ 17.
- The diagram shows one logic box (`@1`) after the input registers, so there is no pipelining inside the calculation.

---

## 6. Pipelined Pythagoras in Makerchip

![Pipelined Makerchip screenshot](Pipelined.png)

Now the same code is split into the three stages from the slide: squares at `@1`, sum at `@2` and square root at `@3`.

- The waveform signals no longer change together. `$cc` appears a few cycles after its inputs.
- The diagram has a box for each stage, with flip-flops between them. We did not write any flip-flop code, because the stage markers imply them.

---

## 7. Implying flip-flops and feedback loops

![Implying flip-flops and feedback loops](Implying%20flipflops%20and%20feedback.png)

Here we changed the code to see how the diagram reacts.

- Spreading the stages out leaves empty stage boxes (`@1` and `@3`) in the diagram. Nothing is calculated there, but the values pass through, so flip-flops are implied.
- We also made one multiplication use an earlier-cycle value of `$aa` (the `>>4` in the code). The highlighted path in the diagram shows this as a feedback path.
- Part of the diagram is cut off at the top of the screenshot, so we describe only what is visible.
- The diagram is a useful way to check the logic that our code implies.

---

## Key Points Learnt

1. Pipelining splits a calculation (here Pythagoras' theorem) across several clock cycles using flip-flops between the logic blocks.
2. We distributed `sqrt(a^2 + b^2)` over three cycles: squares, then sum, then square root.
3. TL-Verilog describes timing with stage markers (`@1`, `@2`, `@3`) instead of hand-written flip-flops, so the code shows both the function and its timing.
4. Compared with SystemVerilog, the TL-Verilog version needs far less code, and SystemVerilog is more bug prone because every stage needs its own signals and registers.
5. Retiming means changing the stage numbers only. It changes the physical staging but not the behavior, so it is easy and safe.
6. More pipeline stages mean less logic between flip-flops, so the clock can run faster and more data can be processed.
7. In Makerchip, the non-pipelined circuit computes everything in one stage, while the pipelined version shows its results a few cycles after the inputs.
8. Spreading the stages out leaves empty stage boxes in the diagram, which means flip-flops are implied there.
9. Using an earlier-cycle value of a signal (`>>4`) gives a feedback path in the diagram.
10. The diagram is useful for seeing the logic that our code implies.
