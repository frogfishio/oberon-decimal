# @oberon/decimal

Exact base-10 values use a signed 64-bit coefficient and scale 0 through 18.
The package is heap-free, MIT licensed, and pins `@oberon/stdlib =1.0.0`.
Parsing consumes a `Bytes.Range`, accepts an optional minus and a required whole
part with an optional fractional part, and does not accept exponents or spaces.
There is no arbitrary input length cap. Parse and arithmetic commit values only
on success. `errorAt` gives an absolute source position or -1 for non-source
errors. Formatting preserves scale and emits no terminator; it returns -1
without writing if the destination is short. `Exact`, `HalfEven`, and
`TowardZero` specify quantization behavior.

The following consumer is also in `examples/Main.ob`:

```oberon
MODULE Main;
IMPORT D := Decimal, Bytes;
PROCEDURE main(): INTEGER;
VAR data, out: ARRAY 8 OF BYTE; part: Bytes.Range; a, b, sum: D.Value; at, n: INTEGER;
BEGIN
  data[0] := 48; data[1] := 46; data[2] := 49;
  part.start := 0; part.count := 3;
  ASSERT(D.Parse(data, part, a, at) = D.Ok);
  data[2] := 50; ASSERT(D.Parse(data, part, b, at) = D.Ok);
  ASSERT(D.Add(a, b, sum) = D.Ok); n := D.Format(sum, out);
  ASSERT((n = 3) & (out[0] = 48) & (out[1] = 46) & (out[2] = 51));
RETURN 0 END main;
END Main.
```

Use `gritpack add @oberon/decimal '=0.1.0'`, then build with
`oberon build . -O --heap none -o demo`. Run `bosun check`, and use
`bosun test compiler="$compiler" stdlib="$stdlib" scratch="$scratch" suite=self profile=heap-free`
with fresh scratch space and the published stdlib source. `bosun mutate` accepts
`fault=wrong`, `fault=round`, `fault=scale`, `fault=format`, or `fault=parse`.
Run each separately with fresh scratch, for example:

```sh
bosun mutate compiler="$compiler" stdlib="$stdlib" scratch="$scratch" profile=heap-free fault=wrong
bosun mutate compiler="$compiler" stdlib="$stdlib" scratch="$scratch" profile=heap-free fault=round
bosun mutate compiler="$compiler" stdlib="$stdlib" scratch="$scratch" profile=heap-free fault=scale
bosun mutate compiler="$compiler" stdlib="$stdlib" scratch="$scratch" profile=heap-free fault=format
bosun mutate compiler="$compiler" stdlib="$stdlib" scratch="$scratch" profile=heap-free fault=parse
```

After `bosun check`, use a separately prepared local hub and fresh scratch
with `bosun install compiler="$compiler" scratch="$scratch" hub="$hub" ca="$ca" path="$PATH"`,
then `bosun restore` with the same arguments. These checks do not publish.
