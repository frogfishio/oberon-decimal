# Limits

Every number this library holds something to is here: a size, a count, a length,
a depth or a time. Each has the reason its users need it, and says what happens
when it is reached. Both come from the arithmetic itself: the 64-bit integer of
Oberon, and base ten. The library adds none of its own.

A scale may be any number from 0 up, and the text Parse reads may be as long as
your array. Text you lend is read where it lies, and nothing is kept after the
call.

## coefficient
- Value: 19, 20, 21
- Why: a coefficient is an Oberon INTEGER, a signed 64-bit integer, so it lies between -9223372036854775808 and 9223372036854775807 and has at most 19 digits. Add moves the operand of smaller scale to the other's scale before adding. Moved, it may have 20 digits and still cancel to a coefficient, as 1 + -0.9223372036854775808 is 0.0776627963145224192; with 21 or more, the sum is at least 10^20 - 10^19 and no coefficient can hold it. The sum of two such operands needs one digit more, for the carry. Quantize adds digits only while the result still has at most 19. A larger coefficient would need numbers of any size, and so memory, which this library does not allocate.
- At the limit: Parse says Overflow at the digit with which the coefficient no longer fits. Add and Quantize say Overflow when the result has no coefficient, whatever the scale. Nothing is changed.

## half-even
- Value: 10, 5
- Why: these are decimal numbers, so each digit is one of ten, and 5 is half of ten. Rounding with HalfEven looks at the first digit it drops: above 5 it rounds away from zero, below 5 toward it, and at exactly 5 with only zeros after it to the even neighbour, as accounting and IEEE 754 decimal arithmetic do.
- At the limit: Quantize with HalfEven turns 2.345 into 2.34, 2.355 into 2.36 and 2.3451 into 2.35.
