# Decimal 0.1.0 qualification

**Technically accepted · 2026-12-20 UTC · Awaiting human review.** Publication requires separate authorization. Terra authored the implementation, public example, tests and automation. Astra independently ran the core gate and owns final acceptance. Local distribution installation and cold restore passed.

The candidate uses signed 64-bit coefficients and scales 0..18, exact scale alignment using temporary decimal digits, explicit rounding, and atomic failure results. It pins `@oberon/stdlib =1.0.0` and carries the first-party MIT license. The implementation and clients are first-party work; the MIT license and harness conventions were adapted from the first-party `oberon-datetime` package. The stdlib source used for these checks was the verified installed package at the path recorded in the gate logs. No external decimal implementation or generated Python script is shipped. The fixed oracle vectors were derived offline using arbitrary-precision decimal arithmetic.

## Core evidence

The [24 gate records and paired logs](evidence/stream/) cover self, demo, restored self, four isolated product faults and a wrong-oracle control for each of debug, optimized and heap-free. All clean and restored clients passed; clean and restored binaries and work were identical. The four faults were detected in all three profiles (12/12), and the wrong-oracle controls reached the intended assertion in all three (3/3). Mutant failures are expected negative controls, not passing builds. The published Oberon 1.0.0 compiler digest in the logs is `1ad0fb64d32d69ad56d1055f87935aae6462aa99c4d7b04912b751e0f1f65c1f`. Profiles are build configurations of that compiler, not independent compiler implementations.

| Fault or control | Actual assertion in `tests/src/Main.ob` | Meaning |
| --- | --- | --- |
| parse | line 202: `D.Parse(b, part, a, at) = D.Ok` | First valid decimal must parse. |
| scale | line 208: `(D.Coefficient(v) = expected) & (D.Scale(v) = 1)` | Addition preserves the aligned scale. |
| format | line 221: `n = 4` in the formatted-output assertion | Formatting reserves the exact payload length. |
| round | line 234: `D.Coefficient(a) = 234` | Half-even tie rounds toward the even coefficient. |
| wrong | line 208: `(D.Coefficient(v) = expected) & (D.Scale(v) = 1)` | Changed client expectation is detected. |

The self client covers minimum and maximum coefficients, scale gaps through 18, cancellation after intermediate scale growth, overflow, signed ties and carry, toward-zero rounding, invalid inputs, and short-output guards. The example demonstrates exact 0.1 + 0.2. Each gate JSON retains the exact command, resource admission and result; the corresponding log retains compiler and executable identities and assertion diagnostics.

## Local distribution evidence

The paired [list, check, install and restore logs and gate records](evidence/stream/) record successful local verification. The [accepted capsule](evidence/stream/accepted/decimal.capsule) has SHA-256 `7d1f4c725b775b9ab6df7436bdfa8fd944d6526bc6bf5e2a739f13728caa8278`; the cold consumer's [lock](evidence/stream/consumer.lock) and [input inventory](evidence/stream/inputs.sha256) are retained. The local install and frozen restore do not establish public registry availability or authorize publication. Architect review remains pending.

## Oberon Patterns

The public caller uses the stdlib `Bytes.Range` coordinates and caller-owned output. Formatting applies [preflight and commit](../oberon-ecosystem/patterns/bytes.md#3-preflight-and-commit): the short-buffer client checks that output guards remain unchanged. Exact cancellation uses temporary decimal digits, a numeric technique specific to this library. No new shared pattern is proposed; the existing preflight pattern covers the transferable failure-atomicity lesson.

## Independent verdict

**Astra · 20 December 2026 · Ready for architect review**

Terra implemented the library, tests and corrections. I inspected the sources,
verified each isolated mutation and its assertion, compared restored binaries
and checked the installed files and dependency lock. The [Observer record](evidence/stream/observer.json)
passes package, behaviour, faults and installation for this exact capsule.
The [amounts client](../oberon-examples/amounts/README.md) passed with the heap
disabled and rejected a deliberately wrong expected count at line 121.
The human review remains open. Publication requires separate authorization.
