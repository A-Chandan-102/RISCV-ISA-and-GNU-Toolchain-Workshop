# Pipelined Logic and Re-Timing in TL-Verilog

This class covers pipelining, using Pythagoras' theorem as the example circuit. We looked at how a calculation can be split across clock cycles, how TL-Verilog (Transaction-Level Verilog) describes that with timing stages instead of hand-written flip-flops, and how it compares with SystemVerilog. We then used Makerchip to run the circuit with and without pipelining, and changed the code to see empty stage blocks (implied flip-flops) and feedback loops in the diagram. Before this, we learned sequential logic with the Fibonacci series as the example, built a counter in Makerchip, and practised Verilog syntax with a sequential calculator.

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

We start with a familiar calculation, Pythagoras' theorem, `c = sqrt(a^2 + b^2)`, and ask how to build it in hardware.

- The first diagram is purely combinational. The inputs `a` and `b` go through the squaring blocks, the adder and `sqrt` in one go, so the output is only correct after the delay of the whole chain.
- That total delay limits how fast the circuit can be clocked, because every block must finish within one clock period.
- To fix this, the second diagram distributes the calculation over three cycles by adding flip-flops after the squares and before `sqrt`.
- Each cycle now does one piece of the work: squares, then sum, then square root. While one input is in the square-root stage, the next input can already be in the squaring stage, so the pipeline works on several inputs at once.

---

## 2. SystemVerilog vs. TL-Verilog

![SystemVerilog vs TL-Verilog slide](Comparision.png)

The slide shows the same three-stage Pythagoras pipeline written in both languages.

**RTL vs timing-abstract.** SystemVerilog is an RTL (register transfer level) description. We have to write the registers and the signals between them ourselves, so the timing is mixed into the code. TL-Verilog is a timing-abstract description. We write what each calculation is, and the timing is just a stage label attached to it.

**The theorem in TL-Verilog.** The pipeline is named `|calc`, and its signals start with `$`. The squares of `$aa` and `$bb` are in stage `@1`, their sum is in stage `@2`, and the square root is in stage `@3`. The flip-flops between these stages are implied by the markers, so we do not write them.

**Code reduction, function and timing.**

- In SystemVerilog, each signal is repeated for every stage, with a name for each stage, and the flip-flops are written by hand with `always_ff`. The function being performed is spread across many lines.
- In TL-Verilog, each signal is written once, so the code is much shorter (the slide marks about 3.5x). Both the function performed and the timing are clear from the same few lines.

**Bug-proneness.** SystemVerilog is more bug prone. With so many stage-specific names and hand-written registers, it is easy to use a signal from the wrong stage or forget a register, and the code still compiles.

---

## 3. Retiming: easy and safe

![Retiming slide](Retiming.png)

Both versions on the slide are the same logic, and the "==" sign means they behave identically.

- Only the stage numbers differ between the two. Changing a number moves the flip-flops in the diagram, and the logic is not rewritten.
- The stage numbers do not need to be consecutive or the same for related calculations, as the second version shows.
- In SystemVerilog, moving a calculation to another stage means moving registers and renaming signals, which is risky. In TL-Verilog, it is a change to one number, so retiming is easy and safe.
- As the slide says, staging is a physical attribute and has no impact on behavior. It decides where the flip-flops go, not what is calculated.

---

## 4. High frequency with a pipeline

![High frequency slide](Frequency%20changes.png)

This slide is from the lecture on the advantages of pipelined logic. It shows why we pipeline at all.

- The top circuit has flip-flops only at the input and output, so one long path (square, add, square root) must finish within one clock period. This limits it to a slow clock.
- The bottom circuit has extra flip-flops, so each piece of logic between two flip-flops is shorter. A shorter path needs less time, so the clock can run faster, as the extra cycles in its waveform show.
- A higher clock speed means more data processed in the same amount of time.
- The price is that the first result comes a few cycles later, because the data must pass through every stage.

---

## 5. Non-pipelined Pythagoras in Makerchip

![Non-pipelined Makerchip screenshot](Non%20pipelined.png)

In this first Makerchip run, we wrote the Pythagoras code without pipelining, with all the calculation in a single stage.

- The code includes `sqrt32.v` for the square root, and the simulation stops after 40 cycles.
- The signal widths are kept small, so the squares, the sum and the root only need as many bits as their values.
- In the waveform, all the signals change in the same cycle. For example, the cursor shows `$aa` = `f` and `$bb` = `9` (hex) giving `$cc` = `11`, which matches 15² + 9² = 306 and sqrt(306) ≈ 17.
- The diagram shows one logic box (`@1`) after the input registers, so there is no pipelining inside the calculation.

---

## 6. Pipelined Pythagoras in Makerchip

![Pipelined Makerchip screenshot](Pipelined.png)

Now we changed the same code to see it with pipelining. The calculation is split into the three stages from the slide: squares at `@1`, sum at `@2` and square root at `@3`.

- The waveform signals no longer change together. `$cc` appears a few cycles after the inputs that produced it, which is the cost of pipelining. After that, a new result comes out every cycle.
- Comparing this with the previous screenshot shows the difference: the same calculation, but the work is spread over several cycles.
- The diagram has a box for each stage, with flip-flops between them. We did not write any flip-flop code, because the stage markers imply them.

---

## 7. Implying flip-flops and feedback loops

![Implying flip-flops and feedback loops](Implying%20flipflops%20and%20feedback.png)

Here we changed the code again to see how the diagram reacts.

**Empty blocks, implying flip-flops.** When the stages are spread out, the diagram shows empty stage boxes (`@1` and `@3`). Nothing is calculated in them, but the values still pass through, so flip-flops are implied there. The tool adds them for us whenever a value has to wait for a later stage.

**Feedback loops.** We also made one multiplication use an earlier-cycle value of `$aa` (the `>>4` in the code). The highlighted path in the diagram shows this as a path going back in time, which is what a feedback loop looks like.

**Why the diagram helps.** Part of the diagram is cut off at the top of the screenshot, so we describe only what is visible. Even so, it shows clearly which stages are empty, where flip-flops are implied and where a signal is fed back. So the diagram is a useful way to see the logic that our code implies, and we should check it after every change.

---

## Key Points Learnt

1. Pipelining splits a calculation (here Pythagoras' theorem) across several clock cycles using flip-flops between the logic blocks.
2. RTL (SystemVerilog) mixes registers and timing into the code, while TL-Verilog is timing-abstract: the logic is written once and the timing is a stage marker (`@1`, `@2`, `@3`).
3. In TL-Verilog the theorem is three lines of logic: squares in `@1`, sum in `@2` and square root in `@3`, with the flip-flops implied.
4. TL-Verilog needs far less code than SystemVerilog (the slide marks about 3.5x), and both the function and the timing are visible in the same lines.
5. SystemVerilog is more bug prone, because every stage needs its own signal names and hand-written registers.
6. Retiming means changing the stage numbers only. It changes the physical staging but not the behavior, so it is easy and safe.
7. A pipeline allows a higher clock speed, because there is less logic between flip-flops, and so more data can be processed in the same time.
8. Running the Makerchip code with and without pipelining shows that the result appears a few cycles later when pipelined, but the circuit can work on several inputs at once.
9. Spreading the stages out gives empty blocks in the diagram, which means flip-flops are implied there, and using an earlier-cycle value (`>>4`) gives a feedback path.
10. The diagram is useful for seeing the logic that our code implies.
