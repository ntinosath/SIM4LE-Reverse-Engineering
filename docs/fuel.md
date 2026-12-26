[Home](../README.md) · [Air model](air.md) · [Feedback](feedback.md)

# From charge to injector pulse

## 1. Base duration

I started at the result E44A. Walking back from `0x70816` I found a multiplier D15D and a high-word product at `0x707FE–0x7080A`. The two inputs are E51A and the word at `0x986A`. The helper `0x3CDE4` returns the high 16 bits of the unsigned product.

```text
base_ticks = floor(E51A × K / 65536)
slope = K × 0.004 / (65536 × 3125/147456)
      = K × 0.00000288 ms per (mg/stk)
```

In this image K = 6,051, so the slope is 0.01742688. At 800 mg/stk the nearest raw charge is 37,749. The high word is 3,485 ticks, about 13.940 ms. This is before other factors. A different K of 5,143 would give 0.01481184, an arithmetic example only. Injector capacity in cc/min cannot be recovered from this coefficient alone. Numbers from other software builds must be traced separately.

## 2. Two correction surfaces and a pressure-ratio flag

`0x707AA` selects the 16-point speed header `0xA390`. `0x707B6` selects the 12-point full-word charge header `0xA75C`. `0x707C2` reads `0xCA27` and writes D15D. The secondary call at `0x707E8` reuses charge with a different speed range, 700–3,250 rpm at `0xAB02`. Both surfaces are 12 × 16 bytes with unity at 128. The helper `0x3CEF0` combines the terms using a seven-bit shift and saturation.

The second path needs `E062 < 109` and `0Fh.1` set. Its speed comparison is at 3,488 rpm in this image. At `0x4525E–0x452A8` the controller compares E538 with `0x96D6` and a band from `0x96D8`. This drives `0Fh.2`. Further state checks determine `0Fh.1`, which also participates in the E540 flow selection. A pressure comparison alone cannot establish that CAE7 is active.

The division near `0x73092` and helper `0x3CA30` support a normalized ratio, with 55,706 / 65,536 ≈ 0.85 and a band near 0.05. If the denominator were exactly 1,000 hPa, 0.85 would mean 850 hPa absolute, or −0.15 bar gauge relative to that reference. The actual denominator E1A0 is calculated. A fixed boost threshold cannot be inferred.

## 3. Pressure, minimum time and battery delay

| Item | How I identified it | Interpretation |
| --- | --- | --- |
| `0xEFD6` | `0x47234–0x47250` forms `32768 + E178 − E53C`, looks up eight words and stores C9C8. `0x46F62` uses the result with a 16,384 divisor. | Multiplier Z / 16,384. Gauge pressure estimate `(32768 − X)/12060` bar. The sign reverses along the stored axis. |
| `0x987A` | The compare at `0x46F6E` substitutes the threshold for a smaller duration. | 200 ticks ≈ 0.800 ms in the ordinary active path. |
| `0xEE78` | Battery ADC processing at `0x39D7C` and `0x66FA2` produces E082. `0x66FD2` reads the curve into F69A, later copied to F7F4. | At X = 137, estimated 13.97 V, Z = 210 gives 0.840 ms. The voltage scale is approximate. |
| `0x9882` | `0x46FAC` compares successive commands. | Change threshold, distinct from a minimum pulse. |

The ordinary path writes F7EE at `0x46FC0`. Per-cylinder code reads that base, applies a multiplier and adds F7F4. The first addition is at `0x37808`. The separate F7F2 path at `0x471BC` orders operations differently. A cut mask can still suppress a pulse. I have not found a separate short-pulse linearization curve.

## 4. Full-load recognition and enrichment

See the [E0C4 open-loop example](torque-model.md) for the numerical boundaries and the relationship to requested charge.

The 16-point `0xE0C4` speed curve supplies L. At `0x3F478–0x3F4A8`, set `0Ah.3` when E51A reaches `min(65535, L + 1416)`, clear it below L and retain state in between. At 5,000 rpm the two boundaries are 762.43 and 732.42 mg/stk. At 6,000 rpm they are 690.40 and 660.39 mg/stk. At several lower knots addition saturates. A separate E039 path uses `0xB2A6` and `0x9211`, setting at 246 and clearing below 238.

At `0x3F4AA`, BCMP followed by a no-overflow branch tests whether **either** criterion is active. The common checks include E062 ≥ 17, E06F ≥ 131, E085 ≥ 0 and a clear `0Eh.4`. The resulting `09h.6` is used by both enrichment and lambda permission. [Feedback](feedback.md) describes the additional gates.

`0x652B8–0x652DB` reads `0xCD6B` with X = E51B and Y = E35A. The result E076 is requested enrichment. E075 follows through a transition. At `0x46E38` the applied byte enters a combined coefficient multiplied by 64. `0x46EE4` uses a 16,384 divisor. The contribution is therefore `E075 / 256`. A value of 31 adds 0.12109375 to that coefficient. A change of 16 counts adds 0.0625. With a hypothetical 12.8 ms multiplicand and all downstream gains at unity this is 0.8 ms. This is why a percentage change in the table alone cannot predict final pulse width or lambda.

## 5. Cranking and after-start

At `0x46DA6` the cranking state selects a different path. In `0x65148–0x65198` the 8 × 3 word table `0xEF50` supplies CD32. The 6 × 8 byte surface `0xCBF7` uses coolant and counter CD30. Combining them gives `floor(CD32 × Z / 256)` in CD2A. **0xCBFB is column five of row one**, since its offset from the loaded base is four bytes.

After starting, `0x6519E` initializes the counter. `0xC9C7` supplies an initial temperature weight, `0xCBC7` provides a term indexed by coolant and count, and `0xC9E7` weights the result by charge and rpm. CD2C enters the combined factor. I have not measured the counter period. Post-start transient compensation is a separate calculation.
