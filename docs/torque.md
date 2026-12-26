[Home](../README.md) · [Shift intervention](shift.md) · [Air model](air.md)

# Torque, air request and bypass control

A small change in bypass position does not identify which limit was active. Trace the request, measured position and diagnostic branch separately.

```mermaid
flowchart TD
    A["C244 speed curve"] --> B["Corrected charge E1F0"]
    B --> C["F3B2 reference E1EC"]
    C --> D["Request calculation"]
    D --> E["E1FE after limits"]
    E --> F["E2FC charge request E212"]
    F --> G["Flow and pressure targets"]
    G --> H["Bypass command E3C4"]
    I["Measured charge E51B"] --> J["F3B2 and spark efficiency"]
    J --> K["E22E versus E224"]
    L["E42B plus F282 and F28A"] --> K
    K -->|"Conditional intervention"| E
```

## What the two torque surfaces do

| Table | Identification | Use |
| --- | --- | --- |
| `0xF292` | 12 × 12 words. X `0xABDE`, Y `0xA8DA`. | `0x3FF6A–0x3FFC2` first evaluates `0xE5F0` with E132 and rpm. Its output indexes F292. The result feeds E14C, sometimes with E294. The final three X values are all 65,535. I have not settled the physical meaning of the intermediate. |
| `0xF3B2` | 11 × 12 words. X `0x9EF0` charge high byte, Y `0x9EE3` speed. | The same surface is called with different charge sources at `0x473A6` and `0x47A9A`. One supplies E1EC, the other E22A. The input source distinguishes reference from current modeled torque. |

The `0xFADF` grid provides an independent torque-scale check. Its 48 common operating points approximately match F3B2 when the two encodings are interpreted as 2 Nm/count and 1/32 Nm/count respectively. The maximum difference across those points is within one count of either encoding. Absolute Nm still needs external validation.

## C244 and the monitor

1. At `0x47340–0x473B0`, correct the speed curve using `E1F0 = min(65535, 2 × C244(E062) × CEC2)` for ordinary positive inputs. The high byte indexes F3B2. CEC2 depends on E790 and CEC4. At nominal CEC2 = 128 and 4,000 rpm, raw 145 corresponds to about 786.7 mg/stk. Interpolating between 277 and 325 model Nm at X = 138 and 160 gives approximately 292.3 Nm.
2. At `0x474B0`, the positive difference between E1EC and E14C is weighted by E1EA / 32768 before being combined with E1E2. Flags `49h.1` or `49h.2` can limit the increment with `0xF15E`. Thus C244 can affect the request even without a monitor trip.
3. At `0x3E2F8–0x3E486`, D04A, a bounded conversion of E1EC, and the gain from `0xF999` or CF33 feed a monitored value. The update depends on `2Ah.1`. Use the resulting E42B for the next comparison. `0xFAB6` belongs to another test at `0x3ED02` involving D19F.
4. At `0x4794E–0x479B4`, `0xF28A` is indexed by E42B and `0xF282` by E062. Subtract 32,768 from each interpolated word to get a signed margin. In the ordinary unsaturated case, `E224 = 64 × E42B + margin_F282 + margin_F28A`. With the estimated torque scale, F282 contains margins of 80, 20, 20 and 20 Nm. F28A contains 20, 40, 80 and 100 Nm.
5. The comparison uses E22E after an efficiency term. With permissions present and `0x9483` clear, E22E > E224 sets `13h.5`. E798 counts rising edges subject to saturation. `0x98D0` bounds recovery of E228. At `0x478F2–0x47946` the selected branch can use the minimum of E216 and E1EC plus a further factor involving E220. The observed `0x9484 = 1` and `0x9485 = 0` affect different branches. They do not describe a single global torque switch.

Other conditional boundaries include `0xD88E` through E292 at `0x49852` and state-dependent CD56 values at `0x66960`. Check the actual branch before assigning a physical limit to a number.

## Requested charge and pressure checks

At `0x4752C–0x4754E` the 12 × 12 word surface `0xE2FC` maps E1FE and E062 to E212. X `0xA81C` ranges from 0 to 11,200 raw. The speed axis is `0xA0A6`. The inverse air calculation at `0x64AD8` converts charge to a flow request and then a pressure target. `0x6343A–0x63646` includes `0xE840` in the bypass calculation. E3C4 is the requested position in the ordinary branch at `0x63312`. Feedback is compared at `0x627C8`. A charge target alone cannot predict a flap angle.

At `0x4B348` the pressure reference is `E2C8 = E17A − C9E8`. The ratio term E2D6 is approximately `16384 × E2BE / E2C8`. In the enabled test at `0x4B434` the interpolated C34F byte is shifted left eight before comparison. The threshold is consequently `Z / 64`. At 4,000 rpm raw 112 represents a ratio of 1.75. Gauge pressure depends on the corrected reference. The companion `0xC347` compares a different quantity, CEEB, at `0x4B490`. The [underboost calculation](boost-monitoring.md) traces its nominal ratio scale of 1/128. See the [complete torque calculation](torque-model.md) for the air request and E0C4 transition.

The diagnostic call at `0x4B452` points to C737, which resolves to the record at `0x30C1C + 8 × (0xC737 − 0xC6B2) = 0x31044`. The [DAS cross-check](validation.md) associates P2038 subcode 2 with high charge pressure. The subsequent fault path can change bypass behavior. I have not demonstrated an independent direct fuel cut from C34F.
