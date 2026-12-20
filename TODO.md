# Decimal · historical phase 7 plan

The checklist below records the original scope and is historical; current evidence and pending release work are in [QUALIFICATION.md](QUALIFICATION.md).

Reserved package for exact decimal values. Begin with a bounded coefficient and explicit scale. Keep the package independent of bignum and locale. Do not route input through REAL. A larger coefficient implementation would need a separate compatibility and dependency decision.

## First profile

- [ ] Represent `Decimal.Value` by a signed 64-bit coefficient and decimal scale 0..18. The value is coefficient × 10 to the power −scale. Default zero has scale zero. Preserve explicit trailing zeros in formatting. Normalize negative zero to zero while preserving its scale. A copied record is independent.
- [ ] Accept optional minus, decimal digits and an optional point with at least one following digit. Require a whole part. Accept input without an arbitrary byte cap; reject exponent, whitespace and grouping. Accumulate negatively to handle minimum INTEGER. Distinguish Syntax, ScaleLimit and Overflow; TooLong is reserved. Report an absolute byte position or −1 for non-source outcomes. Commit outputs only on success.

```oberon
PROCEDURE Parse*(src: ARRAY OF BYTE; part: Bytes.Range;
                 VAR value: Value; VAR errorAt: INTEGER): INTEGER;
PROCEDURE Add*(a, b: Value; VAR sum: Value): INTEGER;
PROCEDURE Quantize*(x: Value; scale, rule: INTEGER; VAR result: Value): INTEGER;
PROCEDURE Format*(x: Value; VAR dst: ARRAY OF BYTE): INTEGER;
```

```oberon
status := D.Add(price, tax, total);
IF status = D.Ok THEN status := D.Quantize(total, 2, D.HalfEven, rounded) END
```

- [ ] Align operands to the greater input scale with checked integer arithmetic. Compute in temporary decimal digits for cancellation near the boundary. Reject only an unrepresentable final coefficient. Use an explicit Exact rule by default. A discarded nonzero fraction returns Inexact. HalfEven and TowardZero are deliberate choices. Compare discarded digits without doubling the remainder or taking ABS of minimum INTEGER. Growing scale must check coefficient overflow.
- [ ] For Format reserve bytes before output, preserve guards, return payload count or −1 and omit a terminator. Twenty-one bytes cover the minimum signed coefficient with an inserted decimal point. Retry with larger capacity.

## Release checks

- [ ] Compare decimal strings and scaled coefficients with an independent integer or decimal oracle. Include 0.1 + 0.2 → 0.3, 1.20 + 0.3 → 1.50, 2.345 → 2.34 and −2.355 → −2.36 at two places under HalfEven. Exact must reject 2.345 at scale two without changing result.
- [ ] Exercise minimum INTEGER, 19 fractional digits, multiple points, one-byte-short output, cancellation after scale alignment and an in-place scalar update on both builds.
- [ ] Add multiply and division only with explicit target scale and rounding. Defer currency, tax policy and arbitrary precision.

## Candidate status

Core self and demo checks passed in three profiles; four product mutations and the wrong-oracle control were detected in each. Distribution checks and final acceptance remain pending. Publication requires separate authorization.
