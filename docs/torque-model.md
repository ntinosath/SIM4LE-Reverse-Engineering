[Home](../README.md) · [Torque overview](torque.md) · [Boost monitor](boost-monitoring.md)

# From torque request to cylinder charge

The ECU uses F3B2 to estimate torque from charge. It also needs to solve the opposite problem, calculating how much air a selected torque request needs. E2FC supplies that charge target. F292 contributes a separate reference to the request calculation. These operations can occur at the same engine speed with different inputs.

In this chapter I use decoded file offsets with `0x` and RAM variables without it. It applies to the 512 KiB image with decoded SHA-256 `9af351946802c5503504ba304b2a906de615fd10baccaf652232f8c97468e3e0`. Torque values in Nm are my estimates. All decisions can be checked in raw counts.

## 1. Follow the data in both directions

```mermaid
flowchart TD
    A["E132 and rpm"] --> B["E5F0 then F292"]
    B --> C["Baseline E14C"]
    D["C244 and CEC2"] --> E["Charge reference E1F0"]
    E --> F["F3B2 gives E1EC"]
    C --> G["Weighted request E1E4"]
    F --> G
    G --> H["Request processing and arbitration"]
    I["Transmission, ESP and speed limits"] --> H
    J["Current charge E51B"] --> K["F3B2 gives E22A"]
    K --> L["Efficiency and torque monitor"]
    M["E42B, F282 and F28A"] --> L
    L -->|"Conditional intervention"| H
    H --> N["Selected request E1FE"]
    N --> O["E2FC gives E212"]
    O --> P["Requested flow and pressure"]
    P --> Q["Bypass command E3C4"]
```

The diagram groups several routines. E1E4 passes through state-dependent processing before arbitration. A line between two boxes does not imply a direct copy within one scheduler tick.

### Address convention and the B292 ambiguity

At `0x3FF9A` the instruction bytes `E6 FC 92 B2` load the immediate **B292**. In the observed page configuration the first-block file offset is **`0xF292`**, obtained by adding `0x4000`. The bytes `E6 FC B2 B3` at `0x473A6` resolve to `0xF3B2` in the same way. Opening file offset `0xB292` instead lands 20 bytes into the `0xB27E` cut sequence table.

| Offset   | Dimensions and storage | X first point        | Y first point  | Result                          |
| -------- | ---------------------- | -------------------- | -------------- | ------------------------------- |
| `0xE5F0` | 12 × 12 u16 LE         | `0xA8F4` E132        | `0xA8DA` rpm   | E14E, intermediate              |
| `0xF292` | 12 × 12 u16 LE         | `0xABDE` E14E        | `0xA8DA` rpm   | Contribution to E14C            |
| `0xC244` | 8 × 1 u8               | `0xA048` speed       | —              | Nominal reference charge code   |
| `0xF3B2` | 11 × 12 u16 LE         | `0x9EF0` charge code | `0x9EE3` speed | E1EC or E22A in the paths below |
| `0xF282` | 4 × 1 u16 LE           | `0xA2CA` speed       | —              | Signed monitor margin           |
| `0xF28A` | 4 × 1 u16 LE           | `0xA2CF` E42B        | —              | Signed monitor margin           |
| `0xE2FC` | 12 × 12 u16 LE         | `0xA81C` E1FE        | `0xA0A6` speed | E212, requested charge          |
| `0xE840` | 12 × 1 u16 LE          | `0xA91C` E3C8        | —              | Intermediate bypass command     |

For the byte speed axes use `32 × raw` rpm. The word speed axis at `0xA8DA` uses rpm directly. The first-block E5F0, F292, F3B2 and E2FC cell regions each match all four copies at successive `0x7000` strides. Compare axes separately, particularly `0xA91C`, which varies by block.

## 2. Establish the two reference terms

### E5F0 and F292

Follow `0x3FF6A–0x3FFC2`. The ECU uses E35A with the word speed axis, then E132 with a second word axis. E5F0 writes E14E. The next axis call uses that result against `0xABDE` while retaining the speed lookup. F292 returns a value which goes to E14C directly or, when `3Ah.14` is set, also to E150 and through an addition with E294.

At 4,000 rpm and an illustrative E132 of 65,535 the word at `0xE6F6` is 15,932. This value lies between F292 breakpoints 11,272 and 16,646. The neighboring cells at `0xF386` and `0xF388` contain 1,184 and 1,824.

```text
F292 ≈ 1184 + (15932 − 11272) × (1824 − 1184) / (16646 − 11272)
     ≈ 1739 counts ≈ 54.34 model Nm
```

The final three X points of F292 are all 65,535. Preserve them in storage order and avoid dividing by a zero-width interval. I have not identified what E132 and E14E physically are. I would need a separate input trace before calling the X axis pedal percentage.

### C244 and F3B2

At `0x47340–0x473B0`, E790 and CEC4 contribute to the correction byte CEC2. The ECU combines it with C244 and uses the high byte of E1F0 for the next surface. For ordinary positive inputs the reconstruction is

```text
E1F0 = min(65535, 2 × C244(E062) × CEC2)
E1EC = F3B2(E1F0 >> 8, E062)
E22A = F3B2(E51B, E062)                 separate call at 0x47A9A
```

At 4,000 rpm C244 gives 145. With CEC2 = 128, E1F0 is 37,120 counts or about 786.68 mg/stk. At X = 145 the F3B2 words at `0xF45E` and `0xF460` bracket the result.

```text
E1EC ≈ 8864 + (145 − 138) × (10400 − 8864) / (160 − 138)
     ≈ 9353 counts ≈ 292.27 model Nm
```

**Scale check.** The factor of eight and bias of 2,000 in the arbitration conversions support two numerical representations. A second grid at `0xFADF` shares 48 operating points with F3B2. Scaling FADF by 2 and F3B2 by 1/32 gives a maximum difference of 2 model Nm over those points. Actual crankshaft torque still needs an independent reference.

## 3. Combine the request and apply competing limits

At `0x473C8` E14C combines with E284 to produce E1E2. At `0x474B0–0x474F8` the ECU subtracts E14C from E1EC with a floor at zero, applies E1EA and can cap the increment using `0xF15E`. In the ordinary unsaturated case, ignoring integer truncation,

```text
E1E2 = E14C + E284
increment = max(E1EC − E14C, 0) × E1EA / 32768
E1E4 = E1E2 + applicable_increment
```

Using the previous two examples, assume E294 contributes zero, E284 = 512, E1EA = 24,576 and no increment cap. The request is about `1739 + 512 + 0.75 × (9353 − 1739) = 7961.5` counts. This is a calculation at E1E4. The value used for the air request must be read later.

| Code region       | What to follow                                                                                                                                                                  |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `0x475C4–0x47618` | E238 and E1E2 enter the biased domain as E204 and E206. A speed-limit contribution from E5D0 and E284 gives E20E. A conditional E290 path affects E208.                         |
| `0x47628–0x476E0` | E0EC and E0EE participate in separate arbitration stages. E292 is an alternative input. The direction of selection depends on flags.                                            |
| `0x476F2–0x47756` | E20C is bounded against E20E. The selected E210 is compared to E206. Bias removal and a left shift by three form E200, with saturation.                                         |
| `0x47758–0x478A8` | An intervention branch can shape E202. Additional paths can use CD56 or E212 from a previous calculation. E284 is subtracted and the result is floored at zero for E216.        |
| `0x478F2–0x47946` | With `4Ah.2` clear the result is zero. With permission, the ordinary branch writes E216 into E1FE. A monitor branch can use the smaller of E216 and E1EC with a further factor. |

### F282 and F28A monitor margins

The code at `0x47962–0x479B2` subtracts 32,768 in effect by adding `0x8000` in 16-bit arithmetic. Treat each resulting margin as signed.

| Curve | Breakpoints                  | Margins in model Nm |
| ----- | ---------------------------- | ------------------- |
| F282  | 800, 1,504, 4,000, 6,016 rpm | 80, 20, 20, 20      |
| F28A  | E42B raw 10, 75, 125, 150    | 20, 40, 80, 100     |

At 4,000 rpm and E42B = 125, `E224 = 64 × 125 + 640 + 2560 = 11200`, approximately 350 model Nm. This is a hypothetical monitor state. At `0x47A9A–0x47AEA` F3B2 supplies E22A and efficiency terms contribute to E22E. With the monitor enabled and `0x9483` clear, the comparison at `0x479BE` can set `13h.5` when E22E exceeds E224. Follow the effect through E1FE before attributing a change in the flap command to this comparison.

## 4. Convert the selected request to an air target

At `0x4752C–0x4754E` the ECU looks up E062, then E1FE. The immediate `A2FC` selects E2FC and the output goes to E212. X contains 0, 800, 1600, 2400, 3200, 4000, 4800, 5600, 6400, 8000, 9600 and 11200 counts. A fully depressed pedal does not guarantee selection of the final column.

| E1FE raw | Approx. model Nm | 4,000 rpm | 4,992 rpm | 6,016 rpm |
| -------: | ---------------: | --------: | --------: | --------: |
|    8,000 |              250 |    684.40 |    684.40 |    684.40 |
|    9,600 |              300 |    810.47 |    798.46 |    816.47 |
|   11,200 |              350 |    930.53 |    900.52 |    948.55 |

Cells are requested mg/stk, converted using `raw × 3125 / 147456`. For an illustrative selected request of 9,600 at 4,000 rpm, row 9 and column 10 with zero-based numbering give `0xE2FC + 2 × (9 × 12 + 10) = 0xE3E8`. The file word is 38,243. RAM E3E8 in the temperature calculation is unrelated.

```text
charge = 38243 × 3125 / 147456 ≈ 810.47 mg/stk
flow   = 38243 × 4000 / 12288 / 32 ≈ 389.03 kg/h
Pabs   ≈ (389.03 + 16.84375) / 272.167 ≈ 1.491 bar absolute
```

The last line uses the nominal 4,000 rpm slope and offset with unity corrections, zero cam contribution and zero additional pressure term. The flow formula follows `0x64AD8–0x64AEA`. The inverse filling calculation uses E1A2 and E1A4, with a possible E530 addition at `0x64B12`. The result is a model pressure before subsequent command processing.

At `0x6343A` E3F4 enters a calculation with E2C8, E2C0 and additional limits. At `0x63606–0x63642` E3C8 indexes E840, E3DC is added and the result may be rate limited. As a separate example, E3C8 = 1,107 selects the block-one word 417. With E3DC = 0, no rate limit, ordinary control and a nonbinding E7A8 cap, the command would be 417 raw. E3C8 must be observed to connect that example to a real pressure request. The position feedback comparison occurs at `0x627C8`.

## 5. Interpret a 900 mg/stk observation

A calculated 900 mg/stk corresponds to approximately 42,467 full-word counts. The high byte is 165. F3B2 ends at code 160, about 868.06 mg/stk. The axis helper clamps to the endpoint, so this lookup alone cannot distinguish higher charges at a fixed speed. The E2FC output can still exceed that charge. These two surfaces have different domains and need not invert each other exactly.

At 4,992 rpm a reading near 900 mg/stk is close to the last E2FC cell. Only E1FE and E212 can establish whether that cell was requested. Compare E51A and E212 alongside E22E, E224, `13h.5`, E3C4 and actual flap position. A plateau in modeled torque can arise from axis saturation without a monitor intervention.

## 6. E0C4 and open-loop operation

E0C4 uses **current charge E51A** and full-resolution rpm E35A. It is a 16 × 1 unsigned little-endian word curve with speed points at `0xA392`. The charge request E212 does not enter this comparison.

At `0x3F478–0x3F4A8` the ECU obtains L from E0C4 and adds `0x963E` (1,416 counts, about 30.01 mg/stk) with saturation. Set `0Ah.3` when E51A reaches the upper boundary, clear it below L and retain the previous state in between.

|   rpm |  L raw | Clear below, mg/stk | Set at or above, mg/stk |
| ----: | -----: | ------------------: | ----------------------: |
| 4,500 | 65,522 |            1,388.59 |                1,388.87 |
| 5,000 | 34,560 |              732.42 |                  762.43 |
| 5,500 | 32,577 |              690.40 |                  720.41 |
| 6,000 | 31,161 |              660.39 |                  690.40 |
| 6,500 | 29,744 |              630.36 |                  660.37 |

For example, at 5,000 rpm and 750 mg/stk the previous load flag matters. At 900 mg/stk the load criterion is met. At 4,500 rpm the same 900 mg/stk is below both charge boundaries, yet a separate E039 criterion can still qualify.

At `0x3F4AA` either `0Ah.2` from the E039 path or `0Ah.3` can satisfy the first test. Common speed, coolant, E085 and `0Eh.4` checks precede `09h.6`. The ordinary feedback path at `0x58FA2–0x5902A` uses that flag to remove lambda permission. The enrichment path also uses it. To confirm open loop, record `24h.6` and active feedback `24h.4` alongside both criteria. E0C4 alone cannot establish that feedback is inactive.
