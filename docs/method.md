[Home](../README.md) · [Map index](catalog.md)

# Reproducing the identification

## 1. Identify the image before following an address

The two SHA-256 values describe different representations of the same 524,288 bytes.

| Representation | SHA-256 |
| --- | --- |
| Original programmer read | `b3f86b81b11b4035762fff318e8e3d5852f8f62f840f2a79a082b2165f1213d9` |
| Decoded working image | `9af351946802c5503504ba304b2a906de615fd10baccaf652232f8c97468e3e0` |

For this raw read only, form an unsigned big-endian word from each pair. Route input bits 0 through 15 in order to output positions `14 12 10 8 6 4 2 0 15 13 11 9 7 5 3 1`. Store each result little-endian at the same offset. At `0xD2FA` the raw pair `60 E8` becomes `3D 01`, or 317. Check the decoded fingerprint before following any address, so that an already decoded image is never transformed twice.

This bit order applies to the reference read. I don’t have a record of how it was first identified. You can check the result by looking for a monotonic MAF curve, valid axis counts and repeated C166-family pointer loads at the expected addresses. If you have a partial read or a different software revision, verify the bit order separately.

## 2. Separate file offsets, operands and RAM

* `0xBB35` denotes a decoded **file offset**. `E01B` denotes a **RAM address**. `03h.13` denotes bit 13 of a bit-addressed location. Identical numbers in different spaces can represent unrelated objects.
* For the first calibration region, immediate operands in the observed lookup sequences resolve as follows. For offsets `0x9000–0xBFFF` subtract `0x8000`. For `0xC000–0xFFFF` subtract `0x4000`. In the observed configuration, `0x92E4` with DPP2 = `0x23` gives CPU address `(0x23 << 14) + 0x12E4 = 0x8D2E4`. The file offset is `0xD2E4`. Verify page state before reusing this relationship.
* For example, `E6 FC 35 3B` at `0x42C9E` loads R12 with `0x3B35`. The first-block table is `0xBB35`. The earlier load of `0x1F0D` selects a count at `0x9F0D` and a first axis point at `0x9F0E`.
* Indexed descriptors need a different check. `0x4FD88` loads `0x53E6`. The record at file offset `0x313E6` contains `9158 2351 2358` as little-endian words. These resolve to data `0xD158` and axis headers `0xA351` and `0xA358`. I list the record as the reference in the catalog.
* A match in a byte search alone can be an unrelated immediate or instruction. Follow the input register, interpolation call and consumer. Check at least one independent clue, such as a reverse calculation or a PID conversion.

## 3. Recover dimensions and axes

In these counted tables, an unsigned count of the same width immediately precedes the first axis value. Width is in bytes. The helpers I found here include `0x3C04A` and `0x3C094` for byte axes, `0x3C002` and `0x3C0E6` for word axes, `0x3C224` and `0x3C1F2` for byte and word curves, and `0x3C138` and `0x3C256` for byte and word surfaces. Other paths use discrete indices. Confirm the helper at each call.

Take `0xBC41`. The two word counts are 16 at `0xA390` and 12 at `0xA75C`. The inputs immediately before `0x3F806` are rpm and charge. The stored row has 12 charge columns. The last byte is `0xBC41 + 12 × 16 − 1 = 0xBD00`. Axis orientation follows the lookup sequence and row stride. The MAF and cut mask instead use implicit indices.

**Byte-order sanity check.** At `0xA56C`, the first three word pairs are `00 00 BC 02 E8 03`. Read as little-endian they give 0, 700 and 1,000 rpm. A display of 48,130 and 59,395 indicates reversed pairs. At `0xDBF4` the word 178 gives 5.5625 kg/h. Use both checks to separate an axis display issue from a data display issue. A byte-order change in a viewer should leave the source image intact.

## 4. Derive scales from independent operations

| Quantity | Evidence and derivation |
| --- | --- |
| rpm | `0x5C424` forms E35A. `0x5C44A` shifts right by 5 with saturation for E062. One E062 step represents 32 rpm. |
| Flow | `0x72B76` divides accumulated MAF words by twice the sample count. A transfer word uses 1/64 kg/h, while E514 uses 1/32 kg/h. The high threshold 20,480 corresponds to 640 kg/h. |
| Charge | Four cylinders on a four-stroke cycle give 120 × rpm induction events per hour. `0x72D28` scales flow counts by 49,152 / (4 × rpm). Equating both forms yields `1,000,000 / (120 × 32 × 12,288) = 3125/147456` mg/stk per E51A count. E51B is the upper byte, so its factor is 256 times larger. |
| Time | The half-revolution interval at `0x3736A` and rpm numerator 7,500,000 at `0x5C424` imply 30,000 / 7,500,000 = 0.004 ms per tick. The output timing path at `0x3781C` corroborates it. This does not assign that unit to software counters. |
| Angle | The complemented output F58C and PID 0E conversion at `0x6021C` give `72 − 0.375 × (255 − Z) = 0.375 × (Z − 63)` before rounding. Differences may use a center of 128 or no offset. |
| Temperature | Coolant signal and PID 05 at `0x64426` and `0x60F10` support approximately `0.75 × raw − 48` °C. Applying it to the air-temperature channel is my inference, not something I traced. |
| Torque | `0x475C4` and `0x47714` show the reciprocal factor of eight and bias 2,000. The physical units `raw/32` and `(raw−2000)/4` Nm are my estimates. Ratios within a common unbiased encoding do not require the absolute Nm scale. |

## 5. Compare variants and audit the catalog

Block starts are `0x09000`, `0x10000`, `0x17000`, `0x1E000` and `0x25000`. For a first-block calibration offset, add `0x7000 × n` for n from 0 to 4. Code references and RAM addresses stay fixed. Only compare offsets within the identified calibration regions.

The [map catalog](catalog.md) lists X columns, Y rows, storage, axis links and reference locations. In both the catalog and the axis table, `physical = raw × factor + offset` after decoding signedness. `raw` retains an internal quantity. A factor of 1 in a raw field makes no physical claim. The [axis table](axes.md) contains first-block breakpoints, in storage order. Duplicate endpoints are intentional in `0xABDE`.

Letters in `groups` describe exact byte equality **within a row**. For `ABACB`, blocks 1 and 3 match, blocks 2 and 5 match and block 4 differs. Map groups compare only cells. Axis groups include the count. Recheck both. I have not established which block is active.

When auditing an entry, check its length, non-overlap with neighbours, axis counts, ordering, block equality pattern and the code operand that references it. Static analysis does not execute the ECU, prove the identity of a sensor or infer branch coverage. See [validation](validation.md) for evidence that would change the interpretations.
