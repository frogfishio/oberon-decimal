# Decimal for Oberon

Exact decimal numbers, for amounts of money and anything else that must add up
to the cent: 0.1 + 0.2 is 0.3, not 0.30000000000000004. Read a number from text,
add, round it to the scale you need by the rule you choose, and write it back
out, with trailing zeros kept.

A number is a signed 64-bit coefficient and a scale, the count of digits after
the point, so 2.50 is 250 at scale 2. The scale may be any number from 0 up.
Nothing goes through floating point, no memory is allocated, and a call that
fails leaves its result as it was. It does not multiply or divide, compare, or
read grouping, exponents or a locale's decimal comma: those choices belong in
your program.

## Getting started

The commands below use a Unix shell. Gritpack shows you the
[Oberon](https://oberonlang.org) compiler licence and asks you to accept it.

```sh
curl -fsSL https://get.gritpack.org/install/gritpack | sh
export PATH="$HOME/.frogfish/gritpack/bin:$PATH"
gritpack install oberon
oberon new demo
cd demo
gritpack add @oberon/decimal '=0.1.0'
gritpack add @oberon/stdlib '=1.0.0'
```

Decimal reads text through `Bytes.Range` from the standard library, which says
where a number is in your array. Put this in `src/main.ob`:

```oberon
MODULE Main;
(* Add up a bill exactly, and round it to cents. *)
IMPORT Decimal, Bytes, IO, C := IO.Console, Text;

VAR text: ARRAY 64 OF BYTE;   (* the number at hand, as text *)

(* Set value to the number written in s. *)
PROCEDURE Read(s: STRING; VAR value: Decimal.Value);
VAR bytes: BYTES; part: Bytes.Range; i, at: INTEGER;
BEGIN
  bytes := Text.Encode(s);
  FOR i := 0 TO LEN(bytes) - 1 DO text[i] := bytes[i] END;
  part.start := 0; part.count := LEN(bytes);
  ASSERT(Decimal.Parse(text, part, value, at) = Decimal.Ok)
END Read;

(* Add the number written in s to total. *)
PROCEDURE Plus(VAR total: Decimal.Value; s: STRING);
VAR amount: Decimal.Value;
BEGIN
  Read(s, amount);
  ASSERT(Decimal.Add(total, amount, total) = Decimal.Ok)
END Plus;

(* x, written out. *)
PROCEDURE Show(x: Decimal.Value): STRING;
VAR part: Bytes.Range; s: STRING; at: INTEGER;
BEGIN
  part.start := 0; part.count := Decimal.Format(x, text);
  ASSERT((part.count >= 0) & (Text.DecodeField(text, part, s, at) = 0))
RETURN s
END Show;

PROCEDURE main(): INTEGER;
VAR sum, total, cents: Decimal.Value;
BEGIN
  Read("0.1", sum); Plus(sum, "0.2");
  ASSERT(C.PrintLine("0.1 + 0.2 = " + Show(sum)) = IO.Ok);

  Read("19.99", total); Plus(total, "4.50"); Plus(total, "0.125");
  ASSERT(C.PrintLine("total " + Show(total)) = IO.Ok);

  IF Decimal.Quantize(total, 2, Decimal.Exact, cents) = Decimal.Inexact THEN
    ASSERT(C.PrintLine(Show(total) + " is not a whole number of cents") = IO.Ok)
  END;
  ASSERT(Decimal.Quantize(total, 2, Decimal.HalfEven, cents) = Decimal.Ok);
  ASSERT(C.PrintLine("to the cent " + Show(cents)) = IO.Ok);
  ASSERT(Decimal.Quantize(total, 2, Decimal.TowardZero, cents) = Decimal.Ok);
  ASSERT(C.PrintLine("cut to the cent " + Show(cents)) = IO.Ok);
  RETURN 0
END main;
END Main.
```

`oberon run` prints

```text
0.1 + 0.2 = 0.3
total 24.615
24.615 is not a whole number of cents
to the cent 24.62
cut to the cent 24.61
```

## Adding up a column of amounts

This program reads amounts from standard input, one to a line, and prints their
exact sum and the sum rounded to the cent. It reads each number where it lies in
the line, and writes the result with `IO.Console.WriteAllRange`.

```oberon
MODULE Main;
(* Add up the amounts on standard input, one to a line, and print their exact
   sum, then the sum rounded to the cent. A line that holds no number is
   reported on standard error, with the byte at which it goes wrong, and left
   out, and the program then ends with status 1. *)
IMPORT Decimal, Bytes, IO, C := IO.Console, Text;

CONST Longest = 4096;                  (* the longest line we accept *)
VAR line: ARRAY Longest OF BYTE;        (* the line read *)
    used: INTEGER;                      (* how much of line is used *)
    long: BOOLEAN;                      (* line was cut short at Longest *)
    sum: Decimal.Value;                 (* of the amounts so far *)
    number, exit: INTEGER;              (* the line read, from 1, and the status *)

PROCEDURE Refuse(why: STRING);
BEGIN
  ASSERT(C.ErrorLine("line " + Text.FromInt(number) + ": " + why) = IO.Ok); exit := 1
END Refuse;

PROCEDURE Take;
VAR part: Bytes.Range; amount: Decimal.Value; status, at: INTEGER;
BEGIN
  INC(number);
  IF (used > 0) & (line[used - 1] = 13) THEN DEC(used) END;
  part.start := 0; part.count := used;
  IF long THEN Refuse("longer than " + Text.FromInt(Longest) + " bytes")
  ELSIF used > 0 THEN
    status := Decimal.Parse(line, part, amount, at);
    IF status = Decimal.Syntax THEN Refuse("not a number, at byte " + Text.FromInt(at + 1))
    ELSIF status = Decimal.Overflow THEN Refuse("too many digits, at byte " + Text.FromInt(at + 1))
    ELSIF Decimal.Add(sum, amount, sum) = Decimal.Overflow THEN Refuse("the sum grows too large")
    END
  END;
  used := 0; long := FALSE
END Take;

(* Print x and a line feed. A sum has a sign, fewer than Longest digits after
   its point, the point, and at most 19 digits before it. *)
PROCEDURE Show(x: Decimal.Value);
VAR text: ARRAY Longest + 24 OF BYTE; part: Bytes.Range; sent: INTEGER;
BEGIN
  part.start := 0; part.count := Decimal.Format(x, text);
  ASSERT(part.count >= 0);
  text[part.count] := 10; INC(part.count);
  ASSERT(C.WriteAllRange(C.Stdout, text, part, sent) = IO.Ok)
END Show;

PROCEDURE main(): INTEGER;
VAR chunk: ARRAY 4096 OF BYTE; size, got, i: INTEGER; cents: Decimal.Value;
BEGIN
  used := 0; long := FALSE; number := 0; exit := 0;
  got := C.ReadSome(chunk, 0, LEN(chunk), size);
  WHILE got = IO.Ok DO
    FOR i := 0 TO size - 1 DO
      IF chunk[i] = 10 THEN Take
      ELSIF used < Longest THEN line[used] := chunk[i]; INC(used)
      ELSE long := TRUE
      END
    END;
    got := C.ReadSome(chunk, 0, LEN(chunk), size)
  END;
  ASSERT(got = IO.End);
  IF (used > 0) OR long THEN Take END;
  Show(sum);
  IF Decimal.Quantize(sum, 2, Decimal.HalfEven, cents) = Decimal.Ok THEN Show(cents)
  ELSE ASSERT(C.ErrorLine("the sum has more digits than a coefficient holds, in cents") = IO.Ok); exit := 1
  END;
  RETURN exit
END main;
END Main.
```

Given

```text
19.99
4.50
0.125
-1.10

3
```

it prints

```text
26.515
26.52
```

The sum has the scale of the amount with the most digits after its point, 3
here. At exactly half a cent, HalfEven goes to the even cent: 26.515 becomes
26.52, and 26.525 would become 26.52 too.

## Reference

```oberon
TYPE Value = RECORD (* coefficient, scale *) END;
PROCEDURE Coefficient*(x: Value): INTEGER;
PROCEDURE Scale*(x: Value): INTEGER;
PROCEDURE Parse*(src: ARRAY OF BYTE; part: Bytes.Range; VAR value: Value; VAR errorAt: INTEGER): INTEGER;
PROCEDURE Add*(a, b: Value; VAR sum: Value): INTEGER;
PROCEDURE Quantize*(x: Value; scale, rule: INTEGER; VAR result: Value): INTEGER;
PROCEDURE Format*(x: Value; VAR dst: ARRAY OF BYTE): INTEGER;
```

**`Value`** is a number, `Coefficient(x)` × 10<sup>−`Scale(x)`</sup>. A
variable of a module starts as 0 at scale 0; give a local one a value with
`Parse`, `Add` or `Quantize` before you use it. Assignment copies it.
**`Coefficient`** and **`Scale`** give its two parts. -0.00 is the coefficient
0 at scale 2.

**`Parse`** reads the `part.count` bytes of `src` from `part.start`: an optional
`-`, one digit or more, and optionally a `.` and one digit or more, such as
`-12.50`, `007` or `0.0000000000000000000000001`. The scale is the count of
digits after the point. There is no `+`, exponent, space, grouping or decimal
comma, and `.5` and `5.` are not numbers. The bytes around the part are not read,
so a number may stand in the middle of a line. On `Ok`, `errorAt` is -1.

**`Add`** sets `sum` to `a + b`, exactly, at the greater of the two scales:
1.20 + 0.3 is 1.50. `sum` may be `a` or `b`.

**`Quantize`** sets `result` to `x` at `scale`, which may be any number from 0
up. Adding digits is exact: 2.3 at scale 4 is 2.3000. Dropping digits follows
`rule`:

| Rule | Drops digits | 2.345 at scale 2 | -2.355 | -7.999 |
|---|---|---|---|---|
| `Exact` | never: if a dropped digit is not 0, says `Inexact` | `Inexact` | `Inexact` | `Inexact` |
| `HalfEven` | to the nearer number; at exactly half, to the even one, as accounting and IEEE 754 do | 2.34 | -2.36 | -8.00 |
| `TowardZero` | by cutting them off | 2.34 | -2.35 | -7.99 |

`result` may be `x`.

**`Format`** writes `x` into `dst` from `dst[0]`, as text `Parse` reads back to
the same value: a `-` if it is negative, its digits with a `.` before the last
`Scale(x)` of them, and a `0` before the point if there is no whole part, so 5 at
scale 2 is `0.05` and 0 at scale 3 is `0.000`. It writes no terminator and
returns how many bytes it wrote. A number needs 21 bytes at most, or 3 more
than its scale where that is more.

### What can go wrong

On anything but `Ok`, the result, `value`, `sum` or `result`, is left as it was,
and `Format` writes nothing.

| Status | Meaning | `errorAt` |
|---|---|---|
| `Ok` | It worked | -1 |
| `InvalidRange` | `Parse`: the part does not lie within `src`. Nothing was read | -1 |
| `Syntax` | `Parse`: the text is not a number | the first byte that cannot belong to one, or the end of the part where it stops too soon |
| `Overflow` | `Parse`: the coefficient does not fit in 64 bits. `Add`, `Quantize`: the result's does not | `Parse`: the digit with which it no longer fits |
| `Inexact` | `Quantize` with `Exact`: a digit that is not 0 would be dropped | |
| `InvalidScale` | `Quantize`: the scale is below 0 | |
| `InvalidRule` | `Quantize`: the rule is not `Exact`, `HalfEven` or `TowardZero` | |

`Format` returns -1 if `dst` is too short.

The coefficient is the only limit. It lies between -9223372036854775808 and
9223372036854775807, so a number has at most 19 significant digits, wherever
its point is. `Add` still finds a sum that fits when one operand, moved to the
other's scale, would not fit alone: 1 + -0.9223372036854775808 is
0.0776627963145224192. [LIMITS.md](LIMITS.md) has the reason for each limit and
what happens at it.

## What it costs

Each call works through the digits of its numbers once, so its time grows with
their digits, and with nothing else; `Parse` and `Format` grow with the text.
Nothing is allocated, and each call holds a few dozen integers on the stack. On
an AMD Ryzen 5 8645HS, one core takes over 1.5 million amounts a second, each
read from text, added to a running total, rounded to the cent and written out,
in a program built with `oberon run --release`, and the whole benchmark runs in
under 400 KB, however many amounts it takes. The benchmark is in
[the repository](https://github.com/frogfishio/oberon-decimal/tree/main/benchmarks).
To measure your own machine, set up [as for the tests](#running-the-tests) and
run this, which takes 2 million amounts; the argument counts thousands:

```sh
oberon run --release --member benchmarks -- 2000
```

## Running the tests

With Oberon installed as above:

```sh
git clone https://github.com/frogfishio/oberon-decimal
cd oberon-decimal
gritpack sync
oberon run --member tests
```

No output and exit status 0 mean that every test passed. A failure names the
line that failed.

## Learn more

- [oberonlang.org](https://oberonlang.org) teaches the language and has its reference.
- [gritpack.org](https://gritpack.org/install/) explains the package manager.

## Licence

[MIT](LICENSE). Copyright (c) 2026 Alexander R. Croft. Published by Frogfish LLC.
