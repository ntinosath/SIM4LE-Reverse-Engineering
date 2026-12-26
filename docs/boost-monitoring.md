[Home](../README.md) · [Torque model](torque-model.md) · [Validation](validation.md)

# Overboost and underboost monitoring

At 4,000 rpm the two stored limits are 112 and 152. The larger byte belongs to the **lower** pressure test. The ECU builds the two comparison values from different signals at different scales. Converting both curves with the same factor would invert their apparent order.

In this chapter I use decoded file offsets prefixed by `0x` and RAM variables without a prefix. It applies to the 512 KiB image whose decoded SHA-256 is `9af351946802c5503504ba304b2a906de615fd10baccaf652232f8c97468e3e0`. All five copies of the two curves and the speed axis match byte for byte.

## 1. Locate the tests from the fault records

The [DAS M111 listing, page 5](https://benzbits.com/DTC/DTC%20M111.pdf#page=5) associates P2038 subcodes 1 and 2 with low and high charge pressure. Both report P0243. This is a terminology cross-check for the two adjacent records. The actual lookup addresses come from the image.

For each diagnostic index, calculate `0x30C1C + 8 × (index − 0xC6B2)`. The results share group byte `38` and the little-endian code bytes `43 02`. The second byte changes from zero to one. Follow the callers of `0x530D0` back to the comparisons that supply F4D3.

| Test          | Index → file record | Diagnostic call | Curve pointer load     | Raw failure condition when enabled |
| ------------- | ------------------- | --------------- | ---------------------- | ---------------------------------- |
| Low pressure  | `C736 → 0x3103C`    | `0x4B4BA`       | `0x4B490` loads `8347` | `CEEB < C347(E062)`                |
| High pressure | `C737 → 0x31044`    | `0x4B462`       | `0x4B434` loads `834F` | `E2D6 > 256 × C34F(E062)`          |

The comparisons are strict. Equality goes to the clear branch for that sample. The stored diagnostic result can persist across samples.

## 2. Axis, storage and working scales

Both curves are 8 × 1 unsigned bytes. `0x4B428` selects the count at `0xA102`. The first breakpoint is `0xA103`. The speed input is E062 in steps of 32 rpm. The second curve call reuses the axis lookup. The cross-check is the pair of byte-curve calls to `0x3C224`.

|   rpm | E062 | C347 raw | Low ratio, nominal | C34F raw | High ratio |
| ----: | ---: | -------: | -----------------: | -------: | ---------: |
|   800 |   25 |      115 |           0.898438 |       90 |   1.406250 |
| 1,216 |   38 |      128 |           1.000000 |       90 |   1.406250 |
| 1,696 |   53 |      140 |           1.093750 |       95 |   1.484375 |
| 2,240 |   70 |      150 |           1.171875 |      102 |   1.593750 |
| 3,200 |  100 |      159 |           1.242188 |      109 |   1.703125 |
| 4,000 |  125 |      152 |           1.187500 |      112 |   1.750000 |
| 4,992 |  156 |      152 |           1.187500 |      115 |   1.796875 |
| 6,016 |  188 |      166 |           1.296875 |      150 |   2.343750 |

My earlier catalog kept the low threshold in raw units. Tracing its divide helper supports a nominal scale of **1/128** for the E55C-to-C9D0 ratio. The high threshold uses **1/64** for the E2BE-to-E2C8 ratio. Keep raw values for exact branch checks. The two ratios need independent validation against measured pressure.

## 3. Reconstruct the lower comparison

At `0x4B46A–0x4B478` the ECU loads E55C, shifts it right once, loads C9D0 and calls `0x3CB08`. The helper divides an unsigned 32-bit dividend with the numerator in its high word. It shifts the quotient right by eight and uses the carry for rounding. The result is a saturated byte in CEEB.

```text
n = floor(E55C / 2)
q = floor(65536 × n / C9D0)              for a valid positive divisor
CEEB = min(255, floor((q + 128) / 256))
CEEB ≈ 128 × E55C / C9D0                 before saturation
```

The helper returns 255 on divide overflow. A zero denominator is outside the physical interpretation. See the [C166 instruction manual](https://www.keil.com/dd/docs/datashts/infineon/c166ism.pdf) for DIVLU, SHR, ADDCB and the unsigned branch conditions.

**Signal provenance.** `0x7329E–0x732B2` and `0x732F4–0x73308` use E55E with the two-point transfer `0xE41C`. An alternate branch copies E53C into E55C at `0x7330E`. C9D0 comes from the paths at `0x491FE` and `0x49240`, including `0xD6EA` or the substitute `0x94B4` and an optional update against its previous value. At `0x4951C` the controller also subtracts E55C from C9D0. These clues support a common pressure scale. They leave the effective physical reference dependent on state.

**Local gates.** At `0x4B47C–0x4B48E`, E07C must exceed `0x9354` (85 raw) and E3A2 must be below `0x971A` (20 raw). I read these as candidate throttle and measured bypass signals. Neither threshold is specified in degrees. If either gate fails, execution skips the low comparison and writes zero to the sample flag. At `0x4B498` the byte comparison tests whether the curve exceeds CEEB. The unsigned less-than-or-equal jump at `0x4B49C` skips the failure write.

**Boundary example.** Assume E062 = 125, E07C = 100, E3A2 = 10 and C9D0 = 12,000. With E55C = 13,800, CEEB rounds to 147. The sample fails because 147 < 152. With E55C = 14,250, CEEB is 152 and the sample clears. The latter is the nominal equality point. Rounding causes some adjacent raw inputs to produce the same byte.

## 4. Reconstruct the upper comparison

At `0x4B348` the corrected reference is `E2C8 = E17A − C9E8`. The preceding calculation uses `0xD6DA`. The numerator E2BE is bounded at `0x4B3AA–0x4B3B4`. At `0x4B3B8–0x4B3C6` the helper `0x3CA30` sees half the numerator and twice the denominator. The nominal ratio scale is therefore 65536 / 4 = 16384.

```text
E2D6 ≈ 16384 × E2BE / E2C8
limit_code = interpolated_C34F × 256
nominal_ratio_limit = limit_code / 16384 = interpolated_C34F / 64
```

At 4,000 rpm the threshold code is 28,672. The comparison at `0x4B440` clears at 28,672 and fails at 28,673. For a hypothetical reference of 1,000 hPa absolute, a ratio of 1.75 corresponds to 1,750 hPa absolute. With 980 hPa ambient that would be 770 hPa gauge. Subtract the actual ambient pressure when converting absolute pressure to gauge. The reference itself can differ from ambient.

## 5. From a failed sample to bypass control

```mermaid
flowchart TD
    G["Common diagnostic gates"] --> H["E2D6 vs C34F"]
    G --> L["Throttle and flap gates"]
    L --> U["CEEB vs C347"]
    H --> A["C737 diagnostic state"]
    U --> B["C736 diagnostic state"]
    A --> F["Combined flag 18h.4"]
    B --> F
    F --> D{"Bypass control branch"}
    D --> R["Calculated command"]
    D --> S["Fallback position with cap"]
```

1. At `0x4B418` the normal check needs `09h.8` set. BCMP and a branch on overflow skip it if either `29h.9` or `15h.5` is set, or if either `11h.12` or `18h.4` is set. The alternate path at `0x4B4CC` clears CEEB and passes status 2 into diagnostic processing. This status is distinct from an evaluated pass.
2. Each enabled comparison supplies a sample to `0x530D0`. The two parameter pairs `0x906A / 0x90A5` and `0x906B / 0x90A6` both read 2 and 100. Their units are internal. A time-to-fault in milliseconds cannot be inferred from this pair alone.
3. At `0x4B466` and `0x4B4BE` the returned diagnostic bit is ORed into `18h.6` and `18h.5` respectively. At `0x4B4C2–0x4B4C8` their logical OR becomes `18h.4`. A single clear sample cannot prove the flags have reset.
4. In the applicable bypass branch at `0x632FA–0x6333A`, `18h.4` can redirect control to the fallback value `0x971E` (3,004 raw). The code copies E2C8 to E3C6 and the command is subject to E7A8. Other states can also select fallback. This trace establishes a bypass response. I found no direct fuel or spark cut here.

## 6. Check a real event

Align E062, E07C, E3A2, E55C, C9D0, CEEB, E2BE, E2C8 and E2D6 with both diagnostic states, E3C4 and E7A8. First compare the calculated raw values with CEEB and E2D6. Then determine whether the gates admitted a sample. Finally compare the diagnostic flags with the requested and actual flap position. Mark unavailable channels explicitly. A small flap movement alone cannot decide which branch ran.

These are diagnostic boundaries in one software build. They do not specify a safe operating pressure.
