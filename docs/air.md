[Home](../README.md) · [Units](method.md) · [Axis data](axes.md)

# Air measurement, cylinder filling and intake cam control

## From the ADC to mass flow

My starting clue was a series of eleven zero values followed by about 4.95, 5.14 and 5.31 kg/h. That shape helps locate a candidate. The code determines its length.

1. At `0x72B60`, operand `0x92E4` is copied into F780. The first-block address resolves to `0xD2E4`.
2. At `0x39D1C–0x39D36` the ADC word E668 is masked with `0x03FF`, shifted right twice, doubled for a word offset and added to F780. Each group of four ADC codes selects one of 256 words. There is no separate voltage breakpoint table in this path.
3. The routine accumulates samples at `0x39D4C`. At `0x72B76` it divides the sum by twice the count. The first nonzero word is 317 at index 11 and gives 4.953125 kg/h. The last is 41,046 at index 255 and gives 641.34375 kg/h. The ten-bit ADC, word stride and endpoints independently constrain the identification.
4. Only assuming a linear 0–5 V input, bin i begins at `5 × i / 256` V. I did not measure the reference voltage or the input electronics. The stored quantities are unsigned. The eleven zeroes do not establish how a different sensor handles reverse flow.

At `0x5B67C` and `0x5B702` the controller compares E514 with the diagnostic values at `0x9660` and `0x9668`. The 640 kg/h high comparison, the last transfer point and the representable numeric maximum are three different quantities.

## The second correction

`0x452AC–0x452CC` uses E35A and E07C with `0xA60E` and `0x9DB6`. The 16 × 16 byte surface `0xB4F2` writes CEA1. Its consumer at `0x72BC8` gives the following relationship.

```text
E512 = min(65535, floor(E514 × CEA1 / 128))
```

A cell of 128 is neutral. I get the throttle interpretation from tracing E07C to E5EA at `0x655B8` and comparing the PID 11 conversion at `0x6027C`. The catalog retains raw breakpoints. E512 also feeds the PID 10 path at `0x60258`. At `0x72CD0` the controller can select E512, E51C or E170 for E540. A reported flow and a calculated cylinder charge can therefore differ, particularly in a transient.

## Reconstructing the filling model

The clue I used is a forward calculation and its inverse. At `0x4516A–0x45226` a shared rpm lookup builds a slope E1A4 and a subtracted offset E1A2. At `0x72D0C` they convert the pressure term E54C to E51C. At `0x64AD8` the controller starts with requested charge, adds the offset to the implied flow and divides by the slope.

| File offset | Input | Interpretation in engineering units |
| --- | --- | --- |
| `0xDC2C` | `0xA56C` rpm | Base slope, raw × 12060 / 65536 kg/h/bar |
| `0xDBF0` | same | Base offset, raw / 32 kg/h |
| `0xDC50` | same | Cam slope difference, (raw − 32768) × 12060 / 65536 |
| `0xDC14` | same | Cam offset difference, (raw − 32768) / 32 |
| `0xDBD0` | X `0x9D63` coolant, Y `0x9D5E` intake air | Temperature factor, raw / 32768 |
| `0xDC44` | `0xA586` ambient pressure | Slope factor, raw / 32768 |
| `0xDC08` | same | Offset factor, raw / 32768 |

Temperature inputs are confirmed by `0x452D2–0x452F2` writing C980. Pressure scaling of approximately 12,060 counts/bar follows the six barometric breakpoints and is close to the PID 0B conversion at `0x601D0`. With v representing either endpoint of the cam response, use the converted values above.

```text
S = (DC2C + v × DC50) × DBD0 × DC44
B = (DBF0 + v × DC14) × DC08
Q = max(0, S × Pabs − B)
charge_mg = Q × 1,000,000 / (120 × rpm)    for rpm > 0
Pabs = (Q + B) / S                        for S > 0 and unclipped Q
```

**Example.** In block 1 at 4,000 rpm, v = 0, with unity corrections and a hypothetical absolute pressure term of 1.70 bar, S is 272.167 and B is 16.84375. The result is 445.84 kg/h or 928.83 mg/stk. This continuous approximation ignores filters, integer rounding and limits. It uses absolute pressure, so adding ambient pressure twice invalidates it. The model describes a filling relationship. I have not found a single conventional VE-percent surface. The example predicts neither measured power nor optimum cam timing.

## Y49 command and hysteresis

The main table `0xE240` has five coolant columns and twelve rpm rows. The alternate `0xE2B8` is a speed curve. `0x7004C` selects on `11h.12`, with an additional `11h.14` test in the alternate path. Diagnostic overrides and operating permissions appear at `0x70008–0x7004A`. The output command `44h.0` changes at `0x701FC` and `0x70232`. Compare it to E089, the response used by the filling calculation, rather than treating an electrical command as proof of movement.

The multiple references to E240 resolve the speed question. After the entry test at `0x7007E`, `0x70090–0x700EE` samples the table again at E062 ± 4, with byte saturation. Each result loses up to 1,416 counts of charge with a floor at zero. Exceeding either reduced threshold can retain the current ON state.

At 60 °C and 2,016 rpm, the entry value is 7,082 counts or 150.09 mg/stk. Both displaced lookups also yield 7,082. Retention uses 5,666 or about 120.08 mg/stk. At 135 mg/stk the previous state matters. **4,992 rpm is the last speed knot.** The extra comparison with `0x91CD` occurs after the hold tests fail. No unconditional OFF command at 4,992 rpm follows from this table.
