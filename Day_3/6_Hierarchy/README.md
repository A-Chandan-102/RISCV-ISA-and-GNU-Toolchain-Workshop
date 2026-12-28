# Hierarchy in TL-Verilog

This class introduces hierarchy in TL-Verilog, which lets us describe many similar pieces of logic once and repeat them. We first saw hierarchy explained with Conway's Game of Life, and then used it in a lab that extends the Pythagoras theorem design.

## Table of Contents

1. [Hierarchy using Conway's Game of Life](#1-hierarchy-using-conways-game-of-life)
2. [Lab: hierarchy tutorial](#2-lab-hierarchy-tutorial)
3. [Hierarchy lab: code, waveform and diagram](#3-hierarchy-lab-code-waveform-and-diagram)
4. [Key Points Learnt](#key-points-learnt)

---

## 1. Hierarchy using Conway's Game of Life

![Hierarchy slide with Conway's Game of Life](Hierarchy%20using%20conways%20game%20of%20life.png)

Hierarchy is used when the same logic is needed many times, for example in a grid. Conway's Game of Life is a good example, because the board is a grid of cells and every cell follows the same rule. The picture on the slide shows a board with live cells in black.

**How the hierarchy is written.** The `|default` pipeline contains `/yy[Y_SIZE-1:0]`, which is a row of the board, and inside it `/xx[X_SIZE-1:0]`, which is a cell in that row. So the logic in `@1` is written once but exists for every cell. Each cell has its own copy of the signals, and the board size only depends on `X_SIZE` and `Y_SIZE`.

**The logic of one cell.**

- `$row_cnt` adds the left cell, the cell itself and the right cell, which counts the live cells in one row of three.
- `$cnt` adds three `$row_cnt` values (the row above, the cell's own row and the row below), so it counts the live cells in the 3x3 neighborhood, including the cell itself.
- `$init_alive` is the initial state of the board.
- `$alive` is the cell's next state. During reset it takes the initial state. After that, a cell that was alive in the previous cycle (`>>1$alive`) stays alive if `$cnt` is 3 or 4, and a dead cell becomes alive if `$cnt` is exactly 3.

Because `$cnt` includes the cell itself, "3 or 4" for a live cell means 2 or 3 live neighbors, which are the usual rules of the game. The slide uses `...` for the parts of the expressions that read the neighboring cells, so only the structure is visible.

---

## 2. Lab: hierarchy tutorial

![Lab hierarchy slide](Lab%20Hierarchy.png)

The lab says to do the "Hierarchy" tutorial in a new Makerchip window. The two numbered cursors on the slide show how to start: (1) open the Tutorials menu and pick the hierarchy tutorial, then (2) click "Load Pythagorean example" to load the code.

The tutorial text visible in the screenshot explains the idea:

- In the Pythagoras design, the logic had two similar inputs, called `$aa` and `$bb` before.
- Because they are so similar, they are now described using a behavioral hierarchy, `/coord[1:0]`. So `$aa` and `$bb` become `/coord[0]$value` and `/coord[1]$value`.
- Inside the hierarchy, each coordinate squares its own value in `@1` (the square is called `$sq`). The two squares are added in `@2` to make `$cc_sq`, and the square root `$cc` is calculated in `@3`.
- In Figure 1 of the tutorial, both `rand` inputs sit inside the blue hierarchy box, and the dashed red path shows a print of the result in stage 3.

---

## 3. Hierarchy lab: code, waveform and diagram

![Hierarchy lab waveform and diagram](Lab%20Hierarchy%20waveform%20and%20diagram.png)

This is the solution to the lab. The two-coordinate Pythagoras tutorial is extended to three coordinates, so the pipeline now calculates the distance sqrt(x² + y² + z²).

**What is changed in the code.**

- The hierarchy size is changed from `/coord[1:0]` to `/coord[2:0]`. This adds a third copy of the logic without rewriting it, which is the benefit of hierarchy.
- In `@1`, one line squares `$value` (4 bits) into the 10-bit `$sq`. It is written once, and it applies to every coordinate.
- In `@2`, `$cc_sq` adds the three squares, `/coord[0]$sq`, `/coord[1]$sq` and `/coord[2]$sq`. It is outside the hierarchy, so it uses the `/coord[n]` prefix to reach each coordinate's value.
- In `@3`, `$cc` is the square root of `$cc_sq`, using `sqrt32.v`, which is included at the top.
- The `\SV_plus` block in `@3` adds SystemVerilog code inside the TL-Verilog. It has a clocked block that uses `$display` to print the calculation for each cycle. The output goes to the simulation log, which is not visible in the screenshot.
- `$value` is never assigned in the code, so Makerchip gives each coordinate a random value, as before.

**Waveform.** The coordinates are grouped under `/coord[*]`, and each of `[0]`, `[1]` and `[2]` has its own `$value` and `$sq`. At the cursor, the values `3`, `c` and `d` (hex) give the squares `9`, `90` and `a9`, which are 3², 12² and 13². `$cc_sq` and `$cc` appear later, in `@2` and `@3`, because of the pipeline.

**Diagram.** The blue `/coord[2:0]` box holds the input register (`@0`) and the `$value` and `$sq` signals (`@1`) once, even though there are three coordinates. `$cc_sq` is in `@2` and `$cc` in `@3`, outside the box.

---

## Key Points Learnt

1. Hierarchy describes logic that repeats once and replicates it, so we do not need to write each copy.
2. Conway's Game of Life is a grid of cells, written with the hierarchy `/yy` for rows and `/xx` for cells, with the board size set by `Y_SIZE` and `X_SIZE`.
3. In the Game of Life, `$row_cnt` sums a row of three cells and `$cnt` sums three of those, so it counts the 3x3 neighborhood including the cell itself.
4. A live cell stays alive when `$cnt` is 3 or 4 (2 or 3 neighbors), and a dead cell becomes alive when `$cnt` is exactly 3.
5. In the Pythagoras lab, `/coord[1:0]` replaces `$aa` and `$bb` with `/coord[0]$value` and `/coord[1]$value`, which is a behavioral hierarchy.
6. Extending the design to three coordinates only needs the size changed to `/coord[2:0]` and a third term added in the sum.
7. Signals inside the hierarchy are reached from outside with the `/coord[n]` prefix, and the waveform groups them under `/coord[*]`.
8. `\SV_plus` lets us add SystemVerilog code, such as a clocked `$display`, inside the TL-Verilog, and the diagram shows a replicated hierarchy as a single box.
