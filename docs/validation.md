[Home](../README.md) · [Reproduction guide](method.md) · [Map index](catalog.md)

# Evidence, open questions and runtime validation

The decoded image contains the ASCII label `5WK90420` at `0x3F80` and `M100062010051` at `0x9033`. The [two fingerprints](method.md) identify the exact sample. A matching label alone cannot establish that the calibration, page registers or active block are the same.

## What was checked

| Evidence                             | What it establishes                                             | What remains open                                               |
| ------------------------------------ | --------------------------------------------------------------- | --------------------------------------------------------------- |
| Image bytes, axis counts, references | Location, storage and consistency of the catalog for this build | Whether a branch runs in a specific car                         |
| Traced calculation                   | A lookup participates in a specific operation                   | Factory name, intended purpose in every mode and absolute units |
| Candidate                            | A reference exists and the proposed role has a testable basis   | Signal identity, branch meaning or downstream use               |
| Independent numeric check            | Two representations agree within a stated tolerance             | Behavior beyond the checked range                               |
| Synchronized observation             | Could identify the active branch for that event                 | No synchronized vehicle trace is included                       |

My earlier working notes and the existing map definitions provided search leads. The code locations in the catalog let readers revisit them. Where a label conflicted with a loaded pointer, I let the pointer and the dimensions of the lookup take precedence. A reference can be a descriptor, as in D158. Neither a plausible surface shape nor a spreadsheet label establishes a factory symbol.

## How to test a shift observation

The question is whether the final spark angle followed BB35 and whether fuel delivery continued on the same event. Keep the original calibration unchanged for observation. Use an existing recording or a controlled test facility. Diagnostic channels may be slower than the intervention and some internal signals may be unavailable through standard tools.

1. Establish the active block and record monotonic timestamps, actual sample intervals, missing samples, rpm and load. Align any external capture on a common event. Preserve native samples before interpolation.
2. Identify the request from E004, E005, `06h.2` and E0EE, along with ESP status, E0EC and `13h.5`. Compare the [two caller conditions](shift.md). Mark the source unknown when the log cannot separate them.
3. Compare E1FA and E22A with E01B, allowing for the coolant floor. Check E018, E017 and E00E against the final cylinder angle. If the upper bound is inactive, the observed angle cannot be inverted to a BB35 input. For example, 27° reference and 4° final spark imply about 73% only when the 23° difference comes from this bound.
4. Align E081, E030, the low four bits of FDE2, F7EE and the actual injector electrical events. An observed command pulse establishes actuation. Delivered mass also depends on the fuel system. If only base duration is available, mark cylinder delivery unknown.

## Other comparisons that could change the findings

| Question                          | Observe together                                                                           | Useful comparison                                                                                                |
| --------------------------------- | ------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------- |
| Does measured air explain charge? | E514, E512, E540, E51A, E35A and the selected source                                       | Compare steady segments against `Q × 10⁶ / (120 × rpm)`. Check units, sample timing and alternate sources first. |
| When does cam state change?       | `44h.0`, E089, coolant, speed, charge and independently measured cam position if available | Separate electrical command, response estimate and mechanical phase. Compare rising and falling transitions.     |
| Why does a transient appear lean? | E44A, F69C, F69E, E448, F7EE, corrected pressure, wideband lambda and controller state     | Align sensor transport delay before comparing the fast and slow terms. A peak AFR alone cannot identify a gain.  |
| Is the controller learning?       | E540, E51A, E35A, feedback flags, stored trims and applied terms                           | Compare writes with changes in blend weights. A changing applied value can coexist with constant stored trims.   |
| Why did the bypass move?          | E212, E3C4, actual flap position, E224, E22E, `13h.5` and pressure diagnostics             | Determine which condition changed first. A small position change alone cannot identify the limiter.              |
| Which monitor branch ran?         | `16h.3`, E1CA, E034, sample counters and E7CA                                              | Check the selected denominator and the decision timing against the [monitor calculation](diagnostics.md).        |

## Findings with limited scope

- **`0xBACD`.** The 8 × 8 lookup at `0x5BBCC` takes D039 and D040 with axes `0x9F05` and `0x9EFC`. I have not verified the physical signal names or a spark interpretation.
- **`0xB368`.** The two references at `0x69CDE` and `0x69D02` use CD60 against `0xA3EE` and CD62 or CD8C against `0xA3CC`. The 8 × 16 outputs feed D0EE and D0F1. Additional producer traces are needed before assigning units.
- **Other versions.** The injector multiplier in this image is `0x986A`. I did not establish a corresponding role for `0xB98E`. The offset `0xEB024` from a different project exceeds this file's last byte, `0x7FFFF`. I excluded entries from the separate 590 project.
- **Fuel consumption.** The cluster's fuel quantity calculation and its sensitivity to injector slope remain unknown. Identifying the message producer and independently measuring fuel volume would be necessary. A flow rating in cc/min cannot be certified from the stored slope.
- **Thermal and knock control.** The [two temperature paths](catalyst-temperature-model.md) feed separate diagnostic calculations. Their physical locations, any temperature-triggered spark intervention and the knock target need independent evidence.
- **Profile selection.** A prior offline concept used cruise or limiter inputs with ignition on and the engine stopped, a default first profile and a short tachometer indication. `0x4CDA2` and `0x4CDE6` are input-processing leads. The RAM state CEFD still needs a switch truth table. It is separate from calibration offset `0xCEFD`. At `0x66F90`, `4Ah.2` is a possible ignition-state indicator. `0x40CC2–0x40CD1` copies E35A to a transmit area. Other receivers may consume that speed. I claim no deployed selector, exclusive cluster channel, checksum modification or validated flash image.

## Reference material

These sources help interpret instructions and diagnostic terminology. None supplies the calibration addresses in this repository.

- [Infineon C166 instruction set manual](https://www.keil.com/dd/docs/datashts/infineon/c166ism.pdf) — consult BCMP, JMPR and DIVLU. In particular, V after BCMP represents the logical OR of the tested bits, which matters for full-load recognition.
- [SAE J1979, May 2007, public mirror](https://yabb.autonerdz.com/yabbfiles/Attachments/1979v3.pdf#page=122) — Table B15, PID 0E provides a reference for the reported spark angle. The internal bias is derived separately in [Method](method.md).
- [Daimler DAS M111 diagnostic listing](https://benzbits.com/DTC/DTC%20M111.pdf) — compare P2038 subcodes 1 and 2, P0243 and the intervention context around P2026 and P2027. This is a terminology cross-check. It cannot identify the engine or software version of the sample.

## Contributing a correction

Include the representation and build fingerprint, block number, file offset, axis header and first point, storage type, lookup site, input source, output consumer and one independently checkable example. State what observation would contradict the proposed name or unit. Preserve unresolved alternatives. Run the tests and explain any intentional catalog count change. Share only anonymized evidence that you have permission to publish. Keep firmware, vehicle identifiers and raw logs outside the repository.

After changing a definition in the catalog or axis table, update the WinOLS map pack in `data/` to match.
