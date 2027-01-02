# Binary operations and hexadecimal

Study notes from solving **binhexa** (General Skills, Easy, picoCTF 2024) on CyLab Security Academy.

> Concepts only. The numbers below are my own examples, not the ones from the challenge, and there is no flag.

## What I practised

Addition, multiplication, AND, OR and bit shifts on binary numbers, then converting a binary result to hexadecimal.

## The operations

Example values: `A = 1011` (11) and `B = 0110` (6).

| Operation | Symbol | Rule | Result | Decimal |
|---|---|---|---|---|
| Add | `A + B` | Like decimal addition, but carry at 2 | `10001` | 17 |
| Multiply | `A * B` | Add shifted copies of A | `1000010` | 66 |
| AND | `A & B` | 1 only if both bits are 1 | `0010` | 2 |
| OR | `A \| B` | 1 if at least one bit is 1 | `1111` | 15 |
| Left shift | `A << 1` | Move every bit one place left | `10110` | 22 |
| Right shift | `B >> 1` | Move every bit one place right, dropping the last | `0011` | 3 |

## Key ideas

### Shifting multiplies or divides by 2

Each place in a binary number is worth twice the place to its right. Moving every bit one place left therefore doubles the number, and moving right halves it, rounding down. In a fixed-size value, such as 8 bits, a left shift can push the top bit out and lose it.

### Multiplication is shifting and adding

`B = 0110` has 1s in the 2s and 4s places, so `A * B` is A shifted by 1 plus A shifted by 2:

```
    10110    A << 1  (22)
+  101100    A << 2  (44)
---------
  1000010            (66)
```

### One hex digit is exactly four bits

Four bits have 16 possible values, and so does one hex digit. To convert, group the bits in fours **from the right** and translate each group:

```
1000010  ->  0100 0010  ->  4 2  ->  0x42
```

## A mistake I learned from

My first multiplication answer was too high by exactly 32, the value of a single bit (2⁵). An error that is a power of 2 often points to a slip in a carry. A quick check is to convert to decimal and repeat the calculation, or to use Python:

```python
a, b = 0b1011, 0b0110
print(bin(a * b), a * b, hex(a * b))  # 0b1000010 66 0x42
```

## Why it matters in security

- **Permissions and flags:** AND tests whether a bit is set, and OR sets it. Linux file permissions are stored this way.
- **Reverse engineering:** compiled code often uses shifts and masks.
- **Forensics and binary exploitation:** file contents and memory addresses are usually shown in hex.

## Test yourself

1. Why does a left shift by 1 double a number?
2. Which operation checks whether one particular bit is set?
3. Why do you group bits from the right when converting to hex?

[General Skills](README.md) · [Progress log](../../PROGRESS.md) · [Home](../../README.md)
