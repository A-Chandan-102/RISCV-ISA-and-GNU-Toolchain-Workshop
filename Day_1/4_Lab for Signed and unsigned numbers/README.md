# Lab: Highest and Lowest Numbers – Signed and Unsigned

In this lab I wrote C programs to find the highest unsigned and lowest signed numbers that a 64-bit RISC-V system can represent. Each program was compiled with the RISC-V compiler and run on `spike`.

---

## Table of Contents
- [1. Data types and format specifiers](#1-data-types-and-format-specifiers)
- [2. Highest unsigned number](#2-highest-unsigned-number)
- [3. Unsigned with a negative value](#3-unsigned-with-a-negative-value)
- [4. Lowest signed number](#4-lowest-signed-number)
- [Key Points Learnt](#key-points-learnt)

---

## 1. Data types and format specifiers

![Format specifier](Format%20specifier.png)

| Data type | Memory (bytes) | Format specifier |
|-----------|----------------|------------------|
| `unsigned int` | 4 | `%u` |
| `int` | 4 | `%d` |
| `unsigned long long int` | 8 | `%llu` |
| `long long int` | 8 | `%lld` |

The 8-byte types are the 64-bit (doubleword) types used in this lab.

---

## 2. Highest unsigned number

![Highest unsigned int](Highest%20unsigned%20int.png)

**C source (`unsignedHighest.c`)**
```c
#include<stdio.h>
#include<math.h>

int main() {
        unsigned long long int max = (unsigned long long int) (pow(2,127) -1);
        printf("highest number represented by unsigned long long int is %llu\n", max);
        return 0;
}
```

**Commands used** (the same compile flags as in the earlier lab)
```bash
vim unsignedHighest.c
riscv64-unknown-elf-gcc -Ofast -mabi=lp64 -march=rv64i -o unsignedHighest.o unsignedHighest.c
spike pk unsignedHighest.o
```

**Output**
```
highest number represented by unsigned long long int is 18446744073709551615
```

`2^127` is far larger than 64 bits can hold, so the result is the largest value an `unsigned long long int` can store: 2^64 − 1.

---

## 3. Unsigned with a negative value

![Multiply with -1](Multiply%20with%20-1.png)

The `- 1` in the expression was changed to `* -1`, so the value is negative while the type is still unsigned:

```c
unsigned long long int max = (unsigned long long int) (pow(2,127) * -1);
```

**Output**
```
highest number represented by unsigned long long int is 0
```

An unsigned type cannot hold a negative number, so the result here is `0`.

---

## 4. Lowest signed number

![Signed lowest number](Signed%20lowest%20number.png)

The type was changed to the signed `long long int` and the format specifier to `%lld`:

```c
long long int max = (long long int) (pow(2,127) * -1);
printf("highest number represented by long long int is %lld\n", max);
```

**Output**
```
highest number represented by long long int is -9223372036854775808
```

The result is the smallest value a signed 64-bit integer can hold: −2^63.

---

## Key Points Learnt

1. **`int` and `unsigned int` use 4 bytes; `long long int` and `unsigned long long int` use 8 bytes (64 bits).**
2. **Format specifiers must match the type:** `%d`, `%u`, `%lld` and `%llu`.
3. **The highest unsigned 64-bit number is 2^64 − 1** = `18446744073709551615`.
4. **The lowest signed 64-bit number is −2^63** = `-9223372036854775808`.
5. **An unsigned type cannot hold a negative number.** Assigning one gave `0` in this lab.
6. **Values too large for the type are limited to the type's range** (here the maximum or minimum), so the range of each type can be found this way.
