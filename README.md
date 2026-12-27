# @oberon/decimal

Exact decimal numbers, for money and everything else where 0.1 + 0.2 has to be 0.3. For Oberon-07z.

```oberon
MODULE Main;
(* A bill: 3 pieces at 19.99, tax of 8.1 percent, shared by 7 people. *)
IMPORT Decimal, Decimal.Strings, IO, IO.Console, Text;

PROCEDURE Print(line: STRING);
BEGIN ASSERT(Console.PrintLine(line) = IO.Ok)
END Print;

PROCEDURE Number(text: STRING; VAR n: Decimal.Value);
VAR status, at: INTEGER;
BEGIN
  status := Strings.Parse(text, n, at);
  IF status # Decimal.Ok THEN Print(text + ", character " + Text.FromInt(at) + ": " + Strings.Describe(status)) END
END Number;

PROCEDURE main(): INTEGER;
VAR price, pieces, rate, tax, people, total, share: Decimal.Value;
BEGIN
  Number("19.99", price); Number("0.081", rate);
  ASSERT((Decimal.Make(3, 0, pieces) = Decimal.Ok) & (Decimal.Make(7, 0, people) = Decimal.Ok));
  ASSERT(Decimal.Multiply(price, pieces, 2, Decimal.Exact, total) = Decimal.Ok);
  ASSERT(Decimal.Multiply(total, rate, 2, Decimal.HalfUp, tax) = Decimal.Ok);
  ASSERT(Decimal.Add(total, tax, total) = Decimal.Ok);
  Print("Tax " + Strings.Format(tax) + ", together " + Strings.Format(total));
  ASSERT(Decimal.Divide(total, people, 2, Decimal.HalfUp, share) = Decimal.Ok);
  Print("Each pays " + Strings.Format(share));
  Number("19,99", price)
RETURN 0
END main;
END Main.
```

It prints:

```text
Tax 4.86, together 64.83
Each pays 9.26
19,99, character 2: it is not a number like -12.50
```

## Getting started

The commands below use a Unix shell. Gritpack shows you the [Oberon](https://oberonlang.org) compiler licence and asks you to accept it.

```sh
curl -fsSL https://get.gritpack.org/install/gritpack | sh
export PATH="$HOME/.frogfish/gritpack/bin:$PATH"
gritpack install oberon
oberon new bill
cd bill
gritpack add @oberon/decimal 1.0.1
gritpack add @oberon/stdlib 1.0.0
```

Then put the program above in `src/main.ob` and run it with `oberon run`.

The library works from Oberon 1.2.0 on.

## A value

A `Decimal.Value` is a whole number of 64 bits, the coefficient, and the number of its digits behind the point, the scale.
12.50 has the coefficient 1250 and the scale 2. The scale is part of the value: 12.50 stays 12.50 and does not become 12.5.
A value that was never set is 0.

## The calls

In the module `Decimal`, without a heap:

| Call | What it does |
| --- | --- |
| `Make(coefficient, scale, x)` | make a value from an INTEGER: `Make(1250, 2, x)` is 12.50 |
| `Coefficient(x)`, `Scale(x)` | its two parts |
| `Add(a, b, result)`, `Subtract(a, b, result)` | exact, with the larger scale of the two |
| `Multiply(a, b, scale, rule, result)`, `Divide(a, b, scale, rule, result)` | the result with the scale you name, rounded once by the rule |
| `Quantize(x, scale, rule, result)` | the same value with another scale |
| `Compare(a, b)` | -1, 0 or 1. 1.5 and 1.50 are equal. |
| `Parse(src, part, x, errorAt)`, `Format(x, dst)` | the same as below, for your own arrays of bytes |

**The part** is a `Bytes.Range` of the standard library: `start` is the index of the first byte and `count` the number of bytes. A new
`Range` starts at 0, so for the first `n` bytes of an array one line is enough:

```oberon
VAR line: ARRAY 80 OF BYTE; part: Bytes.Range; x: Decimal.Value; n, status, at: INTEGER;
…
  part.count := n; status := Decimal.Parse(line, part, x, at);
```

`Format` returns the number of bytes it wrote, or -1 if `dst` is too short. An array of `Decimal.MaxText` bytes, 21, is enough for every
number.

In the module `Decimal.Strings`:

| Call | What it does |
| --- | --- |
| `Parse(text, x, errorAt)` | read a number. The result is a status. |
| `Format(x)` | the text |
| `Describe(status)` | a status in words |

If you import the standard module `Text.Strings` as well, one of the two needs another name: `IMPORT Decimal, DS := Decimal.Strings, Text.Strings;`.

## Rounding

| Rule | 0.125 with scale 2 | -0.125 | 0.135 | What it does |
| --- | --- | --- | --- | --- |
| `Exact` | `Inexact` | `Inexact` | `Inexact` | refuses to lose a digit |
| `HalfEven` | 0.12 | -0.12 | 0.14 | to the nearest, from the middle to the even digit |
| `HalfUp` | 0.13 | -0.13 | 0.14 | to the nearest, from the middle away from zero, as on most bills |
| `TowardZero` | 0.12 | -0.12 | 0.13 | cuts off |

The rule comes after the scale. If you swap them, the status is `ScaleLimit`, and if you forget the rule, `InvalidRule`.

Rounded shares need not add up to the whole: 7 times 9.26 is 64.82, not 64.83. Give the difference to someone.

## The form of a text

An optional minus, at least one digit, and if there is a point, at least one digit behind it: `7`, `-0.50`, `007`. No plus,
no blanks, no exponent, no commas. `errorAt` is the place of the first thing that is wrong, counted from 0, or -1.

## Statuses

| Status | Meaning |
| --- | --- |
| `Ok` | done |
| `InvalidRange` | the part is not inside the array |
| `Syntax` | not the form above |
| `ScaleLimit` | the digits behind the point are not from 0 to 18 |
| `Overflow` | the result does not fit in 64 bits |
| `Inexact` | with `Exact`: digits would be lost |
| `InvalidRule` | there is no such rule |
| `DivideByZero` | what it says |

If the status is not `Ok`, the result is what it was before. So `Add(total, price, total)` is safe.

## Limits

- The coefficient goes from -9223372036854775808 to 9223372036854775807, and the scale from 0 to 18. With two digits
  behind the point that is 92 quadrillion. With 18 it is only 9.
- Only the result has to fit. A product of 38 digits on the way is no trouble.
- `Decimal.Strings` needs a heap. `Decimal` works with `--heap none`.
- [LIMITS.md](LIMITS.md) names every number in the code that could be a limit, and why it has its value.

## Speed

Nanoseconds for one call. If no step can leave 64 bits, plain integers do the work. Otherwise it is done digit by digit, and slower.
Which way was taken never changes the result.

| | 1234567.89 and 81.234 | 92233720368547758.07 and -81234567.890123456 |
| --- | --- | --- |
| `Add` | 30 to 32 | 1000 to 1100 |
| `Compare` | 31 to 32 | 330 |
| `Multiply` | 46 to 48 | 3100 to 3300 |
| `Divide` | 57 to 58 | 40000 |
| `Quantize` | 29 to 30 | 870 to 960 |

Measured with Oberon 1.2.0 and `-O` on an Intel Core i9-9980HK under Linux, while other programs used the machine too.

## Running the tests

```sh
git clone https://github.com/frogfishio/oberon-decimal.git
cd oberon-decimal
gritpack sync
oberon run --member tests
oberon run --member tests/oracle
```

Exit status 0 means that every test passed. A failure names the line that failed.

## What was checked

- A second implementation on whole numbers of up to 102 digits, in groups of six, which finds a quotient by trying powers of
  two: all calls with all rules on 729 pairs of the largest, smallest and small numbers, and on 200 seeded pairs in each
  run of the tests. Two runs had 5000 pairs each. There was no difference.
- 262 pairs on both sides of every border between plain integers and digits: a zero more, a sum, a product.
- Texts of every kind of mistake, with status and place, and the limits.
- 12 results at the limits and at the middle of rounding, checked with `bc` 7.0.3. They are stored in `tests/src/Main.ob`.

The tests were run on macOS arm64 and Linux x86-64, with Oberon 1.2.0 and, on Linux, 1.3.0 too.

## Licence

MIT, see [LICENSE](LICENSE). Depends only on `@oberon/stdlib` 1.0.0 or any later 1.x.
