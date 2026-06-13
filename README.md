# 8086 Assembly Bit-Shift Division (Halving)

A basic 8086 Assembly Language program written in MASM/TASM syntax that demonstrates how to perform fast integer division by 2 using the bitwise **`SHR` (Shift Right)** instruction instead of the heavy `DIV` instruction.

## 🚀 Project Overview

This program captures a single-digit number input from the user, converts it from ASCII to its actual numeric decimal value, applies a bitwise right-shift by 1 position to instantly halve its value (integer division), and then converts the result back to ASCII format to display it on the console.

## 🛠️ How It Works & Bitwise Logic

In computer architecture, shifting bits to the right is an optimized hardware shortcut for division. Shifting an unsigned binary number to the right by $1$ position divides its value by $2^1$ ($2$), discarding any fractional remainder (integer division).

### The Shifting Logic ($SHR$):
Suppose you input the number **`6`**.
1. **ASCII Conversion:** Input `'6'` (ASCII 54) $\rightarrow 54 - 48 =$ actual numeric value **`6`**.
2. **Binary Representation:** Decimal `6` is represented in an 8-bit register as `0000 0110`.
3. **Execution of `SHR BL, 1`:** Every bit inside the `BL` register shifts right by one slot, the rightmost bit moves into the Carry Flag, and a `0` fills the empty slot on the leftmost side:
   * Before: `0000 0110` ($6$)
   * After:  `0000 0011` ($3$)
4. **Result:** Binary `0000 0011` is decimal **`3`**, which is exactly $6 \div 2$.

Finally, the program adds $48$ back to `BL` to restore the correct ASCII range (`3 + 48 = 51`, which is the ASCII for character `'3'`) and outputs it.
