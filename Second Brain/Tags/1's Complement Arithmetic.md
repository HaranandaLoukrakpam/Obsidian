# [[1's Complement Arithmetic]]

[[1's Complement Arithmetic]] is a system of signed binary operations where negative integers are formed by taking the [[Bitwise NOT]] of their positive magnitude, allowing subtraction and signed addition to be executed using standard binary adders with an [[End-Around Carry]].

## Number Representation ($n$-Bit)

* **Positive Numbers:** Standard binary with a `0` in the [[Most Significant Bit]] (MSB).
* **Negative Numbers:** Invert all bits ($\sim x$) of the positive value; the MSB is `1`.
* **Representable Range:**
  $$-(2^{n-1} - 1) \le x \le +(2^{n-1} - 1)$$
* **Dual Zero:** Zero has two encodings (`+0` = `0000`, `-0` = `1111` in 4-bit), reducing unique magnitude capacity by one compared to [[2's Complement]].

## Core Operations

* **[[1's Complement Addition]]:** Add operands normally. If a carry-out of `1` exits the MSB, wrap it around and add `1` to the [[Least Significant Bit]] (LSB). If carry-out is `0`, keep the result as is.
* **[[1's Complement Subtraction]]:** Convert $A - B$ into $A + (\sim B)$ by taking the 1's complement of the subtrahend $B$, then apply the standard addition rule.
* **[[Arithmetic Overflow]]:** Occurs if two operands with identical signs produce a result with the opposite sign (equivalently, when $\text{Carry}_{\text{in}}(\text{MSB}) \neq \text{Carry}_{\text{out}}(\text{MSB})$).

## Worked Example (4-Bit Subtraction)

Compute $(+5) - (+3)$ as $(+5) + (-3)$:

* $+5 = 0101_2$
* $+3 = 0011_2 \implies -3 = 1100_2$

$$0101_2 + 1100_2 = \mathbf{1}\,0001_2 \xrightarrow{+\,1\text{ (end-around)}} 0010_2 \quad (+2)$$

## Boundaries & Usage

* **Modern CPUs:** Replaced by [[2's Complement Arithmetic]] because dual-zero checks and end-around carry propagation add hardware latency.
* **Networking:** Still used in [[Internet Checksum]] calculations across [[IPv4]], [[TCP]], and [[UDP]] headers due to its endianness independence.