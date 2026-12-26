[Home](../README.md) · [Feedback](feedback.md) · [Map index](catalog.md)

# Catalyst monitoring and oxygen sensors

**Two 6 × 6 surfaces normalize a measured deviation.** Four speed curves delimit two opportunities to run the test. The strongest evidence I have for these roles is the calculation after each lookup. Looking only at the two flat surfaces would hide both their dimensions and their meaning.

## Find the measured quantity

I started at the repeated additions to E1C2 and E1C8 and the sample counter E1CE in `0x45A8C–0x45AE8`, then followed these accumulators into the divisions at `0x45948–0x4596C`. The resulting E1CA is consistent with mean absolute deviation of the downstream oxygen sensor (B1S2). The surrounding code checks the mean against `0x9942` and `0x9940`, raw 61 and 154. The peak deviation check at `0x459A0` uses `0x993C` and the change in mean at `0x459C0` uses `0x993E`.

### Identify the denominator

At `0x459CC–0x459FE`, operands `0x2161` and `0x2168` point to counts immediately before the following axes.

| Axis | First point | Signal | Raw points | Working conversion |
| --- | --- | --- | --- | --- |
| X | `0xA169` | E51B | 17, 28, 39, 50, 61, 77 | × 5.42534722 mg/stk |
| Y | `0xA162` | E062 | 38, 50, 69, 78, 84, 100 | × 32 rpm |

The test at `0x459E4` selects one of two unsigned little-endian word surfaces. The addresses differ by 72 bytes, exactly 36 words. The axis counts establish the dimensions independently.

| State of `16h.3` | Reference site | First cell | All 36 cells in block 1 | Provisional equivalent |
| --- | --- | --- | ---: | ---: |
| Clear | `0x459E8` | `0xF502` | 37 | 185 mV |
| Set | `0x459F4` | `0xF4BA` | 32 | 160 mV |

My mV estimates assume 5 mV per count. The ratio works in raw counts even if that estimate changes. A physical interpretation of the mode bit still needs independent confirmation.

At `0x459FE`, the deviation is divided by twice the selected reference. Helper `0x3CA30` produces a Q16 fraction. A right shift of nine gives approximately `E034 = 64 × E1CA / reference` before integer rounding and saturation. A deviation of 16 counts with the 32-count reference therefore gives a score of 32, representing 0.5. The reference itself is a deviation in sensor units.

Follow `0x45A10–0x45A58` through C990, C98E and CEA2. The count boundaries at `0x974E` and `0x974C` are 40 and 100. The score comparisons at `0x90F3` and `0x90F4` use 13 and 64. Track E7CA to check the reported result. A single ratio sample cannot establish the final diagnostic decision or a percentage of catalyst efficiency.

## Find the load windows

At each pair of call sites, the speed lookup uses `0xA03A` and the controller compares E51A against the interpolated bounds. The observed condition is `lower < E51A < upper`. The table gives raw charge counts at the six speed knots.

| Window | Curve | Lookup | 1,216 rpm | 1,504 | 2,016 | 2,496 | 3,008 | 3,552 |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| A lower | `0xE0FC` | `0x457D8` | 56656 | 8215 | 4532 | 4532 | 4532 | 4532 |
| A upper | `0xE0F0` | `0x457E6` | 0 | 21246 | 21246 | 21246 | 21246 | 21246 |
| B lower | `0xE12C` | `0x45888` | 56656 | 8498 | 4718 | 4718 | 4718 | 4718 |
| B upper | `0xE120` | `0x45896` | 0 | 21232 | 21232 | 21232 | 21232 | 21232 |

At 1,216 rpm both intervals are empty. At 2,016 rpm window A spans about 96.05 to 450.26 mg/stk using the [charge scale](method.md). The first point demonstrates why swapping labels to make every lower value smaller would give an incorrect result.

There are further conditions. The road speed pairs `0x9414 / 0x9404` and `0x941C / 0x940B` each contain 10 and 150. Inspect the stability tests from `0x45560`, the 3,200 rpm comparison at `0x456F2` using `0x91AF`, temperature and ambient pressure checks and the E0F8 post-start gate. A stored 3,552 rpm knot can exist even when another check restricts test eligibility.

## Keep the neighboring calculations separate

* The special `0Fh.7` branch selects `0x9173` and `0x9177` and changes delay terms through `0x9138` and `0xE9FC`. See the [gain selection trace](feedback.md).
* `0xF54A`, `0xC6BF` and `0xC6AF` are candidates for the rear sensor target and trim responses. The adaptation window uses `0xE114` and `0xE108` with a different axis.
* The period surfaces `0xEB54` and `0xEB9C` and transition references `0xB2EE` and `0xB2F4` are candidates for the upstream sensor (B1S1). Period counts need a measured time base.
* Temperature comparisons in this monitor establish a qualification window. The [temperature model](catalyst-temperature-model.md) traces EC0C and EC8C through the filtered states and the ED0C encoding. I have not verified a direct temperature-triggered spark correction, and I have not found a single monitor enable switch.
