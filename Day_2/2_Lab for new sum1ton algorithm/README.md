# Custom Sum of 1 to N and a RISC-V CPU

This class covers a custom version of the "sum of 1 to N" program, where the C code (`main`) calls a function we wrote by hand in RISC-V assembly, following the ABI rules for arguments and return values. We compiled and disassembled it, ran it on `spike`, and then ran the same kind of program on an actual RISC-V CPU (`picorv32`, written in Verilog) using a testbench and a hex file loaded into memory. The class also shows the files "behind the scenes" that make this work.

## Table of Contents

1. [Algorithm for the sum in assembly](#1-algorithm-for-the-sum-in-assembly)
2. [Custom code: C program and assembly function](#2-custom-code-c-program-and-assembly-function)
3. [Compile, disassemble and run on Spike](#3-compile-disassemble-and-run-on-spike)
4. [Running the program on a RISC-V CPU](#4-running-the-program-on-a-risc-v-cpu)
5. [Behind the scenes: picorv32 and the testbench](#5-behind-the-scenes-picorv32-and-the-testbench)
6. [Running the script and the hex file](#6-running-the-script-and-the-hex-file)
7. [Key Points Learnt](#key-points-learnt)

---

## 1. Algorithm for the sum in assembly

![Sum1ton new algorithm](Sum1ton%20new%20algorithm.png)

The plan is to rewrite the loop of the C program in assembly. The main C program calls the assembly function and passes the inputs in registers `a0` = 0 and `a1` = 10. The flowchart in the image works like this:

```text
Start
  |
  v
a4 = 0          (running sum)
a3 = 0          (loop counter)
a2 = 10         (count)
  |
  v
+--> a4 = a3 + a4
|    a3 = a3 + 1
|      |
|      v
|    a3 < a2 ?
|    yes |      | no
+--------+      v
            a0 = a4 + zero
                |
                v
              Finish (a0 returned to main)
```

The numbers go in through `a0` and `a1` and the result comes back through `a0`. This is exactly the ABI convention for function arguments and return values from the previous class.

---

## 2. Custom code: C program and assembly function

![1to9 custom code](1to9%20custom%20code.png)

Two files are used. The code is in the image; here is what each part does.

| File | Role |
|------|------|
| `1to9_custom.c` | The C program. Its `main` calls the function `load`, then prints the sum with `printf` |
| `load.S` | The assembly file where we wrote the sum loop by hand |

How the two files fit together:

- The `extern` declaration in the C file tells the compiler that `load` is defined somewhere else, here in the assembly file.
- `.global` makes the label `load` visible to the linker so `main` can call it, and `.type` marks it as a function.
- `main` calls `load` with 0 as the first argument (`a0`) and `count+1` = 10 as the second (`a1`).
- Two `add` instructions copy `a0` (which is 0) into `a4` and `a3`. This is how the flowchart's "initialize with zero" steps are done.
- Another `add` computes `a0 + a1` = 10 and keeps it in `a2` as the loop limit.
- Inside `loop:`, `a4` accumulates the sum, `addi` increments `a3`, and `blt` branches back while `a3 < a2`. The loop therefore adds 0 + 1 + ... + 9.
- The last `add` moves the sum into `a0` and `ret` returns to `main`.

---

## 3. Compile, disassemble and run on Spike

![Compile and disassembled code](Compile%20and%20disassembled%20code.png)

Commands used:

```bash
cat 1to9_custom.c
cat load.S
riscv64-unknown-elf-gcc -Ofast -mabi=lp64 -march=rv64i -o 1to9_custom.o 1to9_custom.c load.S
spike pk 1to9_custom.o
riscv64-unknown-elf-objdump -d 1to9_custom.o
```

Both source files are given to the same compiler command, so the C file is compiled, the assembly file is assembled, and the two are linked into one program.

Output on Spike:

```text
Sum of numbers from 1 to 9 is 45
```

The `objdump` output reports the file format as `elf64-littleriscv`. Reading the disassembly of `main` (ABI in action):

- `li` loads the two arguments of the call into `a1` and `a0` before `load` is called.
- `sd ra,8(sp)` saves the return address on the stack, because `main` is about to call other functions.
- `jal` jumps to the assembly function `load` and stores the return address in `ra`.
- When `load` returns, the sum is in `a0`. `mv` copies it into `a2`, the third argument of `printf`.
- `lui` and `addi` build the address of the format string in `a0`, and `li` puts `count` (9) in `a1`. So `printf` receives the format in `a0`, 9 in `a1` and the sum in `a2`.
- After `printf`, `ld` restores `ra`, `li a0,0` sets the return value 0, `addi` restores `sp`, and `ret` ends `main`.
- The `load` function itself is placed further down in the same disassembly, at address `101bc`.

---

## 4. Running the program on a RISC-V CPU

![Lab to run C program on RISC-V CPU](Screenshot%202026-12-15%20221447.png)

So far the program ran on `spike`, which is a software model of RISC-V. The next part runs it on a real CPU design. The diagram shows the setup:

| Block | Role |
|-------|------|
| RISC-V CPU, written in Verilog | The processor design that fetches and executes the instructions |
| Memory | Holds the hex format file of the C program. The CPU reads its instructions and data from here |
| Display | Shows the output of the program: "Sum of numbers from 1 to n is ..." |

In other words, the C program is converted to a hex file, that hex file is loaded into a memory model, and the Verilog CPU runs it and prints the result.

---

## 5. Behind the scenes: picorv32 and the testbench

![picorv32 and testbench](picorv32%20and%20testbench.png)

The lab folder is `riscv_workshop_collaterals/labs`, cloned from the workshop GitHub repository. It contains the CPU, the testbench and the supporting files:

| File | What it is |
|------|------------|
| `picorv32.v` | The RISC-V CPU core, written in Verilog |
| `testbench.v` | The Verilog testbench that drives the CPU and provides its memory |
| `rv32im.sh` | The script used to build and run the program |
| `1to9_custom.c`, `hello.c`, `load.S` | The programs and the assembly function |
| `start.S`, `start.ld`, `riscv.ld`, `syscalls.c` | Startup code, linker scripts and support code for running without an operating system |
| `hex8tohex32.py` | A Python script for converting the hex file format |

**`picorv32.v` (middle window).** The editor shows the inside of the CPU core:

- Local parameters such as `irq_timer`, `irq_ebreak` and `irq_buserror` for interrupts, and `TRACE_BRANCH`, `TRACE_ADDR` and `TRACE_IRQ` for tracing.
- Registers like `count_cycle` and `count_instr` (cycle and instruction counters), `reg_pc` and `reg_next_pc` (the program counter), and `reg_op1` and `reg_op2` (the operands of an instruction).
- Interrupt state: `irq_mask`, `irq_pending`, `irq_active` and `timer`.
- Debug wires such as `dbg_mem_valid`, `dbg_mem_addr` and `dbg_mem_rdata` that mirror the memory interface.

**`testbench.v` (right window).** What the testbench does:

- **Clock:** the clock is flipped every 5 ns, so the clock period is 10 ns.
- **Reset:** the CPU is held in reset for 100 clock cycles, then `resetn` is set to 1 and the CPU starts running.
- **CPU instance:** it creates the `picorv32` core (named `uut`, unit under test) and connects its clock, reset, `trap` output and the memory interface signals (`mem_valid`, `mem_addr`, `mem_wdata`, `mem_wstrb`, `mem_rdata`, ...).
- **Memory:** a 4 MB memory is created as a Verilog array, and `$readmemh` fills it from the hex file. `MEM8BIT` is undefined at the top of the file, so the 32-bit memory version is used and it reads `firmware32.hex`. The 8-bit version reads `firmware.hex` instead.

---

## 6. Running the script and the hex file

![chmod and hex file](chmod%20and%20hex%20file.png)

Commands used inside `labs/`:

```bash
cd riscv_workshop_collaterals/labs/
ls -ltr
vim picorv32.v
chmod 777 rv32im.sh
./rv32im.sh
vim 1to9_custom.c
./rv32im.sh
vim firmware.hex
```

- `ls -ltr` lists the files sorted by time, which shows all the lab files described above.
- `chmod 777 rv32im.sh` gives read, write and execute permission to everyone, so the script can be run directly with `./rv32im.sh`.
- Running the script builds the program, loads it into the testbench memory and simulates the CPU. The output appears in the terminal:

```text
Sum of number from 1 to 2 is 3
TRAP
```

After editing `1to9_custom.c` in `vim` and running the script again:

```text
Sum of number from 1 to 3 is 6
TRAP
```

The program's own output comes first, and `TRAP` is printed when the CPU's `trap` signal goes high, which marks the end of the run.

**The hex file (`firmware.hex`, right window).** The file holds the program as bytes that are loaded into memory:

- Lines starting with `@` are addresses. The bytes after each one are placed in memory starting there. The image shows `@00000000` and `@00010000`.
- The first block at address 0 is the startup code, and the program continues at address `0x10000`.
- Each instruction is 4 bytes written little-endian. For example, the bytes `93 00 00 00` form the 32-bit word `0x00000093`, which is `addi x1, x0, 0`. The next words are similar `addi` instructions for the following registers, so the startup code first clears the registers.
- Near the end of the first block, the word `0x00400137` is `lui sp, 0x400`. It sets the stack pointer to `0x400000`, the top of the 4 MB memory used by the testbench.

---

## Key Points Learnt

1. A C program can call a function written in assembly: `extern` declares it in C, and `.global` and `.type` expose it from the `.S` file.
2. The ABI makes this work: arguments go in `a0` and `a1`, the return value comes back in `a0`, and `main` saves `ra` on the stack before calling another function.
3. The sum loop uses `add`, `addi`, `blt` and `ret`: accumulate in `a4`, count in `a3`, and compare with the limit in `a2`. For a count of 9 the result is 45.
4. Both the C file and the assembly file are passed to one `riscv64-unknown-elf-gcc` command, which compiles, assembles and links them into one program.
5. `objdump -d` shows how the compiler prepares a call: `li` for the arguments, `jal` to call and `mv` to move the returned value.
6. `spike` is a software model of RISC-V, while `picorv32.v` is a real CPU design in Verilog that can run the same kind of program.
7. `testbench.v` drives the CPU: it generates the clock and reset and provides the memory, which is loaded with `$readmemh` from a hex file.
8. A hex file is the program in memory form: `@address` lines followed by little-endian instruction bytes, starting with startup code that clears the registers and sets the stack pointer.
9. Running `rv32im.sh` builds and simulates the program, and `TRAP` in the output marks the end of the run.
