# Signed and Unsigned Number Systems in RISC-V (64-bit)

This class covers how integers are stored in a 64-bit RISC-V system: the basic data units (byte, word, doubleword), the range of unsigned numbers, how the 64 bits are laid out, and how signed numbers use the MSB and two's complement to represent negative values.

---

## Table of Contents
- [1. Unsigned numbers – range](#1-unsigned-numbers--range)
- [2. Bit representation](#2-bit-representation)
- [3. Signed numbers – negative range](#3-signed-numbers--negative-range)
- [Key Points Learnt](#key-points-learnt)

---

## 1. Unsigned numbers – range

![Range of RISCV64](Range%20of%20RISCV64.png)

**Data units**

| Size | Name |
|------|------|
| 8 bits | byte |
| 4 bytes | word |
| 2 words (8 bytes) | doubleword |

A RISC-V 64-bit doubleword holds 64 bits, so the unsigned range is:

| Decimal | 64-bit binary |
|---------|---------------|
| `0` (minimum) | `0000...0000` (all zeros) |
| `17,446,744,073,708,551,615` (example) | `1111001000011111010010010100110001011000100011001011110110111111` |
| `18,446,744,073,709,551,615` (maximum, 2^64 − 1) | `1111...1111` (all ones) |

---

## 2. Bit representation

![Bit representation in RISCV](Bit%20representation%20in%20RISCV.png)

The example number `17,446,744,073,708,551,615` is shown as one doubleword, split into two words and four bytes per word.

| Part | Bits | Size |
|------|------|------|
| Upper word | 63 – 32 | 32 bits |
| Lower word | 31 – 0 | 32 bits |
| Each byte | 8 consecutive bits | 8 bits |

- **MSB** (most significant bit) is bit **63**.
- **LSB** (least significant bit) is bit **0**.

---

## 3. Signed numbers – negative range

![Range of negative numbers](Range%20of%20negative%20numbers.png)

For signed numbers the **MSB is the sign bit**:

- Positive numbers: MSB = `0`
- Negative numbers: MSB = `1`

| Decimal | Binary (64-bit) |
|---------|-----------------|
| `9223372036854775807` = 2^63 − 1 (largest positive) | `0111...1111` |
| `-1` | `1111...1111` |
| `-2` | `1111...1110` |
| `-9223372036854775808` = −2^63 (smallest negative) | `1000...0000` |

**Finding the value of a negative number (two's complement):** invert all bits and add 1. For all ones, inverting gives all zeros and adding 1 gives `1`, so the value is `-1`.

**Signed range:** −2^63 to 2^63 − 1

---

## Key Points Learnt

1. **8 bits = byte, 4 bytes = word, 2 words (8 bytes) = doubleword.** A RISC-V 64-bit register holds one doubleword.
2. **Unsigned 64-bit numbers range from `0` to 2^64 − 1** (`18,446,744,073,709,551,615`).
3. **Bit 63 is the MSB and bit 0 is the LSB.** The upper word is bits 63–32 and the lower word is bits 31–0.
4. **In signed numbers the MSB is the sign bit:** `0` for positive and `1` for negative.
5. **Signed 64-bit numbers range from −2^63 to 2^63 − 1.**
6. **Negative numbers are stored in two's complement:** invert the bits and add 1 to get the magnitude.
