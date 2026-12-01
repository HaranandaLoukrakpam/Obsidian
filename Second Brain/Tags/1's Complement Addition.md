# [[1's Complement Addition]]

[[1's Complement Addition]] is a signed binary arithmetic method where negative integers are represented by the bitwise inverse of their positive values, and any carry-out bit from the [[Most Significant Bit]] (MSB) is wrapped back and added to the [[Least Significant Bit]] (LSB).

## Core Rules

* **Representation ($n$-bit):** Positive numbers start with `0`; negative numbers invert every bit ($\sim x$) and start with `1`. Range is $-(2^{n-1} - 1)$ to $+(2^{n-1} - 1)$, with dual zero representations (`+0` = `0000`, `-0` = `1111`).
* **[[End-Around Carry]]:** If standard binary addition produces a carry-out of `1` past the MSB, add `1` to the LSB.
* **No Carry-Out:** If carry-out is `0`, the sum is final (already in 1's complement form if the MSB is `1`).
* **[[Arithmetic Overflow]]:** Occurs when two operands of the same sign yield a sum with the opposite sign.

## Worked Examples (4-Bit)

* **Positive Result ($+6 + (-4)$):**
  $$0110_2 + 1011_2 = \mathbf{1}\,0001_2 \xrightarrow{+\,1\text{ (end-around)}} 0010_2 \quad (+2)$$
* **Negative Result ($+3 + (-6)$):**
  $$0011_2 + 1001_2 = 1100_2 \quad (\text{invert } 1100_2 \rightarrow 0011_2 \implies -3)$$
* **Two Negatives ($-2 + (-3)$):**
  $$1101_2 + 1100_2 = \mathbf{1}\,1001_2 \xrightarrow{+\,1\text{ (end-around)}} 1010_2 \quad (\text{invert } 1010_2 \rightarrow 0101_2 \implies -5)$$

## Comparison & Usage

* **Vs. [[2's Complement]]:** [[1's Complement]] requires extra hardware cycles for the [[End-Around Carry]] and suffers from dual zeros, whereas [[2's Complement]] discards the carry-out in a single adder pass.
* **Primary Application:** Used to compute internet checksums in [[IPv4]], [[TCP]], and [[UDP]] packet headers rather than modern [[CPU]] integer units.