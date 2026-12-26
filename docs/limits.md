[Home](../README.md) · [Ignition](shift.md) · [Validation](validation.md)

# Speed limits, overrun and cylinder suppression

## Three similar bytes, three different references

I traced E36A back to `0x5CC54–0x5CD10`. Multiple candidates are considered and the selected byte is scaled by 32. The base `0x91A9` and conditional `0x91B9` both read 194, or 6,208 rpm. `0x91B5` also reads 194 but is compared at `0x738C8` in the E598 path. Identical numbers alone do not prove a three-stage limit.

| First-block data | Indicated speed | Context |
| --- | ---: | --- |
| `0x91AC` | 4,192 rpm | Low-speed branch with `16h.3` set |
| `0x91C1` | 4,000 rpm | Other low-speed branch |
| `0x91C2` | 1,504 rpm | Additional flag-dependent limit |
| `0x91C9` | 5,216 rpm | Conditional candidate |

## Why a progressive intervention can precede a hard threshold

The path at `0x73F5A–0x74164` selects E042 from a transmission-state path. `0x9B2D` stores nine state codes. E042 cannot be treated as a physical gear number without validating the mapping. The table families are `0xB2C8 / 0xADA4 / 0xD254` and `0xB2D1 / 0xADAD / 0xD266`. A predicted speed CE46 can include a positive filtered speed change D1AD. E5D2 is the difference from the selected limit. The progressive branch `48h.1` uses proportional and integral terms to reduce E5D0. This request re-enters arbitration through E20E at `0x475E0`.

The separate `48h.2` flag is set above E36A plus the word at `0x949A` and cleared at or below E36A. With E36A = 6,208 and a margin of 200, exactly 6,408 preserves the old state. A new transition requires a value above 6,408. `0x74130` clears E5D0 in that state. This arithmetic describes the decision boundary in the reference image. It predicts neither overshoot nor a safe mechanical speed.

## Low-speed logic and overrun

`0x3F532` selects coolant axis `0x9C54` and state axis `0x9C5B` or `0x9C62`. A second flag selects the member of each pair. The six-by-six byte surfaces give a speed threshold in 32 rpm steps.

| `16h.3` | `14h.11` set | `14h.11` clear | State input |
| --- | --- | --- | --- |
| Set | `0xB1A8` | `0xB236` | E041 |
| Clear | `0xB1CC` | `0xB25A` | E040 |

Calls near `0x3F33E` and `0x3F358` pass E006 or zero. Follow the six adjacent state curves from `0xB212` through `0xB230`. B1A8 and B236 agree in block 1. Looking for hysteresis by subtracting those two tables misses the additive input and state logic. `0xB27E` feeds E054 through the sequence at `0x4FDA4–0x4FE22`.

## Does fuel continue during a shift?

**The ignition path alone cannot answer this.** The scheduler at `0x749E8` calls the cut calculation, the reference/intervention calculation, then the per-cylinder spark routine. Separate paths can act within the same update.

1. `0x66AC2` evaluates flags and the limiter. The full-cut branch can zero E436 and request four suppressed cylinders in E081. `0x66AE6` also considers a progressive path. The earlier conditional tests include `12h.12`, `04h.8` and `04h.10`, with calibration gates `0x9469` and `0x9477`. A transmission request alone does not force the full-cut branch.
2. `0x445E2` combines E081 and E054. The selected E030 index addresses the word array `0xD4F2`. The low nibbles by index 0 through 7 are `0, 8, A, E, F, 7, 5, 1` in hexadecimal. Transitions can combine masks. Track FDE2 itself.
3. The four output paths read FDE2 at `0x377A0`, `0x3785A`, `0x37914` and `0x379CE`. Independent inhibit conditions and zero duration can also affect delivery. F7EE is a base duration before individual output decisions.

A nonzero F7EE sample does not prove that all injectors fired. A zero cut mask does not establish delivered fuel volume. Synchronize actual injector electrical events with gear state, cut mask and final spark for a conclusive observation.
