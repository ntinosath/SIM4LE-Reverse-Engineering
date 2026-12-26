[Home](../README.md) · [Catalyst monitor](diagnostics.md) · [Map index](catalog.md)

# Exhaust and catalyst temperature model

EC0C and EC8C supply two base temperatures. The ECU corrects each base, maintains two separate filtered states and converts one of those states for the catalyst monitor. A cell in either map is only the starting point for the calculation.

I use the working names **pre-catalyst** for the EC0C path and **post-catalyst** for the EC8C path. The code establishes the two calculations, their different dynamics and the monitor connection. I have not verified the physical sensor locations or how closely the model tracks actual gas or substrate temperatures.

All `0x` addresses are decoded file offsets. Other hexadecimal identifiers denote RAM or bit locations. Decoded SHA-256 for the 512 KiB reference image is `9af351946802c5503504ba304b2a906de615fd10baccaf652232f8c97468e3e0`.

## 1. Recover the three surfaces

| Working name           | Cell range      | Pointer load           | Output from this path         |
| ---------------------- | --------------- | ---------------------- | ----------------------------- |
| Pre-catalyst base      | `0xEC0C–0xEC8B` | `0x64078` loads `AC0C` | Target E3E4, filtered E3E2    |
| Post-catalyst base     | `0xEC8C–0xED0B` | `0x64198` loads `AC8C` | Target E3E8, filtered E3E6    |
| Closed-loop correction | `0xD642–0xD6C1` | `0x6416A` loads `9642` | CD20 added to the second path |

1. Find `E6 FC 0C AC` and `E6 FC 8C AC`. Both loads precede a call to `0x3C256`, the unsigned word surface lookup. The code uses `0x4000` more than the operand to locate first-block data in this area. Apply the same mapping to `9642`. File offset `0x9642` itself is a different calibration.
2. Walk back to `0x64060`, `0x64180` and `0x64152`. Each sequence selects E062 with header operand `1CE4` and E51B with `1CED`. In this part of the block add `0x8000`. Both count bytes are 8.
3. The second axis supplies the row width. Each row has eight charge columns, each cell occupies two bytes, and successive rows are 16 bytes apart. Each table spans `8 × 8 × 2 = 128` bytes. The base surfaces are exactly 128 bytes apart.
4. The three cell regions and both counted axes match at all five positions separated by `0x7000` bytes. This check is specific to the reference image.

### Shared axes and units

| Axis                | First point                   | Stored bytes                         | Working conversion                        |
| ------------------- | ----------------------------- | ------------------------------------ | ----------------------------------------- |
| X, charge E51B      | `0x9CEE`                      | 15, 20, 28, 37, 55, 73, 110, 158     | raw × 3125 / 576 mg/stk                   |
| Y, speed E062       | `0x9CE5`                      | 25, 47, 63, 75, 94, 125, 156, 188    | raw × 32 rpm                              |
| Z, all three tables | Unsigned 16-bit little-endian | Absolute base or additive difference | raw / 16 °C or °C difference, zero offset |

E51B is the upper byte of E51A. Multiplying the full-word factor `3125 / 147456` by 256 gives the X conversion. I inferred the temperature scale from several checks. The ED0C input spans 0 to 15,840 counts, equivalent to 0–990 °C. Both diagnostic axes at `0xABF8` and `0xAC06` give 500, 650, 750, 850, 900 and 950 °C under the same conversion. The two fallback constants then give 60 and 150 °C. This numerical agreement supports a working scale of 0.0625 °C/count. It is not a calibration certificate.

## 2. First-block values

Column headings are approximate mg/stk at the listed E51B codes. Use the raw codes when identifying an exact knot.

### EC0C · Pre-catalyst base, °C

| rpm / mg per stroke | 81.38 | 108.51 | 151.91 | 200.74 | 298.39 | 396.05 |  596.79 |  857.20 |
| ------------------: | ----: | -----: | -----: | -----: | -----: | -----: | ------: | ------: |
|                 800 |   430 |    430 |    405 |    430 |    490 |    555 |     640 |     640 |
|               1,504 |   440 |    510 |    525 |    550 |    595 |    665 |     740 |     740 |
|               2,016 |   565 |    590 |    600 |    610 |    675 |    720 |     755 |     790 |
|               2,400 |   560 |    595 |    620 |    665 |    710 |    760 |  777.75 |     810 |
|               3,008 |   575 |    625 |    675 |    680 |    740 |    785 | 806.625 | 831.625 |
|               4,000 |   690 |    710 |    735 |    745 |    790 |    820 |  847.75 | 871.625 |
|               4,992 |   820 |    795 |    805 |    820 |    840 |    880 |     900 | 913.875 |
|               6,016 |   870 |    850 |    860 |    875 |    905 |    880 | 913.875 |  937.75 |

### EC8C · Post-catalyst base, °C

| rpm / mg per stroke | 81.38 | 108.51 | 151.91 | 200.74 | 298.39 | 396.05 | 596.79 | 857.20 |
| ------------------: | ----: | -----: | -----: | -----: | -----: | -----: | -----: | -----: |
|                 800 |   270 |    270 |    270 |    270 |    405 |    460 |    560 |    600 |
|               1,504 |   310 |    320 |    330 |    360 |    530 |    590 |    650 |    690 |
|               2,016 |   375 |    430 |    475 |    515 |    585 |    645 |    678 |    738 |
|               2,400 |   380 |    440 |    490 |    560 |    630 |    680 |    720 |    772 |
|               3,008 |   390 |    469 |    545 |    595 |    660 |    725 |    760 |    810 |
|               4,000 |   521 |    591 |    620 |    670 |    715 |    760 |    785 |    850 |
|               4,992 |   595 |    620 |    670 |    758 |    780 |    835 |    855 |    874 |
|               6,016 |   655 |    690 |    725 |    765 |    860 |    870 |    880 |    900 |

### D642 · Closed-loop addition to the second path, Δ°C

| rpm / mg per stroke | 81.38 | 108.51 | 151.91 | 200.74 | 298.39 | 396.05 | 596.79 | 857.20 |
| ------------------: | ----: | -----: | -----: | -----: | -----: | -----: | -----: | -----: |
|                 800 |     0 |      0 |      0 |     10 |     15 |     20 |      5 |      5 |
|               1,504 |     0 |      0 |      0 |     10 |     15 |     20 |     15 |     15 |
|               2,016 |     0 |      0 |      0 |     10 |     15 |     20 |     20 |     40 |
|               2,400 |     0 |      0 |      0 |     10 |     20 |     20 |     30 |     40 |
|               3,008 |     0 |      0 |      0 |     15 |     25 |     25 |     35 |     45 |
|               4,000 |     0 |      0 |      5 |     20 |     35 |     45 |     50 |     50 |
|               4,992 |     0 |      0 |      5 |     20 |     45 |     45 |     50 |     50 |
|               6,016 |     0 |      0 |      5 |     20 |     25 |     45 |     50 |     50 |

At 4,000 rpm and an E51B code of 158, the zero-based row is 5 and the column is 7. The byte displacement is `2 × (5 × 8 + 7) = 94`. This gives three independently checkable reads.

| Cell     | Raw word |  Converted |
| -------- | -------: | ---------: |
| `0xEC6A` |   13,946 | 871.625 °C |
| `0xECEA` |   13,600 |     850 °C |
| `0xD6A0` |      800 |     +50 °C |

At a calculated 900 mg/stk the high byte is about 165. It exceeds the last charge code of 158. The axis helper clamps to the last column. Other terms, including flow-dependent filtering, can still change. A plateau in the surface lookup alone cannot establish that the real exhaust temperature has stopped rising.

## 3. From table values to corrected targets

```mermaid
flowchart TD
    A["E062 and E51B"] --> B["EC0C"]
    A --> C["EC8C"]
    A --> D["D642 if feedback active"]
    B --> E["Shared corrections"]
    C --> F["Shared corrections"]
    D --> G["CD20"]
    F --> H["Add CD20"]
    G --> H
    E --> I["E3E4 target"]
    H --> J["E3E8 target"]
    I --> K["E3E2 filtered"]
    J --> L["E3E6 filtered"]
    L --> M["ED0C diagnostic conversion"]
```

### Shared calculations

At `0x63F74–0x63FAC` a branch uses E11E relative to 32,768, E22A and E062 to form CD1C. At `0x63FAC–0x63FBE` CD1C indexes the six-point curve `0xD6C2` using `0xA400`. Its result stays in R7 for both temperature paths. This links a modeled efficiency term to the thermal calculation.

At `0x63FC2–0x6405A` the code also builds a multiplier in R9, a byte weight in RL6 and a shared additive term on the stack. The inputs include E085, E030, E540, E06F and E3EA. The arithmetic around `0x64092` and `0x641B2` uses the same helpers. A useful approximation for the ordinary enabled path is

```text
u = min(base_word + R7, 32752)
v = floor(u × R9 / 4096)
shared_result ≈ floor(v × RL6 / 256) + signed_shared_term
target_A ≈ clamp_to_upper_limit(shared_result_A)
target_B ≈ clamp_to_upper_limit(shared_result_B + CD20)
```

The formula omits intermediate saturation and fallback branches. The divide by 4,096 is visible in `0x3CEC2`. The next operation uses the high word of a product with the byte weight shifted left eight bits at `0x3CDE4`. The final upper bound is `0x7FF0`. That arithmetic ceiling is separate from thermal protection thresholds.

### Feedback and fallback selection

- At `0x6414E` the code tests `24h.4`, the active lambda feedback bit. With it clear, `0x64178` writes zero to CD20. With it set, the D642 result is stored at `0x64172`. The addition occurs at `0x641D0–0x641D4`, after the shared operations. The EC0C path contains no equivalent CD20 addition.
- At `0x6405C` and `0x6417C`, `35h.12` and `35h.13` select the active calculations. Their clear branches use `0x984E` (960) and `0x984A` (2,400) when that part of the routine runs. Earlier logic at `0x63E82–0x63F78` can skip the update entirely.
- For the 4,000 rpm example, assume the shared result for the second path is 13,600. With all other terms fixed and no clipping, feedback off leaves 850 °C and feedback on gives 900 °C at **the target**. This isolates the effect of D642. The filtered state may take many updates to approach the new target.

## 4. Thermal response over time

When `35h.14` or `35h.15` is clear, the corresponding branch initially copies its target into the state. Later calls compare target and state. The signed difference passes through `0x3C8CC`, a signed high-word multiplication at `0x3CCA0` and addition at `0x3C8BC`. For ordinary differences use

```text
change ≈ sign(target − state) × floor(abs(target − state) × gain / 65536)
next_state ≈ state + change
```

The speed of response depends on the selected gain. The code at `0x3C378` selects a discrete index and `0x3C340` reads the indexed word. The six E540 flow points at `0xA362` are 480, 800, 1,440, 2,560, 4,160 and 8,000 raw, or 15, 25, 45, 80, 130 and 250 kg/h. The entries below are **raw gains per update**.

| Path and direction | Curve    |   15 |   25 |   45 |   80 |  130 |   250 |
| ------------------ | -------- | ---: | ---: | ---: | ---: | ---: | ----: |
| A rising or equal  | `0xD204` |  983 | 2621 | 3604 | 4588 | 6554 | 13107 |
| A falling          | `0xD1E0` | 3277 | 4588 | 5571 | 7209 | 7864 |  7864 |
| B rising or equal  | `0xD1F8` |  262 |  393 |  590 |  852 | 1245 |  2163 |
| B falling          | `0xD1EC` |  377 |  755 |  850 | 1132 | 1888 |  1888 |

On the falling branches, `09h.4` or `09h.5` can select fixed gains `0x9520` (4,588) and `0x9522` (655). Follow CD18 from `0x640DC–0x6414A` and CD1A from `0x64208–0x64276`.

With a 100 °C positive error at the final flow point, A changes by `floor(1600 × 13107 / 65536) / 16 = 19.9375` °C in one ordinary update. B changes by `floor(1600 × 2163 / 65536) / 16 = 3.25` °C. The slower response of B helps explain the downstream interpretation. The routine period is unknown. These gains cannot establish seconds to warm-up.

## 5. Diagnostic use and ignition timing

The two states feed separate tests. At `0x5AFE0` the controller uses E3E2 with `0xAC06`. At `0x5AC3A` it uses E3E6 with `0xABF8`. The stronger clue for the second path is `0x3FFE6–0x3FFFA`. It passes E3E6 through `0xED0C`, stores CCDA and supplies its high byte CCDB to the catalyst monitor at `0x4574A`.

The two ED0C output words are 2,114 and 65,535. Within the input interval the approximate inverse conversion for the **bottom of a code bin** is

```text
temperature_C ≈ (256 × CCDB − 2114) × 990 / (65535 − 2114)
```

The comparisons at `0x45774` and `0x4577A` require a code above `0x930B` (133) and below `0x930A` (170) in this branch. Thus integer codes 134 through 169 qualify before the counter and hysteresis checks. One code spans about 4 °C. `0x9309` contains 12 codes and `0x977C` contains 50 counter units.

**Ignition scope.** The trace shows that an efficiency-related term contributes to modeled temperature and that modeled temperature can qualify a monitor. It does not show a temperature threshold that commands spark retard. A direct claim would require tracing a temperature-dependent value into the final spark calculation. I assign no such threshold here.

For a runtime check, synchronize E062, E51B, E540, `24h.4`, CD20, both targets, both filtered states and CCDB with independent temperature measurements where available. Compare the immediate target change first, then the state trajectory and finally the diagnostic code. This separates map selection, thermal lag and monitor qualification.
