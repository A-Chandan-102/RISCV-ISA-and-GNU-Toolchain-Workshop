# Lab Work: Sum of Numbers 1 to N – From C to RISC-V Assembly

In this lab I wrote a C program that adds the numbers from 1 to `n`, compiled it first with the native `gcc` and then with the RISC-V cross compiler (`riscv64-unknown-elf-gcc`), and disassembled the result to see the RISC-V instructions. Finally, I ran the RISC-V binary on the `spike` simulator and stepped through it instruction by instruction, checking register values along the way.

---

## Table of Contents
- [1. Writing and compiling the C program with gcc](#1-writing-and-compiling-the-c-program-with-gcc)
- [2. Compiling with the RISC-V compiler](#2-compiling-with-the-risc-v-compiler)
- [3. Running step by step on Spike](#3-running-step-by-step-on-spike)
- [Key Points Learnt](#key-points-learnt)

---

## 1. Writing and compiling the C program with gcc

![Sum of numbers 1 to n](Sum%20of%20numbers%201%20to%20n.png)

The lab runs inside an Ubuntu virtual machine (Oracle VirtualBox, `riscv_workshop`). The program `sum1ton.c` was written in the Leafpad text editor.

**C source (`sum1ton.c`)**
```c
#include <stdio.h>

int main(){
        int i, sum = 0, n = 5;
        for (i=1; i<=n; ++i){
                sum += i;
        }
        printf("Sum of number from 1 to %d is %d", n, sum);
        return 0;
}
```

**Commands used**
```bash
leafpad sum1ton.c     # open / edit the source
gcc sum1ton.c         # compile with the native compiler (output: a.out)
ls                    # list files
./a.out               # run the program
```

**Output**
```
Sum of number from 1 to 5 is 15
```

---

## 2. Compiling with the RISC-V compiler

![RISC-V compiler for sum1ton](Riscv%20compiler%20sum1ton.png)

The same C file was compiled with the RISC-V cross compiler, and the object file was disassembled.

**Command used**
```bash
riscv64-unknown-elf-gcc -Ofast -mabi=lp64 -march=rv64i -o sum1ton.o sum1ton.c
```

**What each part of the command means**

| Part | Meaning |
|------|---------|
| `riscv64-unknown-elf-gcc` | The GCC cross compiler that generates 64-bit RISC-V code (not code for the host PC) |
| `-Ofast` | Optimization level. It enables all `-O3` optimizations plus aggressive ones such as `-ffast-math`, which may break strict standards compliance for floating point. The letter is a capital **O**, not a zero |
| `-mabi=lp64` | The **ABI** to use. In `lp64`, `long` and pointers are 64 bits wide and `int` is 32 bits. It uses no floating-point registers for passing arguments |
| `-march=rv64i` | The target **architecture**. `rv64i` is the 64-bit base integer ISA with no extensions (no M, A, F or D) |
| `-o sum1ton.o` | Name of the output file |
| `sum1ton.c` | Input C source file |

**Disassembly of `main` (`-Ofast`)**

Disassembled with `riscv64-unknown-elf-objdump -d sum1ton.o` (output header: `file format elf64-littleriscv`).

```
00000000000100b0 <main>:
   100b0:  00021537   lui    a0,0x21
   100b4:  ff010113   addi   sp,sp,-16
   100b8:  00f00613   li     a2,15
   100bc:  00500593   li     a1,5
   100c0:  18050513   addi   a0,a0,384    # 21180 <__clzdi2+0x48>
   100c4:  00113423   sd     ra,8(sp)
   100c8:  340000ef   jal    ra,10408 <printf>
   100cc:  00813083   ld     ra,8(sp)
   100d0:  00000513   li     a0,0
   100d4:  01010113   addi   sp,sp,16
   100d8:  00008067   ret
```

**Reading the code**
- With `-Ofast` the loop has disappeared. The compiler worked out the sum itself and just loads the constants: `li a2,15` (the sum) and `li a1,5` (`n`).
- `lui` and `addi` together build the address of the format string in `a0`: `0x21000 + 384 = 0x21180`.
- `printf` is then called with `a0` = format string, `a1` = `n`, `a2` = sum.
- `addi sp,sp,-16` makes room on the stack, `sd ra,8(sp)` saves the return address, and `ld ra,8(sp)` and `addi sp,sp,16` restore it before `ret`.
- `li a0,0` sets the return value `0`.
- The whole `main` is 11 instructions.

The disassembly also lists other functions that were linked in: `register_fini`, `_start` and `__do_global_dtors_aux`.

---

## 3. Running step by step on Spike

![Using spike](using%20spike.png)

`spike` is the RISC-V ISA simulator. It was used to run the RISC-V binary and to inspect the registers one instruction at a time.

**Commands used**
```bash
spike pk sum1ton.o        # run the program (pk = proxy kernel)
spike -d pk sum1ton.o     # run in interactive debug mode
```
The `bbl loader` line is printed by the proxy kernel when it starts.

**Spike debug commands**

| Command | Meaning |
|---------|---------|
| `until pc 0 <address>` | Run core 0 until its program counter reaches `<address>` |
| `reg 0 <register>` | Print the value of a register on core 0 |
| *(Enter)* | Execute the next instruction and show it |
| `q` | Quit the simulator |

**First few steps**
```
(spike) until pc 0 100b0
(spike) reg 0 a2
0x0000000000000000
(spike)                  <- Enter: executes the next instruction
core 0: 0x00000000000100b0 (0x00021537) lui a0, 0x21
(spike) reg 0 a0
0x0000000000021000
(spike) reg 0 sp
0x0000003ffffffb40
(spike) q
```

**What it showed**
- The addresses and encodings Spike prints match the `objdump` listing (for example `0x00021537` is `lui a0,0x21` at `100b0`).

---

## Key Points Learnt

1. **Native `gcc` produces code for the host PC (`a.out`)**, while `riscv64-unknown-elf-gcc` is a **cross compiler** that produces RISC-V code. That code is run on a simulator such as Spike, not directly on the PC.
2. **`-march=rv64i`** selects the architecture (64-bit base integer ISA) and **`-mabi=lp64`** selects the ABI (64-bit `long` and pointers, 32-bit `int`).
3. **`-Ofast`** is the most aggressive optimization level. Here it removed the loop completely by calculating the sum at compile time.
4. **`riscv64-unknown-elf-objdump -d`** shows the generated assembly together with the address and machine code of every instruction.
5. **Function calls use registers and the stack:** arguments go in `a0`, `a1`, `a2`..., the return value in `a0`, and `sp`/`ra` are saved and restored around the call.
6. **Spike (`spike -d pk file`)** lets us step through a RISC-V program with `until pc`, `reg` and Enter, to verify what each instruction does to the registers.
