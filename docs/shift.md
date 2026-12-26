[Home](../README.md) · [Torque model](torque.md) · [Injection masks](limits.md)

# Ignition, torque ratio and automatic shifts

**The BB35 input is the fraction of model reference torque requested on the active path.** A reading close to 100% can occur at part load. A fully depressed pedal does not select the final point. The controller can also skip this lookup entirely.

## Establish the reference first

| Offset | Dimensions and inputs | Evidence |
| --- | --- | --- |
| `0xBC41` | 12 × 16, E51A and E35A | At `0x3F7EE–0x3F80E` a byte surface feeds E009 before corrections. This is a base angle. |
| `0xBA49` | 11 × 12, E51B and E062 | `0x42AA2` produces E019. The shared axes are `0x9EF0` and `0x9EE3`. The result enters a reference calculation. |
| `0xB9C5` | Same pair as BA49 | `0x42AAE` reads a centered correction, weighted using E089, then combined with E019 and E01E. The bounded result is E018. |
| `0xBB4D` | 6 × 6, E071 and E06F | `0x3FEFC–0x3FF20` indexes temperature axes `0x9F2F` and `0x9F28`, then centers the byte at 128 and writes E015. The signal identity supports intake air and coolant. I did not identify an independent oil-temperature input here. |
| `0xB464` and `0xB494` | 6 × 8, E51B and E062 | `0x3F72C–0x3F760` selects a weight according to E015, then writes E00B. Reading BB4D as a final spark angle would skip this operation. |

The reference is used to calculate the efficiency cost of timing differences. A basic angle below the reference does not establish a knock-control strategy that tries to advance all the way to the reference. Actual MBT requires separate evidence.

## How I found BB35

1. I walked backwards from the per-cylinder comparison at `0x41EC6`. The upper bound comes from E017. The first cylinder subsequently encounters E00E near `0x41F0C`.
2. I followed the write to E017 at `0x42CBC`. The bounded subtraction takes E018 and the difference between the table result and 63. The other branch handles the opposite sign. `0x42C9E` supplies operand `0x3B35` to the byte-curve lookup. This is first-block `0xBB35`.
3. At `0x42C62` the inputs to `0x3CB08` are E1FA and E22A. E1FA comes through `0x475AA–0x475BE`. E22A comes from F3B2 at `0x47A9A`. E0EE, the transmission request, is upstream of the arbitration. Substituting E0EE directly for E1FA skips those steps.
4. The divide helper uses a scaled unsigned quotient and narrows it to a byte. For positive ordinary inputs the ratio is approximately `256 × E1FA / E22A`, capped at 255. The lookup at `0x42C7E` applies a coolant-dependent floor from `0xB93A` before the speed-independent BB35 lookup. The resulting input byte is E01B.
5. The curve at `0xDBB0` gave me a second check. For index i from 0 to 15, `BB35[i] − 63 = axis_DBB0[15−i]`. Also `min(255, round(DBB0[15−i] / 128)) = axis_BB35[i]`. I checked both equalities at every knot in this build and they hold. This supports a paired angle-loss and efficiency interpretation.

## Reading the curve

The X count is at `0x9F0D`. The first X byte is `0x9F0E`. Percentage is `100 × X / 256`. The stored Y value is an unsigned byte. Its retard in crank degrees is `0.375 × (Y − 63)`. For ordinary positive retard, `upper spark bound = corrected reference − retard` before other limits. The table shows selected knots with one-based numbering.

| Knot | Cell | Ratio code | Ratio | Retard | Upper bound if E018 is 27° |
| ---: | --- | ---: | ---: | ---: | ---: |
| 1 | `0xBB35` | 54 | 21.09% | 43.125° | −16.125° |
| 9 | `0xBB3D` | 168 | 65.63% | 26.250° | 0.750° |
| 10 | `0xBB3E` | 181 | 70.70% | 24.000° | 3.000° |
| 11 | `0xBB3F` | 194 | 75.78% | 21.750° | 5.250° |
| 12 | `0xBB40` | 210 | 82.03% | 18.750° | 8.250° |
| 14 | `0xBB42` | 242 | 94.53% | 10.875° | 16.125° |
| 15 | `0xBB43` | 251 | 98.05% | 5.625° | 21.375° |
| 16 | `0xBB44` | 255 | 99.61% | 0° | 27° |

**Worked inference.** With a corrected E018 of 27° and a binding E017 of 4°, the difference would be 23°. Linear interpolation gives `181 + (24 − 23) × 13 / 2.25 ≈ 186.78` or 72.96%. This falls between knots 10 and 11. A dashboard reading of 4° paired with a static BA49 cell of 27° does not establish either premise. Actual ECU values are quantized and the input may move across multiple knots.

## Two callers and their limits

| Call site | What the surrounding code establishes |
| --- | --- |
| `0x42BCE` | The first path checks `09h.8`, `03h.13`, one of `03h.15` or `04h.6`, E062 above `0x91A4` and E124 below `0x97BA`. The latter is 500 counter units. No conversion to milliseconds was verified. |
| `0x42BFE` | The second path can be reached through `03h.8` with `03h.10` clear, `14h.0`, `13h.10` or a conditional monitor branch involving `13h.5` and `0x9484`. The E0EC path is consistent with ESP torque intervention. I have not identified all the remaining flags. |

The EGS receive path at `0x41362` splits a byte into current and requested gear candidates E004 and E005. `0x41392` copies a shift-state bit to `06h.2`. At `0x41680` the controller stores E0EE and intervention flags. This supports the first caller's association with the transmission. A call alone does not distinguish an upshift from another transmission request. The E0EC path at `0x412FE` and its arbitration at `0x47628` provide separate evidence for the other caller. See [diagnostic references](validation.md).

## The lower bound can change the result

`0x4222A` centers the B992 coolant term at 128. `0x42248` reads the 8 × 8 B952 surface, applies that correction and forms E00E. At `0x42276` a larger D00A can raise this minimum. D00A comes from the indirect D158 lookup when `3Ah.14` is set, E0EE exceeds the threshold at `0x99B8`, `03h.13` is set and `03h.15` is clear.

The final B952 point in block 1 is −1.875° at 4,000 rpm. Block 4 ends at −12° at 6,016 rpm. The different axis matters as much as the cell. These are lower bounds before other applicable corrections.

BB35 provides neither duration nor a guarantee of injection. I found no dedicated sound control in this sample. The shared callers, changing ratio and lower limits prevent a single observation from proving a particular shift effect. See [the trace plan](validation.md).
