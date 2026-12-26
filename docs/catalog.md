# SIM4LE calibration catalog

**Mercedes-Benz Kompressor · 5WK90420 · M100062010051**

The [WinOLS map pack](../data/SIM4LE-5WK90420-M100062010051.kp) contains **1,128 definitions at 1,103 offsets**. I named the maps and folders in English based on my interpretation of their functions. Each row lists the address, dimensions, data type and conversion of the corresponding WinOLS entry.

[Browse by system](#systems) · [Shared offsets](#shared-offsets) · [Axis register](#axis-register) · [Source and checks](#source-and-checks)

## Quick access

| System               | Common starting points                                                                                                                                 |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Air and boost        | [0xD2E4](#map-6) MAF curve · [0xDBF0](#map-1092) filling offset · [0xDC2C](#map-1091) slope · [0xC347](#map-941) lower and upper pressure checks       |
| Torque               | [0xE2FC](#map-34) target charge · [0xF292](#map-53) and [0xF3B2](#map-54) reference torque · [0xF0FE](#map-1125) throttle ceiling                      |
| Fuel                 | [0x986A](#map-937) injector constant · [0xEE78](#map-934) dead time · [0xE0C4](#map-136) open-loop threshold · [0xCD6B](#map-933) full-load enrichment |
| Spark and cam timing | [0xBC41](#map-5) base advance · [0xBA49](#map-4) reference timing · [0xBB35](#map-954) torque-related retard · [0xE240](#map-120) cam switching        |
| Exhaust              | [0xEC0C](#map-58) and [0xEC8C](#map-59) temperature models · [0xF502](#map-989) rear oxygen sensor reference                                           |

## Reading an entry

Search for a hexadecimal offset such as `0xE2FC`. The table lists **X columns × Y rows**. Select an axis address to see its input, conversion and reference breakpoints. A star (★) marks a shared offset. Both views refer to the same bytes.

- **Storage** uses `u` for unsigned and `s` for signed values. All 16-bit words use low byte first (LoHi). **DP** is the number of decimal places displayed in WinOLS.
- **Conversion** applies to the decoded cell. For example, at `0xDBF0`, a raw value of 539 gives 539 × 0.03125 = **16.84375 kg/h**. A dash in the unit column means the pack supplies no unit.
- **Index** means the pack provides no external breakpoints. The MAF curves use the upper eight bits of a 10-bit ADC reading. No voltage scale is assumed.
- **Evidence** refers to the address. **T** and **C** give the first code or descriptor reference from my earlier analysis for a traced or candidate role. **Lookup** indicates a separately checked table access. **KP** identifies a pack definition without a linked project reference. **Open** flags an unresolved interpretation.

Names describe my working interpretation. A reference at an address does not independently verify every label, unit or factor. Where views differ, each row shows its own display settings.

## Systems

| System                                                                      | Folders | Scalars | Curves  | Tables  | Total     |
| --------------------------------------------------------------------------- | ------- | ------- | ------- | ------- | --------- |
| [Air metering and cylinder filling](#air-metering-and-cylinder-filling)     | 10      | 9       | 9       | 7       | 25        |
| [Supercharger and throttle](#supercharger-and-throttle)                     | 12      | 127     | 3       | 1       | 131       |
| [Fuel delivery and starting](#fuel-delivery-and-starting)                   | 9       | 23      | 6       | 8       | 37        |
| [Lambda and fuel trims](#lambda-and-fuel-trims)                             | 12      | 60      | 4       | 9       | 73        |
| [Transient fueling](#transient-fueling)                                     | 4       | 0       | 10      | 8       | 18        |
| [Spark and knock](#spark-and-knock)                                         | 8       | 9       | 8       | 25      | 42        |
| [Torque and driveline](#torque-and-driveline)                               | 16      | 32      | 1       | 22      | 55        |
| [Torque monitoring](#torque-monitoring)                                     | 6       | 4       | 3       | 7       | 14        |
| [Idle and engine speed](#idle-and-engine-speed)                             | 12      | 19      | 16      | 4       | 39        |
| [Cruise and speed limits](#cruise-and-speed-limits)                         | 7       | 221     | 1       | 5       | 227       |
| [Exhaust and catalyst](#exhaust-and-catalyst)                               | 14      | 75      | 16      | 6       | 97        |
| [Purge and auxiliary air](#purge-and-auxiliary-air)                         | 9       | 31      | 5       | 4       | 40        |
| [Diagnostics and sensors](#diagnostics-and-sensors)                         | 36      | 145     | 1       | 0       | 146       |
| [Onboard tests and misfire detection](#onboard-tests-and-misfire-detection) | 15      | 50      | 1       | 4       | 55        |
| [Vehicle systems and service](#vehicle-systems-and-service)                 | 11      | 25      | 1       | 0       | 26        |
| [Other calibrations](#other-calibrations)                                   | 5       | 0       | 50      | 53      | 103       |
| **Total**                                                                   | **186** | **830** | **135** | **163** | **1,128** |

## Air metering and cylinder filling

[Air mass measurement](#folder-129) · [Cylinder filling - Base curves](#folder-45) · [Cylinder filling - Compensation](#folder-46) · [Intake manifold model](#folder-172) · [Air meter processing](#folder-179) · [Airflow and pressure estimates](#folder-180) · [Ambient pressure estimate](#folder-169) · [Intake air temperature](#folder-183) · [Intake cam switching](#folder-186) · [Intake cam actuation](#folder-22)

<a name="folder-129"></a>

### Air mass measurement

| Offset    | Calibration                                                    | Size · storage | X                 | Y                 | Conversion              | Unit   | DP  | Evidence      |
| --------- | -------------------------------------------------------------- | -------------- | ----------------- | ----------------- | ----------------------- | ------ | --- | ------------- |
| `0xB4F2`  | <a name="map-1"></a>Air meter flow correction                  | 16×16 u8       | [0x9DB6](#0x9db6) | [0xA60E](#0xa60e) | raw × 0.0078125         | x      | 4   | T · `0x452C4` |
| `0xC110`  | <a name="map-8"></a>Air charge check by throttle angle         | 12×12 u8       | [0xA00B](#0xa00b) | [0x9FFE](#0x9ffe) | raw × 5.425347222222222 | mg/stk | 2   | KP            |
| `0xC1A0`  | <a name="map-9"></a>Extra compressor charge by bypass position | 12×12 u8       | [0xA018](#0xa018) | [0x9FFE](#0x9ffe) | raw × 5.425347222222222 | mg/stk | 2   | KP            |
| `0xD2E4`  | <a name="map-6"></a>MAF transfer curve                         | 256×1 u16le    | ADC >> 2          | —                 | raw × 0.015625          | kg/h   | 2   | T · `0x72B60` |
| `0x142E4` | <a name="map-35"></a>MAF transfer curve - Variant 2            | 256×1 u16le    | ADC >> 2          | —                 | raw × 0.015625          | kg/h   | 2   | KP            |

<a name="folder-45"></a>

### Cylinder filling - Base curves

| Offset   | Calibration                                                     | Size · storage | X                 | Y   | Conversion                    | Unit     | DP  | Evidence      |
| -------- | --------------------------------------------------------------- | -------------- | ----------------- | --- | ----------------------------- | -------- | --- | ------------- |
| `0xDBF0` | <a name="map-1092"></a>Cylinder Filling - Base Offset           | 12×1 u16le     | [0xA56C](#0xa56c) | —   | raw × 0.03125                 | kg/h     | 4   | T · `0x4517A` |
| `0xDC14` | <a name="map-1094"></a>Cylinder Filling - VVT Offset Correction | 12×1 u16le     | [0xA56C](#0xa56c) | —   | raw × 0.03125 − 1024          | kg/h     | 4   | T · `0x45198` |
| `0xDC2C` | <a name="map-1091"></a>Cylinder Filling - Base Slope            | 12×1 u16le     | [0xA56C](#0xa56c) | —   | raw × 0.18402099609375        | kg/h/bar | 2   | T · `0x45184` |
| `0xDC50` | <a name="map-1093"></a>Cylinder Filling - VVT Slope Correction  | 12×1 u16le     | [0xA56C](#0xa56c) | —   | raw × 0.18402099609375 − 6030 | kg/h/bar | 2   | T · `0x451B2` |

<a name="folder-46"></a>

### Cylinder filling - Compensation

| Offset   | Calibration                                                            | Size · storage | X                 | Y                 | Conversion              | Unit | DP  | Evidence      |
| -------- | ---------------------------------------------------------------------- | -------------- | ----------------- | ----------------- | ----------------------- | ---- | --- | ------------- |
| `0xDBD0` | <a name="map-1095"></a>Cylinder Filling - Temperature Correction       | 4×4 u16le      | [0x9D63](#0x9d63) | [0x9D5E](#0x9d5e) | raw × 0.000030517578125 | x    | 5   | T · `0x452EA` |
| `0xDC08` | <a name="map-1097"></a>Cylinder Filling - Barometric Offset Correction | 6×1 u16le      | [0xA586](#0xa586) | —                 | raw × 0.000030517578125 | x    | 5   | T · `0x45214` |
| `0xDC44` | <a name="map-1096"></a>Cylinder Filling - Barometric Slope Correction  | 6×1 u16le      | [0xA586](#0xa586) | —                 | raw × 0.000030517578125 | x    | 5   | T · `0x451F6` |

<a name="folder-172"></a>

### Intake manifold model

| Offset   | Calibration                                            | Size · storage | X                 | Y                 | Conversion             | Unit  | DP  | Evidence |
| -------- | ------------------------------------------------------ | -------------- | ----------------- | ----------------- | ---------------------- | ----- | --- | -------- |
| `0xDE14` | <a name="map-98"></a>Compressor air temperature factor | 12×8 u16le     | [0xA6C0](#0xa6c0) | [0xA6AE](#0xa6ae) | raw × 0.00006103515625 | x     | 5   | KP       |
| `0xF7A6` | <a name="map-70"></a>Base compressor volume flow       | 12×8 u16le     | [0xA6C0](#0xa6c0) | [0xA6AE](#0xa6ae) | raw × 0.054932         | m^3/h | 5   | KP       |

<a name="folder-179"></a>

### Air meter processing

| Offset   | Calibration                                        | Storage | Conversion      | Unit   | DP  | Evidence |
| -------- | -------------------------------------------------- | ------- | --------------- | ------ | --- | -------- |
| `0x9684` | <a name="map-248"></a>Filtered air mass hysteresis | u16le   | raw × 0.0211951 | mg/stk | 2   | KP       |

<a name="folder-180"></a>

### Airflow and pressure estimates

| Offset   | Calibration                                                | Storage | Conversion        | Unit   | DP  | Evidence |
| -------- | ---------------------------------------------------------- | ------- | ----------------- | ------ | --- | -------- |
| `0x9356` | <a name="map-566"></a>Minimum throttle for pulsation check | u8      | raw × 0.468627451 | °TPS   | 3   | KP       |
| `0x9686` | <a name="map-231"></a>Airflow pulsation hysteresis         | u16le   | raw × 0.02119478  | mg/stk | 2   | KP       |

<a name="folder-169"></a>

### Ambient pressure estimate

| Offset   | Calibration                                                   | Storage | Conversion                            | Unit | DP  | Evidence |
| -------- | ------------------------------------------------------------- | ------- | ------------------------------------- | ---- | --- | -------- |
| `0x99EA` | <a name="map-916"></a>Barometric model error integral ceiling | s16le   | raw × 0.08291625849 − 0.0000417996798 | hPa  | 3   | KP       |
| `0x99EE` | <a name="map-917"></a>Barometric model error integral floor   | s16le   | raw × 0.08291625849 − 0.0000417996798 | hPa  | 3   | KP       |

<a name="folder-183"></a>

### Intake air temperature

| Offset   | Calibration                                                | Storage | Conversion | Unit | DP  | Evidence |
| -------- | ---------------------------------------------------------- | ------- | ---------- | ---- | --- | -------- |
| `0x9335` | <a name="map-544"></a>Maximum intake temperature rise rate | u8      | raw × 0.75 | °C   | 3   | KP       |

<a name="folder-186"></a>

### Intake cam switching

| Offset   | Calibration                                               | Size · storage | X                 | Y                 | Conversion                 | Unit   | DP  | Evidence      |
| -------- | --------------------------------------------------------- | -------------- | ----------------- | ----------------- | -------------------------- | ------ | --- | ------------- |
| `0x91A5` | <a name="map-939"></a>Intake cam speed hysteresis         | 1×1 u8         | —                 | —                 | raw × 32                   | rpm    | 0   | T · `0x70094` |
| `0x9642` | <a name="map-940"></a>Intake cam charge hysteresis        | 1×1 u16le      | —                 | —                 | raw × 0.021192762586805556 | mg/stk | 2   | T · `0x700B2` |
| `0xE240` | <a name="map-120"></a>Intake cam switching load           | 5×12 u16le     | [0xA083](#0xa083) | [0xA076](#0xa076) | raw × 0.021192762586805556 | mg/stk | 2   | T · `0x7006C` |
| `0xE2B8` | <a name="map-135"></a>Alternate intake cam switching load | 12×1 u16le     | [0xA089](#0xa089) | —                 | raw × 0.021192762586805556 | mg/stk | 2   | T · `0x7013A` |

<a name="folder-22"></a>

### Intake cam actuation

| Offset   | Calibration                                                 | Storage | Conversion | Unit | DP  | Evidence |
| -------- | ----------------------------------------------------------- | ------- | ---------- | ---- | --- | -------- |
| `0x919E` | <a name="map-367"></a>Cam control release speed at end stop | u8      | raw × 32   | rpm  | 0   | KP       |

[Back to systems](#systems) · [Axis register](#axis-register)

## Supercharger and throttle

[Boost deviation checks](#folder-29) · [Supercharger bypass target](#folder-24) · [Supercharger bypass servo](#folder-25) · [Bypass motor drive](#folder-37) · [Bypass motor checks](#folder-144) · [Throttle angle model](#folder-92) · [Throttle servo](#folder-89) · [Throttle fallback demand](#folder-90) · [Throttle movement checks](#folder-91) · [Effective throttle area](#folder-170) · [Throttle sensor learning](#folder-184) · [Pedal signal processing](#folder-182)

<a name="folder-29"></a>

### Boost deviation checks

| Offset   | Calibration                                      | Size · storage | X                 | Y   | Conversion      | Unit  | DP  | Evidence      |
| -------- | ------------------------------------------------ | -------------- | ----------------- | --- | --------------- | ----- | --- | ------------- |
| `0xC347` | <a name="map-941"></a>Lower pressure ratio check | 8×1 u8         | [0xA103](#0xa103) | —   | raw × 0.0078125 | ratio | 4   | T · `0x4B490` |
| `0xC34F` | <a name="map-118"></a>Upper pressure ratio check | 8×1 u8         | [0xA103](#0xa103) | —   | raw × 0.015625  | ratio | 4   | T · `0x4B434` |

<a name="folder-24"></a>

### Supercharger bypass target

| Offset   | Calibration                                             | Storage | Conversion          | Unit | DP  | Evidence      |
| -------- | ------------------------------------------------------- | ------- | ------------------- | ---- | --- | ------------- |
| `0x971C` | <a name="map-794"></a>Manual bypass angle target        | u16le   | raw × 0.02563476557 | °RFP | 3   | KP            |
| `0x971E` | <a name="map-795"></a>Bypass opening target in fallback | u16le   | raw × 0.02563476557 | °RFP | 3   | T · `0x632C0` |

<a name="folder-25"></a>

### Supercharger bypass servo

| Offset   | Calibration                                                 | Storage | Conversion           | Unit | DP  | Evidence |
| -------- | ----------------------------------------------------------- | ------- | -------------------- | ---- | --- | -------- |
| `0x92A7` | <a name="map-491"></a>Bypass fallback duty duration         | u8      | raw × 0.01           | s    | 3   | KP       |
| `0x9381` | <a name="map-592"></a>Bypass lower stop learning hysteresis | u8      | raw × 0.001220703137 | V    | 3   | KP       |
| `0x9714` | <a name="map-790"></a>Bypass fallback lower stop            | u16le   | raw × 0.02563476557  | °RFP | 3   | KP       |
| `0x9716` | <a name="map-791"></a>Bypass fallback position check 2      | u16le   | raw × 0.02563476557  | °RFP | 3   | KP       |
| `0x9718` | <a name="map-792"></a>Bypass fallback upper stop            | u16le   | raw × 0.02563476557  | °RFP | 3   | KP       |
| `0x9720` | <a name="map-796"></a>Minimum bypass opening target         | u16le   | raw × 0.02563476557  | °RFP | 3   | KP       |
| `0x98F2` | <a name="map-874"></a>Bypass sensor 1 initial stop voltage  | u16le   | raw × 0.001220703297 | V    | 3   | KP       |
| `0x98F4` | <a name="map-875"></a>Bypass sensor 2 initial stop voltage  | u16le   | raw × 0.001220703297 | V    | 3   | KP       |
| `0x98F6` | <a name="map-876"></a>Bypass sensor 1 maximum stop voltage  | u16le   | raw × 0.001220703297 | V    | 3   | KP       |
| `0x98F8` | <a name="map-877"></a>Bypass sensor 2 maximum stop voltage  | u16le   | raw × 0.001220703297 | V    | 3   | KP       |
| `0x98FA` | <a name="map-878"></a>Bypass sensor 1 minimum stop voltage  | u16le   | raw × 0.001220703297 | V    | 3   | KP       |
| `0x98FC` | <a name="map-879"></a>Bypass sensor 2 minimum stop voltage  | u16le   | raw × 0.001220703297 | V    | 3   | KP       |
| `0x98FE` | <a name="map-880"></a>Bypass lower stop voltage offset      | u16le   | raw × 0.001220703297 | V    | 3   | KP       |
| `0x9900` | <a name="map-881"></a>Bypass fallback voltage hysteresis    | u16le   | raw × 0.001220703297 | V    | 3   | KP       |
| `0x9902` | <a name="map-882"></a>Bypass fallback voltage target 1      | u16le   | raw × 0.001220703297 | V    | 3   | KP       |
| `0x9904` | <a name="map-883"></a>Bypass fallback voltage target 2      | u16le   | raw × 0.001220703297 | V    | 3   | KP       |

<a name="folder-37"></a>

### Bypass motor drive

| Offset   | Calibration                                                         | Storage | Conversion       | Unit | DP  | Evidence |
| -------- | ------------------------------------------------------------------- | ------- | ---------------- | ---- | --- | -------- |
| `0x9A90` | <a name="map-200"></a>Bypass duty threshold for lower stop learning | s16le   | raw × 0.024414   | %    | 3   | KP       |
| `0x9A92` | <a name="map-204"></a>Bypass learning threshold while opening       | s16le   | raw × 0.024414   | %    | 3   | KP       |
| `0x9A94` | <a name="map-203"></a>Bypass integrator lower limit                 | s16le   | raw × 0.024414   | %    | 3   | KP       |
| `0x9A96` | <a name="map-201"></a>Bypass integrator upper limit                 | s16le   | raw × 0.02441406 | —    | 3   | KP       |
| `0x9A98` | <a name="map-202"></a>Bypass duty in fallback mode                  | s16le   | raw × 0.024414   | —    | 3   | KP       |

<a name="folder-144"></a>

### Bypass motor checks

| Offset   | Calibration                               | Storage | Conversion       | Unit | DP  | Evidence |
| -------- | ----------------------------------------- | ------- | ---------------- | ---- | --- | -------- |
| `0x9A9A` | <a name="map-205"></a>Maximum bypass duty | s16le   | raw × 0.02441406 | %    | 3   | KP       |
| `0x9A9C` | <a name="map-206"></a>Minimum bypass duty | s16le   | raw × 0.024414   | %    | 3   | KP       |

<a name="folder-92"></a>

### Throttle angle model

| Offset   | Calibration                                                   | Size · storage | X                 | Y                 | Conversion            | Unit | DP  | Evidence           |
| -------- | ------------------------------------------------------------- | -------------- | ----------------- | ----------------- | --------------------- | ---- | --- | ------------------ |
| `0x9358` | <a name="map-568"></a>Throttle target at engine stop          | 1×1 u8         | —                 | —                 | raw × 0.468627451     | °TPS | 3   | KP                 |
| `0x94C4` | <a name="map-743"></a>Maximum effective throttle area target  | 1×1 u16le      | —                 | —                 | raw × 0.0008940696574 | cm^2 | 3   | KP                 |
| `0x98C6` | <a name="map-869"></a>Throttle target at key-off              | 1×1 u16le      | —                 | —                 | raw × 0.007294146371  | °TPS | 3   | KP                 |
| `0x98C8` | <a name="map-870"></a>Manual throttle angle target            | 1×1 u16le      | —                 | —                 | raw × 0.007294146371  | °TPS | 3   | KP                 |
| `0xF01E` | <a name="map-75"></a>Base throttle angle request              | 6×16 u16le     | [0x9CFE](#0x9cfe) | [0xABA8](#0xaba8) | raw × 0.007294        | TPS  | 5   | KP                 |
| `0xF0FE` | <a name="map-1125"></a>Throttle angle ceiling by engine speed | 8×1 u16le      | [0xA274](#0xa274) | —                 | raw × 0.007294        | TPS  | 6   | Lookup · `0x315F8` |

<a name="folder-89"></a>

### Throttle servo

| Offset   | Calibration                                                        | Storage | Conversion          | Unit | DP  | Evidence |
| -------- | ------------------------------------------------------------------ | ------- | ------------------- | ---- | --- | -------- |
| `0x934A` | <a name="map-556"></a>Throttle error limit for integrator decrease | u8      | raw × 0.02563478431 | °TPS | 3   | KP       |
| `0x934B` | <a name="map-557"></a>Throttle error limit for integrator increase | u8      | raw × 0.02563478431 | °TPS | 3   | KP       |
| `0x9353` | <a name="map-563"></a>Fallback window for throttle integral action | u8      | raw × 0.02563478431 | °TPS | 3   | KP       |
| `0x939D` | <a name="map-618"></a>Battery floor for throttle integral limit    | u8      | raw × 0.1019607843  | V    | 3   | KP       |
| `0x93A0` | <a name="map-621"></a>Throttle motor battery smoothing factor      | u8      | raw                 | —    | 0   | KP       |
| `0x93A1` | <a name="map-622"></a>Nominal battery voltage for throttle motor   | u8      | raw × 0.1019607843  | V    | 3   | KP       |
| `0x93A4` | <a name="map-625"></a>Throttle 1A high supply threshold            | u8      | raw × 0.1019607843  | V    | 3   | KP       |
| `0x93A5` | <a name="map-626"></a>Throttle 1A low supply threshold             | u8      | raw × 0.1019607843  | V    | 3   | KP       |
| `0x988E` | <a name="map-851"></a>Throttle position averaging factor           | u16le   | raw                 | —    | 0   | KP       |
| `0x98BA` | <a name="map-863"></a>Throttle angle floor for zone 2              | u16le   | raw × 0.02563476557 | °TPS | 3   | KP       |
| `0x98BC` | <a name="map-864"></a>Throttle angle floor for zone 3              | u16le   | raw × 0.02563476557 | °TPS | 3   | KP       |
| `0x98BE` | <a name="map-865"></a>Throttle angle floor for zone 4              | u16le   | raw × 0.02563476557 | °TPS | 3   | KP       |
| `0x9A60` | <a name="map-207"></a>Throttle integrator decrement                | s16le   | raw × 0.195313      | %    | 5   | KP       |
| `0x9A62` | <a name="map-208"></a>Throttle integrator increment                | s16le   | raw × 0.195313      | %    | 5   | KP       |
| `0x9A64` | <a name="map-209"></a>Throttle integrator initial value            | s16le   | raw × 0.195313      | %    | 5   | KP       |
| `0x9A66` | <a name="map-210"></a>Throttle integrator lower limit              | s16le   | raw × 0.195313      | %    | 5   | KP       |
| `0x9A68` | <a name="map-211"></a>Throttle integrator lower limit - Zone 1     | s16le   | raw × 0.195313      | %    | 5   | KP       |
| `0x9A6A` | <a name="map-212"></a>Throttle integrator lower limit - Zone 2     | s16le   | raw × 0.195313      | %    | 5   | KP       |
| `0x9A6C` | <a name="map-213"></a>Throttle integrator lower limit - Zone 3     | s16le   | raw × 0.195313      | %    | 5   | KP       |
| `0x9A6E` | <a name="map-214"></a>Throttle integrator lower limit - Zone 4     | s16le   | raw × 0.195313      | %    | 5   | KP       |
| `0x9A70` | <a name="map-215"></a>Throttle integrator upper limit              | s16le   | raw × 0.195313      | %    | 5   | KP       |
| `0x9A72` | <a name="map-216"></a>Throttle integrator upper limit - Zone 2     | s16le   | raw × 0.195313      | %    | 5   | KP       |
| `0x9A74` | <a name="map-217"></a>Throttle integrator upper limit - Zone 3     | s16le   | raw × 0.195313      | %    | 5   | KP       |
| `0x9A76` | <a name="map-218"></a>Throttle integrator upper limit - Zone 4     | s16le   | raw × 0.195313      | %    | 5   | KP       |

<a name="folder-90"></a>

### Throttle fallback demand

| Offset   | Calibration                                                | Storage | Conversion          | Unit | DP  | Evidence |
| -------- | ---------------------------------------------------------- | ------- | ------------------- | ---- | --- | -------- |
| `0x98C4` | <a name="map-868"></a>Throttle target with motor unpowered | u16le   | raw × 0.02563476557 | °TPS | 3   | KP       |
| `0x98CA` | <a name="map-871"></a>Maximum throttle angle request       | u16le   | raw × 0.02563476557 | °TPS | 3   | KP       |

<a name="folder-91"></a>

### Throttle movement checks

| Offset   | Calibration                                                        | Storage | Conversion | Unit | DP  | Evidence |
| -------- | ------------------------------------------------------------------ | ------- | ---------- | ---- | --- | -------- |
| `0x928C` | <a name="map-482"></a>Cold throttle learning error timeout         | u8      | raw × 0.02 | s    | 3   | KP       |
| `0x9290` | <a name="map-483"></a>Cold throttle learning speed timeout in gear | u8      | raw × 0.02 | s    | 3   | KP       |

<a name="folder-170"></a>

### Effective throttle area

| Offset   | Calibration                                                     | Storage | Conversion                              | Unit | DP  | Evidence |
| -------- | --------------------------------------------------------------- | ------- | --------------------------------------- | ---- | --- | -------- |
| `0x99F0` | <a name="map-918"></a>Maximum additive throttle area adjustment | s16le   | raw × 0.0008938735027 + 0.0004469364736 | cm^2 | 3   | KP       |
| `0x99F2` | <a name="map-919"></a>Minimum additive throttle area adjustment | s16le   | raw × 0.0008938735027 + 0.0004469364736 | cm^2 | 3   | KP       |
| `0x99F4` | <a name="map-920"></a>Maximum throttle area learning gain       | s16le   | raw × 0.001525878904 − 0.000000073728   | %    | 3   | KP       |
| `0x99F6` | <a name="map-921"></a>Minimum throttle area learning gain       | s16le   | raw × 0.001525878904 − 0.000000073728   | %    | 3   | KP       |

<a name="folder-184"></a>

### Throttle sensor learning

| Offset   | Calibration                                                         | Storage | Conversion                            | Unit   | DP  | Evidence |
| -------- | ------------------------------------------------------------------- | ------- | ------------------------------------- | ------ | --- | -------- |
| `0x91EC` | <a name="map-404"></a>Maximum pedal for throttle learning           | u8      | raw × 0.390625                        | %      | 3   | KP       |
| `0x92B6` | <a name="map-498"></a>Fallback throttle learning delay              | u8      | raw × 0.01                            | s      | 3   | KP       |
| `0x92B7` | <a name="map-499"></a>Fallback throttle averaging time              | u8      | raw × 0.01                            | s      | 3   | KP       |
| `0x92B8` | <a name="map-500"></a>Throttle closing stop time                    | u8      | raw × 0.01                            | s      | 3   | KP       |
| `0x92B9` | <a name="map-501"></a>Throttle opening stop time                    | u8      | raw × 0.01                            | s      | 3   | KP       |
| `0x92BA` | <a name="map-502"></a>Maximum throttle gain time                    | u8      | raw × 0.01                            | s      | 3   | KP       |
| `0x92BB` | <a name="map-503"></a>Minimum throttle gain time                    | u8      | raw × 0.01                            | s      | 3   | KP       |
| `0x92BC` | <a name="map-504"></a>Throttle fallback check time 1                | u8      | raw × 0.01                            | s      | 3   | KP       |
| `0x92BD` | <a name="map-505"></a>Throttle fallback check time 2                | u8      | raw × 0.01                            | s      | 3   | KP       |
| `0x92FF` | <a name="map-538"></a>Coolant ceiling for throttle learning         | u8      | raw × 0.75 − 48                       | °C     | 3   | KP       |
| `0x9300` | <a name="map-539"></a>Coolant floor for throttle learning           | u8      | raw × 0.75 − 48                       | °C     | 3   | KP       |
| `0x9301` | <a name="map-540"></a>Coolant floor for throttle fallback           | u8      | raw × 0.75 − 48                       | °C     | 3   | KP       |
| `0x9302` | <a name="map-541"></a>Coolant floor for throttle offset             | u8      | raw × 0.75 − 48                       | °C     | 3   | KP       |
| `0x9340` | <a name="map-553"></a>Intake air floor for throttle learning        | u8      | raw × 0.75 − 48                       | °C     | 3   | KP       |
| `0x9341` | <a name="map-554"></a>Intake air floor for throttle fallback        | u8      | raw × 0.75 − 48                       | °C     | 3   | KP       |
| `0x9359` | <a name="map-569"></a>Minimum target for throttle offset            | u8      | raw × 0.02563478431                   | °TPS   | 3   | KP       |
| `0x9386` | <a name="map-595"></a>Throttle stop learning voltage difference     | u8      | raw × 0.001220703137                  | V      | 3   | KP       |
| `0x9387` | <a name="map-596"></a>Throttle stop learning voltage hysteresis     | u8      | raw × 0.001220703137                  | V      | 3   | KP       |
| `0x9388` | <a name="map-597"></a>Closed throttle voltage floor                 | u8      | raw × 0.001220703137                  | V      | 3   | KP       |
| `0x938D` | <a name="map-602"></a>Throttle offset voltage correction            | u8      | raw × 0.001219585657 + 0.000005657372 | V      | 3   | KP       |
| `0x938E` | <a name="map-603"></a>Throttle offset voltage ceiling               | u8      | raw × 0.001220703137                  | V      | 3   | KP       |
| `0x938F` | <a name="map-604"></a>Throttle switching voltage 1                  | u8      | raw × 0.01953125098                   | V      | 3   | KP       |
| `0x93A6` | <a name="map-627"></a>Battery floor for throttle learning           | u8      | raw × 0.1019607843                    | V      | 3   | KP       |
| `0x957C` | <a name="map-762"></a>Throttle duty threshold for stop learning     | u16le   | raw × 0.001525878906                  | %      | 3   | KP       |
| `0x957E` | <a name="map-763"></a>Minimum throttle duty for offset check        | u16le   | raw × 0.001525878906                  | %      | 3   | KP       |
| `0x96C6` | <a name="map-788"></a>Maximum speed for throttle learning           | u16le   | raw                                   | rpm    | 0   | KP       |
| `0x96C8` | <a name="map-789"></a>Maximum speed for throttle fallback           | u16le   | raw                                   | rpm    | 0   | KP       |
| `0x981A` | <a name="map-840"></a>Throttle learning delay                       | u16le   | raw × 0.01                            | s      | 3   | KP       |
| `0x981C` | <a name="map-841"></a>Throttle offset settling time                 | u16le   | raw × 0.05                            | s      | 3   | KP       |
| `0x9890` | <a name="map-249"></a>Throttle gain factor 1A                       | u16le   | raw × 0.00001525                      | —      | 5   | KP       |
| `0x9892` | <a name="map-250"></a>Throttle gain ceiling                         | u16le   | raw × 0.000015                        | —      | 5   | KP       |
| `0x9894` | <a name="map-251"></a>Throttle gain floor                           | u16le   | raw × 0.000015                        | —      | 5   | KP       |
| `0x98A0` | <a name="map-856"></a>Throttle fallback angle floor                 | u16le   | raw × 0.02563476557                   | °TPS   | 3   | KP       |
| `0x98A2` | <a name="map-857"></a>Throttle fallback angle check 0               | u16le   | raw × 0.02563476557                   | °TPS   | 3   | KP       |
| `0x98A4` | <a name="map-858"></a>Throttle fallback angle check 1               | u16le   | raw × 0.02563476557                   | °TPS   | 3   | KP       |
| `0x98A6` | <a name="map-859"></a>Throttle fallback angle check 2               | u16le   | raw × 0.02563476557                   | °TPS   | 3   | KP       |
| `0x98A8` | <a name="map-234"></a>Throttle fallback upper bound                 | u16le   | raw × 0.02563476                      | —      | 3   | KP       |
| `0x98C0` | <a name="map-866"></a>Minimum throttle sensor slope                 | u16le   | raw × 0.0006407614252                 | °TPS/V | 3   | KP       |
| `0x98C2` | <a name="map-867"></a>Lower opening target for throttle             | u16le   | raw × 0.001602172854                  | °TPS   | 3   | KP       |
| `0x990E` | <a name="map-888"></a>Throttle sensor 1 initial stop voltage        | u16le   | raw × 0.001220703297                  | V      | 3   | KP       |
| `0x9910` | <a name="map-889"></a>Throttle sensor 2 initial stop voltage        | u16le   | raw × 0.001220703297                  | V      | 3   | KP       |
| `0x9912` | <a name="map-890"></a>Throttle sensor 1 maximum stop voltage        | u16le   | raw × 0.001220703297                  | V      | 3   | KP       |
| `0x9914` | <a name="map-891"></a>Throttle sensor 2 maximum stop voltage        | u16le   | raw × 0.001220703297                  | V      | 3   | KP       |
| `0x9916` | <a name="map-892"></a>Throttle sensor 1 minimum stop voltage        | u16le   | raw × 0.001220703297                  | V      | 3   | KP       |
| `0x9918` | <a name="map-893"></a>Throttle sensor 2 minimum stop voltage        | u16le   | raw × 0.001220703297                  | V      | 3   | KP       |
| `0x991A` | <a name="map-894"></a>Throttle lower stop voltage offset            | u16le   | raw × 0.001220703297                  | V      | 3   | KP       |
| `0x991C` | <a name="map-895"></a>Throttle sensor 1 lower stop gain ceiling     | u16le   | raw × 0.001220703297                  | V      | 3   | KP       |
| `0x991E` | <a name="map-896"></a>Throttle sensor 1 upper stop gain floor       | u16le   | raw × 0.001220703297                  | V      | 3   | KP       |
| `0x9920` | <a name="map-897"></a>Throttle gain changeover voltage offset       | u16le   | raw × 0.001220703297                  | V      | 3   | KP       |
| `0x9922` | <a name="map-898"></a>Throttle fallback negative voltage hysteresis | u16le   | raw × 0.001220703297                  | V      | 3   | KP       |
| `0x9924` | <a name="map-899"></a>Throttle fallback positive voltage hysteresis | u16le   | raw × 0.001220703297                  | V      | 3   | KP       |
| `0x9926` | <a name="map-900"></a>Throttle sensor voltage span 1                | u16le   | raw × 0.001220703297                  | V      | 3   | KP       |
| `0x9928` | <a name="map-901"></a>Throttle fallback voltage target 1            | u16le   | raw × 0.001220703297                  | V      | 3   | KP       |
| `0x992A` | <a name="map-902"></a>Throttle fallback voltage target 2            | u16le   | raw × 0.001220703297                  | V      | 3   | KP       |

<a name="folder-182"></a>

### Pedal signal processing

| Offset   | Calibration                                                   | Storage | Conversion           | Unit   | DP  | Evidence |
| -------- | ------------------------------------------------------------- | ------- | -------------------- | ------ | --- | -------- |
| `0x91F7` | <a name="map-413"></a>Pedal and brake plausibility difference | u8      | raw × 0.390625       | %      | 3   | KP       |
| `0x91FA` | <a name="map-416"></a>Maximum fallback pedal rate             | u8      | raw × 0.00153        | %/10ms | 3   | KP       |
| `0x91FC` | <a name="map-418"></a>Maximum fallback pedal demand           | u8      | raw × 0.390625       | %      | 3   | KP       |
| `0x920B` | <a name="map-431"></a>Pedal target for brake plausibility     | u8      | raw × 0.390625       | %      | 3   | KP       |
| `0x920F` | <a name="map-435"></a>Pedal and brake negative rate limit     | u8      | raw × 0.390625       | %      | 3   | KP       |
| `0x9210` | <a name="map-436"></a>Pedal and brake positive rate limit     | u8      | raw × 0.390625       | %      | 3   | KP       |
| `0x9377` | <a name="map-585"></a>Pedal 1 voltage offset                  | u8      | raw × 0.004882811765 | V      | 3   | KP       |
| `0x9378` | <a name="map-586"></a>Pedal 2 voltage offset                  | u8      | raw × 0.004882811765 | V      | 3   | KP       |
| `0x9379` | <a name="map-587"></a>Pedal 1 voltage slope                   | u8      | raw × 0.3125         | %/V    | 3   | KP       |
| `0x937A` | <a name="map-588"></a>Pedal 2 voltage slope                   | u8      | raw × 0.3125         | %/V    | 3   | KP       |
| `0x937B` | <a name="map-589"></a>Pedal 1 kickdown voltage threshold      | u8      | raw × 0.01953125098  | V      | 3   | KP       |
| `0x9438` | <a name="map-704"></a>Speed for pedal and brake plausibility  | u8      | raw                  | km/h   | 0   | KP       |

[Back to systems](#systems) · [Axis register](#axis-register)

## Fuel delivery and starting

[Injector behavior](#folder-124) · [Fuel injection](#folder-122) · [Post-start fueling](#folder-103) · [Warm-up fueling](#folder-123) · [Fueling by fuel grade](#folder-115) · [Fuel rail pressure](#folder-16) · [Fuel pressure options](#folder-17) · [Starting aids](#folder-84) · [Starter relay operation](#folder-27)

<a name="folder-124"></a>

### Injector behavior

| Offset   | Calibration                                                          | Size · storage | X                 | Y   | Conversion             | Unit        | DP  | Evidence      |
| -------- | -------------------------------------------------------------------- | -------------- | ----------------- | --- | ---------------------- | ----------- | --- | ------------- |
| `0x986A` | <a name="map-937"></a>Injector constant - Base pulse per unit charge | 1×1 u16le      | —                 | —   | raw × 0.00000288       | ms/(mg/stk) | 8   | T · `0x70802` |
| `0x987A` | <a name="map-935"></a>Minimum injection duration                     | 1×1 u16le      | —                 | —   | raw × 0.004            | ms          | 3   | T · `0x46DE2` |
| `0xEE78` | <a name="map-934"></a>Injector dead time                             | 8×1 u16le      | [0x9D1F](#0x9d1f) | —   | raw × 0.004            | ms          | 3   | T · `0x66FD2` |
| `0xEFD6` | <a name="map-936"></a>Injector pressure differential correction      | 8×1 u16le      | [0xAB66](#0xab66) | —   | raw × 0.00006103515625 | x           | 5   | T · `0x47248` |

<a name="folder-122"></a>

### Fuel injection

| Offset   | Calibration                                                              | Size · storage | X                 | Y                 | Conversion                 | Unit   | DP  | Evidence      |
| -------- | ------------------------------------------------------------------------ | -------------- | ----------------- | ----------------- | -------------------------- | ------ | --- | ------------- |
| `0x96D6` | <a name="map-974"></a>Pressure ratio threshold for secondary correction  | 1×1 u16le      | —                 | —                 | raw × 0.0000152587890625   | x      | 5   | T · `0x4525E` |
| `0x96D8` | <a name="map-975"></a>Pressure ratio hysteresis for secondary correction | 1×1 u16le      | —                 | —                 | raw × 0.0000152587890625   | x      | 5   | T · `0x4526A` |
| `0xCA27` | <a name="map-93"></a>Base injection pulse multiplier                     | 12×16 u8       | [0xA75E](#0xa75e) | [0xA392](#0xa392) | raw × 0.0078125            | x      | 4   | T · `0x707C2` |
| `0xCAE7` | <a name="map-109"></a>Conditional injection pulse multiplier             | 12×16 u8       | [0xA75E](#0xa75e) | [0xAB02](#0xab02) | raw × 0.0078125            | x      | 4   | T · `0x707E8` |
| `0xCD6B` | <a name="map-933"></a>Full-load fuel enrichment                          | 12×16 u8       | [0xA222](#0xa222) | [0xA392](#0xa392) | raw × 0.390625             | %      | 2   | T · `0x652D0` |
| `0xE0C4` | <a name="map-136"></a>Open-loop charge threshold                         | 16×1 u16le     | [0xA392](#0xa392) | —                 | raw × 0.021192762586805556 | mg/stk | 2   | T · `0x3F484` |

<a name="folder-103"></a>

### Post-start fueling

| Offset   | Calibration                                                              | Size · storage | X                 | Y                 | Conversion       | Unit | DP  | Evidence      |
| -------- | ------------------------------------------------------------------------ | -------------- | ----------------- | ----------------- | ---------------- | ---- | --- | ------------- |
| `0xCBC7` | <a name="map-125"></a>Initial post-start fuel correction by temperature  | 8×6 u8         | [0x9AF9](#0x9af9) | [0xAB24](#0xab24) | raw × 0.015625   | —    | 5   | T · `0x651F6` |
| `0xCBF7` | <a name="map-126"></a>Start enrichment multiplier by coolant and counter | 6×8 u8         | [0xA1FA](#0xa1fa) | [0xAB32](#0xab32) | raw × 0.00390625 | x    | 4   | T · `0x65184` |
| `0xCC27` | <a name="map-1106"></a>Post-start counter and coolant lookup [CC27]      | 8×8 u8         | [0xA656](#0xa656) | [0xA206](#0xa206) | raw              | raw  | 0   | Open          |

<a name="folder-123"></a>

### Warm-up fueling

| Offset   | Calibration                                                                     | Size · storage | X                 | Y                 | Conversion       | Unit | DP  | Evidence |
| -------- | ------------------------------------------------------------------------------- | -------------- | ----------------- | ----------------- | ---------------- | ---- | --- | -------- |
| `0xCF81` | <a name="map-145"></a>Warm-up enrichment decay by start and current temperature | 3×8 u8         | [0xA25F](#0xa25f) | [0xA256](#0xa256) | raw × 0.015625   | —    | 5   | KP       |
| `0xCF99` | <a name="map-144"></a>Warm-up fuel multiplier by speed and charge               | 8×8 u8         | [0xA1C8](#0xa1c8) | [0xA1BF](#0xa1bf) | raw × 0.00390625 | x    | 4   | KP       |

<a name="folder-115"></a>

### Fueling by fuel grade

| Offset   | Calibration                                                      | Storage | Conversion      | Unit | DP  | Evidence |
| -------- | ---------------------------------------------------------------- | ------- | --------------- | ---- | --- | -------- |
| `0x931B` | <a name="map-252"></a>Post-start pulse multiplier - Fuel grade 0 | u8      | raw × 0.0078125 | —    | 3   | KP       |
| `0x931C` | <a name="map-253"></a>Post-start pulse multiplier - Fuel grade 1 | u8      | raw × 0.007813  | —    | 3   | KP       |
| `0x931D` | <a name="map-254"></a>Post-start pulse multiplier - Fuel grade 2 | u8      | raw × 0.007813  | —    | 3   | KP       |
| `0x931E` | <a name="map-255"></a>Post-start pulse multiplier - Fuel grade 3 | u8      | raw × 0.007813  | —    | 3   | KP       |
| `0x931F` | <a name="map-256"></a>Base fuel pulse multiplier - Fuel grade 0  | u8      | raw × 0.007813  | —    | 3   | KP       |
| `0x9320` | <a name="map-257"></a>Base fuel pulse multiplier - Fuel grade 1  | u8      | raw × 0.007813  | —    | 3   | KP       |
| `0x9321` | <a name="map-258"></a>Base fuel pulse multiplier - Fuel grade 2  | u8      | raw × 0.007813  | —    | 3   | KP       |
| `0x9322` | <a name="map-259"></a>Base fuel pulse multiplier - Fuel grade 3  | u8      | raw × 0.007813  | —    | 3   | KP       |
| `0x9323` | <a name="map-260"></a>Cranking pulse multiplier - Fuel grade 0   | u8      | raw × 0.007813  | —    | 3   | KP       |
| `0x9324` | <a name="map-261"></a>Cranking pulse multiplier - Fuel grade 1   | u8      | raw × 0.007813  | —    | 3   | KP       |
| `0x9325` | <a name="map-262"></a>Cranking pulse multiplier - Fuel grade 2   | u8      | raw × 0.007813  | —    | 3   | KP       |
| `0x9326` | <a name="map-263"></a>Cranking pulse multiplier - Fuel grade 3   | u8      | raw × 0.007813  | —    | 3   | KP       |
| `0x9327` | <a name="map-264"></a>Warm-up pulse multiplier - Fuel grade 0    | u8      | raw × 0.007813  | —    | 3   | KP       |
| `0x9328` | <a name="map-265"></a>Warm-up pulse multiplier - Fuel grade 1    | u8      | raw × 0.007813  | —    | 3   | KP       |
| `0x9329` | <a name="map-266"></a>Warm-up pulse multiplier - Fuel grade 2    | u8      | raw × 0.007813  | —    | 3   | KP       |
| `0x932A` | <a name="map-267"></a>Warm-up pulse multiplier - Fuel grade 3    | u8      | raw × 0.007813  | —    | 3   | KP       |

<a name="folder-16"></a>

### Fuel rail pressure

| Offset     | Calibration                                                          | Storage | Conversion      | Unit | DP  | Evidence      |
| ---------- | -------------------------------------------------------------------- | ------- | --------------- | ---- | --- | ------------- |
| `0x92E0` ★ | <a name="map-521"></a>Minimum coolant temperature - Overrun learning | u8      | raw × 0.75 − 48 | °C   | 3   | C · `0x4573A` |

<a name="folder-17"></a>

### Fuel pressure options

| Offset   | Calibration                                               | Storage | Conversion | Unit | DP  | Evidence |
| -------- | --------------------------------------------------------- | ------- | ---------- | ---- | --- | -------- |
| `0x925D` | <a name="map-455"></a>Maximum shutdown time for hot start | u8      | raw        | min  | 0   | KP       |

<a name="folder-84"></a>

### Starting aids

| Offset   | Calibration                                     | Storage | Conversion | Unit | DP  | Evidence |
| -------- | ----------------------------------------------- | ------- | ---------- | ---- | --- | -------- |
| `0x97E2` | <a name="map-830"></a>Minimum ECU rest interval | u16le   | raw × 0.1  | s    | 3   | KP       |

<a name="folder-27"></a>

### Starter relay operation

| Offset   | Calibration                                                              | Size · storage | X                 | Y   | Conversion | Unit | DP  | Evidence |
| -------- | ------------------------------------------------------------------------ | -------------- | ----------------- | --- | ---------- | ---- | --- | -------- |
| `0xC2FB` | <a name="map-196"></a>Starter speed ceiling by initial coolant - Stage 1 | 2×1 u8         | [0xA0F4](#0xa0f4) | —   | raw × 32   | rpm  | 0   | KP       |
| `0xC2FD` | <a name="map-197"></a>Starter speed ceiling by initial coolant - Stage 2 | 2×1 u8         | [0xA0F7](#0xa0f7) | —   | raw × 32   | rpm  | 0   | KP       |
| `0xC8D7` | <a name="map-198"></a>Maximum cranking time by initial coolant           | 2×1 u8         | [0xA170](#0xa170) | —   | raw × 0.32 | s    | 2   | KP       |

[Back to systems](#systems) · [Axis register](#axis-register)

## Lambda and fuel trims

[Mixture feedback](#folder-108) · [Fuel trim learning](#folder-105) · [Fuel trim options](#folder-106) · [Long-term fuel trim](#folder-145) · [Rear sensor trim](#folder-109) · [Rear trim response limits](#folder-110) · [Lambda test excitation](#folder-111) · [Rear oxygen sensor signal](#folder-112) · [Rear oxygen sensor heating](#folder-113) · [Front oxygen sensor heating](#folder-114) · [Wideband sensor offset](#folder-121) · [Catalyst purge enrichment](#folder-107)

<a name="folder-108"></a>

### Mixture feedback

| Offset     | Calibration                                                        | Size · storage | X                 | Y                 | Conversion                            | Unit | DP  | Evidence      |
| ---------- | ------------------------------------------------------------------ | -------------- | ----------------- | ----------------- | ------------------------------------- | ---- | --- | ------------- |
| `0x9172`   | <a name="map-980"></a>Lambda Integral Gain Multiplier              | 1×1 u8         | —                 | —                 | raw                                   | —    | 0   | T · `0x5989A` |
| `0x9173` ★ | <a name="map-981"></a>Lambda Integral Gain Multiplier 2            | 1×1 u8         | —                 | —                 | raw                                   | —    | 0   | C · `0x59868` |
| `0x9174`   | <a name="map-982"></a>Lambda Integral Gain Multiplier 3            | 1×1 u8         | —                 | —                 | raw                                   | —    | 0   | T · `0x59890` |
| `0x9176`   | <a name="map-983"></a>Lambda Proportional Gain Multiplier          | 1×1 u8         | —                 | —                 | raw                                   | —    | 0   | T · `0x59884` |
| `0x9177` ★ | <a name="map-984"></a>Lambda Proportional Gain Multiplier 2        | 1×1 u8         | —                 | —                 | raw                                   | —    | 0   | C · `0x59860` |
| `0x917C`   | <a name="map-985"></a>Idle Lambda Integral Gain - Rich to Lean     | 1×1 u8         | —                 | —                 | raw                                   | —    | 0   | T · `0x59994` |
| `0x917D`   | <a name="map-986"></a>Idle Lambda Proportional Step - Rich to Lean | 1×1 u8         | —                 | —                 | raw                                   | —    | 0   | T · `0x59A24` |
| `0x9182`   | <a name="map-987"></a>Idle Lambda Integral Gain - Lean to Rich     | 1×1 u8         | —                 | —                 | raw                                   | —    | 0   | T · `0x599DA` |
| `0x9183`   | <a name="map-988"></a>Idle Lambda Proportional Step - Lean to Rich | 1×1 u8         | —                 | —                 | raw                                   | —    | 0   | T · `0x59A4E` |
| `0x9A34`   | <a name="map-927"></a>Maximum lambda deviation                     | 1×1 s16le      | —                 | —                 | raw × 0.001525878904 − 0.000000073728 | %    | 3   | KP            |
| `0xBF13`   | <a name="map-41"></a>Lambda integral gain from rich to lean        | 8×8 u8         | [0x9FE3](#0x9fe3) | [0x9FDA](#0x9fda) | raw                                   | raw  | 0   | T · `0x59BF0` |
| `0xBF53`   | <a name="map-976"></a>Lambda proportional step from rich to lean   | 8×8 u8         | [0x9FE3](#0x9fe3) | [0x9FDA](#0x9fda) | raw                                   | raw  | 0   | T · `0x59C44` |
| `0xBF93`   | <a name="map-977"></a>Lambda integral gain from lean to rich       | 8×8 u8         | [0x9FE3](#0x9fe3) | [0x9FDA](#0x9fda) | raw                                   | raw  | 0   | T · `0x59C12` |
| `0xC000`   | <a name="map-978"></a>Lambda proportional step from lean to rich   | 8×8 u8         | [0x9FE3](#0x9fe3) | [0x9FDA](#0x9fda) | raw                                   | raw  | 0   | T · `0x59C70` |
| `0xEA44`   | <a name="map-86"></a>Lambda feedback delay from lean to rich       | 8×8 u16le      | [0x9FE3](#0x9fe3) | [0x9FDA](#0x9fda) | raw                                   | raw  | 0   | T · `0x59B50` |
| `0xEAC4`   | <a name="map-979"></a>Lambda feedback delay from rich to lean      | 8×8 u16le      | [0x9FE3](#0x9fe3) | [0x9FDA](#0x9fda) | raw                                   | raw  | 0   | T · `0x59ADC` |

<a name="folder-105"></a>

### Fuel trim learning

| Offset   | Calibration                                  | Storage | Conversion | Unit | DP  | Evidence |
| -------- | -------------------------------------------- | ------- | ---------- | ---- | --- | -------- |
| `0x97DC` | <a name="map-828"></a>Fuel trim timing bound | u16le   | raw × 0.1  | s    | 3   | KP       |

<a name="folder-106"></a>

### Fuel trim options

| Offset   | Calibration                                                  | Storage | Conversion | Unit | DP  | Evidence |
| -------- | ------------------------------------------------------------ | ------- | ---------- | ---- | --- | -------- |
| `0x976E` | <a name="map-800"></a>Fuel trim activation delay after start | u16le   | raw × 0.1  | s    | 3   | KP       |

<a name="folder-145"></a>

### Long-term fuel trim

| Offset   | Calibration                                                             | Size · storage | X                 | Y   | Conversion          | Unit   | DP  | Evidence      |
| -------- | ----------------------------------------------------------------------- | -------------- | ----------------- | --- | ------------------- | ------ | --- | ------------- |
| `0x932D` | <a name="map-968"></a>Minimum temperature for fuel trim learning        | 1×1 u8         | —                 | —   | raw × 0.75 − 48     | °C     | 2   | T · `0x59194` |
| `0x9330` | <a name="map-969"></a>Intake temperature ceiling for fuel trim learning | 1×1 u8         | —                 | —   | raw × 0.75 − 48     | °C     | 2   | T · `0x591BA` |
| `0x966E` | <a name="map-971"></a>Airflow at end of trim region blend               | 1×1 u16le      | —                 | —   | raw × 0.03125       | kg/hr  | 2   | T · `0x59690` |
| `0x9670` | <a name="map-965"></a>Upper part-load trim - Maximum airflow            | 1×1 u16le      | —                 | —   | raw × 0.03125       | —      | 2   | T · `0x59458` |
| `0x9672` | <a name="map-966"></a>Upper part-load trim - Minimum airflow            | 1×1 u16le      | —                 | —   | raw × 0.03125       | kg/hr  | 2   | T · `0x5945E` |
| `0x9674` | <a name="map-970"></a>Airflow at start of trim region blend             | 1×1 u16le      | —                 | —   | raw × 0.03125       | kg/hr  | 2   | T · `0x5967C` |
| `0x9676` | <a name="map-962"></a>Lower part-load trim - Maximum airflow            | 1×1 u16le      | —                 | —   | raw × 0.03125       | —      | 2   | T · `0x59398` |
| `0x9678` | <a name="map-961"></a>Lower part-load trim - Minimum airflow            | 1×1 u16le      | —                 | —   | raw × 0.03125       | kg/hr  | 2   | T · `0x5939E` |
| `0x986E` | <a name="map-956"></a>Maximum idle fuel learning load                   | 1×1 u16le      | —                 | —   | raw × 0.021193      | mg/stk | 3   | T · `0x59294` |
| `0x9870` | <a name="map-964"></a>Upper part-load trim - Maximum charge             | 1×1 u16le      | —                 | —   | raw × 0.021193      | mg/stk | 2   | T · `0x59448` |
| `0x9872` | <a name="map-963"></a>Upper part-load trim - Minimum charge             | 1×1 u16le      | —                 | —   | raw × 0.02119276259 | mg/stk | 2   | T · `0x5944E` |
| `0x9874` | <a name="map-960"></a>Lower part-load trim - Maximum charge             | 1×1 u16le      | —                 | —   | raw × 0.021193      | mg/stk | 2   | T · `0x59388` |
| `0x9876` | <a name="map-959"></a>Lower part-load trim - Minimum charge             | 1×1 u16le      | —                 | —   | raw × 0.02119276259 | mg/stk | 2   | T · `0x5938E` |
| `0x9878` | <a name="map-967"></a>Maximum load for fuel trim learning               | 1×1 u16le      | —                 | —   | raw × 0.02119276259 | mg/stk | 2   | T · `0x591C4` |
| `0x987C` | <a name="map-955"></a>Maximum idle fuel learning speed                  | 1×1 u16le      | —                 | —   | raw                 | rpm    | 0   | T · `0x5928E` |
| `0x987E` | <a name="map-957"></a>Maximum part-load fuel learning speed             | 1×1 u16le      | —                 | —   | raw                 | rpm    | 0   | T · `0x59378` |
| `0x9880` | <a name="map-958"></a>Minimum part-load fuel learning speed             | 1×1 u16le      | —                 | —   | raw                 | rpm    | 0   | T · `0x59380` |
| `0xC989` | <a name="map-972"></a>Idle trim weighting                               | 6×1 u8         | [0xA1AD](#0xa1ad) | —   | raw × 0.390625      | %      | 2   | T · `0x5974A` |
| `0xC9A8` | <a name="map-973"></a>Part-load trim weighting                          | 6×1 u8         | [0xA1AD](#0xa1ad) | —   | raw × 0.390625      | %      | 2   | T · `0x59726` |

<a name="folder-109"></a>

### Rear sensor trim

| Offset   | Calibration                                                               | Storage | Conversion | Unit | DP  | Evidence |
| -------- | ------------------------------------------------------------------------- | ------- | ---------- | ---- | --- | -------- |
| `0x919D` | <a name="map-366"></a>Minimum speed change for proportional lambda action | u8      | raw × 32   | rpm  | 0   | KP       |

<a name="folder-110"></a>

### Rear trim response limits

| Offset   | Calibration                                                       | Storage | Conversion          | Unit   | DP  | Evidence |
| -------- | ----------------------------------------------------------------- | ------- | ------------------- | ------ | --- | -------- |
| `0x934E` | <a name="map-558"></a>Throttle closing rate delay                 | u8      | raw × 11.71568627   | °TPS/s | 3   | KP       |
| `0x934F` | <a name="map-559"></a>Accumulated throttle closing rate delay     | u8      | raw × 0.02          | s      | 3   | KP       |
| `0x9654` | <a name="map-775"></a>Minimum accumulated air for stability delay | u16le   | raw × 0.02777749294 | g      | 3   | KP       |
| `0x9898` | <a name="map-853"></a>Maximum delay for accumulated throttle rate | u16le   | raw × 11.71764706   | °TPS/s | 3   | KP       |
| `0x989A` | <a name="map-233"></a>Minimum delay for accumulated throttle rate | u16le   | raw × 11.717647     | —      | 0   | KP       |

<a name="folder-111"></a>

### Lambda test excitation

| Offset   | Calibration                                                      | Size · storage | X                 | Y                 | Conversion | Unit | DP  | Evidence |
| -------- | ---------------------------------------------------------------- | -------------- | ----------------- | ----------------- | ---------- | ---- | --- | -------- |
| `0x9218` | <a name="map-438"></a>Lambda ramp for catalyst test              | 1×1 u8         | —                 | —                 | raw        | —    | 0   | KP       |
| `0xAD12` | <a name="map-28"></a>Lambda oscillation period for catalyst test | 8×8 u8         | [0x9B1C](#0x9b1c) | [0x9B13](#0x9b13) | raw × 0.01 | s    | 2   | KP       |

<a name="folder-112"></a>

### Rear oxygen sensor signal

| Offset   | Calibration                                                             | Storage | Conversion           | Unit | DP  | Evidence |
| -------- | ----------------------------------------------------------------------- | ------- | -------------------- | ---- | --- | -------- |
| `0x9293` | <a name="map-484"></a>Minimum rear sensor readiness time                | u8      | raw × 0.1            | s    | 3   | KP       |
| `0x9366` | <a name="map-577"></a>Rear heater voltage - Minimum                     | u8      | raw × 0.1019607843   | V    | 3   | KP       |
| `0x9367` | <a name="map-578"></a>Rear heater voltage - Minimum for readiness       | u8      | raw × 0.1019607843   | V    | 3   | KP       |
| `0x93DA` | <a name="map-667"></a>Sulfur removal speed - End of filtered transition | u8      | raw                  | km/h | 0   | KP       |
| `0x9590` | <a name="map-768"></a>Nominal rear sensor factor                        | u16le   | raw                  | —    | 0   | KP       |
| `0x9786` | <a name="map-807"></a>Rear sensor current activation time 1             | u16le   | raw × 0.002666       | ms   | 3   | KP       |
| `0x9844` | <a name="map-848"></a>Exhaust temperature for rear sensor current 1     | u16le   | raw × 0.0625         | °C   | 3   | KP       |
| `0x9846` | <a name="map-849"></a>Exhaust temperature for rear sensor readiness     | u16le   | raw × 0.0625         | °C   | 3   | KP       |
| `0x9948` | <a name="map-907"></a>Rear sensor voltage difference 1                  | u16le   | raw × 0.004882812317 | V    | 3   | KP       |
| `0x9950` | <a name="map-910"></a>Rear sensor lean readiness voltage                | u16le   | raw × 0.004882812317 | V    | 3   | KP       |
| `0x9954` | <a name="map-912"></a>Rear sensor rich readiness voltage                | u16le   | raw × 0.004882812317 | V    | 3   | KP       |

<a name="folder-113"></a>

### Rear oxygen sensor heating

| Offset   | Calibration                                                    | Size · storage | X                 | Y                 | Conversion         | Unit | DP  | Evidence |
| -------- | -------------------------------------------------------------- | -------------- | ----------------- | ----------------- | ------------------ | ---- | --- | -------- |
| `0x9286` | <a name="map-479"></a>Rear sensor heater ramp time             | 1×1 u8         | —                 | —                 | raw                | s    | 0   | KP       |
| `0x928B` | <a name="map-481"></a>Rear heater fast voltage correction time | 1×1 u8         | —                 | —                 | raw × 0.01         | s    | 3   | KP       |
| `0x9363` | <a name="map-574"></a>Reduced rear sensor voltage              | 1×1 u8         | —                 | —                 | raw × 0.1019607843 | V    | 3   | KP       |
| `0x9364` | <a name="map-575"></a>Rear heater voltage - Limit              | 1×1 u8         | —                 | —                 | raw × 0.1019607843 | V    | 3   | KP       |
| `0x9365` | <a name="map-576"></a>Rear heater voltage - Maximum            | 1×1 u8         | —                 | —                 | raw × 0.1019607843 | V    | 3   | KP       |
| `0x9368` | <a name="map-579"></a>Rear heater voltage - Protection         | 1×1 u8         | —                 | —                 | raw × 0.1019607843 | V    | 3   | KP       |
| `0x9369` | <a name="map-580"></a>Rear heater voltage - Upper bound        | 1×1 u8         | —                 | —                 | raw × 0.1019607843 | V    | 3   | KP       |
| `0x93A2` | <a name="map-623"></a>Rear heater protection voltage ceiling   | 1×1 u8         | —                 | —                 | raw × 0.1019607843 | V    | 3   | KP       |
| `0xD059` | <a name="map-52"></a>Estimated rear oxygen heater voltage      | 6×6 u8         | [0xAC06](#0xac06) | [0xA2F2](#0xa2f2) | raw × 0.101960784  | V    | 2   | Open     |
| `0xD07D` | <a name="map-166"></a>Rear oxygen heater initial voltage       | 6×1 u8         | [0xA2F9](#0xa2f9) | —                 | raw × 0.101961     | V    | 2   | KP       |

<a name="folder-114"></a>

### Front oxygen sensor heating

| Offset   | Calibration                                                       | Size · storage | X                 | Y                 | Conversion         | Unit | DP  | Evidence |
| -------- | ----------------------------------------------------------------- | -------------- | ----------------- | ----------------- | ------------------ | ---- | --- | -------- |
| `0x913F` | <a name="map-356"></a>Front heater voltage multiplier after start | 1×1 u8         | —                 | —                 | raw                | —    | 0   | KP       |
| `0x928A` | <a name="map-480"></a>Front sensor heater time ceiling            | 1×1 u8         | —                 | —                 | raw × 0.1          | s    | 3   | KP       |
| `0x93A3` | <a name="map-624"></a>Battery protection voltage ceiling          | 1×1 u8         | —                 | —                 | raw × 0.1019607843 | V    | 3   | KP       |
| `0xD02F` | <a name="map-51"></a>Estimated front oxygen heater voltage        | 6×6 u8         | [0xABF8](#0xabf8) | [0xA2E4](#0xa2e4) | raw × 0.101960784  | V    | 2   | Open     |
| `0xD053` | <a name="map-165"></a>Front oxygen heater initial voltage         | 6×1 u8         | [0xA2EB](#0xa2eb) | —                 | raw × 0.101960784  | V    | 2   | KP       |

<a name="folder-121"></a>

### Wideband sensor offset

| Offset   | Calibration                                           | Storage | Conversion | Unit | DP  | Evidence |
| -------- | ----------------------------------------------------- | ------- | ---------- | ---- | --- | -------- |
| `0x979C` | <a name="map-818"></a>Wideband sensor pulsation delay | u16le   | raw × 0.01 | s    | 3   | KP       |

<a name="folder-107"></a>

### Catalyst purge enrichment

| Offset   | Calibration                                                 | Storage | Conversion | Unit | DP  | Evidence |
| -------- | ----------------------------------------------------------- | ------- | ---------- | ---- | --- | -------- |
| `0x9253` | <a name="map-450"></a>Rear sensor activity delay on overrun | u8      | raw × 0.02 | s    | 3   | KP       |

[Back to systems](#systems) · [Axis register](#axis-register)

## Transient fueling

[Acceleration enrichment](#folder-152) · [Deceleration fueling](#folder-153) · [Post-start fuel transients](#folder-143) · [Fuel transient thresholds](#folder-166)

<a name="folder-152"></a>

### Acceleration enrichment

| Offset   | Calibration                                                        | Size · storage | X                 | Y                 | Conversion      | Unit | DP  | Evidence      |
| -------- | ------------------------------------------------------------------ | -------------- | ----------------- | ----------------- | --------------- | ---- | --- | ------------- |
| `0xCBB7` | <a name="map-1077"></a>Tip-in Enrichment - Fast Filter Coefficient | 8×1 u8         | [0xA1F1](#0xa1f1) | —                 | raw × 0.1953125 | %    | 3   | T · `0x705D0` |
| `0xCBBF` | <a name="map-1078"></a>Tip-in Enrichment - Slow Filter Coefficient | 8×1 u8         | [0xA1F1](#0xa1f1) | —                 | raw × 0.1953125 | %    | 3   | T · `0x70666` |
| `0xCCE7` | <a name="map-1073"></a>Tip-in Enrichment - Fast Load Gain          | 8×8 u8         | [0xA219](#0xa219) | [0xA1F1](#0xa1f1) | raw             | raw  | 0   | T · `0x70458` |
| `0xCD27` | <a name="map-1075"></a>Tip-in Enrichment - Slow Load Gain          | 8×8 u8         | [0xA219](#0xa219) | [0xA1F1](#0xa1f1) | raw             | raw  | 0   | T · `0x704F2` |
| `0xCEFD` | <a name="map-1074"></a>Tip-in Enrichment - Fast Coolant Gain       | 8×8 u8         | [0xA248](#0xa248) | [0xA1F1](#0xa1f1) | raw             | raw  | 0   | T · `0x7046E` |
| `0xCF3D` | <a name="map-1076"></a>Tip-in Enrichment - Slow Coolant Gain       | 8×8 u8         | [0xA248](#0xa248) | [0xA1F1](#0xa1f1) | raw             | raw  | 0   | T · `0x70508` |

<a name="folder-153"></a>

### Deceleration fueling

| Offset   | Calibration                                              | Size · storage | X                 | Y                 | Conversion      | Unit | DP  | Evidence      |
| -------- | -------------------------------------------------------- | -------------- | ----------------- | ----------------- | --------------- | ---- | --- | ------------- |
| `0xCBA7` | <a name="map-1083"></a>Tip-out - Fast Filter Coefficient | 8×1 u8         | [0xA1F1](#0xa1f1) | —                 | raw × 0.1953125 | %    | 3   | T · `0x705E8` |
| `0xCBAF` | <a name="map-1084"></a>Tip-out - Slow Filter Coefficient | 8×1 u8         | [0xA1F1](#0xa1f1) | —                 | raw × 0.1953125 | %    | 3   | T · `0x7067E` |
| `0xCC67` | <a name="map-1079"></a>Tip-out - Fast Load Gain          | 8×8 u8         | [0xA219](#0xa219) | [0xA1F1](#0xa1f1) | raw             | raw  | 0   | T · `0x704AA` |
| `0xCCA7` | <a name="map-1081"></a>Tip-out - Slow Load Gain          | 8×8 u8         | [0xA219](#0xa219) | [0xA1F1](#0xa1f1) | raw             | raw  | 0   | T · `0x70538` |
| `0xCE7D` | <a name="map-1080"></a>Tip-out - Fast Coolant Gain       | 8×8 u8         | [0xA248](#0xa248) | [0xA1F1](#0xa1f1) | raw             | raw  | 0   | T · `0x704C0` |
| `0xCEBD` | <a name="map-1082"></a>Tip-out - Slow Coolant Gain       | 8×8 u8         | [0xA248](#0xa248) | [0xA1F1](#0xa1f1) | raw             | raw  | 0   | T · `0x7054E` |

<a name="folder-143"></a>

### Post-start fuel transients

| Offset   | Calibration                                                     | Size · storage | X                 | Y   | Conversion | Unit | DP  | Evidence      |
| -------- | --------------------------------------------------------------- | -------------- | ----------------- | --- | ---------- | ---- | --- | ------------- |
| `0xC425` | <a name="map-1088"></a>Post-start Positive Transient Correction | 4×1 u8         | [0xA9AC](#0xa9ac) | —   | raw        | raw  | 0   | T · `0x70700` |
| `0xCD67` | <a name="map-1090"></a>Additional Transient Correction Weight   | 4×1 u8         | [0xAB44](#0xab44) | —   | raw        | raw  | 0   | C · `0x46E92` |
| `0xCF7D` | <a name="map-1089"></a>Post-start Transient Coolant Weight      | 4×1 u8         | [0xA251](#0xa251) | —   | raw        | raw  | 0   | T · `0x70716` |

<a name="folder-166"></a>

### Fuel transient thresholds

| Offset   | Calibration                                                                   | Size · storage | X                 | Y   | Conversion  | Unit | DP  | Evidence      |
| -------- | ----------------------------------------------------------------------------- | -------------- | ----------------- | --- | ----------- | ---- | --- | ------------- |
| `0xEF80` | <a name="map-1085"></a>Minimum Injection Time Change for Transient Correction | 4×1 u16le      | [0xA201](#0xa201) | —   | raw × 0.004 | ms   | 3   | T · `0x70334` |
| `0xEFA8` | <a name="map-1086"></a>Fast Transient Correction Minimum Threshold            | 4×1 u16le      | [0xAB4E](#0xab4e) | —   | raw × 0.004 | ms   | 3   | T · `0x7063A` |
| `0xEFE6` | <a name="map-1087"></a>Slow Transient Correction Minimum Threshold            | 4×1 u16le      | [0xAB4E](#0xab4e) | —   | raw × 0.004 | ms   | 3   | T · `0x706C0` |

[Back to systems](#systems) · [Axis register](#axis-register)

## Spark and knock

[Spark advance](#folder-102) · [Ignition coil charging](#folder-96) · [Multiple spark events](#folder-98) · [Spark timing by fuel grade](#folder-99) · [Spark timing by temperature](#folder-100) · [Spark timing by cam state](#folder-101) · [Knock detection](#folder-127) · [Knock response](#folder-97)

<a name="folder-102"></a>

### Spark advance

| Offset   | Calibration                                        | Size · storage | X                 | Y                 | Conversion           | Unit       | DP  | Evidence      |
| -------- | -------------------------------------------------- | -------------- | ----------------- | ----------------- | -------------------- | ---------- | --- | ------------- |
| `0xB952` | <a name="map-938"></a>Minimum spark advance        | 8×8 u8         | [0x9EC4](#0x9ec4) | [0x9EBB](#0x9ebb) | raw × 0.375 − 23.625 | deg BTDC   | 3   | T · `0x42260` |
| `0xBA49` | <a name="map-4"></a>Reference spark timing         | 11×12 u8       | [0x9EF0](#0x9ef0) | [0x9EE3](#0x9ee3) | raw × 0.375 − 23.625 | deg BTDC   | 3   | T · `0x42AA2` |
| `0xBB35` | <a name="map-954"></a>Spark retard by torque ratio | 16×1 u8        | [0x9F0E](#0x9f0e) | —                 | raw × 0.375 − 23.625 | deg retard | 3   | T · `0x42C9E` |
| `0xBC41` | <a name="map-5"></a>Base spark advance             | 12×16 u8       | [0xA75E](#0xa75e) | [0xA392](#0xa392) | raw × 0.375 − 23.625 | deg BTDC   | 3   | T · `0x3F806` |

<a name="folder-96"></a>

### Ignition coil charging

| Offset   | Calibration                                         | Size · storage | X                 | Y   | Conversion  | Unit | DP  | Evidence |
| -------- | --------------------------------------------------- | -------------- | ----------------- | --- | ----------- | ---- | --- | -------- |
| `0xEBEC` | <a name="map-159"></a>Coil dwell by battery voltage | 8×1 u16le      | [0x9D1F](#0x9d1f) | —   | raw × 0.004 | ms   | 3   | KP       |

<a name="folder-98"></a>

### Multiple spark events

| Offset   | Calibration                                                  | Size · storage | X                 | Y   | Conversion         | Unit | DP  | Evidence |
| -------- | ------------------------------------------------------------ | -------------- | ----------------- | --- | ------------------ | ---- | --- | -------- |
| `0x92DD` | <a name="map-519"></a>Coolant ceiling for multiple sparks    | 1×1 u8         | —                 | —   | raw × 0.75 − 48    | °C   | 3   | KP       |
| `0x9392` | <a name="map-607"></a>Battery ceiling for multiple sparks    | 1×1 u8         | —                 | —   | raw × 0.1019607843 | V    | 3   | KP       |
| `0xEBFC` | <a name="map-94"></a>Multiple spark dwell by battery voltage | 8×1 u16le      | [0x9D1F](#0x9d1f) | —   | raw × 0.004        | —    | 3   | KP       |

<a name="folder-99"></a>

### Spark timing by fuel grade

| Offset     | Calibration                                                  | Storage | Conversion | Unit | DP  | Evidence      |
| ---------- | ------------------------------------------------------------ | ------- | ---------- | ---- | --- | ------------- |
| `0x91BC` ★ | <a name="map-381"></a>Octane timing correction speed ceiling | u8      | raw × 32   | rpm  | 0   | C · `0x44732` |

<a name="folder-100"></a>

### Spark timing by temperature

| Offset   | Calibration                                                           | Size · storage | X                 | Y                 | Conversion       | Unit | DP  | Evidence      |
| -------- | --------------------------------------------------------------------- | -------------- | ----------------- | ----------------- | ---------------- | ---- | --- | ------------- |
| `0xBB4D` | <a name="map-185"></a>Spark correction by air and coolant temperature | 6×6 u8         | [0x9F2F](#0x9f2f) | [0x9F28](#0x9f28) | raw × 0.375 − 48 | deg  | 3   | T · `0x3FF14` |

<a name="folder-101"></a>

### Spark timing by cam state

| Offset   | Calibration                                                           | Size · storage | X                 | Y                 | Conversion       | Unit | DP  | Evidence |
| -------- | --------------------------------------------------------------------- | -------------- | ----------------- | ----------------- | ---------------- | ---- | --- | -------- |
| `0xBB81` | <a name="map-186"></a>Coolant spark adjustment with intake cam active | 12×16 u8       | [0x9F51](#0x9f51) | [0x9F40](#0x9f40) | raw × 0.375 − 48 | deg  | 3   | KP       |

<a name="folder-127"></a>

### Knock detection

| Offset   | Calibration                                                  | Size · storage | X                 | Y                 | Conversion    | Unit  | DP  | Evidence      |
| -------- | ------------------------------------------------------------ | -------------- | ----------------- | ----------------- | ------------- | ----- | --- | ------------- |
| `0xADBE` | <a name="map-3"></a>Knock threshold multiplier - Channel 0   | 4×16 u8        | [0x9B51](#0x9b51) | [0x9B40](#0x9b40) | raw × 0.03125 | —     | 5   | KP            |
| `0xADFE` | <a name="map-161"></a>Knock threshold multiplier - Channel 1 | 4×16 u8        | [0x9B51](#0x9b51) | [0x9B40](#0x9b40) | raw × 0.03125 | —     | 5   | KP            |
| `0xAE3E` | <a name="map-162"></a>Knock threshold multiplier - Channel 2 | 4×16 u8        | [0x9B51](#0x9b51) | [0x9B40](#0x9b40) | raw × 0.03125 | —     | 5   | KP            |
| `0xAE7E` | <a name="map-163"></a>Knock threshold multiplier - Channel 3 | 4×16 u8        | [0x9B51](#0x9b51) | [0x9B40](#0x9b40) | raw × 0.03125 | —     | 5   | KP            |
| `0xAECC` | <a name="map-15"></a>Knock filter frequency - Channel 0      | 4×1 u8         | [0x9B5B](#0x9b5b) | —                 | raw           | raw   | 0   | KP            |
| `0xAED0` | <a name="map-16"></a>Knock filter frequency - Channel 1      | 4×1 u8         | [0x9B5B](#0x9b5b) | —                 | raw           | raw   | 0   | KP            |
| `0xAED4` | <a name="map-17"></a>Knock filter frequency - Channel 2      | 4×1 u8         | [0x9B5B](#0x9b5b) | —                 | raw           | raw   | 0   | KP            |
| `0xAED8` | <a name="map-18"></a>Knock filter frequency - Channel 3      | 4×1 u8         | [0x9B5B](#0x9b5b) | —                 | raw           | raw   | 0   | KP            |
| `0xAF9C` | <a name="map-11"></a>Knock integration time - Channel 0      | 4×16 u8        | [0x9B51](#0x9b51) | [0x9B40](#0x9b40) | raw           | raw   | 0   | KP            |
| `0xAFDC` | <a name="map-12"></a>Knock integration time - Channel 1      | 4×16 u8        | [0x9B51](#0x9b51) | [0x9B40](#0x9b40) | raw           | raw   | 0   | KP            |
| `0xB01C` | <a name="map-13"></a>Knock integration time - Channel 2      | 4×16 u8        | [0x9B51](#0x9b51) | [0x9B40](#0x9b40) | raw           | raw   | 0   | KP            |
| `0xB05C` | <a name="map-14"></a>Knock integration time - Channel 3      | 4×16 u8        | [0x9B51](#0x9b51) | [0x9B40](#0x9b40) | raw           | raw   | 0   | KP            |
| `0xB09C` | <a name="map-20"></a>Knock window opening - Channel 0        | 2×10 u8        | [0x9BDB](#0x9bdb) | [0x9BD0](#0x9bd0) | raw × 6       | CRK   | 0   | KP            |
| `0xB0B0` | <a name="map-21"></a>Knock window opening - Channel 1        | 2×10 u8        | [0x9BDB](#0x9bdb) | [0x9BD0](#0x9bd0) | raw × 6       | CRK   | 0   | KP            |
| `0xB0C4` | <a name="map-22"></a>Knock window opening - Channel 2        | 2×10 u8        | [0x9BDB](#0x9bdb) | [0x9BD0](#0x9bd0) | raw × 6       | CRK   | 0   | KP            |
| `0xB0D8` | <a name="map-23"></a>Knock window opening - Channel 3        | 2×10 u8        | [0x9BDB](#0x9bdb) | [0x9BD0](#0x9bd0) | raw × 6       | CRK   | 0   | KP            |
| `0xB0EC` | <a name="map-24"></a>Knock window closing - Channel 0        | 2×10 u8        | [0x9BDB](#0x9bdb) | [0x9BD0](#0x9bd0) | raw × 6       | CRK   | 0   | KP            |
| `0xB100` | <a name="map-25"></a>Knock window closing - Channel 1        | 2×10 u8        | [0x9BDB](#0x9bdb) | [0x9BD0](#0x9bd0) | raw × 6       | CRK   | 0   | KP            |
| `0xB114` | <a name="map-26"></a>Knock window closing - Channel 2        | 2×10 u8        | [0x9BDB](#0x9bdb) | [0x9BD0](#0x9bd0) | raw × 6       | CRK   | 0   | KP            |
| `0xB128` | <a name="map-27"></a>Knock window closing - Channel 3        | 2×10 u8        | [0x9BDB](#0x9bdb) | [0x9BD0](#0x9bd0) | raw × 6       | CRK   | 0   | KP            |
| `0xB208` | <a name="map-193"></a>Maximum speed rise for knock detection | 10×1 u8        | [0x9BA6](#0x9ba6) | —                 | raw × 32      | rpm/s | 0   | C · `0x727C0` |
| `0xB6E6` | <a name="map-116"></a>Knock amplifier gain - Channel 0       | 4×16 u8        | [0x9B51](#0x9b51) | [0x9B40](#0x9b40) | raw           | raw   | 0   | KP            |
| `0xB726` | <a name="map-38"></a>Knock amplifier gain - Channel 1        | 4×16 u8        | [0x9B51](#0x9b51) | [0x9B40](#0x9b40) | raw           | raw   | 0   | KP            |
| `0xB766` | <a name="map-37"></a>Knock amplifier gain - Channel 2        | 4×16 u8        | [0x9B51](#0x9b51) | [0x9B40](#0x9b40) | raw           | raw   | 0   | KP            |
| `0xB7A6` | <a name="map-117"></a>Knock amplifier gain - Channel 3       | 4×16 u8        | [0x9B51](#0x9b51) | [0x9B40](#0x9b40) | raw           | raw   | 0   | KP            |

<a name="folder-97"></a>

### Knock response

| Offset   | Calibration                                                          | Storage | Conversion       | Unit | DP  | Evidence |
| -------- | -------------------------------------------------------------------- | ------- | ---------------- | ---- | --- | -------- |
| `0x915B` | <a name="map-362"></a>Knock learning 1 increase threshold            | u8      | raw × 0.375 − 48 | °CRK | 3   | KP       |
| `0x915C` | <a name="map-363"></a>Knock learning 2 upper bound                   | u8      | raw × 0.375 − 48 | °CRK | 3   | KP       |
| `0x915D` | <a name="map-364"></a>Knock learning 2 decrease threshold            | u8      | raw × 0.375 − 48 | °CRK | 3   | KP       |
| `0x915E` | <a name="map-365"></a>Knock learning 2 increase threshold            | u8      | raw × 0.375 − 48 | °CRK | 3   | KP       |
| `0x91DE` | <a name="map-398"></a>Knock background noise filter                  | u8      | raw              | —    | 0   | KP       |
| `0x92DF` | <a name="map-520"></a>Minimum coolant temperature - Knock learning 2 | u8      | raw × 0.75 − 48  | °C   | 3   | KP       |

[Back to systems](#systems) · [Axis register](#axis-register)

## Torque and driveline

[Pedal response](#folder-162) · [Reference torque - Homogeneous](#folder-163) · [Reference torque - Stratified](#folder-164) · [Torque arbitration](#folder-156) · [Engine torque losses](#folder-157) · [Torque response times](#folder-165) · [Driveline oscillation control](#folder-155) · [Torque intervention pattern](#folder-158) · [Torque pattern options](#folder-159) · [Power ceiling](#folder-160) · [Power ceiling options](#folder-161) · [Shift schedule adjustment](#folder-19) · [Automatic gearbox protection](#folder-23) · [Gearbox identification](#folder-173) · [Launch assistance](#folder-174) · [Torque and combustion mode](#folder-88)

<a name="folder-162"></a>

### Pedal response

| Offset   | Calibration                                                  | Size · storage | X                 | Y                 | Conversion              | Unit | DP  | Evidence |
| -------- | ------------------------------------------------------------ | -------------- | ----------------- | ----------------- | ----------------------- | ---- | --- | -------- |
| `0xDD14` | <a name="map-55"></a>Driver torque request gain - Manual     | 8×8 u16le      | [0x9E31](#0x9e31) | [0xA69C](#0xa69c) | raw × 0.000030517578125 | x    | 5   | KP       |
| `0xDD94` | <a name="map-156"></a>Driver torque request gain - Automatic | 8×8 u16le      | [0x9E31](#0x9e31) | [0xA69C](#0xa69c) | raw × 0.000030517578125 | x    | 5   | KP       |

<a name="folder-163"></a>

### Reference torque - Homogeneous

| Offset   | Calibration                                                          | Size · storage | X                 | Y                 | Conversion    | Unit      | DP  | Evidence      |
| -------- | -------------------------------------------------------------------- | -------------- | ----------------- | ----------------- | ------------- | --------- | --- | ------------- |
| `0xF3B2` | <a name="map-54"></a>Homogeneous torque reference by cylinder charge | 11×12 u16le    | [0x9EF0](#0x9ef0) | [0x9EE3](#0x9ee3) | raw × 0.03125 | Nm (est.) | 2   | T · `0x44548` |

<a name="folder-164"></a>

### Reference torque - Stratified

| Offset   | Calibration                                                           | Size · storage | X                 | Y                 | Conversion    | Unit      | DP  | Evidence      |
| -------- | --------------------------------------------------------------------- | -------------- | ----------------- | ----------------- | ------------- | --------- | --- | ------------- |
| `0xF292` | <a name="map-53"></a>Stratified torque reference by intermediate load | 12×12 u16le    | [0xABDE](#0xabde) | [0xA8DA](#0xa8da) | raw × 0.03125 | Nm (est.) | 2   | C · `0x3FF9A` |

<a name="folder-156"></a>

### Torque arbitration

| Offset   | Calibration                                                     | Size · storage | X                 | Y                 | Conversion                 | Unit   | DP  | Evidence      |
| -------- | --------------------------------------------------------------- | -------------- | ----------------- | ----------------- | -------------------------- | ------ | --- | ------------- |
| `0x9AA0` | <a name="map-931"></a>Idle torque difference 1                  | 1×1 s16le      | —                 | —                 | raw × 0.03125              | Nm     | 3   | KP            |
| `0x9AA2` | <a name="map-932"></a>Idle torque difference 2                  | 1×1 s16le      | —                 | —                 | raw × 0.03125              | Nm     | 3   | KP            |
| `0xE2FC` | <a name="map-34"></a>Target cylinder charge by torque and speed | 12×12 u16le    | [0xA81C](#0xa81c) | [0xA0A6](#0xa0a6) | raw × 0.021192762586805556 | mg/stk | 2   | T · `0x47544` |

<a name="folder-157"></a>

### Engine torque losses

| Offset   | Calibration                                                            | Size · storage | X                 | Y                 | Conversion           | Unit | DP  | Evidence |
| -------- | ---------------------------------------------------------------------- | -------------- | ----------------- | ----------------- | -------------------- | ---- | --- | -------- |
| `0xF1FA` | <a name="map-63"></a>Friction torque adjustment by coolant temperature | 8×8 u16le      | [0xA2B2](#0xa2b2) | [0xA2A9](#0xa2a9) | raw × 0.03125 − 1024 | Nm   | 5   | KP       |

<a name="folder-165"></a>

### Torque response times

| Offset   | Calibration                                                 | Size · storage | X                 | Y                 | Conversion | Unit | DP  | Evidence |
| -------- | ----------------------------------------------------------- | -------------- | ----------------- | ----------------- | ---------- | ---- | --- | -------- |
| `0xC4AF` | <a name="map-181"></a>Torque fall time - Stage 1, automatic | 8×8 u8         | [0xA150](#0xa150) | [0xA147](#0xa147) | raw × 0.01 | —    | 2   | KP       |
| `0xC4EF` | <a name="map-168"></a>Torque fall time - Stage 1, manual    | 8×8 u8         | [0xA159](#0xa159) | [0xA147](#0xa147) | raw × 0.01 | —    | 2   | KP       |
| `0xC52F` | <a name="map-172"></a>Torque fall time - Stage 2, automatic | 8×8 u8         | [0xA150](#0xa150) | [0xA147](#0xa147) | raw × 0.01 | —    | 2   | KP       |
| `0xC56F` | <a name="map-173"></a>Torque fall time - Stage 2, manual    | 8×8 u8         | [0xA159](#0xa159) | [0xA147](#0xa147) | raw × 0.01 | —    | 2   | KP       |
| `0xC5AF` | <a name="map-174"></a>Torque fall time - Stage 3, automatic | 8×8 u8         | [0xA150](#0xa150) | [0xA147](#0xa147) | raw × 0.01 | —    | 2   | KP       |
| `0xC5EF` | <a name="map-175"></a>Torque fall time - Stage 3, manual    | 8×8 u8         | [0xA159](#0xa159) | [0xA147](#0xa147) | raw × 0.01 | —    | 2   | KP       |
| `0xC62F` | <a name="map-177"></a>Torque fall time - Idle, automatic    | 8×8 u8         | [0xA150](#0xa150) | [0xA147](#0xa147) | raw × 0.01 | —    | 2   | KP       |
| `0xC66F` | <a name="map-178"></a>Torque fall time - Idle, manual       | 8×8 u8         | [0xA159](#0xa159) | [0xA147](#0xa147) | raw × 0.01 | —    | 2   | KP       |
| `0xC6CF` | <a name="map-167"></a>Torque rise time - Stage 1, automatic | 8×8 u8         | [0xA150](#0xa150) | [0xA147](#0xa147) | raw × 0.01 | —    | 2   | KP       |
| `0xC70F` | <a name="map-176"></a>Torque rise time - Stage 1, manual    | 8×8 u8         | [0xA159](#0xa159) | [0xA147](#0xa147) | raw × 0.01 | —    | 2   | KP       |
| `0xC74F` | <a name="map-169"></a>Torque rise time - Stage 2, automatic | 8×8 u8         | [0xA150](#0xa150) | [0xA147](#0xa147) | raw × 0.01 | —    | 2   | KP       |
| `0xC78F` | <a name="map-170"></a>Torque rise time - Stage 2, manual    | 8×8 u8         | [0xA159](#0xa159) | [0xA147](#0xa147) | raw × 0.01 | —    | 2   | KP       |
| `0xC7CF` | <a name="map-171"></a>Torque rise time - Stage 3, automatic | 8×8 u8         | [0xA150](#0xa150) | [0xA147](#0xa147) | raw × 0.01 | —    | 2   | KP       |
| `0xC80F` | <a name="map-46"></a>Torque rise time - Stage 3, manual     | 8×8 u8         | [0xA159](#0xa159) | [0xA147](#0xa147) | raw × 0.01 | —    | 2   | KP       |
| `0xC84F` | <a name="map-182"></a>Torque rise time - Idle, automatic    | 8×8 u8         | [0xA150](#0xa150) | [0xA147](#0xa147) | raw        | raw  | 0   | KP       |
| `0xC88F` | <a name="map-183"></a>Torque rise time - Idle, manual       | 8×8 u8         | [0xA159](#0xa159) | [0xA147](#0xa147) | raw × 0.01 | —    | 2   | KP       |

<a name="folder-155"></a>

### Driveline oscillation control

| Offset   | Calibration                                                          | Size · storage | X                 | Y   | Conversion  | Unit | DP  | Evidence |
| -------- | -------------------------------------------------------------------- | -------------- | ----------------- | --- | ----------- | ---- | --- | -------- |
| `0x96C4` | <a name="map-787"></a>Minimum speed for driveline damping            | 1×1 u16le      | —                 | —   | raw         | rpm  | 0   | KP       |
| `0x9A26` | <a name="map-925"></a>Driveline damping output filter 1              | 1×1 s16le      | —                 | —   | raw         | —    | 0   | KP       |
| `0x9A28` | <a name="map-926"></a>Driveline damping output filter 2              | 1×1 s16le      | —                 | —   | raw         | —    | 0   | KP       |
| `0x9A78` | <a name="map-219"></a>Speed error for acceleration damping - Stage 2 | 1×1 s16le      | —                 | —   | raw         | rpm  | 0   | KP       |
| `0x9A7A` | <a name="map-220"></a>Speed error for deceleration damping - Stage 1 | 1×1 s16le      | —                 | —   | raw         | rpm  | 0   | KP       |
| `0x9A7C` | <a name="map-221"></a>Speed error for deceleration damping - Stage 2 | 1×1 s16le      | —                 | —   | raw         | rpm  | 0   | KP       |
| `0x9A84` | <a name="map-223"></a>Damping reference speed error ceiling          | 1×1 s16le      | —                 | —   | raw         | rpm  | 0   | KP       |
| `0x9A86` | <a name="map-224"></a>Damping reference speed error floor            | 1×1 s16le      | —                 | —   | raw         | rpm  | 0   | KP       |
| `0xD4E4` | <a name="map-71"></a>Speed error for acceleration damping - Stage 1  | 7×1 u16le      | [0x9B25](#0x9b25) | —   | raw − 32768 | rpm  | 0   | KP       |

<a name="folder-158"></a>

### Torque intervention pattern

| Offset   | Calibration                                                                | Storage | Conversion           | Unit | DP  | Evidence |
| -------- | -------------------------------------------------------------------------- | ------- | -------------------- | ---- | --- | -------- |
| `0x969E` | <a name="map-270"></a>Minimum spark efficiency reduction - Exhaust model 1 | u16le   | raw × 0.000031       | —    | 5   | KP       |
| `0x96A0` | <a name="map-269"></a>Minimum spark efficiency reduction - Exhaust model 2 | u16le   | raw × 0.000030517578 | —    | 5   | KP       |

<a name="folder-159"></a>

### Torque pattern options

| Offset   | Calibration                                                        | Storage | Conversion      | Unit | DP  | Evidence |
| -------- | ------------------------------------------------------------------ | ------- | --------------- | ---- | --- | -------- |
| `0x92E4` | <a name="map-525"></a>Minimum coolant temperature - Rapid fuel cut | u8      | raw × 0.75 − 48 | °C   | 3   | KP       |

<a name="folder-160"></a>

### Power ceiling

| Offset   | Calibration                                                         | Storage | Conversion      | Unit | DP  | Evidence |
| -------- | ------------------------------------------------------------------- | ------- | --------------- | ---- | --- | -------- |
| `0x92EA` | <a name="map-528"></a>Coolant threshold for maximum power injection | u8      | raw × 0.75 − 48 | °C   | 3   | KP       |

<a name="folder-161"></a>

### Power ceiling options

| Offset   | Calibration                                                              | Storage | Conversion      | Unit | DP  | Evidence |
| -------- | ------------------------------------------------------------------------ | ------- | --------------- | ---- | --- | -------- |
| `0x91EB` | <a name="map-403"></a>Pedal threshold for acceleration torque cap        | u8      | raw × 0.390625  | %    | 3   | KP       |
| `0x9304` | <a name="map-542"></a>Coolant threshold for acceleration torque limit    | u8      | raw × 0.75 − 48 | °C   | 3   | KP       |
| `0x9410` | <a name="map-242"></a>Speed ceiling for acceleration torque limit        | u8      | raw             | —    | 0   | KP       |
| `0x9424` | <a name="map-686"></a>Minimum speed for acceleration torque cap          | u8      | raw             | km/h | 0   | KP       |
| `0x981E` | <a name="map-842"></a>Speed condition time for acceleration torque limit | u16le   | raw × 0.01      | s    | 3   | KP       |

<a name="folder-19"></a>

### Shift schedule adjustment

| Offset   | Calibration                                                    | Storage | Conversion | Unit | DP  | Evidence |
| -------- | -------------------------------------------------------------- | ------- | ---------- | ---- | --- | -------- |
| `0x93F2` | <a name="map-672"></a>Shift schedule speed - Phase 1 setting 0 | u8      | raw        | km/h | 0   | KP       |
| `0x93F3` | <a name="map-673"></a>Shift schedule speed - Phase 1 setting 1 | u8      | raw        | km/h | 0   | KP       |
| `0x93F4` | <a name="map-674"></a>Shift schedule speed - Phase 1 idle 0    | u8      | raw        | km/h | 0   | KP       |
| `0x93F5` | <a name="map-675"></a>Shift schedule speed - Phase 1 idle 1    | u8      | raw        | km/h | 0   | KP       |
| `0x93F6` | <a name="map-676"></a>Shift schedule speed - Phase 2 setting 0 | u8      | raw        | km/h | 0   | KP       |
| `0x93F7` | <a name="map-677"></a>Shift schedule speed - Phase 2 setting 1 | u8      | raw        | km/h | 0   | KP       |

<a name="folder-23"></a>

### Automatic gearbox protection

| Offset   | Calibration                                               | Storage | Conversion          | Unit    | DP  | Evidence |
| -------- | --------------------------------------------------------- | ------- | ------------------- | ------- | --- | -------- |
| `0x90EE` | <a name="map-326"></a>Shift torque rate limit on CAN      | u8      | raw × 0.25          | Nm/step | 3   | KP       |
| `0x91B2` | <a name="map-377"></a>Gear engagement speed floor         | u8      | raw × 32            | rpm     | 0   | KP       |
| `0x91B3` | <a name="map-378"></a>Gear engagement speed ceiling       | u8      | raw × 32            | rpm     | 0   | KP       |
| `0x968C` | <a name="map-271"></a>Manifold pressure with gear engaged | u16le   | raw × 0.08291752499 | hPa     | 2   | KP       |

<a name="folder-173"></a>

### Gearbox identification

| Offset   | Calibration                                         | Storage | Conversion | Unit | DP  | Evidence |
| -------- | --------------------------------------------------- | ------- | ---------- | ---- | --- | -------- |
| `0x96C0` | <a name="map-786"></a>Creep target speed difference | u16le   | raw        | rpm  | 0   | KP       |

<a name="folder-174"></a>

### Launch assistance

| Offset   | Calibration                                           | Storage | Conversion | Unit | DP  | Evidence |
| -------- | ----------------------------------------------------- | ------- | ---------- | ---- | --- | -------- |
| `0x91B4` | <a name="map-379"></a>Launch assistance speed ceiling | u8      | raw × 32   | rpm  | 0   | KP       |

<a name="folder-88"></a>

### Torque and combustion mode

| Offset   | Calibration                                             | Storage | Conversion | Unit | DP  | Evidence |
| -------- | ------------------------------------------------------- | ------- | ---------- | ---- | --- | -------- |
| `0x97A0` | <a name="map-820"></a>Indicated torque changeover delay | u16le   | raw × 0.01 | s    | 3   | KP       |

[Back to systems](#systems) · [Axis register](#axis-register)

## Torque monitoring

[Torque plausibility](#folder-154) · [Secondary torque supervision](#folder-146) · [Airflow supervision](#folder-147) · [Torque loss supervision](#folder-148) · [Indicated torque estimate](#folder-149) · [Indicated torque supervision](#folder-150)

<a name="folder-154"></a>

### Torque plausibility

| Offset   | Calibration                                                | Size · storage | X                 | Y   | Conversion           | Unit      | DP  | Evidence      |
| -------- | ---------------------------------------------------------- | -------------- | ----------------- | --- | -------------------- | --------- | --- | ------------- |
| `0xF282` | <a name="map-943"></a>Torque deviation by engine speed     | 4×1 u16le      | [0xA2CA](#0xa2ca) | —   | raw × 0.03125 − 1024 | Nm (est.) | 2   | T · `0x4798A` |
| `0xF28A` | <a name="map-944"></a>Torque tolerance by monitored torque | 4×1 u16le      | [0xA2CF](#0xa2cf) | —   | raw × 0.03125 − 1024 | Nm (est.) | 2   | T · `0x4796E` |

<a name="folder-146"></a>

### Secondary torque supervision

| Offset   | Calibration                                                               | Size · storage | X                 | Y                 | Conversion | Unit      | DP  | Evidence |
| -------- | ------------------------------------------------------------------------- | -------------- | ----------------- | ----------------- | ---------- | --------- | --- | -------- |
| `0x90C7` | <a name="map-314"></a>Debounce limit - Monitor 2 mixture transition       | 1×1 u8         | —                 | —                 | raw        | —         | 0   | KP       |
| `0x90D0` | <a name="map-323"></a>Debounce limit - Monitor 2 stoichiometric torque    | 1×1 u8         | —                 | —                 | raw        | —         | 0   | KP       |
| `0x90D1` | <a name="map-324"></a>Debounce limit - Monitor 2 nonstoichiometric torque | 1×1 u8         | —                 | —                 | raw        | —         | 0   | KP       |
| `0x91C3` | <a name="map-386"></a>Monitor 2 throttle fallback speed threshold         | 1×1 u8         | —                 | —                 | raw × 32   | rpm       | 0   | KP       |
| `0xCFEF` | <a name="map-152"></a>Allowed indicated torque deviation - Monitor 2      | 4×4 u8         | [0xA2C5](#0xa2c5) | [0xA2C0](#0xa2c0) | raw × 2    | Nm (est.) | 2   | KP       |
| `0xCFFF` | <a name="map-50"></a>Indicated torque reference - Monitor 2               | 8×6 u8         | [0xA2DB](#0xa2db) | [0xA2D4](#0xa2d4) | raw × 2    | Nm (est.) | 2   | KP       |

<a name="folder-147"></a>

### Airflow supervision

| Offset   | Calibration                                                        | Size · storage | X                 | Y                 | Conversion              | Unit   | DP  | Evidence |
| -------- | ------------------------------------------------------------------ | -------------- | ----------------- | ----------------- | ----------------------- | ------ | --- | -------- |
| `0xFA19` | <a name="map-77"></a>Compressor charge contribution for monitoring | 8×8 u8         | [0xF93F](#0xf93f) | [0xF936](#0xf936) | raw × 5.425347222222222 | mg/stk | 2   | KP       |
| `0xFA59` | <a name="map-158"></a>Filtered charge subtraction threshold        | 2×1 u8         | [0xF948](#0xf948) | —                 | raw × 5.425347222222222 | mg/stk | 2   | KP       |
| `0xFA5B` | <a name="map-81"></a>Air charge estimate by throttle angle         | 8×8 u8         | [0xF954](#0xf954) | [0xF94B](#0xf94b) | raw × 5.425347222222222 | mg/stk | 2   | KP       |

<a name="folder-148"></a>

### Torque loss supervision

| Offset   | Calibration                                             | Size · storage | X                 | Y                 | Conversion | Unit | DP  | Evidence |
| -------- | ------------------------------------------------------- | -------------- | ----------------- | ----------------- | ---------- | ---- | --- | -------- |
| `0xFAC6` | <a name="map-79"></a>Torque loss ceiling for monitoring | 5×5 u8         | [0xF97C](#0xf97c) | [0xF976](#0xf976) | raw × -2   | —    | 0   | KP       |

<a name="folder-149"></a>

### Indicated torque estimate

| Offset   | Calibration                                                    | Size · storage | X                 | Y                 | Conversion | Unit      | DP  | Evidence      |
| -------- | -------------------------------------------------------------- | -------------- | ----------------- | ----------------- | ---------- | --------- | --- | ------------- |
| `0xFADF` | <a name="map-78"></a>Indicated torque reference for monitoring | 8×6 u8         | [0xF989](#0xf989) | [0xF982](#0xf982) | raw × 2    | Nm (est.) | 2   | T · `0x3EC88` |

<a name="folder-150"></a>

### Indicated torque supervision

| Offset   | Calibration                                             | Size · storage | X                 | Y                 | Conversion | Unit      | DP  | Evidence      |
| -------- | ------------------------------------------------------- | -------------- | ----------------- | ----------------- | ---------- | --------- | --- | ------------- |
| `0xFAB6` | <a name="map-80"></a>Allowed indicated torque deviation | 4×4 u8         | [0xF971](#0xf971) | [0xF96C](#0xf96c) | raw × 2    | Nm (est.) | 2   | T · `0x3ED2C` |

[Back to systems](#systems) · [Axis register](#axis-register)

## Idle and engine speed

[Idle targets](#folder-95) · [Idle learning](#folder-125) · [Idle feedback](#folder-126) · [Target engine speed](#folder-181) · [Engine speed arbitration](#folder-177) · [Engine speed limiting](#folder-83) · [Overrun fuel control](#folder-93) · [Cylinder cut and restart](#folder-104) · [Engine shutdown](#folder-13) · [Engine state helpers](#folder-85) · [Basic operating conditions](#folder-86) · [Combustion mode logic](#folder-87)

<a name="folder-95"></a>

### Idle targets

| Offset   | Calibration                                               | Size · storage | X                 | Y   | Conversion | Unit | DP  | Evidence |
| -------- | --------------------------------------------------------- | -------------- | ----------------- | --- | ---------- | ---- | --- | -------- |
| `0xD636` | <a name="map-132"></a>Park idle target - Curve A          | 6×1 u16le      | [0x9C54](#0x9c54) | —   | raw        | rpm  | 0   | KP       |
| `0xDB7C` | <a name="map-133"></a>In-gear idle target - Automatic     | 6×1 u16le      | [0x9C54](#0x9c54) | —   | raw        | rpm  | 0   | KP       |
| `0xDB88` | <a name="map-1121"></a>Alternate idle speed target [DB88] | 6×1 u16le      | [0x9C54](#0x9c54) | —   | raw        | rpm  | 0   | KP       |
| `0xE484` | <a name="map-134"></a>Park idle target - Curve B          | 6×1 u16le      | [0x9C54](#0x9c54) | —   | raw        | rpm  | 0   | KP       |

<a name="folder-125"></a>

### Idle learning

| Offset   | Calibration                                             | Storage | Conversion | Unit | DP  | Evidence |
| -------- | ------------------------------------------------------- | ------- | ---------- | ---- | --- | -------- |
| `0x9104` | <a name="map-333"></a>Idle torque error learning filter | u8      | raw        | —    | 0   | KP       |

<a name="folder-126"></a>

### Idle feedback

| Offset   | Calibration                                      | Storage | Conversion | Unit | DP  | Evidence |
| -------- | ------------------------------------------------ | ------- | ---------- | ---- | --- | -------- |
| `0x9518` | <a name="map-761"></a>Engine acceleration filter | u16le   | raw        | —    | 0   | KP       |

<a name="folder-181"></a>

### Target engine speed

| Offset   | Calibration                                             | Storage | Conversion | Unit  | DP  | Evidence |
| -------- | ------------------------------------------------------- | ------- | ---------- | ----- | --- | -------- |
| `0x919F` | <a name="map-368"></a>Engine speed difference filter    | u8      | raw        | —     | 0   | KP       |
| `0x91A0` | <a name="map-369"></a>Speed difference gain             | u8      | raw        | —     | 0   | KP       |
| `0x9A82` | <a name="map-222"></a>Minimum filtered speed difference | s16le   | raw        | rpm/s | 0   | KP       |

<a name="folder-177"></a>

### Engine speed arbitration

| Offset   | Calibration                                                  | Storage | Conversion | Unit | DP  | Evidence      |
| -------- | ------------------------------------------------------------ | ------- | ---------- | ---- | --- | ------------- |
| `0x91AC` | <a name="map-373"></a>Maximum engine speed - Automatic       | u8      | raw × 32   | rpm  | 0   | T · `0x5CCCA` |
| `0x91C1` | <a name="map-384"></a>Maximum engine speed - Manual          | u8      | raw × 32   | rpm  | 0   | T · `0x5CC6C` |
| `0x91C2` | <a name="map-385"></a>Throttle fallback speed limit          | u8      | raw × 32   | rpm  | 0   | T · `0x5CCDA` |
| `0x941F` | <a name="map-246"></a>Minimum road speed with manual gearbox | u8      | raw        | —    | 0   | KP            |

<a name="folder-83"></a>

### Engine speed limiting

| Offset   | Calibration                                                       | Size · storage | X                 | Y   | Conversion | Unit | DP  | Evidence      |
| -------- | ----------------------------------------------------------------- | -------------- | ----------------- | --- | ---------- | ---- | --- | ------------- |
| `0x91A9` | <a name="map-945"></a>Engine speed ceiling 1                      | 1×1 u8         | —                 | —   | raw × 32   | —    | 0   | T · `0x5CC56` |
| `0x91B9` | <a name="map-946"></a>Engine speed ceiling 2                      | 1×1 u8         | —                 | —   | raw × 32   | —    | 0   | T · `0x5CC90` |
| `0x949A` | <a name="map-947"></a>Engine speed cut hysteresis                 | 1×1 u16le      | —                 | —   | raw        | rpm  | 0   | T · `0x74064` |
| `0xADA4` | <a name="map-949"></a>Speed limiter proportional gain - Automatic | 9×1 u8         | [0x9B2D](#0x9b2d) | —   | raw        | raw  | 0   | T · `0x74024` |
| `0xADAD` | <a name="map-951"></a>Speed limiter proportional gain             | 9×1 u8         | [0x9B2D](#0x9b2d) | —   | raw        | raw  | 0   | T · `0x74030` |
| `0xB2C8` | <a name="map-948"></a>Predicted speed rise - Automatic            | 9×1 u8         | [0x9B2D](#0x9b2d) | —   | raw        | raw  | 0   | T · `0x73FD8` |
| `0xB2D1` | <a name="map-952"></a>Predicted speed rise                        | 9×1 u8         | [0x9B2D](#0x9b2d) | —   | raw        | raw  | 0   | T · `0x73FE4` |
| `0xD254` | <a name="map-950"></a>Speed limiter integral gain - Automatic     | 9×1 u16le      | [0x9B2D](#0x9b2d) | —   | raw        | raw  | 0   | T · `0x740A6` |
| `0xD266` | <a name="map-953"></a>Speed limiter integral gain                 | 9×1 u16le      | [0x9B2D](#0x9b2d) | —   | raw        | raw  | 0   | T · `0x740B2` |

<a name="folder-93"></a>

### Overrun fuel control

| Offset   | Calibration                                                              | Size · storage | X                 | Y                 | Conversion | Unit | DP  | Evidence      |
| -------- | ------------------------------------------------------------------------ | -------------- | ----------------- | ----------------- | ---------- | ---- | --- | ------------- |
| `0xB1A8` | <a name="map-7"></a>Overrun speed threshold with A/C request - Automatic | 6×6 u8         | [0x9C5B](#0x9c5b) | [0x9C54](#0x9c54) | raw × 32   | rpm  | 0   | T · `0x3F556` |
| `0xB1CC` | <a name="map-29"></a>Overrun speed threshold with A/C request - Manual   | 6×6 u8         | [0x9C62](#0x9c62) | [0x9C54](#0x9c54) | raw × 32   | rpm  | 0   | T · `0x3F57E` |
| `0xB212` | <a name="map-187"></a>Upper overrun speed hysteresis - Automatic         | 6×1 u8         | [0x9C5B](#0x9c5b) | —                 | raw × 32   | rpm  | 0   | T · `0x3F3A0` |
| `0xB218` | <a name="map-188"></a>Upper overrun speed hysteresis - Manual            | 6×1 u8         | [0x9C62](#0x9c62) | —                 | raw × 32   | rpm  | 0   | T · `0x3F3BA` |
| `0xB21E` | <a name="map-189"></a>Lower overrun speed hysteresis - Automatic         | 6×1 u8         | [0x9C5B](#0x9c5b) | —                 | raw × 32   | rpm  | 0   | T · `0x3F50A` |
| `0xB224` | <a name="map-190"></a>Lower overrun speed hysteresis - Manual            | 6×1 u8         | [0x9C62](#0x9c62) | —                 | raw × 32   | rpm  | 0   | T · `0x3F524` |
| `0xB22A` | <a name="map-191"></a>Initial overrun speed hysteresis - Automatic       | 6×1 u8         | [0x9C5B](#0x9c5b) | —                 | raw × 32   | rpm  | 0   | T · `0x3F20A` |
| `0xB230` | <a name="map-192"></a>Initial overrun speed hysteresis - Manual          | 6×1 u8         | [0x9C62](#0x9c62) | —                 | raw × 32   | rpm  | 0   | T · `0x3F226` |
| `0xB236` | <a name="map-30"></a>Overrun cutoff speed - Automatic                    | 6×6 u8         | [0x9C5B](#0x9c5b) | [0x9C54](#0x9c54) | raw × 32   | rpm  | 0   | T · `0x3F562` |
| `0xB25A` | <a name="map-31"></a>Overrun cutoff speed - Manual                       | 6×6 u8         | [0x9C62](#0x9c62) | [0x9C54](#0x9c54) | raw × 32   | rpm  | 0   | T · `0x3F58A` |

<a name="folder-104"></a>

### Cylinder cut and restart

| Offset   | Calibration                                                           | Storage | Conversion        | Unit   | DP  | Evidence |
| -------- | --------------------------------------------------------------------- | ------- | ----------------- | ------ | --- | -------- |
| `0x9352` | <a name="map-562"></a>Throttle rate ceiling for replacement selection | u8      | raw × 11.71764706 | °TPS/s | 3   | KP       |

<a name="folder-13"></a>

### Engine shutdown

| Offset   | Calibration                                           | Storage | Conversion     | Unit  | DP  | Evidence |
| -------- | ----------------------------------------------------- | ------- | -------------- | ----- | --- | -------- |
| `0x91A1` | <a name="map-370"></a>Engine stop speed threshold     | u8      | raw × 32       | rpm/s | 0   | KP       |
| `0x91F8` | <a name="map-414"></a>Pedal threshold for engine stop | u8      | raw × 0.390625 | %     | 3   | KP       |

<a name="folder-85"></a>

### Engine state helpers

| Offset   | Calibration                                          | Storage | Conversion | Unit | DP  | Evidence |
| -------- | ---------------------------------------------------- | ------- | ---------- | ---- | --- | -------- |
| `0x91B0` | <a name="map-375"></a>Catalyst heating speed ceiling | u8      | raw × 32   | rpm  | 0   | KP       |

<a name="folder-86"></a>

### Basic operating conditions

| Offset   | Calibration                                      | Storage | Conversion     | Unit | DP  | Evidence      |
| -------- | ------------------------------------------------ | ------- | -------------- | ---- | --- | ------------- |
| `0x9211` | <a name="map-437"></a>Full-load pedal hysteresis | u8      | raw × 0.390625 | %    | 3   | T · `0x3F45C` |

<a name="folder-87"></a>

### Combustion mode logic

| Offset   | Calibration                                                         | Storage | Conversion      | Unit | DP  | Evidence |
| -------- | ------------------------------------------------------------------- | ------- | --------------- | ---- | --- | -------- |
| `0x9157` | <a name="map-361"></a>Minimum coolant hysteresis for lean operation | u8      | raw × 0.75      | °C   | 3   | KP       |
| `0x92E1` | <a name="map-522"></a>Minimum coolant temperature - Lean operation  | u8      | raw × 0.75 − 48 | °C   | 3   | KP       |

[Back to systems](#systems) · [Axis register](#axis-register)

## Cruise and speed limits

[Cruise - Gearbox requests](#folder-38) · [Cruise - Speed display](#folder-39) · [Adjustable limiter - Display](#folder-40) · [Cruise - Speed regulation](#folder-41) · [Fixed road speed limit](#folder-42) · [Cruise and limiter torque](#folder-43) · [Adjustable road speed limit](#folder-44)

<a name="folder-38"></a>

### Cruise - Gearbox requests

| Offset   | Calibration                                                              | Storage | Conversion         | Unit | DP  | Evidence |
| -------- | ------------------------------------------------------------------------ | ------- | ------------------ | ---- | --- | -------- |
| `0x9133` | <a name="map-352"></a>Initial cruise pedal multiplier                    | u8      | raw × 0.7843137255 | %    | 3   | KP       |
| `0x9134` | <a name="map-353"></a>Cruise pedal feedforward gain - Automated manual   | u8      | raw × 0.7843137255 | %    | 3   | KP       |
| `0x9135` | <a name="map-354"></a>Cruise pedal feedforward gain                      | u8      | raw × 0.7843137255 | %    | 3   | KP       |
| `0x925E` | <a name="map-456"></a>Cruise gearbox response timeout                    | u8      | raw × 0.02         | s    | 3   | KP       |
| `0x9266` | <a name="map-462"></a>Cruise slope timer for 3 to 2 shift                | u8      | raw × 0.02         | s    | 3   | KP       |
| `0x9268` | <a name="map-463"></a>Cruise slope timer for 5 to 4 shift                | u8      | raw × 0.02         | s    | 3   | KP       |
| `0x926D` | <a name="map-468"></a>Cruise top gear pull exit time                     | u8      | raw × 0.02         | s    | 3   | KP       |
| `0x9271` | <a name="map-472"></a>Cruise minimum gear time - 2 to 1 automated manual | u8      | raw × 0.02         | s    | 3   | KP       |
| `0x9272` | <a name="map-473"></a>Cruise minimum gear time - 2 to 1                  | u8      | raw × 0.02         | s    | 3   | KP       |
| `0x9273` | <a name="map-474"></a>Cruise minimum gear time - 3 to 2                  | u8      | raw × 0.02         | s    | 3   | KP       |
| `0x9274` | <a name="map-475"></a>Cruise minimum gear time - 4 to 3                  | u8      | raw × 0.02         | s    | 3   | KP       |
| `0x9275` | <a name="map-476"></a>Cruise minimum gear time - 5 to 4                  | u8      | raw × 0.02         | s    | 3   | KP       |
| `0x9277` | <a name="map-477"></a>Cruise minimum gear time - 6 to 5 automated manual | u8      | raw × 0.02         | s    | 3   | KP       |
| `0x9278` | <a name="map-478"></a>Cruise downshift hysteresis on deceleration        | u8      | raw × 0.02         | s    | 3   | KP       |
| `0x929A` | <a name="map-486"></a>Cruise maximum rpm time by gear                    | u8      | raw × 0.02         | s    | 3   | KP       |
| `0x97B6` | <a name="map-823"></a>Cruise top gear release time                       | u16le   | raw × 0.02         | s    | 3   | KP       |
| `0x980A` | <a name="map-836"></a>Cruise top gear support during acceleration        | u16le   | raw × 0.02         | s    | 3   | KP       |
| `0x980C` | <a name="map-837"></a>Cruise top gear support during resume              | u16le   | raw × 0.02         | s    | 3   | KP       |

<a name="folder-39"></a>

### Cruise - Speed display

| Offset   | Calibration                                       | Storage | Conversion | Unit | DP  | Evidence |
| -------- | ------------------------------------------------- | ------- | ---------- | ---- | --- | -------- |
| `0x93DE` | <a name="map-669"></a>Cruise display cutoff speed | u8      | raw        | km/h | 0   | KP       |

<a name="folder-40"></a>

### Adjustable limiter - Display

| Offset   | Calibration                                               | Storage | Conversion | Unit     | DP  | Evidence |
| -------- | --------------------------------------------------------- | ------- | ---------- | -------- | --- | -------- |
| `0x9246` | <a name="map-448"></a>Limiter speed display startup delay | u8      | raw × 0.02 | s        | 3   | KP       |
| `0x93D1` | <a name="map-659"></a>Limiter activation speed in mph     | u8      | raw        | mph      | 0   | KP       |
| `0x93D2` | <a name="map-660"></a>Limiter activation speed in km/h    | u8      | raw        | km/h     | 0   | KP       |
| `0x9411` | <a name="map-243"></a>Maximum adjustable speed in km/h    | u8      | raw        | —        | 0   | KP       |
| `0x941E` | <a name="map-245"></a>Minimum adjustable speed in mph     | u8      | raw        | —        | 0   | KP       |
| `0x9425` | <a name="map-687"></a>Minimum adjustable speed in km/h    | u8      | raw        | km/h     | 0   | KP       |
| `0x977A` | <a name="map-801"></a>Limiter buzzer delay                | u16le   | raw × 0.02 | s/(km/h) | 3   | KP       |
| `0x978C` | <a name="map-810"></a>Limiter display fault duration      | u16le   | raw × 0.02 | s        | 3   | KP       |
| `0x9790` | <a name="map-812"></a>Limiter new display high time       | u16le   | raw × 0.02 | s        | 3   | KP       |
| `0x9792` | <a name="map-813"></a>Limiter new display low time        | u16le   | raw × 0.02 | s        | 3   | KP       |
| `0x9794` | <a name="map-814"></a>Limiter display flash duration      | u16le   | raw × 0.02 | s        | 3   | KP       |
| `0x9796` | <a name="map-815"></a>Limiter display plausibility delay  | u16le   | raw × 0.02 | s        | 3   | KP       |
| `0x979A` | <a name="map-817"></a>Limiter road speed display time     | u16le   | raw × 0.02 | s        | 3   | KP       |
| `0x97AE` | <a name="map-821"></a>Limiter flash delay                 | u16le   | raw × 0.02 | s/(km/h) | 3   | KP       |

<a name="folder-41"></a>

### Cruise - Speed regulation

| Offset   | Calibration                                                                | Size · storage | X                 | Y                 | Conversion                        | Unit           | DP  | Evidence |
| -------- | -------------------------------------------------------------------------- | -------------- | ----------------- | ----------------- | --------------------------------- | -------------- | --- | -------- |
| `0x9128` | <a name="map-343"></a>Cruise load gain - Resume automatic                  | 1×1 u8         | —                 | —                 | raw × 0.390625                    | %              | 3   | KP       |
| `0x9129` | <a name="map-344"></a>Cruise load gain - Resume                            | 1×1 u8         | —                 | —                 | raw × 0.390625                    | %              | 3   | KP       |
| `0x912A` | <a name="map-345"></a>Cruise load gain - Reduced resume automatic          | 1×1 u8         | —                 | —                 | raw × 0.390625                    | %              | 3   | KP       |
| `0x912B` | <a name="map-346"></a>Cruise load gain - Reduced resume                    | 1×1 u8         | —                 | —                 | raw × 0.390625                    | %              | 3   | KP       |
| `0x912C` | <a name="map-347"></a>Cruise load gain - Set automatic                     | 1×1 u8         | —                 | —                 | raw × 0.390625                    | %              | 3   | KP       |
| `0x912D` | <a name="map-348"></a>Cruise load gain - Set                               | 1×1 u8         | —                 | —                 | raw × 0.390625                    | %              | 3   | KP       |
| `0x912E` | <a name="map-349"></a>Cruise load gain - Reduced set automatic             | 1×1 u8         | —                 | —                 | raw × 0.390625                    | %              | 3   | KP       |
| `0x912F` | <a name="map-350"></a>Cruise load gain - Reduced set                       | 1×1 u8         | —                 | —                 | raw × 0.390625                    | %              | 3   | KP       |
| `0x9130` | <a name="map-351"></a>Cruise load gain - Tap adjustment                    | 1×1 u8         | —                 | —                 | raw × 0.390625                    | %              | 3   | KP       |
| `0x9141` | <a name="map-358"></a>Cruise uncorrected speed target gain                 | 1×1 u8         | —                 | —                 | raw × 0.0514529148 − 0.6704932736 | %              | 3   | KP       |
| `0x91E4` | <a name="map-399"></a>Cruise tap-down rate - Automatic                     | 1×1 u8         | —                 | —                 | raw × 0.02441411765               | % cruise pedal | 3   | KP       |
| `0x91E5` | <a name="map-400"></a>Cruise tap-down rate                                 | 1×1 u8         | —                 | —                 | raw × 0.02441411765               | % cruise pedal | 3   | KP       |
| `0x91E8` | <a name="map-401"></a>Pedal hysteresis during acceleration override        | 1×1 u8         | —                 | —                 | raw × 0.04896078431               | % cruise pedal | 3   | KP       |
| `0x91EF` | <a name="map-405"></a>Cruise pedal reduction on deceleration - Automatic   | 1×1 u8         | —                 | —                 | raw × 0.09765625                  | % cruise pedal | 3   | KP       |
| `0x91F0` | <a name="map-406"></a>Cruise pedal reduction on deceleration               | 1×1 u8         | —                 | —                 | raw × 0.09765625                  | % cruise pedal | 3   | KP       |
| `0x91F1` | <a name="map-407"></a>Pedal reduction on brake cancellation                | 1×1 u8         | —                 | —                 | raw × 0.09765625                  | % cruise pedal | 3   | KP       |
| `0x91F2` | <a name="map-408"></a>Pedal reduction on cruise cancellation - Automatic   | 1×1 u8         | —                 | —                 | raw × 0.09765625                  | % cruise pedal | 3   | KP       |
| `0x91F3` | <a name="map-409"></a>Pedal reduction on cruise cancellation               | 1×1 u8         | —                 | —                 | raw × 0.09765625                  | % cruise pedal | 3   | KP       |
| `0x91F4` | <a name="map-410"></a>Pedal reduction on resume cancellation - Automatic   | 1×1 u8         | —                 | —                 | raw × 0.09765625                  | % cruise pedal | 3   | KP       |
| `0x91F5` | <a name="map-411"></a>Pedal reduction on resume cancellation               | 1×1 u8         | —                 | —                 | raw × 0.09765625                  | % cruise pedal | 3   | KP       |
| `0x91F6` | <a name="map-412"></a>Cruise pedal reduction while passing                 | 1×1 u8         | —                 | —                 | raw × 0.09765625                  | % cruise pedal | 3   | KP       |
| `0x9202` | <a name="map-422"></a>Cruise overrun release pedal                         | 1×1 u8         | —                 | —                 | raw × 0.04896078431               | % cruise pedal | 3   | KP       |
| `0x9229` | <a name="map-440"></a>Acceleration filter time                             | 1×1 u8         | —                 | —                 | raw × 0.002                       | s              | 3   | KP       |
| `0x923A` | <a name="map-442"></a>Cruise clutch switch delay                           | 1×1 u8         | —                 | —                 | raw × 0.02                        | s              | 3   | KP       |
| `0x925C` | <a name="map-454"></a>Cruise tap-down end delay                            | 1×1 u8         | —                 | —                 | raw × 0.02                        | s              | 3   | KP       |
| `0x9261` | <a name="map-458"></a>Cruise gear change delay                             | 1×1 u8         | —                 | —                 | raw × 0.02                        | s              | 3   | KP       |
| `0x92B1` | <a name="map-496"></a>Wheel slip time                                      | 1×1 u8         | —                 | —                 | raw × 0.02                        | s              | 3   | KP       |
| `0x9342` | <a name="map-555"></a>Maximum tap count                                    | 1×1 u8         | —                 | —                 | raw                               | —              | 0   | KP       |
| `0x9401` | <a name="map-680"></a>High load speed hysteresis                           | 1×1 u8         | —                 | —                 | raw × 0.0625                      | km/h           | 3   | KP       |
| `0x9427` | <a name="map-688"></a>Minimum speed for cruise wheel learning              | 1×1 u8         | —                 | —                 | raw                               | km/h           | 0   | KP       |
| `0x942E` | <a name="map-694"></a>Cruise clutch release speed hysteresis               | 1×1 u8         | —                 | —                 | raw × 0.0625                      | km/h           | 3   | KP       |
| `0x9431` | <a name="map-697"></a>Cruise overrun speed 1 - Automatic                   | 1×1 u8         | —                 | —                 | raw × 0.0625                      | km/h           | 3   | KP       |
| `0x9432` | <a name="map-698"></a>Cruise overrun speed 1                               | 1×1 u8         | —                 | —                 | raw × 0.0625                      | km/h           | 3   | KP       |
| `0x9434` | <a name="map-700"></a>Cruise overrun speed 2 - Automatic                   | 1×1 u8         | —                 | —                 | raw × 0.0625                      | km/h           | 3   | KP       |
| `0x9435` | <a name="map-701"></a>Cruise overrun speed 2                               | 1×1 u8         | —                 | —                 | raw × 0.0625                      | km/h           | 3   | KP       |
| `0x9439` | <a name="map-705"></a>Cruise acceleration ramp hysteresis                  | 1×1 u8         | —                 | —                 | raw × 0.0625                      | km/h           | 3   | KP       |
| `0x943A` | <a name="map-706"></a>Cruise speed ramp step - High acceleration automatic | 1×1 u8         | —                 | —                 | raw × 0.1085070588                | m/s^2          | 3   | KP       |
| `0x943B` | <a name="map-707"></a>Cruise speed ramp step - High acceleration           | 1×1 u8         | —                 | —                 | raw × 0.1085070588                | m/s^2          | 3   | KP       |
| `0x943C` | <a name="map-708"></a>Cruise speed ramp step - Low acceleration automatic  | 1×1 u8         | —                 | —                 | raw × 0.1085070588                | m/s^2          | 3   | KP       |
| `0x943D` | <a name="map-709"></a>Cruise speed ramp step - Low acceleration            | 1×1 u8         | —                 | —                 | raw × 0.1085070588                | m/s^2          | 3   | KP       |
| `0x943E` | <a name="map-710"></a>Cruise speed ramp step - Fast resume automatic       | 1×1 u8         | —                 | —                 | raw × 0.1085070588                | m/s^2          | 3   | KP       |
| `0x943F` | <a name="map-711"></a>Cruise speed ramp step - Fast resume                 | 1×1 u8         | —                 | —                 | raw × 0.1085070588                | m/s^2          | 3   | KP       |
| `0x9440` | <a name="map-712"></a>Cruise speed ramp step - Slow resume automatic       | 1×1 u8         | —                 | —                 | raw × 0.1085070588                | m/s^2          | 3   | KP       |
| `0x9441` | <a name="map-713"></a>Cruise speed ramp step - Slow resume                 | 1×1 u8         | —                 | —                 | raw × 0.1085070588                | m/s^2          | 3   | KP       |
| `0x9442` | <a name="map-714"></a>Cruise speed ramp step - Tap up automatic            | 1×1 u8         | —                 | —                 | raw × 0.1085070588                | m/s^2          | 3   | KP       |
| `0x9443` | <a name="map-715"></a>Cruise speed ramp step - Tap up                      | 1×1 u8         | —                 | —                 | raw × 0.1085070588                | m/s^2          | 3   | KP       |
| `0x9444` | <a name="map-716"></a>Resume speed hysteresis                              | 1×1 u8         | —                 | —                 | raw × 0.0625                      | km/h           | 3   | KP       |
| `0x9445` | <a name="map-717"></a>Cruise resume end hysteresis - Automatic             | 1×1 u8         | —                 | —                 | raw × 0.0625                      | km/h           | 3   | KP       |
| `0x9446` | <a name="map-718"></a>Cruise resume end hysteresis                         | 1×1 u8         | —                 | —                 | raw × 0.0625                      | km/h           | 3   | KP       |
| `0x944B` | <a name="map-721"></a>Slip switching speed                                 | 1×1 u8         | —                 | —                 | raw                               | km/h           | 0   | KP       |
| `0x945B` | <a name="map-737"></a>Cruise filter changeover speed                       | 1×1 u8         | —                 | —                 | raw                               | km/h           | 0   | KP       |
| `0x945C` | <a name="map-738"></a>Cruise acceleration ramp changeover - Automatic      | 1×1 u8         | —                 | —                 | raw                               | km/h           | 0   | KP       |
| `0x945D` | <a name="map-739"></a>Cruise acceleration ramp changeover                  | 1×1 u8         | —                 | —                 | raw                               | km/h           | 0   | KP       |
| `0x945E` | <a name="map-740"></a>Cruise tap-up speed hysteresis - Automatic           | 1×1 u8         | —                 | —                 | raw × 0.0625                      | km/h           | 3   | KP       |
| `0x945F` | <a name="map-741"></a>Cruise tap-up speed hysteresis                       | 1×1 u8         | —                 | —                 | raw × 0.0625                      | km/h           | 3   | KP       |
| `0x9820` | <a name="map-272"></a>Cruise speed filter time - Stage 1                   | 1×1 u16le      | —                 | —                 | raw × 0.001                       | —              | 3   | KP       |
| `0x9822` | <a name="map-273"></a>Cruise speed filter time - Stage 2                   | 1×1 u16le      | —                 | —                 | raw × 0.001                       | —              | 3   | KP       |
| `0x9824` | <a name="map-274"></a>Cruise speed filter time - Stage 3                   | 1×1 u16le      | —                 | —                 | raw × 0.001                       | —              | 3   | KP       |
| `0xAEDC` | <a name="map-19"></a>Cruise gear estimate                                  | 14×1 u8        | [0x9B60](#0x9b60) | —                 | raw                               | raw            | 0   | KP       |
| `0xE560` | <a name="map-89"></a>Cruise pedal feedforward - Automatic                  | 6×6 u16le      | [0x9AE4](#0x9ae4) | [0xA8CC](#0xa8cc) | raw × 0.001525878                 | —              | 5   | KP       |
| `0xE5A8` | <a name="map-90"></a>Cruise pedal feedforward                              | 6×6 u16le      | [0x9AE4](#0x9ae4) | [0xA8CC](#0xa8cc) | raw × 0.001525878                 | —              | 5   | KP       |

<a name="folder-42"></a>

### Fixed road speed limit

| Offset   | Calibration                                                 | Storage | Conversion   | Unit | DP  | Evidence |
| -------- | ----------------------------------------------------------- | ------- | ------------ | ---- | --- | -------- |
| `0x9241` | <a name="map-443"></a>Fixed limiter display duration        | u8      | raw × 0.02   | s    | 3   | KP       |
| `0x9242` | <a name="map-444"></a>Fixed limiter display high time       | u8      | raw × 0.02   | s    | 3   | KP       |
| `0x9243` | <a name="map-445"></a>Fixed limiter display low time        | u8      | raw × 0.02   | s    | 3   | KP       |
| `0x9247` | <a name="map-449"></a>Fixed limiter display wait            | u8      | raw × 0.02   | s    | 3   | KP       |
| `0x92A2` | <a name="map-488"></a>Fixed limiter programming off time    | u8      | raw × 0.02   | s    | 3   | KP       |
| `0x92A3` | <a name="map-489"></a>Fixed limiter programming on time     | u8      | raw × 0.02   | s    | 3   | KP       |
| `0x92A4` | <a name="map-490"></a>Fixed limiter programming interval    | u8      | raw × 0.02   | s    | 3   | KP       |
| `0x93B0` | <a name="map-628"></a>Fixed speed preset 10 in mph          | u8      | raw          | mph  | 0   | KP       |
| `0x93B1` | <a name="map-629"></a>Fixed speed preset 10 in km/h         | u8      | raw          | km/h | 0   | KP       |
| `0x93B2` | <a name="map-630"></a>Fixed speed preset 11 in mph          | u8      | raw          | mph  | 0   | KP       |
| `0x93B3` | <a name="map-631"></a>Fixed speed preset 11 in km/h         | u8      | raw          | km/h | 0   | KP       |
| `0x93B4` | <a name="map-632"></a>Fixed speed preset 12 in mph          | u8      | raw          | mph  | 0   | KP       |
| `0x93B5` | <a name="map-633"></a>Fixed speed preset 12 in km/h         | u8      | raw          | km/h | 0   | KP       |
| `0x93B6` | <a name="map-634"></a>Fixed speed preset 13 in mph          | u8      | raw          | mph  | 0   | KP       |
| `0x93B7` | <a name="map-635"></a>Fixed speed preset 13 in km/h         | u8      | raw          | km/h | 0   | KP       |
| `0x93B8` | <a name="map-636"></a>Fixed speed preset 14 in mph          | u8      | raw          | mph  | 0   | KP       |
| `0x93B9` | <a name="map-637"></a>Fixed speed preset 14 in km/h         | u8      | raw          | km/h | 0   | KP       |
| `0x93BC` | <a name="map-638"></a>Fixed speed preset 2 in mph           | u8      | raw          | mph  | 0   | KP       |
| `0x93BD` | <a name="map-639"></a>Fixed speed preset 2 in km/h          | u8      | raw          | km/h | 0   | KP       |
| `0x93BF` | <a name="map-641"></a>Fixed speed preset 3 in mph           | u8      | raw          | mph  | 0   | KP       |
| `0x93C0` | <a name="map-642"></a>Fixed speed preset 3 in km/h          | u8      | raw          | km/h | 0   | KP       |
| `0x93C2` | <a name="map-644"></a>Fixed speed preset 4 in mph           | u8      | raw          | mph  | 0   | KP       |
| `0x93C3` | <a name="map-645"></a>Fixed speed preset 4 in km/h          | u8      | raw          | km/h | 0   | KP       |
| `0x93C4` | <a name="map-646"></a>Fixed speed preset 5 in mph           | u8      | raw          | mph  | 0   | KP       |
| `0x93C5` | <a name="map-647"></a>Fixed speed preset 5 in km/h          | u8      | raw          | km/h | 0   | KP       |
| `0x93C6` | <a name="map-648"></a>Fixed speed preset 6 in mph           | u8      | raw          | mph  | 0   | KP       |
| `0x93C7` | <a name="map-649"></a>Fixed speed preset 6 in km/h          | u8      | raw          | km/h | 0   | KP       |
| `0x93C8` | <a name="map-650"></a>Fixed speed preset 7 in mph           | u8      | raw          | mph  | 0   | KP       |
| `0x93C9` | <a name="map-651"></a>Fixed speed preset 7 in km/h          | u8      | raw          | km/h | 0   | KP       |
| `0x93CA` | <a name="map-652"></a>Fixed speed preset 8 in mph           | u8      | raw          | mph  | 0   | KP       |
| `0x93CB` | <a name="map-653"></a>Fixed speed preset 8 in km/h          | u8      | raw          | km/h | 0   | KP       |
| `0x93CC` | <a name="map-654"></a>Fixed speed preset 9 in mph           | u8      | raw          | mph  | 0   | KP       |
| `0x93CD` | <a name="map-655"></a>Fixed speed preset 9 in km/h          | u8      | raw          | km/h | 0   | KP       |
| `0x93DB` | <a name="map-668"></a>Electronic speed control threshold 1  | u8      | raw × 0.0625 | km/h | 3   | KP       |
| `0x93E4` | <a name="map-670"></a>Fixed limiter display threshold       | u8      | raw × 0.0625 | km/h | 3   | KP       |
| `0x93FF` | <a name="map-678"></a>Fixed limiter kickdown release speed  | u8      | raw × 0.0625 | km/h | 3   | KP       |
| `0x940A` | <a name="map-235"></a>Fixed speed cap ceiling               | u8      | raw          | —    | 0   | KP       |
| `0x940C` | <a name="map-236"></a>Maximum fixed speed in mph            | u8      | raw          | —    | 0   | KP       |
| `0x940D` | <a name="map-237"></a>Maximum adjustable speed in mph       | u8      | raw          | —    | 0   | KP       |
| `0x940E` | <a name="map-238"></a>Maximum fixed speed in km/h           | u8      | raw          | —    | 0   | KP       |
| `0x941D` | <a name="map-244"></a>Minimum fixed speed in mph            | u8      | raw          | —    | 0   | KP       |
| `0x9421` | <a name="map-685"></a>Minimum fixed speed in km/h           | u8      | raw          | km/h | 0   | KP       |
| `0x9452` | <a name="map-728"></a>Fixed limiter step in mph             | u8      | raw          | mph  | 0   | KP       |
| `0x9455` | <a name="map-731"></a>Fixed limiter step in km/h            | u8      | raw          | km/h | 0   | KP       |
| `0x978E` | <a name="map-811"></a>Fixed limiter kickdown display time   | u16le   | raw × 0.02   | s    | 3   | KP       |
| `0x9798` | <a name="map-816"></a>Fixed limiter display toggle interval | u16le   | raw × 0.02   | s    | 3   | KP       |
| `0x97F2` | <a name="map-831"></a>Fixed limiter programming beep time   | u16le   | raw × 0.02   | s    | 3   | KP       |

<a name="folder-43"></a>

### Cruise and limiter torque

| Offset   | Calibration                                               | Size · storage | X                 | Y                 | Conversion                          | Unit            | DP  | Evidence |
| -------- | --------------------------------------------------------- | -------------- | ----------------- | ----------------- | ----------------------------------- | --------------- | --- | -------- |
| `0x90EF` | <a name="map-327"></a>Speed limiter CAN torque hysteresis | 1×1 u8         | —                 | —                 | raw × 0.25                          | Nm              | 3   | KP       |
| `0x9208` | <a name="map-428"></a>Limiter pedal reduction during slip | 1×1 u8         | —                 | —                 | raw × 0.04882823622 − 0.00000023622 | % limiter pedal | 3   | KP       |
| `0x9209` | <a name="map-429"></a>Limiter pedal increase during slip  | 1×1 u8         | —                 | —                 | raw × 0.04882823622 − 0.00000023622 | % limiter pedal | 3   | KP       |
| `0x920A` | <a name="map-430"></a>Limiter slip pedal at kickdown      | 1×1 u8         | —                 | —                 | raw × 0.04882823622 − 0.00000023622 | % limiter pedal | 3   | KP       |
| `0x92B2` | <a name="map-497"></a>Limiter slip activation delay       | 1×1 u8         | —                 | —                 | raw × 0.01                          | s               | 3   | KP       |
| `0x9449` | <a name="map-719"></a>Limiter slip release speed          | 1×1 u8         | —                 | —                 | raw × 0.0625                        | km/h            | 3   | KP       |
| `0x944A` | <a name="map-720"></a>Limiter slip entry speed            | 1×1 u8         | —                 | —                 | raw × 0.0625                        | km/h            | 3   | KP       |
| `0x9594` | <a name="map-770"></a>Initial limiter torque factor       | 1×1 u16le      | —                 | —                 | raw                                 | —               | 0   | KP       |
| `0xC35D` | <a name="map-42"></a>Pedal demand and speed - Manual      | 8×8 u8         | [0xA884](#0xa884) | [0xA69C](#0xa69c) | raw × 0.390625                      | %               | 2   | KP       |
| `0xC39D` | <a name="map-72"></a>Pedal demand and speed - Automatic   | 8×8 u8         | [0xA884](#0xa884) | [0xA69C](#0xa69c) | raw × 0.390625                      | %               | 2   | KP       |
| `0xF5F6` | <a name="map-66"></a>Cruise torque stabilization gain     | 10×8 u16le     | [0xAC3C](#0xac3c) | [0xA69C](#0xa69c) | raw × 0.001526                      | % cruise pedal  | 5   | KP       |

<a name="folder-44"></a>

### Adjustable road speed limit

| Offset   | Calibration                                                         | Storage | Conversion                            | Unit               | DP  | Evidence |
| -------- | ------------------------------------------------------------------- | ------- | ------------------------------------- | ------------------ | --- | -------- |
| `0x911A` | <a name="map-337"></a>Limiter acceleration pull factor              | u8      | raw                                   | —                  | 0   | KP       |
| `0x9120` | <a name="map-340"></a>Limiter brake cancellation gear factor        | u8      | raw                                   | —                  | 0   | KP       |
| `0x9122` | <a name="map-342"></a>Limiter kickdown gain                         | u8      | raw                                   | —                  | 0   | KP       |
| `0x9136` | <a name="map-355"></a>Limiter ramp gain - Manual                    | u8      | raw                                   | —                  | 0   | KP       |
| `0x9140` | <a name="map-357"></a>Limiter speed adaptation gain                 | u8      | raw × 0.015625                        | % / % cruise pedal | 3   | KP       |
| `0x91A2` | <a name="map-371"></a>Limiter rapid cancellation speed by gear      | u8      | raw × 32                              | rpm                | 0   | KP       |
| `0x91A3` | <a name="map-372"></a>Limiter selector cancellation speed by gear   | u8      | raw × 32                              | rpm                | 0   | KP       |
| `0x91E9` | <a name="map-402"></a>Speed limiter pedal rise rate                 | u8      | raw × 0.3906250988 − 0.0000001976     | % limiter pedal    | 3   | KP       |
| `0x91F9` | <a name="map-415"></a>Limiter pedal ramp after fault                | u8      | raw × 0.09765625                      | % limiter pedal    | 3   | KP       |
| `0x91FB` | <a name="map-417"></a>Limiter pedal hysteresis                      | u8      | raw × 0.09765625                      | % limiter pedal    | 3   | KP       |
| `0x91FE` | <a name="map-419"></a>Minimum pedal to initialize speed limiting    | u8      | raw × 0.003051756863                  | % limiter pedal    | 3   | KP       |
| `0x9200` | <a name="map-420"></a>Limiter pull pedal threshold 1                | u8      | raw × 0.09765625                      | % limiter pedal    | 3   | KP       |
| `0x9201` | <a name="map-421"></a>Limiter overrun pedal threshold 2             | u8      | raw × 0.09765625                      | % limiter pedal    | 3   | KP       |
| `0x9203` | <a name="map-423"></a>Limiter overrun release pedal                 | u8      | raw × 0.001525878898 + 0.000000001102 | % limiter pedal    | 3   | KP       |
| `0x9204` | <a name="map-424"></a>Limiter shift pedal during overrun            | u8      | raw × 0.09765625                      | % limiter pedal    | 3   | KP       |
| `0x920C` | <a name="map-432"></a>Limiter pedal gradient by speed               | u8      | raw × 0.3906250988 − 0.0000001976     | % limiter pedal    | 3   | KP       |
| `0x9244` | <a name="map-446"></a>Limiter display delay at start                | u8      | raw × 0.02                            | s                  | 3   | KP       |
| `0x9245` | <a name="map-447"></a>Limiter display update delay                  | u8      | raw × 0.02                            | s                  | 3   | KP       |
| `0x925F` | <a name="map-457"></a>Limiter end-of-shift delay                    | u8      | raw × 0.02                            | s                  | 3   | KP       |
| `0x9262` | <a name="map-459"></a>Limiter gear change delay                     | u8      | raw × 0.02                            | s                  | 3   | KP       |
| `0x9263` | <a name="map-460"></a>Limiter top gear time - Stage 1               | u8      | raw × 0.02                            | s                  | 3   | KP       |
| `0x9265` | <a name="map-461"></a>Limiter top gear time - Stage 2               | u8      | raw × 0.02                            | s                  | 3   | KP       |
| `0x9269` | <a name="map-464"></a>Limiter top gear time - Brake cancel          | u8      | raw × 0.02                            | s                  | 3   | KP       |
| `0x926A` | <a name="map-465"></a>Limiter top gear time - Hold                  | u8      | raw × 0.02                            | s                  | 3   | KP       |
| `0x926B` | <a name="map-466"></a>Limiter top gear time - Increase              | u8      | raw × 0.02                            | s                  | 3   | KP       |
| `0x926C` | <a name="map-467"></a>Limiter top gear time - Switch off            | u8      | raw × 0.02                            | s                  | 3   | KP       |
| `0x926E` | <a name="map-469"></a>Limiter top gear time - Selector release      | u8      | raw × 0.02                            | s                  | 3   | KP       |
| `0x926F` | <a name="map-470"></a>Limiter top gear time - Full release          | u8      | raw × 0.02                            | s                  | 3   | KP       |
| `0x9270` | <a name="map-471"></a>Limiter top gear time - Downshift wait        | u8      | raw × 0.02                            | s                  | 3   | KP       |
| `0x929B` | <a name="map-487"></a>Limiter maximum rpm time by gear              | u8      | raw × 0.02                            | s                  | 3   | KP       |
| `0x92A8` | <a name="map-492"></a>Limiter scan interval 1                       | u8      | raw × 0.02                            | s                  | 3   | KP       |
| `0x92A9` | <a name="map-493"></a>Limiter scan interval 3                       | u8      | raw × 0.02                            | s                  | 3   | KP       |
| `0x92AA` | <a name="map-494"></a>Limiter downshift end delay                   | u8      | raw × 0.02                            | s                  | 3   | KP       |
| `0x92AB` | <a name="map-495"></a>Limiter follow-up downshift delay             | u8      | raw × 0.02                            | s                  | 3   | KP       |
| `0x92C1` | <a name="map-506"></a>Limiter speed transition time                 | u8      | raw × 0.02                            | s                  | 3   | KP       |
| `0x92C2` | <a name="map-507"></a>Limiter acceleration to speed transition time | u8      | raw × 0.02                            | s                  | 3   | KP       |
| `0x93BE` | <a name="map-640"></a>Limiter downshift 2 speed point 2             | u8      | raw × 0.125                           | km/h               | 3   | KP       |
| `0x93C1` | <a name="map-643"></a>Limiter downshift 2 speed point 3             | u8      | raw × 0.125                           | km/h               | 3   | KP       |
| `0x93D4` | <a name="map-661"></a>Limiter speed adaptation cutoff               | u8      | raw × 0.03125                         | km/h               | 3   | KP       |
| `0x93D5` | <a name="map-662"></a>Limiter load adaptation rate threshold        | u8      | raw × 0.00390625098                   | km/h               | 3   | KP       |
| `0x93EB` | <a name="map-671"></a>Limiter support enable speed                  | u8      | raw × 0.125                           | km/h               | 3   | KP       |
| `0x9400` | <a name="map-679"></a>Adjustable limiter kickdown speed             | u8      | raw                                   | km/h               | 0   | KP       |
| `0x9403` | <a name="map-682"></a>Maximum speed for limiter support             | u8      | raw                                   | km/h               | 0   | KP       |
| `0x9406` | <a name="map-683"></a>Limiter maximum speed error hysteresis        | u8      | raw × 0.0625                          | km/h               | 3   | KP       |
| `0x9428` | <a name="map-689"></a>Limiter speed monitoring - Drop 1             | u8      | raw × 0.125                           | km/h               | 3   | KP       |
| `0x9429` | <a name="map-690"></a>Limiter speed monitoring - Drop 2             | u8      | raw × 0.125                           | km/h               | 3   | KP       |
| `0x942A` | <a name="map-691"></a>Limiter speed monitoring - Drop 3             | u8      | raw × 0.125                           | km/h               | 3   | KP       |
| `0x942B` | <a name="map-692"></a>Limiter speed monitoring - End                | u8      | raw × 0.125                           | km/h               | 3   | KP       |
| `0x942C` | <a name="map-693"></a>Limiter speed monitoring - Start              | u8      | raw × 0.125                           | km/h               | 3   | KP       |
| `0x942F` | <a name="map-695"></a>Limiter speed for proportional load reduction | u8      | raw × 0.0625                          | km/h               | 3   | KP       |
| `0x9430` | <a name="map-696"></a>Limiter pull speed 2                          | u8      | raw × 0.125                           | km/h               | 3   | KP       |
| `0x9433` | <a name="map-699"></a>Limiter overrun speed 1                       | u8      | raw × 0.0625                          | km/h               | 3   | KP       |
| `0x9436` | <a name="map-702"></a>Limiter overrun speed 2                       | u8      | raw × 0.0625                          | km/h               | 3   | KP       |
| `0x9437` | <a name="map-703"></a>Limiter overrun speed 3                       | u8      | raw × 0.0625                          | km/h               | 3   | KP       |
| `0x944D` | <a name="map-723"></a>Limiter starting speed 1                      | u8      | raw                                   | km/h               | 0   | KP       |
| `0x944E` | <a name="map-724"></a>High limiter step in mph                      | u8      | raw                                   | mph                | 0   | KP       |
| `0x944F` | <a name="map-725"></a>High limiter step in km/h                     | u8      | raw                                   | km/h               | 0   | KP       |
| `0x9450` | <a name="map-726"></a>Low limiter step in mph                       | u8      | raw                                   | mph                | 0   | KP       |
| `0x9451` | <a name="map-727"></a>Low limiter step in km/h                      | u8      | raw                                   | km/h               | 0   | KP       |
| `0x9453` | <a name="map-729"></a>Limiter activation step in mph                | u8      | raw                                   | mph                | 0   | KP       |
| `0x9454` | <a name="map-730"></a>Limiter activation step in km/h               | u8      | raw                                   | km/h               | 0   | KP       |
| `0x9456` | <a name="map-732"></a>Stop limiter step in mph                      | u8      | raw                                   | mph                | 0   | KP       |
| `0x9457` | <a name="map-733"></a>Stop limiter step in km/h                     | u8      | raw                                   | km/h               | 0   | KP       |
| `0x9458` | <a name="map-734"></a>Switching limiter step in mph                 | u8      | raw                                   | mph                | 0   | KP       |
| `0x9459` | <a name="map-735"></a>Switching limiter step in km/h                | u8      | raw                                   | km/h               | 0   | KP       |
| `0x9460` | <a name="map-742"></a>Limiter changeover from acceleration to speed | u8      | raw × 0.0625                          | km/h               | 3   | KP       |
| `0x958A` | <a name="map-765"></a>Limiter pedal end slope gain                  | u16le   | raw                                   | —                  | 0   | KP       |
| `0x958C` | <a name="map-766"></a>Limiter pedal gain at downshift 1             | u16le   | raw × 0.001525878906                  | % limiter pedal    | 3   | KP       |
| `0x958E` | <a name="map-767"></a>Limiter pedal gain at downshift 2             | u16le   | raw × 0.001525878906                  | % limiter pedal    | 3   | KP       |
| `0x97F4` | <a name="map-832"></a>Limiter overrun delay 1                       | u16le   | raw × 0.02                            | s                  | 3   | KP       |
| `0x97F6` | <a name="map-833"></a>Limiter overrun delay 2                       | u16le   | raw × 0.02                            | s                  | 3   | KP       |
| `0x97F8` | <a name="map-834"></a>Limiter overrun delay 3                       | u16le   | raw × 0.02                            | s                  | 3   | KP       |
| `0x9828` | <a name="map-275"></a>Limiter speed drop monitoring time - Stage 1  | u16le   | raw × 0.02                            | —                  | 2   | KP       |
| `0x982A` | <a name="map-276"></a>Limiter speed drop monitoring time - Stage 2  | u16le   | raw × 0.02                            | —                  | 2   | KP       |
| `0x982C` | <a name="map-277"></a>Limiter speed drop monitoring time - Stage 3  | u16le   | raw × 0.02                            | —                  | 2   | KP       |

[Back to systems](#systems) · [Axis register](#axis-register)

## Exhaust and catalyst

[Exhaust temperature estimate](#folder-120) · [Exhaust state](#folder-178) · [Exhaust flap operation](#folder-15) · [Catalyst - Rear oxygen signal](#folder-30) · [Catalyst - Mixture test](#folder-31) · [Catalyst - Test conditions](#folder-32) · [Catalyst - Stability criteria](#folder-33) · [Oxygen sensor - Front cycle time](#folder-34) · [Oxygen sensor - Front transitions](#folder-35) · [Catalyst - Rear sensor scoring](#folder-36) · [NOx trap support](#folder-116) · [Sulfur removal cycle](#folder-117) · [Sulfur removal heat request](#folder-118) · [NOx trap core temperature](#folder-119)

<a name="folder-120"></a>

### Exhaust temperature estimate

| Offset   | Calibration                                                            | Storage | Conversion | Unit | DP  | Evidence |
| -------- | ---------------------------------------------------------------------- | ------- | ---------- | ---- | --- | -------- |
| `0x9121` | <a name="map-341"></a>Secondary air temperature and flow integral gain | u8      | raw        | —    | 0   | KP       |

<a name="folder-178"></a>

### Exhaust state

| Offset   | Calibration                                           | Storage | Conversion | Unit | DP  | Evidence |
| -------- | ----------------------------------------------------- | ------- | ---------- | ---- | --- | -------- |
| `0x9580` | <a name="map-764"></a>EGR exhaust pressure multiplier | u16le   | raw        | —    | 0   | KP       |

<a name="folder-15"></a>

### Exhaust flap operation

| Offset   | Calibration                                                     | Storage | Conversion      | Unit | DP  | Evidence |
| -------- | --------------------------------------------------------------- | ------- | --------------- | ---- | --- | -------- |
| `0x92DC` | <a name="map-518"></a>Coolant ceiling for exhaust valve closure | u8      | raw × 0.75 − 48 | °C   | 3   | KP       |

<a name="folder-30"></a>

### Catalyst - Rear oxygen signal

| Offset     | Calibration                                                                | Size · storage | X                 | Y                 | Conversion     | Unit  | DP  | Evidence      |
| ---------- | -------------------------------------------------------------------------- | -------------- | ----------------- | ----------------- | -------------- | ----- | --- | ------------- |
| `0x90F3`   | <a name="map-997"></a>09 CAT early pass ratio ceiling [90F3]               | 1×1 u8         | —                 | —                 | raw × 0.015625 | x     | 4   | C · `0x45A40` |
| `0x90F4` ★ | <a name="map-998"></a>10 CAT failure ratio threshold - Mode 06 [90F4]      | 1×1 u8         | —                 | —                 | raw × 0.015625 | x     | 4   | C · `0x45A58` |
| `0x921B`   | <a name="map-999"></a>11 CAT completed evaluation count gate [921B]        | 1×1 u8         | —                 | —                 | raw            | count | 0   | C · `0x45B44` |
| `0x9222`   | <a name="map-1000"></a>12 CAT companion test count gate [9222]             | 1×1 u8         | —                 | —                 | raw            | count | 0   | C · `0x45B62` |
| `0x974C`   | <a name="map-996"></a>08 CAT final decision count boundary [974C]          | 1×1 u16le      | —                 | —                 | raw            | count | 0   | C · `0x45A34` |
| `0x974E`   | <a name="map-995"></a>07 CAT early decision count boundary [974E]          | 1×1 u16le      | —                 | —                 | raw            | count | 0   | C · `0x45A3A` |
| `0x993C` ★ | <a name="map-993"></a>05 CAT B1S2 peak deviation check [993C]              | 1×1 u16le      | —                 | —                 | raw × 5        | mV    | 0   | C · `0x459A0` |
| `0x993E` ★ | <a name="map-994"></a>06 CAT B1S2 mean voltage change limit [993E]         | 1×1 u16le      | —                 | —                 | raw × 5        | mV    | 0   | C · `0x459C0` |
| `0x9940` ★ | <a name="map-992"></a>04 CAT B1S2 mean voltage upper bound [9940]          | 1×1 u16le      | —                 | —                 | raw × 5        | mV    | 0   | C · `0x45996` |
| `0x9942` ★ | <a name="map-991"></a>03 CAT B1S2 mean voltage lower bound [9942]          | 1×1 u16le      | —                 | —                 | raw × 5        | mV    | 0   | C · `0x45990` |
| `0xF4BA`   | <a name="map-990"></a>02 CAT B1S2 deviation reference - 16h.3 set [F4BA]   | 6×6 u16le      | [0xA169](#0xa169) | [0xA162](#0xa162) | raw × 5        | mV    | 0   | T · `0x459F4` |
| `0xF502`   | <a name="map-989"></a>01 CAT B1S2 deviation reference - 16h.3 clear [F502] | 6×6 u16le      | [0xA169](#0xa169) | [0xA162](#0xa162) | raw × 5        | mV    | 0   | T · `0x459E8` |

<a name="folder-31"></a>

### Catalyst - Mixture test

| Offset     | Calibration                                                              | Size · storage | X                 | Y                 | Conversion       | Unit  | DP  | Evidence      |
| ---------- | ------------------------------------------------------------------------ | -------------- | ----------------- | ----------------- | ---------------- | ----- | --- | ------------- |
| `0x911C`   | <a name="map-1040"></a>52 CAT test rear trim multiplier [911C]           | 1×1 u8         | —                 | —                 | raw × 0.00390625 | x     | 4   | C · `0x44AAC` |
| `0x9138`   | <a name="map-1038"></a>50 CAT test lambda delay multiplier [9138]        | 1×1 u8         | —                 | —                 | raw × 0.00390625 | x     | 4   | C · `0x59874` |
| `0x9173` ★ | <a name="map-1036"></a>48 CAT test lambda integral gain [9173]           | 1×1 u8         | —                 | —                 | raw              | raw   | 0   | C · `0x59868` |
| `0x9177` ★ | <a name="map-1037"></a>49 CAT test lambda proportional gain [9177]       | 1×1 u8         | —                 | —                 | raw              | raw   | 0   | C · `0x59860` |
| `0x93AA`   | <a name="map-1035"></a>47 CAT special mode period index threshold [93AA] | 1×1 u8         | —                 | —                 | raw              | raw   | 0   | C · `0x45830` |
| `0x946B`   | <a name="map-1033"></a>45 CAT special lambda mode permission [946B]      | 1×1 u8         | —                 | —                 | raw              | flag  | 0   | C · `0x45818` |
| `0x9744`   | <a name="map-1034"></a>46 CAT special mode period count gate [9744]      | 1×1 u16le      | —                 | —                 | raw              | count | 0   | C · `0x45826` |
| `0xE9FC` ★ | <a name="map-1039"></a>51 CAT test additional lambda delay [E9FC]        | 6×6 u16le      | [0xA169](#0xa169) | [0xA162](#0xa162) | raw              | raw   | 0   | C · `0x59B10` |

<a name="folder-32"></a>

### Catalyst - Test conditions

| Offset     | Calibration                                                             | Size · storage | X                 | Y   | Conversion                                   | Unit   | DP  | Evidence      |
| ---------- | ----------------------------------------------------------------------- | -------------- | ----------------- | --- | -------------------------------------------- | ------ | --- | ------------- |
| `0x91AF`   | <a name="map-1011"></a>23 CAT engine speed upper bound [91AF]           | 1×1 u8         | —                 | —   | raw × 32                                     | rpm    | 0   | C · `0x456F2` |
| `0x92E0` ★ | <a name="map-1012"></a>24 CAT coolant temperature lower bound [92E0]    | 1×1 u8         | —                 | —   | raw × 0.75 − 48                              | degC   | 2   | C · `0x4573A` |
| `0x9309`   | <a name="map-1018"></a>30 CAT temperature window hysteresis [9309]      | 1×1 u8         | —                 | —   | raw × 3.9961526939026504                     | degC   | 2   | C · `0x45794` |
| `0x930A`   | <a name="map-1017"></a>29 CAT temperature upper code - exclusive [930A] | 1×1 u8         | —                 | —   | raw × 3.9961526939026504 − 32.99947966761798 | degC   | 2   | C · `0x4577A` |
| `0x930B`   | <a name="map-1016"></a>28 CAT temperature lower code - exclusive [930B] | 1×1 u8         | —                 | —   | raw × 3.9961526939026504 − 32.99947966761798 | degC   | 2   | C · `0x4574E` |
| `0x9404` ★ | <a name="map-1004"></a>16 CAT A maximum road speed [9404]               | 1×1 u8         | —                 | —   | raw                                          | km/h   | 0   | C · `0x457D2` |
| `0x940B`   | <a name="map-1009"></a>21 CAT B maximum road speed [940B]               | 1×1 u8         | —                 | —   | raw                                          | km/h   | 0   | C · `0x45882` |
| `0x9414`   | <a name="map-1003"></a>15 CAT A minimum road speed [9414]               | 1×1 u8         | —                 | —   | raw                                          | km/h   | 0   | C · `0x457CC` |
| `0x941C`   | <a name="map-1008"></a>20 CAT B minimum road speed [941C]               | 1×1 u8         | —                 | —   | raw                                          | km/h   | 0   | C · `0x4587C` |
| `0x946C`   | <a name="map-1015"></a>27 CAT E466 operating state selector [946C]      | 1×1 u8         | —                 | —   | raw                                          | code   | 0   | C · `0x45706` |
| `0x94BE`   | <a name="map-1013"></a>25 CAT ambient pressure lower bound [94BE]       | 1×1 u16le      | —                 | —   | raw                                          | raw    | 0   | C · `0x456FE` |
| `0x94F8`   | <a name="map-1005"></a>17 CAT A E472 gate when 45h.1 set [94F8]         | 1×1 u16le      | —                 | —   | raw                                          | raw    | 0   | C · `0x4580E` |
| `0x94FC` ★ | <a name="map-1010"></a>22 CAT B E472 gate when 45h.1 set [94FC]         | 1×1 u16le      | —                 | —   | raw                                          | raw    | 0   | C · `0x458B2` |
| `0x9762`   | <a name="map-1014"></a>26 CAT A post-start lockout - E0F8 [9762]        | 1×1 u16le      | —                 | —   | raw × 0.1                                    | s      | 1   | C · `0x45800` |
| `0x977C` ★ | <a name="map-1019"></a>31 CAT warm qualification counter limit [977C]   | 1×1 u16le      | —                 | —   | raw                                          | ticks  | 0   | C · `0x45758` |
| `0xE0F0`   | <a name="map-1002"></a>14 CAT A upper load threshold [E0F0]             | 6×1 u16le      | [0xA03A](#0xa03a) | —   | raw × 0.021192762586805556                   | mg/stk | 2   | T · `0x457E6` |
| `0xE0FC`   | <a name="map-1001"></a>13 CAT A lower load threshold [E0FC]             | 6×1 u16le      | [0xA03A](#0xa03a) | —   | raw × 0.021192762586805556                   | mg/stk | 2   | T · `0x457D8` |
| `0xE120`   | <a name="map-1007"></a>19 CAT B upper load threshold [E120]             | 6×1 u16le      | [0xA03A](#0xa03a) | —   | raw × 0.021192762586805556                   | mg/stk | 2   | T · `0x45896` |
| `0xE12C`   | <a name="map-1006"></a>18 CAT B lower load threshold [E12C]             | 6×1 u16le      | [0xA03A](#0xa03a) | —   | raw × 0.021192762586805556                   | mg/stk | 2   | T · `0x45888` |
| `0xED0C`   | <a name="map-1020"></a>32 CAT diagnostic temperature encoding [ED0C]    | 2×1 u16le      | [0xAABC](#0xaabc) | —   | raw                                          | raw    | 0   | T · `0x3FFF2` |

<a name="folder-33"></a>

### Catalyst - Stability criteria

| Offset     | Calibration                                                           | Size · storage | X                 | Y   | Conversion                 | Unit   | DP  | Evidence      |
| ---------- | --------------------------------------------------------------------- | -------------- | ----------------- | --- | -------------------------- | ------ | --- | ------------- |
| `0x91BD` ★ | <a name="map-1021"></a>33 CAT stability check speed ceiling [91BD]    | 1×1 u8         | —                 | —   | raw × 32                   | rpm    | 0   | C · `0x45560` |
| `0x934D`   | <a name="map-1032"></a>44 CAT E1C0 decay step [934D]                  | 1×1 u8         | —                 | —   | raw                        | raw    | 0   | C · `0x4567E` |
| `0x9350` ★ | <a name="map-1031"></a>43 CAT E1C0 decay count interval [9350]        | 1×1 u8         | —                 | —   | raw                        | count  | 0   | C · `0x45672` |
| `0x961E` ★ | <a name="map-1023"></a>35 CAT air charge filter [961E]                | 1×1 u16le      | —                 | —   | raw × 0.0000152587890625   | x      | 5   | C · `0x4558C` |
| `0x962E`   | <a name="map-1025"></a>37 CAT air charge deviation limit [962E]       | 1×1 u16le      | —                 | —   | raw × 0.021192762586805556 | mg/stk | 2   | C · `0x455F4` |
| `0x964C`   | <a name="map-1028"></a>40 CAT integrated airflow count gate [964C]    | 1×1 u16le      | —                 | —   | raw                        | raw    | 0   | C · `0x45620` |
| `0x96AE` ★ | <a name="map-1022"></a>34 CAT engine speed filter [96AE]              | 1×1 u16le      | —                 | —   | raw × 0.0000152587890625   | x      | 5   | C · `0x45578` |
| `0x96BC` ★ | <a name="map-1024"></a>36 CAT engine speed deviation limit [96BC]     | 1×1 u16le      | —                 | —   | raw                        | rpm    | 0   | C · `0x455D4` |
| `0x9748`   | <a name="map-1026"></a>38 CAT CEA5 lookup input count gate [9748]     | 1×1 u16le      | —                 | —   | raw                        | count  | 0   | C · `0x4559C` |
| `0x989C` ★ | <a name="map-1030"></a>42 CAT E1C0 exit threshold - bypassed [989C]   | 1×1 u16le      | —                 | —   | raw                        | raw    | 0   | C · `0x45652` |
| `0x989E` ★ | <a name="map-1029"></a>41 CAT E1C0 entry threshold - bypassed [989E]  | 1×1 u16le      | —                 | —   | raw                        | raw    | 0   | C · `0x4564E` |
| `0xE080`   | <a name="map-1027"></a>39 CAT lambda stability deviation limit [E080] | 4×1 u16le      | [0x9FD2](#0x9fd2) | —   | raw                        | raw    | 0   | C · `0x455BC` |

<a name="folder-34"></a>

### Oxygen sensor - Front cycle time

| Offset   | Calibration                                                            | Size · storage | X                 | Y                 | Conversion | Unit  | DP  | Evidence      |
| -------- | ---------------------------------------------------------------------- | -------------- | ----------------- | ----------------- | ---------- | ----- | --- | ------------- |
| `0x9139` | <a name="map-1043"></a>55 B1S1 period delay compensation weight [9139] | 1×1 u8         | —                 | —                 | raw        | raw   | 0   | C · `0x46038` |
| `0x93A8` | <a name="map-1045"></a>57 B1S1 CEA6 period index upper bound [93A8]    | 1×1 u8         | —                 | —                 | raw        | raw   | 0   | C · `0x45F7E` |
| `0x93A9` | <a name="map-1046"></a>58 B1S1 CEA7 period index upper bound [93A9]    | 1×1 u8         | —                 | —                 | raw        | raw   | 0   | C · `0x45F74` |
| `0x9746` | <a name="map-1044"></a>56 B1S1 period evaluation count gate [9746]     | 1×1 u16le      | —                 | —                 | raw        | count | 0   | C · `0x45F5C` |
| `0x99D7` | <a name="map-1047"></a>59 B1S1 period asymmetry upper bound [99D7]     | 1×1 u8         | —                 | —                 | raw        | raw   | 0   | C · `0x45F84` |
| `0x99D8` | <a name="map-1048"></a>60 B1S1 period asymmetry lower bound [99D8]     | 1×1 s8         | —                 | —                 | raw        | raw   | 0   | C · `0x45F8A` |
| `0xEB54` | <a name="map-1041"></a>53 B1S1 period reference - 28h.7 clear [EB54]   | 6×6 u16le      | [0xAA78](#0xaa78) | [0xA173](#0xa173) | raw        | ticks | 0   | C · `0x460D0` |
| `0xEB9C` | <a name="map-1042"></a>54 B1S1 period reference - 28h.7 set [EB9C]     | 6×6 u16le      | [0xAA78](#0xaa78) | [0xA173](#0xa173) | raw        | ticks | 0   | C · `0x46006` |

<a name="folder-35"></a>

### Oxygen sensor - Front transitions

| Offset   | Calibration                                                              | Size · storage | X                 | Y   | Conversion | Unit  | DP  | Evidence      |
| -------- | ------------------------------------------------------------------------ | -------------- | ----------------- | --- | ---------- | ----- | --- | ------------- |
| `0x93AB` | <a name="map-1053"></a>65 B1S1 falling transition index limit [93AB]     | 1×1 u8         | —                 | —   | raw        | raw   | 0   | C · `0x45E06` |
| `0x93AC` | <a name="map-1054"></a>66 B1S1 rising transition index limit [93AC]      | 1×1 u8         | —                 | —   | raw        | raw   | 0   | C · `0x45DFC` |
| `0x974A` | <a name="map-1049"></a>61 B1S1 transition count gate - zero skips [974A] | 1×1 u16le      | —                 | —   | raw        | count | 0   | C · `0x45BFA` |
| `0x996A` | <a name="map-1050"></a>62 B1S1 transition reversal tolerance [996A]      | 1×1 u16le      | —                 | —   | raw × 5    | mV    | 0   | C · `0x45CA8` |
| `0x99D9` | <a name="map-1055"></a>67 B1S1 transition asymmetry upper bound [99D9]   | 1×1 u8         | —                 | —   | raw        | raw   | 0   | C · `0x45E14` |
| `0x99DA` | <a name="map-1056"></a>68 B1S1 transition asymmetry lower bound [99DA]   | 1×1 s8         | —                 | —   | raw        | raw   | 0   | C · `0x45E0E` |
| `0xB2EE` | <a name="map-1051"></a>63 B1S1 falling transition reference [B2EE]       | 6×1 u8         | [0xA3B4](#0xa3b4) | —   | raw        | ticks | 0   | C · `0x45C4E` |
| `0xB2F4` | <a name="map-1052"></a>64 B1S1 rising transition reference [B2F4]        | 6×1 u8         | [0xA3B4](#0xa3b4) | —   | raw        | ticks | 0   | C · `0x45D02` |

<a name="folder-36"></a>

### Catalyst - Rear sensor scoring

| Offset     | Calibration                                                              | Size · storage | X                 | Y                 | Conversion                                   | Unit   | DP  | Evidence      |
| ---------- | ------------------------------------------------------------------------ | -------------- | ----------------- | ----------------- | -------------------------------------------- | ------ | --- | ------------- |
| `0x90F2`   | <a name="map-1057"></a>69 Rear O2 trim CAT ratio upper bound [90F2]      | 1×1 u8         | —                 | —                 | raw × 0.015625                               | x      | 4   | C · `0x44752` |
| `0x9185`   | <a name="map-1060"></a>72 Rear O2 trim temperature lower code [9185]     | 1×1 u8         | —                 | —                 | raw × 3.9961526939026504 − 32.99947966761798 | degC   | 2   | C · `0x44748` |
| `0x91A7`   | <a name="map-1064"></a>76 Rear O2 trim speed upper bound [91A7]          | 1×1 u8         | —                 | —                 | raw × 32                                     | rpm    | 0   | C · `0x44A58` |
| `0x91A8`   | <a name="map-1063"></a>75 Rear O2 trim speed lower bound [91A8]          | 1×1 u8         | —                 | —                 | raw × 32                                     | rpm    | 0   | C · `0x44A52` |
| `0x91BC` ★ | <a name="map-1061"></a>73 Rear O2 trim speed ceiling [91BC]              | 1×1 u8         | —                 | —                 | raw × 32                                     | rpm    | 0   | C · `0x44732` |
| `0x967A`   | <a name="map-1066"></a>78 Rear O2 trim upper load bound [967A]           | 1×1 u16le      | —                 | —                 | raw × 0.021192762586805556                   | mg/stk | 2   | C · `0x44A48` |
| `0x967C`   | <a name="map-1065"></a>77 Rear O2 trim lower load bound [967C]           | 1×1 u16le      | —                 | —                 | raw × 0.021192762586805556                   | mg/stk | 2   | C · `0x44A42` |
| `0xB3FA`   | <a name="map-1072"></a>84 Rear O2 adaptation airflow weight [B3FA]       | 6×1 u8         | [0xA4F0](#0xa4f0) | —                 | raw                                          | raw    | 0   | C · `0x44B20` |
| `0xB436`   | <a name="map-1058"></a>70 Rear O2 trim weight by CAT ratio [B436]        | 6×1 u8         | [0x9D7E](#0x9d7e) | —                 | raw × 0.00390625                             | x      | 4   | C · `0x449A0` |
| `0xB442`   | <a name="map-1071"></a>83 Rear O2 trim airflow weight [B442]             | 6×1 u8         | [0xA5C2](#0xa5c2) | —                 | raw                                          | raw    | 0   | C · `0x44A8A` |
| `0xC6AF` ★ | <a name="map-1070"></a>82 Rear O2 adaptation error response [C6AF]       | 16×1 u8        | [0xA9EC](#0xa9ec) | —                 | raw − 128                                    | raw    | 0   | C · `0x44B3A` |
| `0xC6BF` ★ | <a name="map-1069"></a>81 Rear O2 trim error response [C6BF]             | 16×1 u8        | [0xAA0E](#0xaa0e) | —                 | raw − 128                                    | raw    | 0   | C · `0x44A6E` |
| `0xDCE8`   | <a name="map-1059"></a>71 E322 depletion weight by CAT ratio [DCE8]      | 6×1 u16le      | [0x9D85](#0x9d85) | —                 | raw                                          | raw    | 0   | C · `0x59E6A` |
| `0xE108`   | <a name="map-1068"></a>80 Rear O2 adaptation upper load threshold [E108] | 6×1 u16le      | [0xA041](#0xa041) | —                 | raw × 0.021192762586805556                   | mg/stk | 2   | C · `0x44AFE` |
| `0xE114`   | <a name="map-1067"></a>79 Rear O2 adaptation lower load threshold [E114] | 6×1 u16le      | [0xA041](#0xa041) | —                 | raw × 0.021192762586805556                   | mg/stk | 2   | C · `0x44AF2` |
| `0xF54A`   | <a name="map-1062"></a>74 Rear O2 trim voltage target [F54A]             | 4×4 u16le      | [0xA305](#0xa305) | [0xA300](#0xa300) | raw × 5                                      | mV     | 0   | C · `0x44A32` |

<a name="folder-116"></a>

### NOx trap support

| Offset   | Calibration                                                     | Storage | Conversion    | Unit | DP  | Evidence |
| -------- | --------------------------------------------------------------- | ------- | ------------- | ---- | --- | -------- |
| `0x9682` | <a name="map-779"></a>Minimum airflow for regeneration learning | u16le   | raw × 0.03125 | kg/h | 3   | KP       |

<a name="folder-117"></a>

### Sulfur removal cycle

| Offset   | Calibration                                                 | Storage | Conversion | Unit | DP  | Evidence |
| -------- | ----------------------------------------------------------- | ------- | ---------- | ---- | --- | -------- |
| `0x944C` | <a name="map-722"></a>Rapid sulfur removal speed hysteresis | u8      | raw        | km/h | 0   | KP       |

<a name="folder-118"></a>

### Sulfur removal heat request

| Offset   | Calibration                                                    | Storage | Conversion | Unit | DP  | Evidence |
| -------- | -------------------------------------------------------------- | ------- | ---------- | ---- | --- | -------- |
| `0x93D6` | <a name="map-663"></a>Sulfur removal speed - Hysteresis        | u8      | raw        | km/h | 0   | KP       |
| `0x93D7` | <a name="map-664"></a>Sulfur removal speed - Minimum           | u8      | raw        | km/h | 0   | KP       |
| `0x93D8` | <a name="map-665"></a>Sulfur removal speed - Minimum stage 1   | u8      | raw        | km/h | 0   | KP       |
| `0x93D9` | <a name="map-666"></a>Sulfur removal speed - Filtered minimum  | u8      | raw        | km/h | 0   | KP       |
| `0x9780` | <a name="map-804"></a>Sulfur removal heat time per drive cycle | u16le   | raw × 0.1  | s    | 3   | KP       |
| `0x9782` | <a name="map-805"></a>Maximum sulfur removal heat time         | u16le   | raw × 0.1  | s    | 3   | KP       |

<a name="folder-119"></a>

### NOx trap core temperature

| Offset   | Calibration                                                            | Storage | Conversion | Unit | DP  | Evidence |
| -------- | ---------------------------------------------------------------------- | ------- | ---------- | ---- | --- | -------- |
| `0x9102` | <a name="map-331"></a>Trap temperature filter on exhaust valve opening | u8      | raw        | —    | 0   | KP       |
| `0x9103` | <a name="map-332"></a>Trap temperature filter on exhaust valve closing | u8      | raw        | —    | 0   | KP       |

[Back to systems](#systems) · [Axis register](#axis-register)

## Purge and auxiliary air

[EVAP - Purge duty cycle](#folder-4) · [EVAP - Enable conditions](#folder-5) · [EVAP - Calibration options](#folder-6) · [EVAP - Purge logic](#folder-7) · [EVAP - Valve learning](#folder-8) · [Purge and fuel trim scheduling](#folder-28) · [EGR - Valve cleaning](#folder-11) · [EGR - Target flow ratio](#folder-12) · [Secondary air delivery](#folder-26)

<a name="folder-4"></a>

### EVAP - Purge duty cycle

| Offset   | Calibration                                          | Size · storage | X                 | Y   | Conversion               | Unit | DP  | Evidence |
| -------- | ---------------------------------------------------- | -------------- | ----------------- | --- | ------------------------ | ---- | --- | -------- |
| `0x9610` | <a name="map-772"></a>Airflow delay filter for purge | 1×1 u16le      | —                 | —   | raw                      | —    | 0   | KP       |
| `0xE710` | <a name="map-154"></a>Purge flow delay filter        | 6×1 u16le      | [0xA119](#0xa119) | —   | raw × 0.0000152587890625 | x    | 5   | KP       |
| `0xE9D0` | <a name="map-74"></a>Purge valve duty cycle delay    | 6×1 u16le      | [0xA119](#0xa119) | —   | raw × 0.000098           | s    | 5   | KP       |

<a name="folder-5"></a>

### EVAP - Enable conditions

| Offset   | Calibration                                                        | Storage | Conversion      | Unit | DP  | Evidence |
| -------- | ------------------------------------------------------------------ | ------- | --------------- | ---- | --- | -------- |
| `0x92E3` | <a name="map-524"></a>Minimum coolant temperature - Canister purge | u8      | raw × 0.75 − 48 | °C   | 3   | KP       |

<a name="folder-6"></a>

### EVAP - Calibration options

| Offset   | Calibration                                       | Storage | Conversion           | Unit | DP  | Evidence |
| -------- | ------------------------------------------------- | ------- | -------------------- | ---- | --- | -------- |
| `0x9508` | <a name="map-758"></a>Purge solenoid duty floor   | u16le   | raw × 0.003051757812 | %    | 3   | KP       |
| `0x950A` | <a name="map-759"></a>Purge solenoid duty ceiling | u16le   | raw × 0.003051757812 | %    | 3   | KP       |

<a name="folder-7"></a>

### EVAP - Purge logic

| Offset   | Calibration                                                   | Size · storage | X                 | Y                 | Conversion               | Unit   | DP  | Evidence |
| -------- | ------------------------------------------------------------- | -------------- | ----------------- | ----------------- | ------------------------ | ------ | --- | -------- |
| `0x9338` | <a name="map-547"></a>Intake air floor for purge              | 1×1 u8         | —                 | —                 | raw × 0.75 − 48          | °C     | 3   | KP       |
| `0x94F2` | <a name="map-748"></a>Canister load ceiling for purge         | 1×1 u16le      | —                 | —                 | raw                      | —      | 0   | KP       |
| `0x94F4` | <a name="map-749"></a>Canister load floor for purge checks    | 1×1 u16le      | —                 | —                 | raw                      | —      | 0   | KP       |
| `0x9502` | <a name="map-755"></a>Initial canister load for purge         | 1×1 u16le      | —                 | —                 | raw                      | —      | 0   | KP       |
| `0x9620` | <a name="map-774"></a>Cylinder airflow delay filter           | 1×1 u16le      | —                 | —                 | raw                      | —      | 0   | KP       |
| `0x9788` | <a name="map-808"></a>Maximum purge inhibition time           | 1×1 u16le      | —                 | —                 | raw × 0.1                | s      | 3   | KP       |
| `0x978A` | <a name="map-809"></a>Opening ramp purge inhibition time      | 1×1 u16le      | —                 | —                 | raw × 0.1                | s      | 3   | KP       |
| `0x982E` | <a name="map-843"></a>Wait before opening ramp                | 1×1 u16le      | —                 | —                 | raw × 0.1                | s      | 3   | KP       |
| `0xC230` | <a name="map-131"></a>Lower charge bound for purge            | 6×1 u8         | [0xA025](#0xa025) | —                 | raw × 5.425347222222222  | mg/stk | 2   | KP       |
| `0xC236` | <a name="map-164"></a>Upper charge bound for purge            | 6×1 u8         | [0xA025](#0xa025) | —                 | raw × 5.425347222222222  | mg/stk | 2   | KP       |
| `0xD89E` | <a name="map-97"></a>Canister load filter by speed and charge | 8×8 u16le      | [0x9D16](#0x9d16) | [0x9D0D](#0x9d0d) | raw × 0.0000152587890625 | x      | 5   | KP       |
| `0xD91E` | <a name="map-102"></a>Canister load filter during purge ramp  | 8×8 u16le      | [0x9D16](#0x9d16) | [0x9D0D](#0x9d0d) | raw × 0.0000152587890625 | x      | 5   | KP       |
| `0xE740` | <a name="map-142"></a>Maximum purge flow fraction             | 8×8 u16le      | [0x9D16](#0x9d16) | [0x9D0D](#0x9d0d) | raw × 0.0000152587890625 | x      | 5   | KP       |
| `0xE7C0` | <a name="map-141"></a>Minimum purge flow fraction             | 8×8 u16le      | [0x9D16](#0x9d16) | [0x9D0D](#0x9d0d) | raw × 0.0000152587890625 | x      | 5   | KP       |

<a name="folder-8"></a>

### EVAP - Valve learning

| Offset   | Calibration                                              | Storage | Conversion                            | Unit | DP  | Evidence |
| -------- | -------------------------------------------------------- | ------- | ------------------------------------- | ---- | --- | -------- |
| `0x94EC` | <a name="map-745"></a>Canister load learning ceiling     | u16le   | raw                                   | —    | 0   | KP       |
| `0x94EE` | <a name="map-746"></a>Upper canister learning hysteresis | u16le   | raw                                   | —    | 0   | KP       |
| `0x94F0` | <a name="map-747"></a>Canister load learning floor       | u16le   | raw                                   | —    | 0   | KP       |
| `0x9504` | <a name="map-756"></a>Purge duty learning step           | u16le   | raw × 0.003051757812                  | %    | 3   | KP       |
| `0x9506` | <a name="map-757"></a>Maximum purge duty adjustment      | u16le   | raw × 0.003051757812                  | %    | 3   | KP       |
| `0x9598` | <a name="map-771"></a>Maximum learned purge flow         | u16le   | raw × 0.0001220703125                 | kg/h | 3   | KP       |
| `0x9A88` | <a name="map-930"></a>Maximum purge pressure adjustment  | s16le   | raw × 0.08291625849 − 0.0000417996798 | hPa  | 3   | KP       |

<a name="folder-28"></a>

### Purge and fuel trim scheduling

| Offset   | Calibration                                                             | Size · storage | X                 | Y   | Conversion      | Unit | DP  | Evidence |
| -------- | ----------------------------------------------------------------------- | -------------- | ----------------- | --- | --------------- | ---- | --- | -------- |
| `0x92F5` | <a name="map-531"></a>Initial coolant threshold for purge delay         | 1×1 u8         | —                 | —   | raw × 0.75 − 48 | °C   | 3   | KP       |
| `0x933F` | <a name="map-552"></a>Intake temperature for purge delay                | 1×1 u8         | —                 | —   | raw × 0.75 − 48 | °C   | 3   | KP       |
| `0x94FE` | <a name="map-753"></a>Maximum filtered canister load in stratified mode | 1×1 u16le      | —                 | —   | raw             | —    | 0   | KP       |
| `0x9500` | <a name="map-754"></a>Stratified canister load hysteresis               | 1×1 u16le      | —                 | —   | raw             | —    | 0   | KP       |
| `0x9784` | <a name="map-806"></a>Short purge and injection learning interval       | 1×1 u16le      | —                 | —   | raw × 0.1       | s    | 3   | KP       |
| `0x97E0` | <a name="map-829"></a>Minimum purge test time                           | 1×1 u16le      | —                 | —   | raw × 0.1       | s    | 3   | KP       |
| `0xE9C4` | <a name="map-73"></a>Purge and fuel trim delay after start              | 6×1 u16le      | [0xA6E2](#0xa6e2) | —   | raw × 0.1       | s    | 1   | KP       |

<a name="folder-11"></a>

### EGR - Valve cleaning

| Offset   | Calibration                       | Storage | Conversion | Unit | DP  | Evidence |
| -------- | --------------------------------- | ------- | ---------- | ---- | --- | -------- |
| `0x9259` | <a name="map-452"></a>EGR delay 5 | u8      | raw × 0.01 | s    | 3   | KP       |
| `0x925A` | <a name="map-453"></a>EGR delay 6 | u8      | raw × 0.01 | s    | 3   | KP       |

<a name="folder-12"></a>

### EGR - Target flow ratio

| Offset   | Calibration                                           | Storage | Conversion         | Unit | DP  | Evidence |
| -------- | ----------------------------------------------------- | ------- | ------------------ | ---- | --- | -------- |
| `0x9339` | <a name="map-548"></a>Intake air floor for EGR        | u8      | raw × 0.75 − 48    | °C   | 3   | KP       |
| `0x9398` | <a name="map-613"></a>Minimum battery voltage for EGR | u8      | raw × 0.1019607843 | V    | 3   | KP       |

<a name="folder-26"></a>

### Secondary air delivery

| Offset   | Calibration                                                            | Storage | Conversion      | Unit | DP  | Evidence |
| -------- | ---------------------------------------------------------------------- | ------- | --------------- | ---- | --- | -------- |
| `0x92EC` | <a name="map-530"></a>Coolant ceiling for secondary air valve cleaning | u8      | raw × 0.75 − 48 | °C   | 3   | KP       |
| `0x9800` | <a name="map-835"></a>Secondary air operating time                     | u16le   | raw × 0.02      | s    | 3   | KP       |

[Back to systems](#systems) · [Axis register](#axis-register)

## Diagnostics and sensors

[Checks - Barometric sensor](#folder-47) · [Checks - Camshaft signal](#folder-48) · [Checks - CAN traffic](#folder-49) · [Checks - Sensor network](#folder-50) · [Checks - Low boost](#folder-51) · [Checks - Clutch switch](#folder-52) · [Checks - Purge solenoid](#folder-53) · [Checks - Cruise and speed limit](#folder-54) · [Checks - Cooling fan](#folder-55) · [Checks - Pump circuit](#folder-56) · [Checks - EGR actuator](#folder-57) · [Checks - Crank speed](#folder-58) · [Checks - Throttle motor](#folder-59) · [Checks - Exhaust valve](#folder-60) · [Checks - Ignition system](#folder-61) · [Checks - Cam timing](#folder-62) · [Checks - Cam solenoid output](#folder-63) · [Checks - Knock signal](#folder-64) · [Checks - Rear oxygen sensor](#folder-65) · [Checks - Rear sensor response](#folder-66) · [Checks - Air mass meter](#folder-67) · [Checks - Manifold pressure](#folder-68) · [Checks - Crankshaft sensor](#folder-69) · [Checks - Excess engine speed](#folder-70) · [Checks - Oil level sensor](#folder-71) · [Checks - Intake port valve](#folder-72) · [Checks - Accelerator pedal](#folder-73) · [Checks - Bypass position](#folder-74) · [Checks - Secondary air valve](#folder-75) · [Checks - Starter circuit](#folder-76) · [Checks - Coolant sensor](#folder-77) · [Checks - Intake air sensor](#folder-78) · [Checks - Throttle feedback](#folder-79) · [Checks - Battery supply](#folder-80) · [Checks - Sensor supply](#folder-81) · [Checks - Road speed](#folder-82)

<a name="folder-47"></a>

### Checks - Barometric sensor

| Offset   | Calibration                                             | Storage | Conversion           | Unit | DP  | Evidence |
| -------- | ------------------------------------------------------- | ------- | -------------------- | ---- | --- | -------- |
| `0x9362` | <a name="map-573"></a>Barometric voltage debounce limit | u8      | raw                  | —    | 0   | KP       |
| `0x98D4` | <a name="map-872"></a>Barometric sensor voltage ceiling | u16le   | raw × 0.004882812317 | V    | 3   | KP       |
| `0x98D6` | <a name="map-873"></a>Barometric sensor voltage floor   | u16le   | raw × 0.004882812317 | V    | 3   | KP       |

<a name="folder-48"></a>

### Checks - Camshaft signal

| Offset   | Calibration                                                | Storage | Conversion | Unit | DP  | Evidence |
| -------- | ---------------------------------------------------------- | ------- | ---------- | ---- | --- | -------- |
| `0x90A5` | <a name="map-288"></a>Debounce limit - Cam direction check | u8      | raw        | —    | 0   | KP       |

<a name="folder-49"></a>

### Checks - CAN traffic

| Offset   | Calibration                                                            | Storage | Conversion | Unit | DP  | Evidence |
| -------- | ---------------------------------------------------------------------- | ------- | ---------- | ---- | --- | -------- |
| `0x90A4` | <a name="map-287"></a>Debounce limit - Brake switch toggle             | u8      | raw        | —    | 0   | KP       |
| `0x90AD` | <a name="map-295"></a>Debounce limit - Transmission signal range       | u8      | raw        | —    | 0   | KP       |
| `0x90AE` | <a name="map-296"></a>Debounce limit - Missing gearbox message         | u8      | raw        | —    | 0   | KP       |
| `0x90AF` | <a name="map-297"></a>Debounce limit - Gearbox toggle bit              | u8      | raw        | —    | 0   | KP       |
| `0x90B0` | <a name="map-298"></a>Debounce limit - Stability control signal range  | u8      | raw        | —    | 0   | KP       |
| `0x90B3` | <a name="map-299"></a>Debounce limit - Stability control toggle bit    | u8      | raw        | —    | 0   | KP       |
| `0x90B5` | <a name="map-301"></a>Debounce limit - Missing gear selector message   | u8      | raw        | —    | 0   | KP       |
| `0x90B6` | <a name="map-302"></a>Debounce limit - Missing ignition switch message | u8      | raw        | —    | 0   | KP       |
| `0x90B7` | <a name="map-303"></a>Debounce limit - Ignition switch toggle bit      | u8      | raw        | —    | 0   | KP       |
| `0x90B9` | <a name="map-304"></a>Debounce limit - Cluster frame 412h              | u8      | raw        | —    | 0   | KP       |
| `0x90BA` | <a name="map-305"></a>Debounce limit - Cluster fuel level              | u8      | raw        | —    | 0   | KP       |
| `0x90BB` | <a name="map-306"></a>Debounce limit - Missing cluster message         | u8      | raw        | —    | 0   | KP       |
| `0x90BC` | <a name="map-307"></a>Debounce limit - Cluster ambient temperature     | u8      | raw        | —    | 0   | KP       |
| `0x90CE` | <a name="map-321"></a>Debounce limit - Gearbox torque request          | u8      | raw        | —    | 0   | KP       |
| `0x90CF` | <a name="map-322"></a>Debounce limit - Stability torque request        | u8      | raw        | —    | 0   | KP       |
| `0x9119` | <a name="map-336"></a>Ignition switch toggle cycle count               | u8      | raw        | —    | 0   | KP       |
| `0x935B` | <a name="map-570"></a>Torque message toggle cycles - Gearbox           | u8      | raw        | —    | 0   | KP       |
| `0x935C` | <a name="map-571"></a>Torque message toggle cycles - Stability control | u8      | raw        | —    | 0   | KP       |
| `0x935D` | <a name="map-572"></a>Torque message toggle cycles - KSG               | u8      | raw        | —    | 0   | KP       |

<a name="folder-50"></a>

### Checks - Sensor network

| Offset   | Calibration                                         | Storage | Conversion | Unit | DP  | Evidence |
| -------- | --------------------------------------------------- | ------- | ---------- | ---- | --- | -------- |
| `0x9832` | <a name="map-845"></a>Sensor network bus-off cycles | u16le   | raw        | —    | 0   | KP       |

<a name="folder-51"></a>

### Checks - Low boost

| Offset   | Calibration                                                    | Storage | Conversion          | Unit | DP  | Evidence      |
| -------- | -------------------------------------------------------------- | ------- | ------------------- | ---- | --- | ------------- |
| `0x9354` | <a name="map-564"></a>Minimum throttle for boost checks        | u8      | raw × 0.468627451   | °TPS | 3   | T · `0x4B480` |
| `0x971A` | <a name="map-793"></a>Maximum bypass angle for low boost check | u16le   | raw × 0.02563476563 | °RFP | 3   | T · `0x4B48A` |

<a name="folder-52"></a>

### Checks - Clutch switch

| Offset   | Calibration                                                   | Storage | Conversion       | Unit | DP  | Evidence |
| -------- | ------------------------------------------------------------- | ------- | ---------------- | ---- | --- | -------- |
| `0x91CC` | <a name="map-387"></a>Clutch switch check speed floor         | u8      | raw × 32         | rpm  | 0   | KP       |
| `0x9223` | <a name="map-439"></a>Accumulation limit for gear changes     | u8      | raw              | —    | 0   | KP       |
| `0x9692` | <a name="map-232"></a>Minimum manifold pressure during shifts | u16le   | raw × 0.08291752 | hPa  | 2   | KP       |
| `0x97D4` | <a name="map-824"></a>Maximum shift duration                  | u16le   | raw × 0.1        | s    | 3   | KP       |

<a name="folder-53"></a>

### Checks - Purge solenoid

| Offset   | Calibration                                           | Storage | Conversion | Unit | DP  | Evidence |
| -------- | ----------------------------------------------------- | ------- | ---------- | ---- | --- | -------- |
| `0x90A7` | <a name="map-290"></a>Debounce limit - Purge solenoid | u8      | raw        | —    | 0   | KP       |

<a name="folder-54"></a>

### Checks - Cruise and speed limit

| Offset   | Calibration                                                | Storage | Conversion | Unit | DP  | Evidence |
| -------- | ---------------------------------------------------------- | ------- | ---------- | ---- | --- | -------- |
| `0x90A2` | <a name="map-285"></a>Debounce limit - Cruise acceleration | u8      | raw        | —    | 0   | KP       |
| `0x90A8` | <a name="map-291"></a>Debounce limit - Cruise deceleration | u8      | raw        | —    | 0   | KP       |

<a name="folder-55"></a>

### Checks - Cooling fan

| Offset   | Calibration                                                | Storage | Conversion     | Unit | DP  | Evidence |
| -------- | ---------------------------------------------------------- | ------- | -------------- | ---- | --- | -------- |
| `0x9111` | <a name="map-334"></a>Minimum cooling fan duty after fault | u8      | raw × 0.390625 | %    | 3   | KP       |

<a name="folder-56"></a>

### Checks - Pump circuit

| Offset   | Calibration                                      | Storage | Conversion | Unit | DP  | Evidence |
| -------- | ------------------------------------------------ | ------- | ---------- | ---- | --- | -------- |
| `0x90AA` | <a name="map-293"></a>Debounce limit - Fuel pump | u8      | raw        | —    | 0   | KP       |

<a name="folder-57"></a>

### Checks - EGR actuator

| Offset   | Calibration                                      | Storage | Conversion | Unit | DP  | Evidence |
| -------- | ------------------------------------------------ | ------- | ---------- | ---- | --- | -------- |
| `0x90AC` | <a name="map-294"></a>Debounce limit - EGR valve | u8      | raw        | —    | 0   | KP       |

<a name="folder-58"></a>

### Checks - Crank speed

| Offset   | Calibration                                               | Storage | Conversion | Unit | DP  | Evidence |
| -------- | --------------------------------------------------------- | ------- | ---------- | ---- | --- | -------- |
| `0x90B4` | <a name="map-300"></a>Debounce limit - Crank speed signal | u8      | raw        | —    | 0   | KP       |

<a name="folder-59"></a>

### Checks - Throttle motor

| Offset   | Calibration                                                    | Storage | Conversion           | Unit | DP  | Evidence |
| -------- | -------------------------------------------------------------- | ------- | -------------------- | ---- | --- | -------- |
| `0x90CD` | <a name="map-320"></a>Debounce limit - Throttle tracking error | u8      | raw                  | —    | 0   | KP       |
| `0x9298` | <a name="map-485"></a>Throttle motor duty time 1               | u8      | raw                  | —    | 0   | KP       |
| `0x9592` | <a name="map-769"></a>Throttle position prediction gain        | u16le   | raw                  | —    | 0   | KP       |
| `0x96A8` | <a name="map-782"></a>Throttle motor duty ceiling              | u16le   | raw × 0.001525878906 | %    | 3   | KP       |
| `0x96AA` | <a name="map-783"></a>Throttle motor duty floor                | u16le   | raw × 0.001525878906 | %    | 3   | KP       |

<a name="folder-60"></a>

### Checks - Exhaust valve

| Offset   | Calibration                                          | Storage | Conversion | Unit | DP  | Evidence |
| -------- | ---------------------------------------------------- | ------- | ---------- | ---- | --- | -------- |
| `0x90A9` | <a name="map-292"></a>Debounce limit - Exhaust valve | u8      | raw        | —    | 0   | KP       |

<a name="folder-61"></a>

### Checks - Ignition system

| Offset   | Calibration                                                  | Storage | Conversion  | Unit | DP  | Evidence |
| -------- | ------------------------------------------------------------ | ------- | ----------- | ---- | --- | -------- |
| `0x90A3` | <a name="map-286"></a>Debounce limit - Coil burn duration    | u8      | raw         | —    | 0   | KP       |
| `0x90C9` | <a name="map-316"></a>Debounce limit - Ignition coil timing  | u8      | raw         | —    | 0   | KP       |
| `0x91AD` | <a name="map-374"></a>Coil burn test speed ceiling           | u8      | raw × 32    | rpm  | 0   | KP       |
| `0x94C8` | <a name="map-744"></a>Minimum spark duration for coil checks | u16le   | raw × 0.004 | ms   | 3   | KP       |

<a name="folder-62"></a>

### Checks - Cam timing

| Offset   | Calibration                                          | Storage | Conversion | Unit | DP  | Evidence |
| -------- | ---------------------------------------------------- | ------- | ---------- | ---- | --- | -------- |
| `0x90A6` | <a name="map-289"></a>Debounce limit - Cam reference | u8      | raw        | —    | 0   | KP       |

<a name="folder-63"></a>

### Checks - Cam solenoid output

| Offset   | Calibration                                         | Storage | Conversion | Unit | DP  | Evidence |
| -------- | --------------------------------------------------- | ------- | ---------- | ---- | --- | -------- |
| `0x90C6` | <a name="map-313"></a>Debounce limit - Cam solenoid | u8      | raw        | —    | 0   | KP       |

<a name="folder-64"></a>

### Checks - Knock signal

| Offset   | Calibration                                                     | Storage | Conversion          | Unit   | DP  | Evidence |
| -------- | --------------------------------------------------------------- | ------- | ------------------- | ------ | --- | -------- |
| `0x91DC` | <a name="map-396"></a>Knock noise debounce increment            | u8      | raw                 | —      | 0   | KP       |
| `0x91DD` | <a name="map-397"></a>Knock noise debounce limit                | u8      | raw                 | —      | 0   | KP       |
| `0x9680` | <a name="map-778"></a>Minimum air charge for knock sensor check | u16le   | raw × 0.02119478141 | mg/stk | 3   | KP       |

<a name="folder-65"></a>

### Checks - Rear oxygen sensor

| Offset   | Calibration                                                                  | Storage | Conversion           | Unit | DP  | Evidence |
| -------- | ---------------------------------------------------------------------------- | ------- | -------------------- | ---- | --- | -------- |
| `0x9255` | <a name="map-451"></a>Rear sensor open circuit test delay                    | u8      | raw × 0.1            | s    | 3   | KP       |
| `0x9656` | <a name="map-776"></a>Minimum accumulated air for rear sensor test           | u16le   | raw × 0.02777749294  | g    | 3   | KP       |
| `0x9848` | <a name="map-850"></a>Rear exhaust temperature ceiling for ground fault test | u16le   | raw × 0.0625         | °C   | 3   | KP       |
| `0x994E` | <a name="map-909"></a>Rear sensor lean test voltage                          | u16le   | raw × 0.004882812317 | V    | 3   | KP       |
| `0x9952` | <a name="map-911"></a>Rear sensor rich test voltage                          | u16le   | raw × 0.004882812317 | V    | 3   | KP       |
| `0x995E` | <a name="map-913"></a>Rear sensor diagnostic voltage ceiling                 | u16le   | raw × 0.004882812317 | V    | 3   | KP       |
| `0x9960` | <a name="map-914"></a>Rear sensor diagnostic voltage floor                   | u16le   | raw × 0.004882812317 | V    | 3   | KP       |
| `0x9962` | <a name="map-915"></a>Minimum rear sensor voltage during overrun             | u16le   | raw × 0.004882812317 | V    | 3   | KP       |

<a name="folder-66"></a>

### Checks - Rear sensor response

| Offset   | Calibration                                                | Storage | Conversion           | Unit | DP  | Evidence |
| -------- | ---------------------------------------------------------- | ------- | -------------------- | ---- | --- | -------- |
| `0x9834` | <a name="map-846"></a>Rear sensor activity test cycles     | u16le   | raw                  | —    | 0   | KP       |
| `0x994C` | <a name="map-908"></a>Rear sensor minimum activity voltage | u16le   | raw × 0.004882812317 | V    | 3   | KP       |

<a name="folder-67"></a>

### Checks - Air mass meter

| Offset   | Calibration                                                   | Storage | Conversion        | Unit | DP  | Evidence      |
| -------- | ------------------------------------------------------------- | ------- | ----------------- | ---- | --- | ------------- |
| `0x91D4` | <a name="map-391"></a>Minimum engine speed for airflow checks | u8      | raw × 32          | rpm  | 0   | KP            |
| `0x9355` | <a name="map-565"></a>Minimum throttle for airflow checks     | u8      | raw × 0.468627451 | °TPS | 3   | KP            |
| `0x9660` | <a name="map-230"></a>Airflow diagnostic ceiling              | u16le   | raw × 0.03125     | kg/h | 2   | T · `0x5B67C` |
| `0x9668` | <a name="map-247"></a>Airflow diagnostic floor                | u16le   | raw × 0.03125     | kg/h | 2   | T · `0x5B702` |

<a name="folder-68"></a>

### Checks - Manifold pressure

| Offset   | Calibration                                                   | Storage | Conversion           | Unit | DP  | Evidence |
| -------- | ------------------------------------------------------------- | ------- | -------------------- | ---- | --- | -------- |
| `0x9371` | <a name="map-581"></a>MAP voltage debounce limit              | u8      | raw                  | —    | 0   | KP       |
| `0x98E4` | <a name="map-278"></a>MAP sensor voltage ceiling              | u16le   | raw × 0.004883       | V    | 3   | KP       |
| `0x98E6` | <a name="map-279"></a>MAP voltage ceiling with engine stopped | u16le   | raw × 0.004882812317 | V    | 3   | KP       |
| `0x98E8` | <a name="map-280"></a>MAP sensor voltage floor                | u16le   | raw × 0.004882812317 | V    | 3   | KP       |
| `0x98EA` | <a name="map-281"></a>MAP voltage floor with engine stopped   | u16le   | raw × 0.004882812317 | V    | 3   | KP       |

<a name="folder-69"></a>

### Checks - Crankshaft sensor

| Offset   | Calibration                                          | Storage | Conversion           | Unit | DP  | Evidence |
| -------- | ---------------------------------------------------- | ------- | -------------------- | ---- | --- | -------- |
| `0x98EC` | <a name="map-282"></a>Crank sensor voltage threshold | u16le   | raw × 0.004882812317 | V    | 3   | KP       |
| `0x98EE` | <a name="map-283"></a>Crank sensor voltage ceiling   | u16le   | raw × 0.004883       | V    | 3   | KP       |
| `0x98F0` | <a name="map-284"></a>Crank sensor voltage floor     | u16le   | raw × 0.004883       | V    | 3   | KP       |

<a name="folder-70"></a>

### Checks - Excess engine speed

| Offset   | Calibration                                    | Storage | Conversion | Unit | DP  | Evidence |
| -------- | ---------------------------------------------- | ------- | ---------- | ---- | --- | -------- |
| `0x91B1` | <a name="map-376"></a>Diagnostic speed ceiling | u8      | raw × 32   | rpm  | 0   | KP       |

<a name="folder-71"></a>

### Checks - Oil level sensor

| Offset   | Calibration                                                 | Storage | Conversion | Unit | DP  | Evidence |
| -------- | ----------------------------------------------------------- | ------- | ---------- | ---- | --- | -------- |
| `0x92CD` | <a name="map-510"></a>Critical oil quantity cycle limit     | u8      | raw        | —    | 0   | KP       |
| `0x92CE` | <a name="map-511"></a>Oil sensor missing signal cycle limit | u8      | raw        | —    | 0   | KP       |
| `0x92CF` | <a name="map-512"></a>Oil sensor range error cycle limit    | u8      | raw        | —    | 0   | KP       |

<a name="folder-72"></a>

### Checks - Intake port valve

| Offset     | Calibration                                                                | Storage | Conversion               | Unit | DP  | Evidence      |
| ---------- | -------------------------------------------------------------------------- | ------- | ------------------------ | ---- | --- | ------------- |
| `0x92E9`   | <a name="map-527"></a>Minimum coolant temperature - Port target activation | u8      | raw × 0.75 − 48          | °C   | 3   | KP            |
| `0x94FC` ★ | <a name="map-752"></a>Filtered canister load ceiling for port check        | u16le   | raw                      | —    | 0   | C · `0x458B2` |
| `0x961E` ★ | <a name="map-773"></a>Air charge filter for catalyst checks                | u16le   | raw × 0.0000152587890625 | x    | 5   | C · `0x4558C` |

<a name="folder-73"></a>

### Checks - Accelerator pedal

| Offset   | Calibration                                           | Storage | Conversion          | Unit | DP  | Evidence |
| -------- | ----------------------------------------------------- | ------- | ------------------- | ---- | --- | -------- |
| `0x9205` | <a name="map-425"></a>Pedal ratio debounce increment  | u8      | raw                 | —    | 0   | KP       |
| `0x9206` | <a name="map-426"></a>Pedal ratio debounce limit      | u8      | raw                 | —    | 0   | KP       |
| `0x9207` | <a name="map-427"></a>Pedal ratio hysteresis          | u8      | raw × 0.390625      | %    | 3   | KP       |
| `0x920D` | <a name="map-433"></a>Pedal sensor debounce increment | u8      | raw                 | —    | 0   | KP       |
| `0x920E` | <a name="map-434"></a>Pedal sensor debounce limit     | u8      | raw                 | —    | 0   | KP       |
| `0x9374` | <a name="map-582"></a>Pedal 2 voltage ceiling         | u8      | raw × 0.01953125098 | V    | 3   | KP       |
| `0x9375` | <a name="map-583"></a>Pedal 1 voltage floor           | u8      | raw × 0.01953125098 | V    | 3   | KP       |
| `0x9376` | <a name="map-584"></a>Pedal 2 voltage floor           | u8      | raw × 0.01953125098 | V    | 3   | KP       |

<a name="folder-74"></a>

### Checks - Bypass position

| Offset   | Calibration                                                        | Storage | Conversion          | Unit | DP  | Evidence |
| -------- | ------------------------------------------------------------------ | ------- | ------------------- | ---- | --- | -------- |
| `0x90C2` | <a name="map-309"></a>Debounce limit - Bypass position in fallback | u8      | raw                 | —    | 0   | KP       |
| `0x90C3` | <a name="map-310"></a>Debounce limit - Bypass motor duty           | u8      | raw                 | —    | 0   | KP       |
| `0x9382` | <a name="map-593"></a>Bypass sensor 1 voltage ceiling              | u8      | raw × 0.01953125098 | V    | 3   | KP       |
| `0x9383` | <a name="map-594"></a>Bypass sensor 2 voltage ceiling              | u8      | raw × 0.01953125098 | V    | 3   | KP       |

<a name="folder-75"></a>

### Checks - Secondary air valve

| Offset   | Calibration                                                | Storage | Conversion | Unit | DP  | Evidence |
| -------- | ---------------------------------------------------------- | ------- | ---------- | ---- | --- | -------- |
| `0x90C5` | <a name="map-312"></a>Debounce limit - Secondary air valve | u8      | raw        | —    | 0   | KP       |

<a name="folder-76"></a>

### Checks - Starter circuit

| Offset   | Calibration                                          | Storage | Conversion | Unit | DP  | Evidence |
| -------- | ---------------------------------------------------- | ------- | ---------- | ---- | --- | -------- |
| `0x90C4` | <a name="map-311"></a>Debounce limit - Starter relay | u8      | raw        | —    | 0   | KP       |

<a name="folder-77"></a>

### Checks - Coolant sensor

| Offset   | Calibration                                                                 | Storage | Conversion           | Unit | DP  | Evidence |
| -------- | --------------------------------------------------------------------------- | ------- | -------------------- | ---- | --- | -------- |
| `0x92D0` | <a name="map-513"></a>Coolant fault debounce increment                      | u8      | raw                  | —    | 0   | KP       |
| `0x92D1` | <a name="map-514"></a>Coolant fault debounce limit                          | u8      | raw                  | —    | 0   | KP       |
| `0x92D9` | <a name="map-517"></a>Maximum coolant temperature rise rate                 | u8      | raw × 0.75           | °C   | 3   | KP       |
| `0x92EB` | <a name="map-529"></a>Raw coolant diagnostic threshold                      | u8      | raw × 0.75 − 48      | °C   | 3   | KP       |
| `0x92F6` | <a name="map-532"></a>Substitute coolant temperature - Lower bound          | u8      | raw × 0.75 − 48      | °C   | 3   | KP       |
| `0x92F7` | <a name="map-533"></a>Substitute coolant temperature - Initial value        | u8      | raw × 0.75 − 48      | °C   | 3   | KP       |
| `0x92F8` | <a name="map-534"></a>Substitute coolant temperature - Initial offset       | u8      | raw × 0.75 − 48      | °C   | 3   | KP       |
| `0x92F9` | <a name="map-535"></a>Substitute coolant temperature - Diagnostic threshold | u8      | raw × 0.75 − 48      | °C   | 3   | KP       |
| `0x92FA` | <a name="map-536"></a>Substitute coolant temperature - Intake air offset    | u8      | raw × 0.75 − 48      | °C   | 3   | KP       |
| `0x92FB` | <a name="map-537"></a>Substitute coolant temperature - Upper bound          | u8      | raw × 0.75 − 48      | °C   | 3   | KP       |
| `0x9337` | <a name="map-546"></a>Intake air ceiling for coolant substitution           | u8      | raw × 0.75 − 48      | °C   | 3   | KP       |
| `0x933B` | <a name="map-549"></a>Intake air floor for coolant check                    | u8      | raw × 0.75 − 48      | °C   | 3   | KP       |
| `0x965E` | <a name="map-777"></a>Idle airflow for coolant test                         | u16le   | raw × 0.03125        | kg/h | 3   | KP       |
| `0x980E` | <a name="map-838"></a>Idle coolant substitution time 1                      | u16le   | raw                  | s    | 0   | KP       |
| `0x9810` | <a name="map-839"></a>Idle coolant substitution time 2                      | u16le   | raw                  | s    | 0   | KP       |
| `0x9906` | <a name="map-884"></a>Coolant sensor voltage ceiling                        | u16le   | raw × 0.004882812317 | V    | 3   | KP       |
| `0x9908` | <a name="map-885"></a>Coolant sensor voltage floor                          | u16le   | raw × 0.004882812317 | V    | 3   | KP       |

<a name="folder-78"></a>

### Checks - Intake air sensor

| Offset   | Calibration                                                     | Storage | Conversion           | Unit | DP  | Evidence |
| -------- | --------------------------------------------------------------- | ------- | -------------------- | ---- | --- | -------- |
| `0x92D8` | <a name="map-516"></a>Coolant check threshold                   | u8      | raw × 0.75 − 48      | °C   | 3   | KP       |
| `0x9332` | <a name="map-543"></a>Intake temperature debounce limit         | u8      | raw                  | —    | 0   | KP       |
| `0x933D` | <a name="map-550"></a>Substitute intake temperature floor       | u8      | raw × 0.75 − 48      | °C   | 3   | KP       |
| `0x933E` | <a name="map-551"></a>Substitute intake temperature ceiling     | u8      | raw × 0.75 − 48      | °C   | 3   | KP       |
| `0x990A` | <a name="map-886"></a>Intake temperature sensor voltage ceiling | u16le   | raw × 0.004882812317 | V    | 3   | KP       |
| `0x990C` | <a name="map-887"></a>Intake temperature sensor voltage floor   | u16le   | raw × 0.004882812317 | V    | 3   | KP       |

<a name="folder-79"></a>

### Checks - Throttle feedback

| Offset   | Calibration                                                             | Size · storage | X                 | Y   | Conversion              | Unit   | DP  | Evidence |
| -------- | ----------------------------------------------------------------------- | -------------- | ----------------- | --- | ----------------------- | ------ | --- | -------- |
| `0x90CA` | <a name="map-317"></a>Debounce limit - Throttle and airflow agreement   | 1×1 u8         | —                 | —   | raw                     | —      | 0   | KP       |
| `0x90CB` | <a name="map-318"></a>Debounce limit - Throttle out of range            | 1×1 u8         | —                 | —   | raw                     | —      | 0   | KP       |
| `0x90CC` | <a name="map-319"></a>Debounce limit - Throttle ratio                   | 1×1 u8         | —                 | —   | raw                     | —      | 0   | KP       |
| `0x91DA` | <a name="map-394"></a>Throttle diagnostic speed threshold               | 1×1 u8         | —                 | —   | raw × 32                | rpm    | 0   | KP       |
| `0x9357` | <a name="map-567"></a>Maximum throttle signal ratio                     | 1×1 u8         | —                 | —   | raw × 0.410156251       | °TPS   | 3   | KP       |
| `0x9389` | <a name="map-598"></a>Throttle sensor 1 voltage ceiling                 | 1×1 u8         | —                 | —   | raw × 0.01953125098     | V      | 3   | KP       |
| `0x938A` | <a name="map-599"></a>Throttle sensor 2 voltage ceiling                 | 1×1 u8         | —                 | —   | raw × 0.01953125098     | V      | 3   | KP       |
| `0x938B` | <a name="map-600"></a>Throttle sensor 1 voltage floor                   | 1×1 u8         | —                 | —   | raw × 0.01953125098     | V      | 3   | KP       |
| `0x938C` | <a name="map-601"></a>Throttle sensor 2 voltage floor                   | 1×1 u8         | —                 | —   | raw × 0.01953125098     | V      | 3   | KP       |
| `0x98AA` | <a name="map-860"></a>Throttle and airflow error filter                 | 1×1 u16le      | —                 | —   | raw                     | —      | 0   | KP       |
| `0x98AC` | <a name="map-861"></a>Integrated throttle and airflow error threshold   | 1×1 u16le      | —                 | —   | raw                     | —      | 0   | KP       |
| `0x98AE` | <a name="map-862"></a>Average throttle and airflow error threshold      | 1×1 u16le      | —                 | —   | raw                     | —      | 0   | KP       |
| `0xC23C` | <a name="map-130"></a>Air charge deviation threshold for throttle check | 8×1 u8         | [0xA031](#0xa031) | —   | raw × 5.425347222222222 | mg/stk | 2   | KP       |

<a name="folder-80"></a>

### Checks - Battery supply

| Offset   | Calibration                                                        | Storage | Conversion         | Unit | DP  | Evidence |
| -------- | ------------------------------------------------------------------ | ------- | ------------------ | ---- | --- | -------- |
| `0x91DB` | <a name="map-395"></a>Battery test engine speed                    | u8      | raw × 32           | rpm  | 0   | KP       |
| `0x9390` | <a name="map-605"></a>Battery fault debounce increment             | u8      | raw                | —    | 0   | KP       |
| `0x9391` | <a name="map-606"></a>Battery fault debounce limit                 | u8      | raw                | —    | 0   | KP       |
| `0x9395` | <a name="map-610"></a>Battery high plausibility debounce increment | u8      | raw                | —    | 0   | KP       |
| `0x9396` | <a name="map-611"></a>Battery high plausibility debounce limit     | u8      | raw                | —    | 0   | KP       |
| `0x9397` | <a name="map-612"></a>Upper battery plausibility threshold         | u8      | raw × 0.1176470588 | V    | 3   | KP       |
| `0x9399` | <a name="map-614"></a>Battery floor for high signal test           | u8      | raw × 0.1176470588 | V    | 3   | KP       |
| `0x939B` | <a name="map-616"></a>Battery floor for low signal test            | u8      | raw × 0.1176470588 | V    | 3   | KP       |

<a name="folder-81"></a>

### Checks - Sensor supply

| Offset   | Calibration                                              | Storage | Conversion          | Unit | DP  | Evidence |
| -------- | -------------------------------------------------------- | ------- | ------------------- | ---- | --- | -------- |
| `0x937F` | <a name="map-590"></a>Reference supply 2 voltage floor   | u8      | raw × 0.01953125098 | V    | 3   | KP       |
| `0x9380` | <a name="map-591"></a>Reference supply 2 voltage ceiling | u8      | raw × 0.01953125098 | V    | 3   | KP       |

<a name="folder-82"></a>

### Checks - Road speed

| Offset   | Calibration                                                 | Storage | Conversion | Unit | DP  | Evidence |
| -------- | ----------------------------------------------------------- | ------- | ---------- | ---- | --- | -------- |
| `0x9153` | <a name="map-360"></a>Substitute gear for manual gearbox    | u8      | raw        | —    | 0   | KP       |
| `0x93CE` | <a name="map-656"></a>Road speed fault debounce increment   | u8      | raw        | —    | 0   | KP       |
| `0x93CF` | <a name="map-657"></a>Cruise speed fault debounce increment | u8      | raw        | —    | 0   | KP       |
| `0x93D0` | <a name="map-658"></a>Speed fault debounce limit            | u8      | raw        | —    | 0   | KP       |
| `0x945A` | <a name="map-736"></a>Substitute road speed                 | u8      | raw        | km/h | 0   | KP       |

[Back to systems](#systems) · [Axis register](#axis-register)

## Onboard tests and misfire detection

[Cylinder roughness estimate](#folder-14) · [Crankshaft speed variation](#folder-175) · [Roughness options](#folder-176) · [OBD - Catalyst test stability](#folder-131) · [OBD - Catalyst conversion](#folder-132) · [OBD - Exhaust valve](#folder-133) · [OBD - Rear sensor heater](#folder-134) · [OBD - Front sensor heater](#folder-135) · [OBD - Misfire thresholds](#folder-136) · [OBD - Misfire counts](#folder-137) · [OBD - NOx sensor](#folder-138) · [OBD - Road surface](#folder-139) · [OBD - Secondary air delivery](#folder-140) · [OBD - Throttle and load agreement](#folder-141) · [OBD - Wideband sensor](#folder-142)

<a name="folder-14"></a>

### Cylinder roughness estimate

| Offset   | Calibration                                       | Storage | Conversion | Unit | DP  | Evidence |
| -------- | ------------------------------------------------- | ------- | ---------- | ---- | --- | -------- |
| `0x9118` | <a name="map-335"></a>Background roughness filter | u8      | raw        | —    | 0   | KP       |

<a name="folder-175"></a>

### Crankshaft speed variation

| Offset   | Calibration                                                        | Storage | Conversion          | Unit | DP  | Evidence |
| -------- | ------------------------------------------------------------------ | ------- | ------------------- | ---- | --- | -------- |
| `0x91D7` | <a name="map-392"></a>Upper speed for segment learning - Manual    | u8      | raw × 32            | rpm  | 0   | KP       |
| `0x91D8` | <a name="map-393"></a>Lower speed for segment learning - Automatic | u8      | raw × 32            | rpm  | 0   | KP       |
| `0x9510` | <a name="map-760"></a>Maximum crank angle variation for roughness  | u16le   | raw × 0.01525878669 | %.   | 3   | KP       |
| `0x9738` | <a name="map-797"></a>Segment time learning filter for roughness   | u16le   | raw                 | —    | 0   | KP       |
| `0x973A` | <a name="map-798"></a>Fast segment time learning filter            | u16le   | raw                 | —    | 0   | KP       |

<a name="folder-176"></a>

### Roughness options

| Offset   | Calibration                                                       | Storage | Conversion        | Unit   | DP  | Evidence |
| -------- | ----------------------------------------------------------------- | ------- | ----------------- | ------ | --- | -------- |
| `0x9351` | <a name="map-561"></a>Throttle rate ceiling for roughness checks  | u8      | raw × 11.71372549 | °TPS/s | 3   | KP       |
| `0x9764` | <a name="map-799"></a>Roughness check delay after start           | u16le   | raw × 0.1         | s      | 3   | KP       |
| `0x9896` | <a name="map-852"></a>Throttle rate delay for roughness detection | u16le   | raw × 0.01        | s      | 3   | KP       |

<a name="folder-131"></a>

### OBD - Catalyst test stability

| Offset     | Calibration                                                     | Storage | Conversion               | Unit   | DP  | Evidence      |
| ---------- | --------------------------------------------------------------- | ------- | ------------------------ | ------ | --- | ------------- |
| `0x91BD` ★ | <a name="map-382"></a>Catalyst stability speed ceiling          | u8      | raw × 32                 | rpm    | 0   | C · `0x45560` |
| `0x9350` ★ | <a name="map-560"></a>Accumulated throttle closing rate         | u8      | raw × 0.02               | s      | 3   | C · `0x45672` |
| `0x96AE` ★ | <a name="map-784"></a>Catalyst test engine speed filter         | u16le   | raw × 0.0000152587890625 | x      | 5   | C · `0x45578` |
| `0x96BC` ★ | <a name="map-785"></a>Speed deviation limit for catalyst test   | u16le   | raw                      | rpm    | 0   | C · `0x455D4` |
| `0x989C` ★ | <a name="map-854"></a>Upper accumulated throttle rate threshold | u16le   | raw × 11.71764706        | °TPS/s | 3   | C · `0x45652` |
| `0x989E` ★ | <a name="map-855"></a>Lower accumulated throttle rate threshold | u16le   | raw × 11.71764706        | °TPS/s | 3   | C · `0x4564E` |

<a name="folder-132"></a>

### OBD - Catalyst conversion

| Offset     | Calibration                                                            | Storage | Conversion           | Unit | DP  | Evidence      |
| ---------- | ---------------------------------------------------------------------- | ------- | -------------------- | ---- | --- | ------------- |
| `0x90F4` ★ | <a name="map-330"></a>Catalyst diagnostic upper threshold              | u8      | raw × 0.015625       | x    | 4   | C · `0x45A58` |
| `0x92E2`   | <a name="map-523"></a>Minimum coolant temperature - Catalyst test      | u8      | raw × 0.75 − 48      | °C   | 3   | T · `0x3F4BE` |
| `0x9404` ★ | <a name="map-240"></a>Maximum speed for catalyst test                  | u8      | raw                  | km/h | 0   | C · `0x457D2` |
| `0x9419`   | <a name="map-241"></a>Minimum speed for catalyst test                  | u8      | raw                  | —    | 0   | KP            |
| `0x94FA`   | <a name="map-751"></a>Filtered canister load ceiling for catalyst test | u16le   | raw                  | —    | 0   | KP            |
| `0x977C` ★ | <a name="map-802"></a>Catalyst warm qualification time limit           | u16le   | raw × 0.02           | s    | 3   | C · `0x45758` |
| `0x977E`   | <a name="map-803"></a>Catalyst temperature test delay                  | u16le   | raw × 0.02           | s    | 3   | KP            |
| `0x993C` ★ | <a name="map-903"></a>Rear oxygen peak deviation for catalyst test     | u16le   | raw × 0.004882812317 | V    | 3   | C · `0x459A0` |
| `0x993E` ★ | <a name="map-904"></a>Rear oxygen mean voltage change limit            | u16le   | raw × 0.004882812317 | V    | 3   | C · `0x459C0` |
| `0x9940` ★ | <a name="map-905"></a>Rear oxygen mean voltage ceiling                 | u16le   | raw × 0.004882812317 | V    | 3   | C · `0x45996` |
| `0x9942` ★ | <a name="map-906"></a>Rear oxygen mean voltage floor                   | u16le   | raw × 0.004882812317 | V    | 3   | C · `0x45990` |

<a name="folder-133"></a>

### OBD - Exhaust valve

| Offset   | Calibration                                           | Storage | Conversion | Unit | DP  | Evidence |
| -------- | ----------------------------------------------------- | ------- | ---------- | ---- | --- | -------- |
| `0x92CC` | <a name="map-509"></a>Exhaust valve test cycle factor | u8      | raw        | —    | 0   | KP       |

<a name="folder-134"></a>

### OBD - Rear sensor heater

| Offset   | Calibration                                               | Storage | Conversion         | Unit | DP  | Evidence |
| -------- | --------------------------------------------------------- | ------- | ------------------ | ---- | --- | -------- |
| `0x939C` | <a name="map-617"></a>Battery floor for rear heater OBD 2 | u8      | raw × 0.1019607843 | V    | 3   | KP       |
| `0x9836` | <a name="map-847"></a>Rear heater OBD cycle count         | u16le   | raw                | —    | 0   | KP       |

<a name="folder-135"></a>

### OBD - Front sensor heater

| Offset   | Calibration                                                 | Storage | Conversion | Unit | DP  | Evidence |
| -------- | ----------------------------------------------------------- | ------- | ---------- | ---- | --- | -------- |
| `0x9830` | <a name="map-844"></a>Front heater open circuit test cycles | u16le   | raw        | —    | 0   | KP       |

<a name="folder-136"></a>

### OBD - Misfire thresholds

| Offset     | Calibration                                                                 | Size · storage | X                 | Y                 | Conversion  | Unit | DP  | Evidence |
| ---------- | --------------------------------------------------------------------------- | -------------- | ----------------- | ----------------- | ----------- | ---- | --- | -------- |
| `0xED10`   | <a name="map-155"></a>Roughness threshold at stoichiometry - Automatic      | 6×10 u16le     | [0xA7E6](#0xa7e6) | [0xAAD4](#0xaad4) | raw − 65536 | us   | 0   | KP       |
| `0xED88`   | <a name="map-60"></a>Roughness at stoichiometry - Automatic, clutch engaged | 6×10 u16le     | [0xA7E6](#0xa7e6) | [0xAAD4](#0xaad4) | raw − 65536 | us   | 0   | KP       |
| `0xEE00` ★ | <a name="map-84"></a>Roughness threshold at stoichiometry - Manual          | 6×10 u16le     | [0xA7E6](#0xa7e6) | [0xAAD4](#0xaad4) | raw − 65536 | us   | 0   | KP       |

<a name="folder-137"></a>

### OBD - Misfire counts

| Offset   | Calibration                                                     | Size · storage | X                 | Y                 | Conversion | Unit | DP  | Evidence      |
| -------- | --------------------------------------------------------------- | -------------- | ----------------- | ----------------- | ---------- | ---- | --- | ------------- |
| `0x90C8` | <a name="map-315"></a>Debounce limit - Segment duration         | 1×1 u8         | —                 | —                 | raw        | —    | 0   | KP            |
| `0x91B5` | <a name="map-380"></a>Maximum speed for roughness evaluation    | 1×1 u8         | —                 | —                 | raw × 32   | rpm  | 0   | T · `0x738C8` |
| `0x91CE` | <a name="map-388"></a>Minimum speed for roughness evaluation    | 1×1 u8         | —                 | —                 | raw × 32   | rpm  | 0   | KP            |
| `0x91CF` | <a name="map-389"></a>Roughness speed floor - Automatic         | 1×1 u8         | —                 | —                 | raw × 32   | rpm  | 0   | T · `0x3F4B4` |
| `0x96A2` | <a name="map-268"></a>Individual misfire threshold A            | 1×1 u16le      | —                 | —                 | raw        | —    | 0   | KP            |
| `0x96A4` | <a name="map-780"></a>Misfire total threshold B - Automatic     | 1×1 u16le      | —                 | —                 | raw        | —    | 0   | KP            |
| `0x96A6` | <a name="map-781"></a>Misfire total threshold B - Manual        | 1×1 u16le      | —                 | —                 | raw        | —    | 0   | KP            |
| `0xC272` | <a name="map-44"></a>Misfire weighting by engine speed and load | 6×6 u8         | [0xA0BA](#0xa0ba) | [0xA0B3](#0xa0b3) | raw        | raw  | 0   | KP            |

<a name="folder-138"></a>

### OBD - NOx sensor

| Offset   | Calibration                                                   | Storage | Conversion | Unit | DP  | Evidence |
| -------- | ------------------------------------------------------------- | ------- | ---------- | ---- | --- | -------- |
| `0x92CA` | <a name="map-508"></a>Maximum wait for oxygen sensor response | u8      | raw × 0.02 | s    | 3   | KP       |

<a name="folder-139"></a>

### OBD - Road surface

| Offset   | Calibration                                                 | Size · storage | X                 | Y   | Conversion          | Unit | DP  | Evidence |
| -------- | ----------------------------------------------------------- | -------------- | ----------------- | --- | ------------------- | ---- | --- | -------- |
| `0x940F` | <a name="map-239"></a>Rough road detection speed ceiling    | 1×1 u8         | —                 | —   | raw                 | —    | 0   | KP       |
| `0xF56A` | <a name="map-194"></a>Filtered wheel acceleration threshold | 6×1 u16le      | [0xA32F](#0xa32f) | —   | raw × 0.06103888177 | —    | 5   | KP       |

<a name="folder-140"></a>

### OBD - Secondary air delivery

| Offset   | Calibration                                    | Storage | Conversion | Unit | DP  | Evidence |
| -------- | ---------------------------------------------- | ------- | ---------- | ---- | --- | -------- |
| `0x979E` | <a name="map-819"></a>Secondary air test delay | u16le   | raw × 0.1  | s    | 3   | KP       |

<a name="folder-141"></a>

### OBD - Throttle and load agreement

| Offset   | Calibration                                                           | Storage | Conversion                            | Unit   | DP  | Evidence |
| -------- | --------------------------------------------------------------------- | ------- | ------------------------------------- | ------ | --- | -------- |
| `0x90BD` | <a name="map-308"></a>Debounce limit - Load and throttle agreement    | u8      | raw                                   | —      | 0   | KP       |
| `0x91BE` | <a name="map-383"></a>Throttle and load check speed ceiling           | u8      | raw × 32                              | rpm    | 0   | KP       |
| `0x91D3` | <a name="map-390"></a>Throttle and load check speed floor             | u8      | raw × 32                              | rpm    | 0   | KP       |
| `0x99F8` | <a name="map-922"></a>Throttle area control ratio ceiling 1           | s16le   | raw × 0.001525878904 − 0.000000073728 | %      | 3   | KP       |
| `0x99FA` | <a name="map-923"></a>Throttle area control ratio ceiling 2           | s16le   | raw × 0.001525878904 − 0.000000073728 | %      | 3   | KP       |
| `0x99FC` | <a name="map-924"></a>Throttle area control ratio floor 1             | s16le   | raw × 0.001525878904 − 0.000000073728 | %      | 3   | KP       |
| `0x9A5C` | <a name="map-928"></a>Pressure rise limit for throttle and load check | s16le   | raw × 0.002529907225 − 0.0000000512   | hPa/ms | 3   | KP       |
| `0x9A5E` | <a name="map-929"></a>Pressure fall limit for throttle and load check | s16le   | raw × 0.002529907225 − 0.0000000512   | hPa/ms | 3   | KP       |

<a name="folder-142"></a>

### OBD - Wideband sensor

| Offset   | Calibration                                                                | Storage | Conversion      | Unit | DP  | Evidence |
| -------- | -------------------------------------------------------------------------- | ------- | --------------- | ---- | --- | -------- |
| `0x92E6` | <a name="map-526"></a>Minimum coolant temperature - Wideband sensor check  | u8      | raw × 0.75 − 48 | °C   | 3   | KP       |
| `0x94F6` | <a name="map-750"></a>Filtered canister load ceiling for front sensor test | u16le   | raw             | —    | 0   | KP       |

[Back to systems](#systems) · [Axis register](#axis-register)

## Vehicle systems and service

[Service - Output tests](#folder-2) · [Service - Fuel leak check](#folder-3) · [Cooling - Fan demand](#folder-9) · [Fuel pump operation](#folder-10) · [Alternator load](#folder-18) · [Power supply after key-off](#folder-20) · [Start authorization](#folder-21) · [Vehicle configuration](#folder-94) · [Air conditioning state](#folder-168) · [Engine CAN signals](#folder-171) · [Battery supply](#folder-185)

<a name="folder-2"></a>

### Service - Output tests

| Offset   | Calibration                                                         | Storage | Conversion | Unit | DP  | Evidence |
| -------- | ------------------------------------------------------------------- | ------- | ---------- | ---- | --- | -------- |
| `0x911E` | <a name="map-338"></a>External roughness threshold learning ceiling | u8      | raw        | —    | 0   | KP       |
| `0x911F` | <a name="map-339"></a>External roughness threshold learning floor   | u8      | raw        | —    | 0   | KP       |

<a name="folder-3"></a>

### Service - Fuel leak check

| Offset   | Calibration                                                 | Storage | Conversion      | Unit | DP  | Evidence |
| -------- | ----------------------------------------------------------- | ------- | --------------- | ---- | --- | -------- |
| `0x9336` | <a name="map-545"></a>Intake air ceiling for fuel leak test | u8      | raw × 0.75 − 48 | °C   | 3   | KP       |
| `0x97B0` | <a name="map-822"></a>Minimum fuel leak test hold time      | u16le   | raw × 0.01      | s    | 3   | KP       |

<a name="folder-9"></a>

### Cooling - Fan demand

| Offset   | Calibration                                                     | Size · storage | X                 | Y   | Conversion     | Unit | DP  | Evidence |
| -------- | --------------------------------------------------------------- | -------------- | ----------------- | --- | -------------- | ---- | --- | -------- |
| `0x9420` | <a name="map-684"></a>Brake system speed release threshold      | 1×1 u8         | —                 | —   | raw            | km/h | 0   | KP       |
| `0xC2F3` | <a name="map-195"></a>Cooling fan demand by coolant temperature | 8×1 u8         | [0xA0E5](#0xa0e5) | —   | raw × 0.390625 | %    | 2   | KP       |

<a name="folder-10"></a>

### Fuel pump operation

| Offset   | Calibration                                           | Storage | Conversion | Unit | DP  | Evidence |
| -------- | ----------------------------------------------------- | ------- | ---------- | ---- | --- | -------- |
| `0x910E` | <a name="map-225"></a>Fuel pump relay delay at key-on | u8      | raw × 0.02 | s    | 2   | KP       |
| `0x910F` | <a name="map-226"></a>Fuel pump stop delay            | u8      | raw × 0.02 | —    | 2   | KP       |

<a name="folder-18"></a>

### Alternator load

| Offset   | Calibration                                   | Storage | Conversion | Unit | DP  | Evidence |
| -------- | --------------------------------------------- | ------- | ---------- | ---- | --- | -------- |
| `0x9152` | <a name="map-359"></a>Minimum alternator load | u8      | raw × 3.2  | %    | 3   | KP       |

<a name="folder-20"></a>

### Power supply after key-off

| Offset   | Calibration                                        | Storage | Conversion | Unit | DP  | Evidence |
| -------- | -------------------------------------------------- | ------- | ---------- | ---- | --- | -------- |
| `0x97D8` | <a name="map-826"></a>Maximum cranking duration    | u16le   | raw × 0.1  | s    | 3   | KP       |
| `0x97DA` | <a name="map-827"></a>External cranking time limit | u16le   | raw × 0.1  | s    | 3   | KP       |

<a name="folder-21"></a>

### Start authorization

| Offset   | Calibration                                               | Storage | Conversion | Unit | DP  | Evidence |
| -------- | --------------------------------------------------------- | ------- | ---------- | ---- | --- | -------- |
| `0x97D6` | <a name="map-825"></a>Start authorization message timeout | u16le   | raw × 0.01 | s    | 3   | KP       |

<a name="folder-94"></a>

### Vehicle configuration

| Offset   | Calibration                                        | Storage | Conversion | Unit | DP  | Evidence |
| -------- | -------------------------------------------------- | ------- | ---------- | ---- | --- | -------- |
| `0x9407` | <a name="map-227"></a>Road speed cap - Equipment 1 | u8      | raw        | km/h | 0   | KP       |
| `0x9408` | <a name="map-228"></a>Road speed cap - Equipment 2 | u8      | raw        | km/h | 0   | KP       |
| `0x9409` | <a name="map-229"></a>Road speed cap - Equipment 3 | u8      | raw        | km/h | 0   | KP       |

<a name="folder-168"></a>

### Air conditioning state

| Offset   | Calibration                                                        | Storage | Conversion      | Unit | DP  | Evidence |
| -------- | ------------------------------------------------------------------ | ------- | --------------- | ---- | --- | -------- |
| `0x922A` | <a name="map-441"></a>Air conditioning transition time             | u8      | raw × 0.1       | s    | 3   | KP       |
| `0x92D2` | <a name="map-515"></a>Coolant threshold for A/C compressor shutoff | u8      | raw × 0.75 − 48 | °C   | 3   | KP       |
| `0x9402` | <a name="map-681"></a>Maximum road speed for A/C compressor cutoff | u8      | raw             | km/h | 0   | KP       |

<a name="folder-171"></a>

### Engine CAN signals

| Offset   | Calibration                                          | Storage | Conversion | Unit    | DP  | Evidence |
| -------- | ---------------------------------------------------- | ------- | ---------- | ------- | --- | -------- |
| `0x90ED` | <a name="map-325"></a>Fallback fuel level on CAN     | u8      | raw        | l       | 0   | KP       |
| `0x90F0` | <a name="map-328"></a>CAN torque rate limit on error | u8      | raw × 0.25 | Nm/step | 3   | KP       |
| `0x90F1` | <a name="map-329"></a>CAN input torque loss factor   | u8      | raw        | —       | 0   | KP       |

<a name="folder-185"></a>

### Battery supply

| Offset   | Calibration                                                      | Storage | Conversion         | Unit | DP  | Evidence |
| -------- | ---------------------------------------------------------------- | ------- | ------------------ | ---- | --- | -------- |
| `0x9393` | <a name="map-608"></a>Maximum battery voltage for OBD 1          | u8      | raw × 0.1019607843 | V    | 3   | KP       |
| `0x9394` | <a name="map-609"></a>Maximum battery voltage for OBD 2          | u8      | raw × 0.1019607843 | V    | 3   | KP       |
| `0x939A` | <a name="map-615"></a>Minimum battery voltage for jump detection | u8      | raw × 0.1019607843 | V    | 3   | KP       |
| `0x939E` | <a name="map-619"></a>Minimum battery voltage for OBD 1          | u8      | raw × 0.1019607843 | V    | 3   | KP       |
| `0x939F` | <a name="map-620"></a>Minimum battery voltage for OBD 2          | u8      | raw × 0.1019607843 | V    | 3   | KP       |

[Back to systems](#systems) · [Axis register](#axis-register)

## Other calibrations

[My maps](#folder-1) · [Variant comparison - C230](#folder-128) · [Additional calibrations](#folder-130) · [Calibration review](#folder-151) · [Unidentified tables](#folder-167)

<a name="folder-1"></a>

### My maps

| Offset   | Calibration                                                         | Size · storage | X                 | Y                 | Conversion              | Unit       | DP  | Evidence      |
| -------- | ------------------------------------------------------------------- | -------------- | ----------------- | ----------------- | ----------------------- | ---------- | --- | ------------- |
| `0x9033` | <a name="map-10"></a>ECU software identifier                        | 13×1 u8        | Index             | —                 | raw                     | raw        | 0   | KP            |
| `0xC244` | <a name="map-942"></a>Full-load charge reference                    | 8×1 u8         | [0xA048](#0xa048) | —                 | raw × 5.425347222222222 | mg/stk     | 2   | T · `0x4736A` |
| `0xD642` | <a name="map-108"></a>Exhaust temperature adjustment in closed loop | 8×8 u16le      | [0x9CEE](#0x9cee) | [0x9CE5](#0x9ce5) | raw × 0.0625            | delta degC | 4   | T · `0x6416A` |
| `0xEC0C` | <a name="map-58"></a>Estimated exhaust temperature before catalyst  | 8×8 u16le      | [0x9CEE](#0x9cee) | [0x9CE5](#0x9ce5) | raw × 0.0625            | degC       | 4   | T · `0x64078` |
| `0xEC8C` | <a name="map-59"></a>Estimated exhaust temperature after catalyst   | 8×8 u16le      | [0x9CEE](#0x9cee) | [0x9CE5](#0x9ce5) | raw × 0.0625            | degC       | 4   | T · `0x64198` |

<a name="folder-128"></a>

### Variant comparison - C230

| Offset     | Calibration                                                       | Size · storage | X                 | Y                 | Conversion         | Unit | DP  | Evidence      |
| ---------- | ----------------------------------------------------------------- | -------------- | ----------------- | ----------------- | ------------------ | ---- | --- | ------------- |
| `0xBD05`   | <a name="map-91"></a>Lookup by air charge and rpm [BD05]          | 6×6 u8         | [0xA786](#0xa786) | [0xA778](#0xa778) | raw                | raw  | 0   | Open          |
| `0xBD29`   | <a name="map-199"></a>Angle by air charge and speed [BD29]        | 6×6 u8         | [0xA786](#0xa786) | [0xA778](#0xa778) | raw × 0.375 − 48   | deg  | 3   | Open          |
| `0xC0C8`   | <a name="map-39"></a>Lookup by gear or state and CD60 [C0C8]      | 6×12 u8        | [0x9AEB](#0x9aeb) | [0xA7CC](#0xa7cc) | raw                | raw  | 0   | Open          |
| `0xE4A0`   | <a name="map-87"></a>Lookup by gear or state and CD60 [E4A0]      | 6×12 u16le     | [0x9AEB](#0x9aeb) | [0xA7CC](#0xa7cc) | raw                | raw  | 0   | Open          |
| `0xE530`   | <a name="map-88"></a>Lookup by input A896 [E530]                  | 8×1 u16le      | [0xA896](#0xa896) | —                 | raw                | raw  | 0   | Open          |
| `0xE540`   | <a name="map-1123"></a>Lookup by input A8A8 [E540]                | 8×1 u16le      | [0xA8A8](#0xa8a8) | —                 | raw                | raw  | 0   | Open          |
| `0xE550`   | <a name="map-1124"></a>Lookup by input A8BA [E550]                | 8×1 u16le      | [0xA8BA](#0xa8ba) | —                 | raw                | raw  | 0   | Open          |
| `0xE5F0`   | <a name="map-56"></a>Intermediate load for the torque model       | 12×12 u16le    | [0xA8F4](#0xa8f4) | [0xA8DA](#0xa8da) | raw                | raw  | 0   | C · `0x3FF84` |
| `0xE918`   | <a name="map-57"></a>Estimated load and speed lookup [E918]       | 8×8 u16le      | [0xA129](#0xa129) | [0x9FEC](#0x9fec) | raw                | raw  | 0   | Open          |
| `0xE9FC` ★ | <a name="map-85"></a>Additional lambda delay during catalyst test | 6×6 u16le      | [0xA169](#0xa169) | [0xA162](#0xa162) | raw                | raw  | 0   | C · `0x59B10` |
| `0xEE00` ★ | <a name="map-61"></a>Roughness threshold - Manual, raw view       | 6×10 u16le     | [0xA7E6](#0xa7e6) | [0xAAD4](#0xaad4) | raw                | raw  | 0   | KP            |
| `0xF1BA`   | <a name="map-62"></a>Lookup by air charge and rpm [F1BA]          | 4×8 u16le      | [0xABD4](#0xabd4) | [0xA2A0](#0xa2a0) | raw × 0.000122 − 4 | —    | 5   | Open          |
| `0xF696`   | <a name="map-67"></a>Lookup by input AC52 [F696]                  | 16×1 u16le     | [0xAC52](#0xac52) | —                 | raw                | raw  | 0   | Open          |
| `0xF6B6`   | <a name="map-1127"></a>Lookup by input AC74 [F6B6]                | 16×1 u16le     | [0xAC74](#0xac74) | —                 | raw                | raw  | 0   | Open          |
| `0xF6D6`   | <a name="map-68"></a>Lookup by gear or state and CD60 [F6D6]      | 6×12 u16le     | [0x9AEB](#0x9aeb) | [0xA7CC](#0xa7cc) | raw                | raw  | 0   | Open          |
| `0xF766`   | <a name="map-69"></a>Internal curve on AC96 [F766]                | 16×1 u16le     | [0xAC96](#0xac96) | —                 | raw                | raw  | 0   | Open          |
| `0xF786`   | <a name="map-1128"></a>Lookup by input AC96 [F786]                | 16×1 u16le     | [0xAC96](#0xac96) | —                 | raw                | raw  | 0   | Open          |
| `0xF999`   | <a name="map-83"></a>Pedal gain for monitoring                    | 8×8 u8         | [0xF91B](#0xf91b) | [0xF912](#0xf912) | raw × 0.0078125    | x    | 4   | T · `0x3E326` |
| `0xF9D9`   | <a name="map-76"></a>Estimated load and speed lookup [F9D9]       | 8×8 u8         | [0xF92D](#0xf92d) | [0xF924](#0xf924) | raw                | raw  | 0   | Open          |
| `0xFA9D`   | <a name="map-82"></a>Lookup by coolant and rpm [FA9D]             | 5×5 u8         | [0xF966](#0xf966) | [0xF960](#0xf960) | raw                | raw  | 0   | Open          |

<a name="folder-130"></a>

### Additional calibrations

| Offset   | Calibration                                                        | Size · storage | X                 | Y                 | Conversion           | Unit      | DP  | Evidence      |
| -------- | ------------------------------------------------------------------ | -------------- | ----------------- | ----------------- | -------------------- | --------- | --- | ------------- |
| `0xB67A` | <a name="map-32"></a>Driver torque reduction factor - Monitor 2    | 8×8 u8         | [0x9E0D](#0x9e0d) | [0x9E04](#0x9e04) | raw × 0.0078125      | x         | 4   | KP            |
| `0xB6E0` | <a name="map-153"></a>Heater voltage factor by exhaust temperature | 6×1 u8         | [0x9E43](#0x9e43) | —                 | raw × 0.015625       | —         | 5   | KP            |
| `0xB8C2` | <a name="map-143"></a>Minimum difference from base spark timing    | 8×4 u8         | [0x9E94](#0x9e94) | [0x9E8F](#0x9e8f) | raw × 0.375 − 48     | deg       | 3   | KP            |
| `0xC048` | <a name="map-40"></a>Possible monitored spark reference limit      | 8×8 u8         | [0x9FF5](#0x9ff5) | [0x9FEC](#0x9fec) | raw × 0.375 − 23.625 | —         | 3   | Open          |
| `0xD99E` | <a name="map-95"></a>Possible purge drive frequency [D99E]         | 16×12 u16le    | [0xA4AA](#0xa4aa) | [0xA490](#0xa490) | raw × 0.003052       | —         | 5   | Open          |
| `0xDB1E` | <a name="map-1120"></a>Lookup by Battery voltage [DB1E]            | 8×1 u16le      | [0x9D1F](#0x9d1f) | —                 | raw                  | raw       | 0   | Open          |
| `0xE898` | <a name="map-2"></a>Possible EGR exhaust temperature model [E898]  | 8×8 u16le      | Index             | Index             | raw × 0.0625         | —         | 4   | Open          |
| `0xF15E` | <a name="map-64"></a>Torque increment ceiling by engine speed      | 6×1 u16le      | [0xA286](#0xa286) | —                 | raw × 0.03125        | Nm (est.) | 2   | T · `0x474DA` |
| `0xF16A` | <a name="map-1126"></a>Lookup by E03D and rpm [F16A]               | 6×6 u16le      | [0xA294](#0xa294) | [0xA28D](#0xa28d) | raw                  | raw       | 0   | Open          |
| `0xF8D0` | <a name="map-160"></a>Upper calibration region - Axis overview     | 16×12 u8       | Index             | Index             | raw                  | raw       | 0   | Open          |

<a name="folder-151"></a>

### Calibration review

| Offset     | Calibration                                                                  | Size · storage | X                 | Y                 | Conversion       | Unit | DP  | Evidence      |
| ---------- | ---------------------------------------------------------------------------- | -------------- | ----------------- | ----------------- | ---------------- | ---- | --- | ------------- |
| `0x9632`   | <a name="map-157"></a>Paired calibration values [9632]                       | 2×1 u16le      | Index             | —                 | raw × 0.000031   | —    | 5   | Open          |
| `0xB368`   | <a name="map-36"></a>Lookup by internal signals CD60 and CD62 or CD8C        | 8×16 u8        | [0xA3EE](#0xa3ee) | [0xA3CC](#0xa3cc) | raw              | raw  | 0   | C · `0x69CDE` |
| `0xC24C`   | <a name="map-129"></a>Coolant and speed lookup [C24C]                        | 4×8 u8         | [0xA071](#0xa071) | [0xA068](#0xa068) | raw              | raw  | 0   | Open          |
| `0xC901`   | <a name="map-47"></a>Lookup by CE7B and CCC8 [C901]                          | 8×8 u8         | [0xA188](#0xa188) | [0xAAC2](#0xaac2) | raw × 0.00390625 | x    | 4   | Open          |
| `0xC9E7` ★ | <a name="map-150"></a>Post-start weighting by speed and charge               | 8×8 u8         | [0xA1C8](#0xa1c8) | [0xA1BF](#0xa1bf) | raw × 0.0078125  | x    | 4   | T · `0x65226` |
| `0xC9E7` ★ | <a name="map-151"></a>Post-start weighting by speed and charge - Shared view | 8×8 u8         | [0xA1C8](#0xa1c8) | [0xA1BF](#0xa1bf) | raw × 0.0078125  | x    | 4   | T · `0x65226` |
| `0xD7CE` ★ | <a name="map-92"></a>Speed and throttle lookup [D7CE]                        | 6×16 u16le     | [0x9CFE](#0x9cfe) | [0xA464](#0xa464) | raw              | raw  | 0   | Open          |
| `0xD7CE` ★ | <a name="map-107"></a>Speed and throttle lookup [D7CE] - Shared view         | 6×16 u16le     | [0x9CFE](#0x9cfe) | [0xA464](#0xa464) | raw              | raw  | 0   | Open          |
| `0xDC68`   | <a name="map-96"></a>Speed and air charge lookup [DC68]                      | 8×8 u16le      | [0x9D6D](#0x9d6d) | [0xA594](#0xa594) | raw × 0.03125    | —    | 5   | Open          |
| `0xE02C`   | <a name="map-146"></a>Lookup by coolant [E02C]                               | 8×1 u16le      | [0x9AF9](#0x9af9) | —                 | raw × 0.000877   | —    | 5   | Open          |
| `0xE03C`   | <a name="map-1122"></a>Lookup by E1B0 centered [E03C]                        | 4×1 u16le      | [0xA7B0](#0xa7b0) | —                 | raw              | raw  | 0   | Open          |
| `0xE1B0`   | <a name="map-100"></a>Lookup by coolant and rpm [E1B0]                       | 6×6 u16le      | [0xA061](#0xa061) | [0xA05A](#0xa05a) | raw              | raw  | 0   | Open          |
| `0xE1F8`   | <a name="map-101"></a>Lookup by coolant and rpm [E1F8]                       | 6×6 u16le      | [0xA061](#0xa061) | [0xA05A](#0xa05a) | raw              | raw  | 0   | Open          |

<a name="folder-167"></a>

### Unidentified tables

| Offset     | Calibration                                                              | Size · storage | X                 | Y                 | Conversion          | Unit | DP  | Evidence      |
| ---------- | ------------------------------------------------------------------------ | -------------- | ----------------- | ----------------- | ------------------- | ---- | --- | ------------- |
| `0xB410`   | <a name="map-138"></a>Lookup by CEF4 [B410]                              | 8×1 u8         | [0x9D3B](#0x9d3b) | —                 | raw                 | raw  | 0   | Open          |
| `0xB420`   | <a name="map-139"></a>Lookup by rpm [B420]                               | 4×1 u8         | [0x9D68](#0x9d68) | —                 | raw                 | raw  | 0   | Open          |
| `0xB424`   | <a name="map-1098"></a>Lookup by rpm [B424]                              | 4×1 u8         | [0x9D76](#0x9d76) | —                 | raw                 | raw  | 0   | Open          |
| `0xB60E`   | <a name="map-33"></a>Possible secondary air target multiplier            | 8×8 u8         | [0x9DD5](#0x9dd5) | [0xA656](#0xa656) | raw × 0.00390625    | x    | 4   | Open          |
| `0xB9A6`   | <a name="map-137"></a>Lookup by coolant and rpm [B9A6]                   | 4×4 u8         | [0x9BC6](#0x9bc6) | [0xA6F0](#0xa6f0) | raw                 | raw  | 0   | Open          |
| `0xB9B6`   | <a name="map-1099"></a>Lookup by rpm [B9B6]                              | 4×1 u8         | [0xA6F0](#0xa6f0) | —                 | raw                 | raw  | 0   | Open          |
| `0xBDAD`   | <a name="map-111"></a>Pedal and speed lookup [BDAD]                      | 5×7 u8         | [0x9F82](#0x9f82) | [0x9F75](#0x9f75) | raw                 | raw  | 0   | Open          |
| `0xBDD0`   | <a name="map-112"></a>Pedal and speed lookup [BDD0]                      | 5×7 u8         | [0x9F82](#0x9f82) | [0x9F75](#0x9f75) | raw                 | raw  | 0   | Open          |
| `0xBDF3`   | <a name="map-113"></a>Lookup by E1AA and rpm [BDF3]                      | 4×4 u8         | [0x9F8D](#0x9f8d) | [0x9F88](#0x9f88) | raw                 | raw  | 0   | Open          |
| `0xBE03`   | <a name="map-114"></a>Lookup by E1AA and rpm [BE03]                      | 4×4 u8         | [0x9F8D](#0x9f8d) | [0x9F88](#0x9f88) | raw                 | raw  | 0   | Open          |
| `0xBE13`   | <a name="map-110"></a>Lookup by input 9F92 [BE13]                        | 8×1 u8         | [0x9F92](#0x9f92) | —                 | raw                 | raw  | 0   | Open          |
| `0xBE1B`   | <a name="map-1100"></a>Lookup by input 9F92 [BE1B]                       | 8×1 u8         | [0x9F92](#0x9f92) | —                 | raw                 | raw  | 0   | Open          |
| `0xBE23`   | <a name="map-1101"></a>Lookup by road speed and coolant [BE23]           | 4×8 u8         | [0x9F9B](#0x9f9b) | [0x9F6C](#0x9f6c) | raw                 | raw  | 0   | Open          |
| `0xBE43`   | <a name="map-115"></a>Lookup by road speed and coolant [BE43]            | 4×8 u8         | [0x9F9B](#0x9f9b) | [0x9F6C](#0x9f6c) | raw                 | raw  | 0   | Open          |
| `0xBE87`   | <a name="map-123"></a>Lookup by E0F8 counter and Coolant at start [BE87] | 8×4 u8         | [0xA656](#0xa656) | [0x9FAE](#0x9fae) | raw                 | raw  | 0   | Open          |
| `0xBED5`   | <a name="map-124"></a>Lookup by E1B0 centered [BED5]                     | 12×1 u8        | [0xA73C](#0xa73c) | —                 | raw                 | raw  | 0   | Open          |
| `0xBEE1`   | <a name="map-1102"></a>Lookup by E1B0 centered [BEE1]                    | 12×1 u8        | [0xA73C](#0xa73c) | —                 | raw                 | raw  | 0   | Open          |
| `0xBEED`   | <a name="map-1103"></a>Lookup by E1B0 centered [BEED]                    | 12×1 u8        | [0xA73C](#0xa73c) | —                 | raw                 | raw  | 0   | Open          |
| `0xBEF9`   | <a name="map-1104"></a>Lookup by E1B0 centered [BEF9]                    | 12×1 u8        | [0xA73C](#0xa73c) | —                 | raw                 | raw  | 0   | Open          |
| `0xC2FF`   | <a name="map-43"></a>Lookup by CEF2 [C2FF]                               | 8×1 u8         | [0xA0FA](#0xa0fa) | —                 | raw                 | raw  | 0   | Open          |
| `0xC307`   | <a name="map-1105"></a>Lookup by E2CE and Pressure ratio [C307]          | 8×8 u8         | [0xA860](#0xa860) | [0xA6AE](#0xa6ae) | raw                 | raw  | 0   | Open          |
| `0xC3DD`   | <a name="map-45"></a>Lookup by gear or state and D0EE / D0F1 [C3DD]      | 6×12 u8        | [0x9AEB](#0x9aeb) | [0xA10C](#0xa10c) | raw                 | raw  | 0   | Open          |
| `0xC6AF` ★ | <a name="map-179"></a>Rear oxygen adaptation response by error           | 16×1 u8        | [0xA9EC](#0xa9ec) | —                 | raw − 128           | raw  | 0   | C · `0x44B3A` |
| `0xC6BF` ★ | <a name="map-180"></a>Rear oxygen trim response by error                 | 16×1 u8        | [0xAA0E](#0xaa0e) | —                 | raw − 128           | raw  | 0   | C · `0x44A6E` |
| `0xC9C7`   | <a name="map-149"></a>Initial fuel weighting by temperature              | 8×4 u8         | [0x9AF9](#0x9af9) | [0xA1BA](#0xa1ba) | raw × 0.00390625    | x    | 4   | T · `0x651C0` |
| `0xCE3D`   | <a name="map-48"></a>Lookup by CE7C and coolant [CE3D]                   | 4×8 u8         | [0xA243](#0xa243) | [0x9AF9](#0x9af9) | raw                 | raw  | 0   | Open          |
| `0xCE5D`   | <a name="map-49"></a>Lookup by CE7C and coolant [CE5D]                   | 4×8 u8         | [0xA243](#0xa243) | [0x9AF9](#0x9af9) | raw                 | raw  | 0   | Open          |
| `0xD083`   | <a name="map-127"></a>Lookup by D07F [D083]                              | 8×1 u8         | [0xA30A](#0xa30a) | —                 | raw                 | raw  | 0   | Open          |
| `0xD08B`   | <a name="map-1107"></a>Lookup by D07F [D08B]                             | 8×1 u8         | [0xA30A](#0xa30a) | —                 | raw                 | raw  | 0   | Open          |
| `0xD093`   | <a name="map-128"></a>Lookup by D07F [D093]                              | 8×1 u8         | [0xA30A](#0xa30a) | —                 | raw                 | raw  | 0   | Open          |
| `0xD09B`   | <a name="map-1108"></a>Lookup by D07F [D09B]                             | 8×1 u8         | [0xA30A](#0xa30a) | —                 | raw                 | raw  | 0   | Open          |
| `0xD0A3`   | <a name="map-140"></a>Lookup by input A313 [D0A3]                        | 8×1 u8         | [0xA313](#0xa313) | —                 | raw                 | raw  | 0   | Open          |
| `0xD0AB`   | <a name="map-121"></a>Gear and internal input lookup [D0AB]              | 6×8 u8         | [0x9AEB](#0x9aeb) | [0xA31C](#0xa31c) | raw                 | raw  | 0   | Open          |
| `0xD0DB`   | <a name="map-122"></a>Lookup by CA36 [D0DB]                              | 6×1 u8         | [0xAC14](#0xac14) | —                 | raw                 | raw  | 0   | Open          |
| `0xD0E1`   | <a name="map-1109"></a>Lookup by CA36 [D0E1]                             | 6×1 u8         | [0xAC14](#0xac14) | —                 | raw                 | raw  | 0   | Open          |
| `0xD0E7`   | <a name="map-1110"></a>Lookup by CA36 [D0E7]                             | 3×1 u8         | [0xAC22](#0xac22) | —                 | raw                 | raw  | 0   | Open          |
| `0xD0EA`   | <a name="map-1111"></a>Lookup by CA36 [D0EA]                             | 3×1 u8         | [0xAC22](#0xac22) | —                 | raw                 | raw  | 0   | Open          |
| `0xD0ED`   | <a name="map-1112"></a>Lookup by CA36 [D0ED]                             | 3×1 u8         | [0xAC22](#0xac22) | —                 | raw                 | raw  | 0   | Open          |
| `0xD0F0`   | <a name="map-1113"></a>Lookup by CA36 [D0F0]                             | 3×1 u8         | [0xAC22](#0xac22) | —                 | raw                 | raw  | 0   | Open          |
| `0xD178`   | <a name="map-119"></a>Lookup by gear or state [D178]                     | 6×1 u16le      | [0x9AE4](#0x9ae4) | —                 | raw                 | raw  | 0   | Open          |
| `0xD184`   | <a name="map-1114"></a>Lookup by gear or state [D184]                    | 6×1 u16le      | [0x9AE4](#0x9ae4) | —                 | raw                 | raw  | 0   | Open          |
| `0xD190`   | <a name="map-1115"></a>Lookup by gear or state [D190]                    | 6×1 u16le      | [0x9AE4](#0x9ae4) | —                 | raw                 | raw  | 0   | Open          |
| `0xD19C`   | <a name="map-1116"></a>Lookup by gear or state [D19C]                    | 6×1 u16le      | [0x9AE4](#0x9ae4) | —                 | raw                 | raw  | 0   | Open          |
| `0xD1A8`   | <a name="map-1117"></a>Lookup by gear or state [D1A8]                    | 6×1 u16le      | [0x9AEB](#0x9aeb) | —                 | raw                 | raw  | 0   | Open          |
| `0xD1B4`   | <a name="map-1118"></a>Lookup by gear or state [D1B4]                    | 6×1 u16le      | [0x9AEB](#0x9aeb) | —                 | raw                 | raw  | 0   | Open          |
| `0xD1C0`   | <a name="map-1119"></a>Lookup by gear or state [D1C0]                    | 6×1 u16le      | [0x9AEB](#0x9aeb) | —                 | raw                 | raw  | 0   | Open          |
| `0xDB3A`   | <a name="map-105"></a>Lookup by Air mass flow [DB3A]                     | 9×1 u16le      | [0xA50C](#0xa50c) | —                 | raw                 | raw  | 0   | Open          |
| `0xDB4C`   | <a name="map-103"></a>Lookup by input A520 [DB4C]                        | 20×1 u16le     | [0xA520](#0xa520) | —                 | raw × 0.08291752499 | —    | 5   | Open          |
| `0xDEE0`   | <a name="map-106"></a>Lookup by E520 [DEE0]                              | 6×1 u16le      | [0xA6E2](#0xa6e2) | —                 | raw                 | raw  | 0   | Open          |
| `0xDEEC`   | <a name="map-99"></a>Lookup by air charge and rpm [DEEC]                 | 8×8 u16le      | [0x9D16](#0x9d16) | [0x9D0D](#0x9d0d) | raw × 0.000977      | —    | 5   | Open          |
| `0xDF9C`   | <a name="map-147"></a>Lookup by intake temp and Coolant at start [DF9C]  | 6×6 u16le      | [0x9F65](#0x9f65) | [0x9F5E](#0x9f5e) | raw                 | raw  | 0   | Open          |
| `0xDFE4`   | <a name="map-148"></a>Lookup by intake temp and Coolant at start [DFE4]  | 6×6 u16le      | [0x9F65](#0x9f65) | [0x9F5E](#0x9f5e) | raw                 | raw  | 0   | Open          |
| `0xEB44`   | <a name="map-184"></a>Lookup by input AA54 [EB44]                        | 8×1 u16le      | [0xAA54](#0xaa54) | —                 | raw                 | raw  | 0   | Open          |
| `0xEF50`   | <a name="map-104"></a>Base cranking pulse                                | 8×3 u16le      | [0x9AF9](#0x9af9) | [0xA756](#0xa756) | raw                 | raw  | 0   | T · `0x65160` |
| `0xF576`   | <a name="map-65"></a>Internal input AC2A and speed [F576]                | 8×8 u16le      | [0xAC2A](#0xac2a) | [0xA69C](#0xa69c) | raw                 | raw  | 0   | Open          |

[Back to systems](#systems) · [Axis register](#axis-register)

## Shared offsets

These 25 pairs share data. The two labels may express different interpretations or units. A change to either view changes the same underlying bytes. For example, the two views at `0x993C` use different voltage scales.

| Offset   | First view                                                 | Second view                                                        | Display conversion |
| -------- | ---------------------------------------------------------- | ------------------------------------------------------------------ | ------------------ |
| `0x90F4` | [Catalyst diagnostic upper threshold](#map-330)            | [10 CAT failure ratio threshold - Mode 06 (90F4)](#map-998)        | Same               |
| `0x9173` | [Lambda Integral Gain Multiplier 2](#map-981)              | [48 CAT test lambda integral gain (9173)](#map-1036)               | Check both         |
| `0x9177` | [Lambda Proportional Gain Multiplier 2](#map-984)          | [49 CAT test lambda proportional gain (9177)](#map-1037)           | Check both         |
| `0x91BC` | [Octane timing correction speed ceiling](#map-381)         | [73 Rear O2 trim speed ceiling (91BC)](#map-1061)                  | Same               |
| `0x91BD` | [Catalyst stability speed ceiling](#map-382)               | [33 CAT stability check speed ceiling (91BD)](#map-1021)           | Same               |
| `0x92E0` | [Minimum coolant temperature - Overrun learning](#map-521) | [24 CAT coolant temperature lower bound (92E0)](#map-1012)         | Check both         |
| `0x9350` | [Accumulated throttle closing rate](#map-560)              | [43 CAT E1C0 decay count interval (9350)](#map-1031)               | Check both         |
| `0x9404` | [Maximum speed for catalyst test](#map-240)                | [16 CAT A maximum road speed (9404)](#map-1004)                    | Same               |
| `0x94FC` | [Filtered canister load ceiling for port check](#map-752)  | [22 CAT B E472 gate when 45h.1 set (94FC)](#map-1010)              | Check both         |
| `0x961E` | [Air charge filter for catalyst checks](#map-773)          | [35 CAT air charge filter (961E)](#map-1023)                       | Same               |
| `0x96AE` | [Catalyst test engine speed filter](#map-784)              | [34 CAT engine speed filter (96AE)](#map-1022)                     | Same               |
| `0x96BC` | [Speed deviation limit for catalyst test](#map-785)        | [36 CAT engine speed deviation limit (96BC)](#map-1024)            | Same               |
| `0x977C` | [Catalyst warm qualification time limit](#map-802)         | [31 CAT warm qualification counter limit (977C)](#map-1019)        | Check both         |
| `0x989C` | [Upper accumulated throttle rate threshold](#map-854)      | [42 CAT E1C0 exit threshold - bypassed (989C)](#map-1030)          | Check both         |
| `0x989E` | [Lower accumulated throttle rate threshold](#map-855)      | [41 CAT E1C0 entry threshold - bypassed (989E)](#map-1029)         | Check both         |
| `0x993C` | [Rear oxygen peak deviation for catalyst test](#map-903)   | [05 CAT B1S2 peak deviation check (993C)](#map-993)                | Check both         |
| `0x993E` | [Rear oxygen mean voltage change limit](#map-904)          | [06 CAT B1S2 mean voltage change limit (993E)](#map-994)           | Check both         |
| `0x9940` | [Rear oxygen mean voltage ceiling](#map-905)               | [04 CAT B1S2 mean voltage upper bound (9940)](#map-992)            | Check both         |
| `0x9942` | [Rear oxygen mean voltage floor](#map-906)                 | [03 CAT B1S2 mean voltage lower bound (9942)](#map-991)            | Check both         |
| `0xC6AF` | [Rear oxygen adaptation response by error](#map-179)       | [82 Rear O2 adaptation error response (C6AF)](#map-1070)           | Same               |
| `0xC6BF` | [Rear oxygen trim response by error](#map-180)             | [81 Rear O2 trim error response (C6BF)](#map-1069)                 | Same               |
| `0xC9E7` | [Post-start weighting by speed and charge](#map-150)       | [Post-start weighting by speed and charge - Shared view](#map-151) | Same               |
| `0xD7CE` | [Speed and throttle lookup (D7CE)](#map-92)                | [Speed and throttle lookup (D7CE) - Shared view](#map-107)         | Same               |
| `0xE9FC` | [Additional lambda delay during catalyst test](#map-85)    | [51 CAT test additional lambda delay (E9FC)](#map-1039)            | Same               |
| `0xEE00` | [Roughness threshold - Manual, raw view](#map-61)          | [Roughness threshold at stoichiometry - Manual](#map-84)           | Check both         |

## Axis register

The 453 linked axis uses resolve to **217 distinct breakpoint arrays**. Each heading gives the first point. The count occupies the preceding byte or LoHi word. Values below come from the decoded factory reference image and may differ in a tuned project. All points remain in storage order, including repeated values. Converted points are rounded to five decimal places at most.

[0x9AE4](#0x9ae4) · [0x9B13](#0x9b13) · [0x9C54](#0x9c54) · [0x9D0D](#0x9d0d) · [0x9E04](#0x9e04) · [0x9F0E](#0x9f0e) · [0xA00B](#0xa00b) · [0xA103](#0xa103) · [0xA201](#0xa201) · [0xA300](#0xa300) · [0xA464](#0xa464) · [0xA50C](#0xa50c) · [0xA60E](#0xa60e) · [0xA73C](#0xa73c) · [0xA81C](#0xa81c) · [0xA9AC](#0xa9ac) · [0xAA0E](#0xaa0e) · [0xAB02](#0xab02) · [0xAC06](#0xac06) · [0xF912](#0xf912)

### 0x9AE4

**Gear / state** · 6 points · u8 · raw · code · 0 DP

**Points** 1 · 2 · 3 · 4 · 5 · 6

Used by [0xD178](#map-119), [0xD184](#map-1114), [0xD190](#map-1115), [0xD19C](#map-1116), [0xE560](#map-89), [0xE5A8](#map-90)

### 0x9AEB

**Gear / state** · 6 points · u8 · raw · code · 0 DP

**Points** 1 · 2 · 3 · 4 · 5 · 6

Used by [0xC0C8](#map-39), [0xC3DD](#map-45), [0xD0AB](#map-121), [0xD1A8](#map-1117), [0xD1B4](#map-1118), [0xD1C0](#map-1119), [0xE4A0](#map-87), [0xF6D6](#map-68)

### 0x9AF9

**Coolant temperature** · 8 points · u8 · raw × 0.75 − 48 · degC · 2 DP

**Raw** 24 · 37 · 51 · 64 · 84 · 117 · 171 · 211  
**Converted** -30 · -20.25 · -9.75 · 0 · 15 · 39.75 · 80.25 · 110.25

Used by [0xC9C7](#map-149), [0xCBC7](#map-125), [0xCE3D](#map-48), [0xCE5D](#map-49), [0xE02C](#map-146), [0xEF50](#map-104)

### 0x9B13

**Engine speed** · 8 points · u8 · raw × 32 · rpm · 0 DP

**Raw** 22 · 31 · 47 · 63 · 94 · 125 · 156 · 255  
**Converted** 704 · 992 · 1504 · 2016 · 3008 · 4000 · 4992 · 8160

Used by [0xAD12](#map-28)

### 0x9B1C

**Air mass per stroke** · 8 points · u8 · raw × 5.425347222222222 · mg/stk · 2 DP

**Raw** 17 · 22 · 28 · 33 · 40 · 46 · 55 · 73  
**Converted** 92.2309 · 119.35764 · 151.90972 · 179.03646 · 217.01389 · 249.56597 · 298.3941 · 396.05035

Used by [0xAD12](#map-28)

### 0x9B25

**MT gear E040** · 7 points · u8 · raw · code · 0 DP

**Points** 0 · 1 · 2 · 3 · 4 · 5 · 6

Used by [0xD4E4](#map-71)

### 0x9B2D

**E042 state** · 9 points · u8 · raw · code · 0 DP

**Points** 0 · 1 · 2 · 3 · 4 · 5 · 6 · 7 · 8

Used by [0xADA4](#map-949), [0xADAD](#map-951), [0xB2C8](#map-948), [0xB2D1](#map-952), [0xD254](#map-950), [0xD266](#map-953)

### 0x9B40

**Engine speed** · 16 points · u8 · raw × 32 · rpm · 0 DP

**Raw** 18 · 26 · 36 · 48 · 56 · 63 · 75 · 89 · 106 · 116 · 133 · 147 · 157 · 173 · 181 · 190  
**Converted** 576 · 832 · 1152 · 1536 · 1792 · 2016 · 2400 · 2848 · 3392 · 3712 · 4256 · 4704 · 5024 · 5536 · 5792 · 6080

Used by [0xADBE](#map-3), [0xADFE](#map-161), [0xAE3E](#map-162), [0xAE7E](#map-163), [0xAF9C](#map-11), [0xAFDC](#map-12), [0xB01C](#map-13), [0xB05C](#map-14), [0xB6E6](#map-116), [0xB726](#map-38), [0xB766](#map-37), [0xB7A6](#map-117)

### 0x9B51

**Air mass per stroke** · 4 points · u8 · raw × 5.425347222222222 · mg/stk · 2 DP

**Raw** 44 · 88 · 110 · 132  
**Converted** 238.71528 · 477.43056 · 596.78819 · 716.14583

Used by [0xADBE](#map-3), [0xADFE](#map-161), [0xAE3E](#map-162), [0xAE7E](#map-163), [0xAF9C](#map-11), [0xAFDC](#map-12), [0xB01C](#map-13), [0xB05C](#map-14), [0xB6E6](#map-116), [0xB726](#map-38), [0xB766](#map-37), [0xB7A6](#map-117)

### 0x9B5B

**Engine speed** · 4 points · u8 · raw × 32 · rpm · 0 DP

**Raw** 32 · 75 · 116 · 172  
**Converted** 1024 · 2400 · 3712 · 5504

Used by [0xAECC](#map-15), [0xAED0](#map-16), [0xAED4](#map-17), [0xAED8](#map-18)

### 0x9B60

**Axis 9B60** · 14 points · u8 · raw · raw · 0 DP

**Points** 0 · 11 · 20 · 23 · 32 · 36 · 47 · 51 · 62 · 65 · 76 · 79 · 90 · 255

Used by [0xAEDC](#map-19)

### 0x9BA6

**Engine speed** · 10 points · u8 · raw × 32 · rpm · 0 DP

**Raw** 25 · 38 · 53 · 79 · 94 · 110 · 125 · 141 · 157 · 172  
**Converted** 800 · 1216 · 1696 · 2528 · 3008 · 3520 · 4000 · 4512 · 5024 · 5504

Used by [0xB208](#map-193)

### 0x9BC6

**Coolant temperature** · 4 points · u8 · raw × 0.75 − 48 · degC · 2 DP

**Raw** 51 · 91 · 144 · 171  
**Converted** -9.75 · 20.25 · 60 · 80.25

Used by [0xB9A6](#map-137)

### 0x9BD0

**Engine speed** · 10 points · u8 · raw × 32 · rpm · 0 DP

**Raw** 19 · 31 · 47 · 63 · 75 · 94 · 116 · 147 · 173 · 188  
**Converted** 608 · 992 · 1504 · 2016 · 2400 · 3008 · 3712 · 4704 · 5536 · 6016

Used by [0xB09C](#map-20), [0xB0B0](#map-21), [0xB0C4](#map-22), [0xB0D8](#map-23), [0xB0EC](#map-24), [0xB100](#map-25), [0xB114](#map-26), [0xB128](#map-27)

### 0x9BDB

**Air mass per stroke** · 2 points · u8 · raw × 5.425347222222222 · mg/stk · 2 DP

**Raw** 92 · 111  
**Converted** 499.13194 · 602.21354

Used by [0xB09C](#map-20), [0xB0B0](#map-21), [0xB0C4](#map-22), [0xB0D8](#map-23), [0xB0EC](#map-24), [0xB100](#map-25), [0xB114](#map-26), [0xB128](#map-27)

### 0x9C54

**Coolant temperature** · 6 points · u8 · raw × 0.75 − 48 · degC · 2 DP

**Raw** 24 · 44 · 64 · 91 · 117 · 158  
**Converted** -30 · -15 · 0 · 20.25 · 39.75 · 70.5

Used by [0xB1A8](#map-7), [0xB1CC](#map-29), [0xB236](#map-30), [0xB25A](#map-31), [0xD636](#map-132), [0xDB7C](#map-133), [0xDB88](#map-1121), [0xE484](#map-134)

### 0x9C5B

**AT gear E041** · 6 points · u8 · raw · code · 0 DP

**Points** 0 · 1 · 2 · 3 · 4 · 6

Used by [0xB1A8](#map-7), [0xB212](#map-187), [0xB21E](#map-189), [0xB22A](#map-191), [0xB236](#map-30)

### 0x9C62

**MT gear E040** · 6 points · u8 · raw · code · 0 DP

**Points** 0 · 1 · 2 · 3 · 4 · 5

Used by [0xB1CC](#map-29), [0xB218](#map-188), [0xB224](#map-190), [0xB230](#map-192), [0xB25A](#map-31)

### 0x9CE5

**Engine speed** · 8 points · u8 · raw × 32 · rpm · 0 DP

**Raw** 25 · 47 · 63 · 75 · 94 · 125 · 156 · 188  
**Converted** 800 · 1504 · 2016 · 2400 · 3008 · 4000 · 4992 · 6016

Used by [0xD642](#map-108), [0xEC0C](#map-58), [0xEC8C](#map-59)

### 0x9CEE

**Air mass per stroke** · 8 points · u8 · raw × 5.425347222222222 · mg/stk · 2 DP

**Raw** 15 · 20 · 28 · 37 · 55 · 73 · 110 · 158  
**Converted** 81.38021 · 108.50694 · 151.90972 · 200.73785 · 298.3941 · 396.05035 · 596.78819 · 857.20486

Used by [0xD642](#map-108), [0xEC0C](#map-58), [0xEC8C](#map-59)

### 0x9CFE

**Engine speed** · 6 points · u8 · raw × 32 · rpm · 0 DP

**Raw** 22 · 63 · 94 · 125 · 156 · 188  
**Converted** 704 · 2016 · 3008 · 4000 · 4992 · 6016

Used by [0xD7CE](#map-92), [0xF01E](#map-75)

### 0x9D0D

**Engine speed** · 8 points · u8 · raw × 32 · rpm · 0 DP

**Raw** 23 · 31 · 47 · 63 · 94 · 125 · 156 · 188  
**Converted** 736 · 992 · 1504 · 2016 · 3008 · 4000 · 4992 · 6016

Used by [0xD89E](#map-97), [0xD91E](#map-102), [0xDEEC](#map-99), [0xE740](#map-142), [0xE7C0](#map-141)

### 0x9D16

**Air mass per stroke** · 8 points · u8 · raw × 5.425347222222222 · mg/stk · 2 DP

**Raw** 9 · 18 · 28 · 37 · 46 · 55 · 83 · 110  
**Converted** 48.82812 · 97.65625 · 151.90972 · 200.73785 · 249.56597 · 298.3941 · 450.30382 · 596.78819

Used by [0xD89E](#map-97), [0xD91E](#map-102), [0xDEEC](#map-99), [0xE740](#map-142), [0xE7C0](#map-141)

### 0x9D1F

**Battery voltage** · 8 points · u8 · raw × 0.10195 · V (est.) · 2 DP

**Raw** 59 · 71 · 90 · 108 · 128 · 137 · 167 · 186  
**Converted** 6.01505 · 7.23845 · 9.1755 · 11.0106 · 13.0496 · 13.96715 · 17.02565 · 18.9627

Used by [0xDB1E](#map-1120), [0xEBEC](#map-159), [0xEBFC](#map-94), [0xEE78](#map-934)

### 0x9D3B

**CEF4** · 8 points · u8 · raw · raw · 0 DP

**Points** 0 · 64 · 108 · 141 · 189 · 220 · 241 · 255

Used by [0xB410](#map-138)

### 0x9D5E

**Intake air temperature** · 4 points · u8 · raw × 0.75 − 48 · degC · 2 DP

**Raw** 24 · 64 · 104 · 171  
**Converted** -30 · 0 · 30 · 80.25

Used by [0xDBD0](#map-1095)

### 0x9D63

**Coolant temperature** · 4 points · u8 · raw × 0.75 − 48 · degC · 2 DP

**Raw** 24 · 64 · 91 · 171  
**Converted** -30 · 0 · 20.25 · 80.25

Used by [0xDBD0](#map-1095)

### 0x9D68

**Engine speed** · 4 points · u8 · raw × 32 · rpm · 0 DP

**Raw** 17 · 19 · 125 · 188  
**Converted** 544 · 608 · 4000 · 6016

Used by [0xB420](#map-139)

### 0x9D6D

**Engine speed** · 8 points · u8 · raw × 32 · rpm · 0 DP

**Raw** 25 · 39 · 47 · 55 · 63 · 78 · 94 · 156  
**Converted** 800 · 1248 · 1504 · 1760 · 2016 · 2496 · 3008 · 4992

Used by [0xDC68](#map-96)

### 0x9D76

**Engine speed** · 4 points · u8 · raw × 32 · rpm · 0 DP

**Raw** 31 · 34 · 47 · 69  
**Converted** 992 · 1088 · 1504 · 2208

Used by [0xB424](#map-1098)

### 0x9D7E

**Normalized B1S2 deviation** · 6 points · u8 · raw × 0.015625 · x · 4 DP

**Raw** 6 · 13 · 25 · 38 · 51 · 64  
**Converted** 0.09375 · 0.20312 · 0.39062 · 0.59375 · 0.79688 · 1

Used by [0xB436](#map-1058)

### 0x9D85

**Normalized B1S2 deviation** · 6 points · u8 · raw × 0.015625 · x · 4 DP

**Raw** 0 · 26 · 64 · 77 · 90 · 127  
**Converted** 0 · 0.40625 · 1 · 1.20312 · 1.40625 · 1.98438

Used by [0xDCE8](#map-1059)

### 0x9DB6

**E07C** · 16 points · u8 · raw · raw · 0 DP

**Points** 1 · 4 · 8 · 12 · 16 · 20 · 25 · 31 · 42 · 52 · 63 · 74 · 84 · 106 · 134 · 171

Used by [0xB4F2](#map-1)

### 0x9DD5

**Coolant at start** · 8 points · u8 · raw × 0.75 − 48 · degC · 2 DP

**Raw** 24 · 44 · 54 · 64 · 84 · 103 · 117 · 131  
**Converted** -30 · -15 · -7.5 · 0 · 15 · 29.25 · 39.75 · 50.25

Used by [0xB60E](#map-33)

### 0x9E04

**Monitor speed (est.)** · 8 points · u8 · raw × 32 · rpm · 0 DP

**Raw** 16 · 31 · 47 · 63 · 94 · 125 · 156 · 188  
**Converted** 512 · 992 · 1504 · 2016 · 3008 · 4000 · 4992 · 6016

Used by [0xB67A](#map-32)

### 0x9E0D

**Pedal (est.)** · 8 points · u8 · raw × 0.390625 · % · 2 DP

**Raw** 0 · 14 · 45 · 72 · 113 · 154 · 197 · 255  
**Converted** 0 · 5.46875 · 17.57812 · 28.125 · 44.14062 · 60.15625 · 76.95312 · 99.60938

Used by [0xB67A](#map-32)

### 0x9E31

**Pedal (est.)** · 8 points · u8 · raw × 0.390625 · % · 2 DP

**Raw** 0 · 14 · 45 · 72 · 113 · 154 · 197 · 255  
**Converted** 0 · 5.46875 · 17.57812 · 28.125 · 44.14062 · 60.15625 · 76.95312 · 99.60938

Used by [0xDD14](#map-55), [0xDD94](#map-156)

### 0x9E43

**Vehicle speed E085** · 6 points · u8 · raw · km/h · 0 DP

**Points** 80 · 120 · 140 · 170 · 200 · 250

Used by [0xB6E0](#map-153)

### 0x9E8F

**Air mass per stroke** · 4 points · u8 · raw × 5.425347222222222 · mg/stk · 2 DP

**Raw** 79 · 104 · 128 · 151  
**Converted** 428.60243 · 564.23611 · 694.44444 · 819.22743

Used by [0xB8C2](#map-143)

### 0x9E94

**Engine speed** · 8 points · u8 · raw × 32 · rpm · 0 DP

**Raw** 94 · 109 · 125 · 141 · 156 · 172 · 188 · 194  
**Converted** 3008 · 3488 · 4000 · 4512 · 4992 · 5504 · 6016 · 6208

Used by [0xB8C2](#map-143)

### 0x9EBB

**Engine speed** · 8 points · u8 · raw × 32 · rpm · 0 DP

**Raw** 25 · 31 · 38 · 41 · 47 · 63 · 94 · 125  
**Converted** 800 · 992 · 1216 · 1312 · 1504 · 2016 · 3008 · 4000

Used by [0xB952](#map-938)

### 0x9EC4

**Air mass per stroke** · 8 points · u8 · raw × 5.425347222222222 · mg/stk · 2 DP

**Raw** 12 · 17 · 22 · 28 · 33 · 55 · 88 · 132  
**Converted** 65.10417 · 92.2309 · 119.35764 · 151.90972 · 179.03646 · 298.3941 · 477.43056 · 716.14583

Used by [0xB952](#map-938)

### 0x9EE3

**Engine speed** · 12 points · u8 · raw × 32 · rpm · 0 DP

**Raw** 19 · 25 · 39 · 63 · 78 · 94 · 109 · 125 · 141 · 156 · 172 · 188  
**Converted** 608 · 800 · 1248 · 2016 · 2496 · 3008 · 3488 · 4000 · 4512 · 4992 · 5504 · 6016

Used by [0xBA49](#map-4), [0xF3B2](#map-54)

### 0x9EF0

**Air mass per stroke** · 11 points · u8 · raw × 5.425347222222222 · mg/stk · 2 DP

**Raw** 11 · 19 · 28 · 39 · 50 · 61 · 77 · 94 · 116 · 138 · 160  
**Converted** 59.67882 · 103.0816 · 151.90972 · 211.58854 · 271.26736 · 330.94618 · 417.75174 · 509.98264 · 629.34028 · 748.69792 · 868.05556

Used by [0xBA49](#map-4), [0xF3B2](#map-54)

### 0x9F0E

**E01B ratio** · 16 points · u8 · raw × 0.390625 · % · 2 DP

**Raw** 54 · 69 · 82 · 95 · 110 · 124 · 139 · 154 · 168 · 181 · 194 · 210 · 228 · 242 · 251 · 255  
**Converted** 21.09375 · 26.95312 · 32.03125 · 37.10938 · 42.96875 · 48.4375 · 54.29688 · 60.15625 · 65.625 · 70.70312 · 75.78125 · 82.03125 · 89.0625 · 94.53125 · 98.04688 · 99.60938

Used by [0xBB35](#map-954)

### 0x9F28

**Coolant temperature** · 6 points · u8 · raw × 0.75 − 48 · degC · 2 DP

**Raw** 37 · 64 · 117 · 177 · 211 · 231  
**Converted** -20.25 · 0 · 39.75 · 84.75 · 110.25 · 125.25

Used by [0xBB4D](#map-185)

### 0x9F2F

**E071 intake air estimate** · 6 points · u8 · raw × 0.75 − 48 · degC · 2 DP

**Raw** 37 · 64 · 91 · 117 · 144 · 171  
**Converted** -20.25 · 0 · 20.25 · 39.75 · 60 · 80.25

Used by [0xBB4D](#map-185)

### 0x9F40

**Engine speed** · 16 points · u8 · raw × 32 · rpm · 0 DP

**Raw** 13 · 22 · 31 · 39 · 47 · 55 · 63 · 78 · 94 · 109 · 125 · 141 · 156 · 172 · 188 · 194  
**Converted** 416 · 704 · 992 · 1248 · 1504 · 1760 · 2016 · 2496 · 3008 · 3488 · 4000 · 4512 · 4992 · 5504 · 6016 · 6208

Used by [0xBB81](#map-186)

### 0x9F51

**Air mass per stroke** · 12 points · u8 · raw × 5.425347222222222 · mg/stk · 2 DP

**Raw** 11 · 19 · 28 · 39 · 50 · 61 · 72 · 88 · 105 · 121 · 138 · 160  
**Converted** 59.67882 · 103.0816 · 151.90972 · 211.58854 · 271.26736 · 330.94618 · 390.625 · 477.43056 · 569.66146 · 656.46701 · 748.69792 · 868.05556

Used by [0xBB81](#map-186)

### 0x9F5E

**Coolant at start** · 6 points · u8 · raw × 0.75 − 48 · degC · 2 DP

**Raw** 49 · 77 · 93 · 117 · 171 · 175  
**Converted** -11.25 · 9.75 · 21.75 · 39.75 · 80.25 · 83.25

Used by [0xDF9C](#map-147), [0xDFE4](#map-148)

### 0x9F65

**Intake air temperature** · 6 points · u8 · raw × 0.75 − 48 · degC · 2 DP

**Raw** 49 · 51 · 64 · 89 · 97 · 117  
**Converted** -11.25 · -9.75 · 0 · 18.75 · 24.75 · 39.75

Used by [0xDF9C](#map-147), [0xDFE4](#map-148)

### 0x9F6C

**Coolant temperature** · 8 points · u8 · raw × 0.75 − 48 · degC · 2 DP

**Raw** 24 · 37 · 51 · 64 · 91 · 117 · 157 · 179  
**Converted** -30 · -20.25 · -9.75 · 0 · 20.25 · 39.75 · 69.75 · 86.25

Used by [0xBE23](#map-1101), [0xBE43](#map-115)

### 0x9F75

**Engine speed** · 7 points · u8 · raw × 32 · rpm · 0 DP

**Raw** 23 · 47 · 60 · 84 · 103 · 125 · 188  
**Converted** 736 · 1504 · 1920 · 2688 · 3296 · 4000 · 6016

Used by [0xBDAD](#map-111), [0xBDD0](#map-112)

### 0x9F82

**Pedal E06C** · 5 points · u8 · raw × 0.390625 · % · 2 DP

**Raw** 0 · 3 · 5 · 6 · 8  
**Converted** 0 · 1.17188 · 1.95312 · 2.34375 · 3.125

Used by [0xBDAD](#map-111), [0xBDD0](#map-112)

### 0x9F88

**Engine speed** · 4 points · u8 · raw × 32 · rpm · 0 DP

**Raw** 19 · 23 · 32 · 47  
**Converted** 608 · 736 · 1024 · 1504

Used by [0xBDF3](#map-113), [0xBE03](#map-114)

### 0x9F8D

**E1AA** · 4 points · u8 · raw · raw · 0 DP

**Points** 19 · 23 · 32 · 38

Used by [0xBDF3](#map-113), [0xBE03](#map-114)

### 0x9F92

**Axis 9F92** · 8 points · u8 · raw · raw · 0 DP

**Points** 66 · 81 · 94 · 112 · 119 · 126 · 147 · 191

Used by [0xBE13](#map-110), [0xBE1B](#map-1100)

### 0x9F9B

**Vehicle speed E085** · 4 points · u8 · raw · km/h · 0 DP

**Points** 5 · 10 · 25 · 40

Used by [0xBE23](#map-1101), [0xBE43](#map-115)

### 0x9FAE

**Coolant at start** · 4 points · u8 · raw × 0.75 − 48 · degC · 2 DP

**Raw** 64 · 84 · 104 · 117  
**Converted** 0 · 15 · 30 · 39.75

Used by [0xBE87](#map-123)

### 0x9FD2

**B1S1 period index CEA5** · 4 points · u8 · raw · raw · 0 DP

**Points** 16 · 32 · 45 · 64

Used by [0xE080](#map-1027)

### 0x9FDA

**Engine speed** · 8 points · u8 · raw × 32 · rpm · 0 DP

**Raw** 22 · 28 · 38 · 50 · 69 · 100 · 138 · 156  
**Converted** 704 · 896 · 1216 · 1600 · 2208 · 3200 · 4416 · 4992

Used by [0xBF13](#map-41), [0xBF53](#map-976), [0xBF93](#map-977), [0xC000](#map-978), [0xEA44](#map-86), [0xEAC4](#map-979)

### 0x9FE3

**Air mass per stroke** · 8 points · u8 · raw × 5.425347222222222 · mg/stk · 2 DP

**Raw** 13 · 22 · 33 · 44 · 55 · 66 · 88 · 110  
**Converted** 70.52951 · 119.35764 · 179.03646 · 238.71528 · 298.3941 · 358.07292 · 477.43056 · 596.78819

Used by [0xBF13](#map-41), [0xBF53](#map-976), [0xBF93](#map-977), [0xC000](#map-978), [0xEA44](#map-86), [0xEAC4](#map-979)

### 0x9FEC

**Engine speed** · 8 points · u8 · raw × 32 · rpm · 0 DP

**Raw** 22 · 31 · 39 · 47 · 55 · 63 · 78 · 94  
**Converted** 704 · 992 · 1248 · 1504 · 1760 · 2016 · 2496 · 3008

Used by [0xC048](#map-40), [0xE918](#map-57)

### 0x9FF5

**Air mass per stroke** · 8 points · u8 · raw × 5.425347222222222 · mg/stk · 2 DP

**Raw** 19 · 28 · 39 · 50 · 61 · 77 · 88 · 121  
**Converted** 103.0816 · 151.90972 · 211.58854 · 271.26736 · 330.94618 · 417.75174 · 477.43056 · 656.46701

Used by [0xC048](#map-40)

### 0x9FFE

**Engine speed** · 12 points · u8 · raw × 32 · rpm · 0 DP

**Raw** 19 · 25 · 31 · 39 · 47 · 63 · 78 · 94 · 109 · 125 · 141 · 156  
**Converted** 608 · 800 · 992 · 1248 · 1504 · 2016 · 2496 · 3008 · 3488 · 4000 · 4512 · 4992

Used by [0xC110](#map-8), [0xC1A0](#map-9)

### 0xA00B

**Throttle position** · 12 points · u8 · raw · raw · 0 DP

**Points** 0 · 5 · 17 · 30 · 41 · 50 · 61 · 73 · 85 · 98 · 134 · 176

Used by [0xC110](#map-8)

### 0xA018

**Bypass position** · 12 points · u8 · raw · raw · 0 DP

**Points** 0 · 6 · 12 · 24 · 37 · 49 · 73 · 98 · 122 · 146 · 171 · 176

Used by [0xC1A0](#map-9)

### 0xA025

**Engine speed** · 6 points · u8 · raw × 32 · rpm · 0 DP

**Raw** 23 · 31 · 38 · 63 · 109 · 156  
**Converted** 736 · 992 · 1216 · 2016 · 3488 · 4992

Used by [0xC230](#map-131), [0xC236](#map-164)

### 0xA031

**Air mass per stroke** · 8 points · u8 · raw × 5.425347222222222 · mg/stk · 2 DP

**Raw** 18 · 28 · 37 · 46 · 55 · 73 · 92 · 110  
**Converted** 97.65625 · 151.90972 · 200.73785 · 249.56597 · 298.3941 · 396.05035 · 499.13194 · 596.78819

Used by [0xC23C](#map-130)

### 0xA03A

**Engine speed** · 6 points · u8 · raw × 32 · rpm · 0 DP

**Raw** 38 · 47 · 63 · 78 · 94 · 111  
**Converted** 1216 · 1504 · 2016 · 2496 · 3008 · 3552

Used by [0xE0F0](#map-1002), [0xE0FC](#map-1001), [0xE120](#map-1007), [0xE12C](#map-1006)

### 0xA041

**Engine speed** · 6 points · u8 · raw × 32 · rpm · 0 DP

**Raw** 31 · 38 · 70 · 125 · 141 · 172  
**Converted** 992 · 1216 · 2240 · 4000 · 4512 · 5504

Used by [0xE108](#map-1068), [0xE114](#map-1067)

### 0xA048

**Engine speed** · 8 points · u8 · raw × 32 · rpm · 0 DP

**Raw** 25 · 39 · 55 · 70 · 94 · 125 · 156 · 188  
**Converted** 800 · 1248 · 1760 · 2240 · 3008 · 4000 · 4992 · 6016

Used by [0xC244](#map-942)

### 0xA05A

**Engine speed** · 6 points · u8 · raw × 32 · rpm · 0 DP

**Raw** 23 · 47 · 63 · 78 · 94 · 188  
**Converted** 736 · 1504 · 2016 · 2496 · 3008 · 6016

Used by [0xE1B0](#map-100), [0xE1F8](#map-101)

### 0xA061

**Coolant temperature** · 6 points · u8 · raw × 0.75 − 48 · degC · 2 DP

**Raw** 0 · 2 · 4 · 6 · 8 · 10  
**Converted** -48 · -46.5 · -45 · -43.5 · -42 · -40.5

Used by [0xE1B0](#map-100), [0xE1F8](#map-101)

### 0xA068

**Engine speed** · 8 points · u8 · raw × 32 · rpm · 0 DP

**Raw** 25 · 38 · 56 · 69 · 94 · 127 · 163 · 192  
**Converted** 800 · 1216 · 1792 · 2208 · 3008 · 4064 · 5216 · 6144

Used by [0xC24C](#map-129)

### 0xA071

**Coolant temperature** · 4 points · u8 · raw × 0.75 − 48 · degC · 2 DP

**Raw** 64 · 111 · 157 · 204  
**Converted** 0 · 35.25 · 69.75 · 105

Used by [0xC24C](#map-129)

### 0xA076

**Engine speed** · 12 points · u8 · raw × 32 · rpm · 0 DP

**Raw** 22 · 27 · 28 · 39 · 47 · 55 · 63 · 75 · 109 · 113 · 125 · 156  
**Converted** 704 · 864 · 896 · 1248 · 1504 · 1760 · 2016 · 2400 · 3488 · 3616 · 4000 · 4992

Used by [0xE240](#map-120)

### 0xA083

**Coolant temperature** · 5 points · u8 · raw × 0.75 − 48 · degC · 2 DP

**Raw** 51 · 77 · 104 · 144 · 177  
**Converted** -9.75 · 9.75 · 30 · 60 · 84.75

Used by [0xE240](#map-120)

### 0xA089

**Engine speed** · 12 points · u8 · raw × 32 · rpm · 0 DP

**Raw** 20 · 22 · 23 · 26 · 34 · 38 · 47 · 63 · 78 · 94 · 125 · 156  
**Converted** 640 · 704 · 736 · 832 · 1088 · 1216 · 1504 · 2016 · 2496 · 3008 · 4000 · 4992

Used by [0xE2B8](#map-135)

### 0xA0A6

**Engine speed** · 12 points · u8 · raw × 32 · rpm · 0 DP

**Raw** 13 · 20 · 23 · 31 · 47 · 63 · 78 · 94 · 109 · 125 · 156 · 188  
**Converted** 416 · 640 · 736 · 992 · 1504 · 2016 · 2496 · 3008 · 3488 · 4000 · 4992 · 6016

Used by [0xE2FC](#map-34)

### 0xA0B3

**Engine speed** · 6 points · u8 · raw × 32 · rpm · 0 DP

**Raw** 31 · 63 · 94 · 125 · 156 · 188  
**Converted** 992 · 2016 · 3008 · 4000 · 4992 · 6016

Used by [0xC272](#map-44)

### 0xA0BA

**Air mass per stroke** · 6 points · u8 · raw × 5.425347222222222 · mg/stk · 2 DP

**Raw** 32 · 44 · 61 · 91 · 122 · 147  
**Converted** 173.61111 · 238.71528 · 330.94618 · 493.7066 · 661.89236 · 797.52604

Used by [0xC272](#map-44)

### 0xA0E5

**Coolant temperature** · 8 points · u8 · raw × 0.75 − 48 · degC · 2 DP

**Raw** 185 · 191 · 193 · 195 · 199 · 203 · 207 · 211  
**Converted** 90.75 · 95.25 · 96.75 · 98.25 · 101.25 · 104.25 · 107.25 · 110.25

Used by [0xC2F3](#map-195)

### 0xA0F4

**Coolant at start** · 2 points · u8 · raw × 0.75 − 48 · degC · 2 DP

**Raw** 44 · 171  
**Converted** -15 · 80.25

Used by [0xC2FB](#map-196)

### 0xA0F7

**Coolant at start** · 2 points · u8 · raw × 0.75 − 48 · degC · 2 DP

**Raw** 31 · 84  
**Converted** -24.75 · 15

Used by [0xC2FD](#map-197)

### 0xA0FA

**CEF2** · 8 points · u8 · raw · raw · 0 DP

**Points** 0 · 26 · 64 · 102 · 141 · 179 · 218 · 255

Used by [0xC2FF](#map-43)

### 0xA103

**Engine speed** · 8 points · u8 · raw × 32 · rpm · 0 DP

**Raw** 25 · 38 · 53 · 70 · 100 · 125 · 156 · 188  
**Converted** 800 · 1216 · 1696 · 2240 · 3200 · 4000 · 4992 · 6016

Used by [0xC347](#map-941), [0xC34F](#map-118)

### 0xA10C

**D0EE / D0F1** · 12 points · u8 · raw · raw · 0 DP

**Points** 4 · 8 · 18 · 24 · 36 · 43 · 54 · 60 · 83 · 97 · 129 · 184

Used by [0xC3DD](#map-45)

### 0xA119

**Engine speed** · 6 points · u8 · raw × 32 · rpm · 0 DP

**Raw** 25 · 38 · 63 · 94 · 125 · 156  
**Converted** 800 · 1216 · 2016 · 3008 · 4000 · 4992

Used by [0xE710](#map-154), [0xE9D0](#map-74)

### 0xA129

**Load (est.)** · 8 points · u8 · raw × 5.425347222222222 · mg/stk · 2 DP

**Raw** 17 · 28 · 39 · 50 · 61 · 72 · 83 · 99  
**Converted** 92.2309 · 151.90972 · 211.58854 · 271.26736 · 330.94618 · 390.625 · 450.30382 · 537.10938

Used by [0xE918](#map-57)

### 0xA147

**Engine speed** · 8 points · u8 · raw × 32 · rpm · 0 DP

**Raw** 25 · 39 · 55 · 70 · 86 · 112 · 143 · 173  
**Converted** 800 · 1248 · 1760 · 2240 · 2752 · 3584 · 4576 · 5536

Used by [0xC4AF](#map-181), [0xC4EF](#map-168), [0xC52F](#map-172), [0xC56F](#map-173), [0xC5AF](#map-174), [0xC5EF](#map-175), [0xC62F](#map-177), [0xC66F](#map-178), [0xC6CF](#map-167), [0xC70F](#map-176), [0xC74F](#map-169), [0xC78F](#map-170), [0xC7CF](#map-171), [0xC80F](#map-46), [0xC84F](#map-182), [0xC88F](#map-183)

### 0xA150

**AT gear E041** · 8 points · u8 · raw · code · 0 DP

**Points** 0 · 1 · 2 · 3 · 4 · 5 · 6 · 7

Used by [0xC4AF](#map-181), [0xC52F](#map-172), [0xC5AF](#map-174), [0xC62F](#map-177), [0xC6CF](#map-167), [0xC74F](#map-169), [0xC7CF](#map-171), [0xC84F](#map-182)

### 0xA159

**MT gear E040** · 8 points · u8 · raw · code · 0 DP

**Points** 0 · 1 · 2 · 3 · 4 · 5 · 6 · 7

Used by [0xC4EF](#map-168), [0xC56F](#map-173), [0xC5EF](#map-175), [0xC66F](#map-178), [0xC70F](#map-176), [0xC78F](#map-170), [0xC80F](#map-46), [0xC88F](#map-183)

### 0xA162

**Engine speed** · 6 points · u8 · raw × 32 · rpm · 0 DP

**Raw** 38 · 50 · 69 · 78 · 84 · 100  
**Converted** 1216 · 1600 · 2208 · 2496 · 2688 · 3200

Used by [0xE9FC](#map-85), [0xF4BA](#map-990), [0xF502](#map-989)

### 0xA169

**Air mass per stroke** · 6 points · u8 · raw × 5.425347222222222 · mg/stk · 2 DP

**Raw** 17 · 28 · 39 · 50 · 61 · 77  
**Converted** 92.2309 · 151.90972 · 211.58854 · 271.26736 · 330.94618 · 417.75174

Used by [0xE9FC](#map-85), [0xF4BA](#map-990), [0xF502](#map-989)

### 0xA170

**Coolant at start** · 2 points · u8 · raw × 0.75 − 48 · degC · 2 DP

**Raw** 31 · 84  
**Converted** -24.75 · 15

Used by [0xC8D7](#map-198)

### 0xA173

**Engine speed** · 6 points · u8 · raw × 32 · rpm · 0 DP

**Raw** 31 · 47 · 63 · 78 · 94 · 125  
**Converted** 992 · 1504 · 2016 · 2496 · 3008 · 4000

Used by [0xEB54](#map-1041), [0xEB9C](#map-1042)

### 0xA188

**CE7B** · 8 points · u8 · raw · raw · 0 DP

**Points** 60 · 80 · 100 · 120 · 140 · 160 · 180 · 200

Used by [0xC901](#map-47)

### 0xA1AD

**Engine speed** · 6 points · u8 · raw × 32 · rpm · 0 DP

**Raw** 16 · 23 · 26 · 38 · 47 · 63  
**Converted** 512 · 736 · 832 · 1216 · 1504 · 2016

Used by [0xC989](#map-972), [0xC9A8](#map-973)

### 0xA1BA

**Intake air temperature** · 4 points · u8 · raw × 0.75 − 48 · degC · 2 DP

**Raw** 24 · 64 · 131 · 197  
**Converted** -30 · 0 · 50.25 · 99.75

Used by [0xC9C7](#map-149)

### 0xA1BF

**Engine speed** · 8 points · u8 · raw × 32 · rpm · 0 DP

**Raw** 23 · 31 · 39 · 47 · 55 · 63 · 94 · 125  
**Converted** 736 · 992 · 1248 · 1504 · 1760 · 2016 · 3008 · 4000

Used by [0xC9E7](#map-150), [0xCF99](#map-144)

### 0xA1C8

**Air mass per stroke** · 8 points · u8 · raw × 5.425347222222222 · mg/stk · 2 DP

**Raw** 11 · 22 · 33 · 44 · 55 · 77 · 110 · 143  
**Converted** 59.67882 · 119.35764 · 179.03646 · 238.71528 · 298.3941 · 417.75174 · 596.78819 · 775.82465

Used by [0xC9E7](#map-150), [0xCF99](#map-144)

### 0xA1F1

**Engine speed** · 8 points · u8 · raw × 32 · rpm · 0 DP

**Raw** 19 · 31 · 38 · 47 · 63 · 94 · 125 · 188  
**Converted** 608 · 992 · 1216 · 1504 · 2016 · 3008 · 4000 · 6016

Used by [0xCBA7](#map-1083), [0xCBAF](#map-1084), [0xCBB7](#map-1077), [0xCBBF](#map-1078), [0xCC67](#map-1079), [0xCCA7](#map-1081), [0xCCE7](#map-1073), [0xCD27](#map-1075), [0xCE7D](#map-1080), [0xCEBD](#map-1082), [0xCEFD](#map-1074), [0xCF3D](#map-1076)

### 0xA1FA

**Coolant temperature** · 6 points · u8 · raw × 0.75 − 48 · degC · 2 DP

**Raw** 24 · 37 · 64 · 91 · 117 · 144  
**Converted** -30 · -20.25 · 0 · 20.25 · 39.75 · 60

Used by [0xCBF7](#map-126)

### 0xA201

**Coolant temperature** · 4 points · u8 · raw × 0.75 − 48 · degC · 2 DP

**Raw** 24 · 64 · 104 · 171  
**Converted** -30 · 0 · 30 · 80.25

Used by [0xEF80](#map-1085)

### 0xA206

**Coolant temperature** · 8 points · u8 · raw × 0.75 − 48 · degC · 2 DP

**Raw** 37 · 51 · 64 · 77 · 91 · 104 · 144 · 171  
**Converted** -20.25 · -9.75 · 0 · 9.75 · 20.25 · 30 · 60 · 80.25

Used by [0xCC27](#map-1106)

### 0xA219

**Air mass per stroke** · 8 points · u8 · raw × 5.425347222222222 · mg/stk · 2 DP

**Raw** 11 · 18 · 29 · 36 · 50 · 66 · 83 · 110  
**Converted** 59.67882 · 97.65625 · 157.33507 · 195.3125 · 271.26736 · 358.07292 · 450.30382 · 596.78819

Used by [0xCC67](#map-1079), [0xCCA7](#map-1081), [0xCCE7](#map-1073), [0xCD27](#map-1075)

### 0xA222

**Air mass per stroke** · 12 points · u8 · raw × 5.425347222222222 · mg/stk · 2 DP

**Raw** 74 · 83 · 90 · 105 · 119 · 129 · 138 · 147 · 156 · 174 · 184 · 193  
**Converted** 401.47569 · 450.30382 · 488.28125 · 569.66146 · 645.61632 · 699.86979 · 748.69792 · 797.52604 · 846.35417 · 944.01042 · 998.26389 · 1047.09201

Used by [0xCD6B](#map-933)

### 0xA243

**CE7C** · 4 points · u8 · raw · code · 0 DP

**Points** 0 · 1 · 2 · 3

Used by [0xCE3D](#map-48), [0xCE5D](#map-49)

### 0xA248

**Coolant temperature** · 8 points · u8 · raw × 0.75 − 48 · degC · 2 DP

**Raw** 24 · 37 · 51 · 64 · 77 · 104 · 144 · 171  
**Converted** -30 · -20.25 · -9.75 · 0 · 9.75 · 30 · 60 · 80.25

Used by [0xCE7D](#map-1080), [0xCEBD](#map-1082), [0xCEFD](#map-1074), [0xCF3D](#map-1076)

### 0xA251

**Coolant at start** · 4 points · u8 · raw × 0.75 − 48 · degC · 2 DP

**Raw** 24 · 64 · 91 · 171  
**Converted** -30 · 0 · 20.25 · 80.25

Used by [0xCF7D](#map-1089)

### 0xA256

**Coolant temperature** · 8 points · u8 · raw × 0.75 − 48 · degC · 2 DP

**Raw** 24 · 51 · 64 · 77 · 91 · 111 · 131 · 168  
**Converted** -30 · -9.75 · 0 · 9.75 · 20.25 · 35.25 · 50.25 · 78

Used by [0xCF81](#map-145)

### 0xA25F

**Coolant at start** · 3 points · u8 · raw × 0.75 − 48 · degC · 2 DP

**Raw** 24 · 88 · 107  
**Converted** -30 · 18 · 32.25

Used by [0xCF81](#map-145)

### 0xA274

**Engine speed** · 8 points · u8 · raw × 32 · rpm · 0 DP

**Raw** 6 · 13 · 19 · 25 · 47 · 63 · 141 · 203  
**Converted** 192 · 416 · 608 · 800 · 1504 · 2016 · 4512 · 6496

Used by [0xF0FE](#map-1125)

### 0xA286

**Engine speed** · 6 points · u8 · raw × 32 · rpm · 0 DP

**Raw** 25 · 38 · 70 · 94 · 125 · 188  
**Converted** 800 · 1216 · 2240 · 3008 · 4000 · 6016

Used by [0xF15E](#map-64)

### 0xA28D

**Engine speed** · 6 points · u8 · raw × 32 · rpm · 0 DP

**Raw** 19 · 25 · 47 · 63 · 94 · 125  
**Converted** 608 · 800 · 1504 · 2016 · 3008 · 4000

Used by [0xF16A](#map-1126)

### 0xA294

**E03D** · 6 points · u8 · raw · raw · 0 DP

**Points** 0 · 10 · 20 · 30 · 40 · 50

Used by [0xF16A](#map-1126)

### 0xA2A0

**Engine speed** · 8 points · u8 · raw × 32 · rpm · 0 DP

**Raw** 19 · 25 · 47 · 63 · 94 · 125 · 156 · 188  
**Converted** 608 · 800 · 1504 · 2016 · 3008 · 4000 · 4992 · 6016

Used by [0xF1BA](#map-62)

### 0xA2A9

**Coolant temperature** · 8 points · u8 · raw × 0.75 − 48 · degC · 2 DP

**Raw** 24 · 37 · 64 · 91 · 117 · 144 · 184 · 224  
**Converted** -30 · -20.25 · 0 · 20.25 · 39.75 · 60 · 90 · 120

Used by [0xF1FA](#map-63)

### 0xA2B2

**D06F** · 8 points · u8 · raw · raw · 0 DP

**Points** 10 · 20 · 40 · 60 · 100 · 130 · 140 · 160

Used by [0xF1FA](#map-63)

### 0xA2C0

**Monitor speed (est.)** · 4 points · u8 · raw × 32 · rpm · 0 DP

**Raw** 25 · 47 · 125 · 188  
**Converted** 800 · 1504 · 4000 · 6016

Used by [0xCFEF](#map-152)

### 0xA2C5

**E34D** · 4 points · u8 · raw · raw · 0 DP

**Points** 10 · 75 · 125 · 150

Used by [0xCFEF](#map-152)

### 0xA2CA

**Engine speed** · 4 points · u8 · raw × 32 · rpm · 0 DP

**Raw** 25 · 47 · 125 · 188  
**Converted** 800 · 1504 · 4000 · 6016

Used by [0xF282](#map-943)

### 0xA2CF

**Nm (est.)** · 4 points · u8 · raw × 2 · Nm (est.) · 2 DP

**Raw** 10 · 75 · 125 · 150  
**Converted** 20 · 150 · 250 · 300

Used by [0xF28A](#map-944)

### 0xA2D4

**Monitor speed (est.)** · 6 points · u8 · raw × 32 · rpm · 0 DP

**Raw** 19 · 25 · 39 · 63 · 125 · 188  
**Converted** 608 · 800 · 1248 · 2016 · 4000 · 6016

Used by [0xCFFF](#map-50)

### 0xA2DB

**Load (est.)** · 8 points · u8 · raw × 5.425347222222222 · mg/stk · 2 DP

**Raw** 11 · 22 · 35 · 66 · 84 · 125 · 147 · 184  
**Converted** 59.67882 · 119.35764 · 189.88715 · 358.07292 · 455.72917 · 678.1684 · 797.52604 · 998.26389

Used by [0xCFFF](#map-50)

### 0xA2E4

**Engine speed** · 6 points · u8 · raw × 32 · rpm · 0 DP

**Raw** 25 · 41 · 63 · 86 · 109 · 141  
**Converted** 800 · 1312 · 2016 · 2752 · 3488 · 4512

Used by [0xD02F](#map-51)

### 0xA2EB

**Temperature (est.)** · 6 points · u8 · raw × 0.75 − 48 · degC · 2 DP

**Raw** 24 · 44 · 64 · 91 · 144 · 254  
**Converted** -30 · -15 · 0 · 20.25 · 60 · 142.5

Used by [0xD053](#map-165)

### 0xA2F2

**Engine speed** · 6 points · u8 · raw × 32 · rpm · 0 DP

**Raw** 25 · 41 · 63 · 86 · 109 · 141  
**Converted** 800 · 1312 · 2016 · 2752 · 3488 · 4512

Used by [0xD059](#map-52)

### 0xA2F9

**Temperature (est.)** · 6 points · u8 · raw × 0.75 − 48 · degC · 2 DP

**Raw** 24 · 44 · 64 · 91 · 144 · 254  
**Converted** -30 · -15 · 0 · 20.25 · 60 · 142.5

Used by [0xD07D](#map-166)

### 0xA300

**Engine speed** · 4 points · u8 · raw × 32 · rpm · 0 DP

**Raw** 38 · 50 · 75 · 119  
**Converted** 1216 · 1600 · 2400 · 3808

Used by [0xF54A](#map-1062)

### 0xA305

**Air mass per stroke** · 4 points · u8 · raw × 5.425347222222222 · mg/stk · 2 DP

**Raw** 28 · 44 · 55 · 77  
**Converted** 151.90972 · 238.71528 · 298.3941 · 417.75174

Used by [0xF54A](#map-1062)

### 0xA30A

**D07F** · 8 points · u8 · raw · raw · 0 DP

**Points** 30 · 50 · 80 · 100 · 130 · 150 · 200 · 250

Used by [0xD083](#map-127), [0xD08B](#map-1107), [0xD093](#map-128), [0xD09B](#map-1108)

### 0xA313

**Axis A313** · 8 points · u8 · raw · raw · 0 DP

**Points** 0 · 5 · 10 · 15 · 20 · 26 · 32 · 38

Used by [0xD0A3](#map-140)

### 0xA31C

**Internal value** · 8 points · u8 · raw · raw · 0 DP

**Points** 4 · 7 · 13 · 19 · 26 · 32 · 42 · 51

Used by [0xD0AB](#map-121)

### 0xA32F

**Vehicle speed E085** · 6 points · u8 · raw · km/h · 0 DP

**Points** 5 · 20 · 40 · 60 · 80 · 150

Used by [0xF56A](#map-194)

### 0xA392

**rpm** · 16 points · u16le · raw · rpm · 0 DP

**Points** 400 · 700 · 1000 · 1250 · 1500 · 1750 · 2000 · 2500 · 3000 · 3500 · 4000 · 4500 · 5000 · 5500 · 6000 · 6500

Used by [0xBC41](#map-5), [0xCA27](#map-93), [0xCD6B](#map-933), [0xE0C4](#map-136)

### 0xA3B4

**Air mass flow** · 6 points · u16le · raw × 0.03125 · kg/h · 2 DP

**Raw** 1600 · 3200 · 4800 · 6400 · 9600 · 12800  
**Converted** 50 · 100 · 150 · 200 · 300 · 400

Used by [0xB2EE](#map-1051), [0xB2F4](#map-1052)

### 0xA3CC

**CD62 or CD8C** · 16 points · u16le · raw · raw · 0 DP

**Points** 64 · 128 · 192 · 256 · 320 · 384 · 512 · 640 · 832 · 1024 · 1344 · 1664 · 2048 · 2432 · 2816 · 3200

Used by [0xB368](#map-36)

### 0xA3EE

**CD60** · 8 points · u16le · raw · raw · 0 DP

**Points** 3840 · 5120 · 6400 · 8960 · 12800 · 19200 · 25600 · 32000

Used by [0xB368](#map-36)

### 0xA464

**Throttle input** · 16 points · u16le · raw · raw · 0 DP

**Points** 0 · 229 · 429 · 637 · 932 · 1254 · 1470 · 1682 · 2100 · 2529 · 2954 · 3597 · 4660 · 5758 · 7773 · 9613

Used by [0xD7CE](#map-92)

### 0xA490

**Axis A490** · 12 points · u16le · raw · raw · 0 DP

**Points** 0 · 82 · 819 · 1638 · 2458 · 3277 · 5734 · 8192 · 12288 · 16384 · 20480 · 24166

Used by [0xD99E](#map-95)

### 0xA4AA

**E4C4** · 16 points · u16le · raw · raw · 0 DP

**Points** 32767 · 33371 · 33371 · 33853 · 34215 · 34577 · 35180 · 35783 · 36386 · 37592 · 38195 · 38798 · 39401 · 40004 · 40607 · 41210

Used by [0xD99E](#map-95)

### 0xA4F0

**Air mass flow** · 6 points · u16le · raw × 0.03125 · kg/h · 2 DP

**Raw** 320 · 2880 · 5760 · 8640 · 12800 · 16000  
**Converted** 10 · 90 · 180 · 270 · 400 · 500

Used by [0xB3FA](#map-1072)

### 0xA50C

**Air mass flow** · 9 points · u16le · raw × 0.03125 · kg/h · 2 DP

**Raw** 0 · 800 · 1600 · 2400 · 3200 · 4800 · 6400 · 8000 · 8000  
**Converted** 0 · 25 · 50 · 75 · 100 · 150 · 200 · 250 · 250

Used by [0xDB3A](#map-105)

### 0xA520

**Axis A520** · 20 points · u16le · raw · raw · 0 DP

**Points** 20768 · 21248 · 21568 · 21888 · 22208 · 22528 · 22848 · 23168 · 23488 · 23808 · 24128 · 24608 · 24928 · 25408 · 25888 · 26208 · 26528 · 27008 · 27328 · 31968

Used by [0xDB4C](#map-103)

### 0xA56C

**Engine speed** · 12 points · u16le · raw · rpm · 0 DP

**Points** 0 · 700 · 1000 · 1500 · 1750 · 2000 · 2500 · 3000 · 3500 · 4000 · 5000 · 6000

Used by [0xDBF0](#map-1092), [0xDC14](#map-1094), [0xDC2C](#map-1091), [0xDC50](#map-1093)

### 0xA586

**Atmospheric pressure** · 6 points · u16le · raw × 0.08291873963515754 · hPa · 2 DP

**Raw** 7236 · 8442 · 9648 · 10854 · 12060 · 13266  
**Converted** 600 · 700 · 800 · 900 · 1000 · 1100

Used by [0xDC08](#map-1097), [0xDC44](#map-1096)

### 0xA594

**Air mass per stroke** · 8 points · u16le · raw × 0.021192762586805556 · mg/stk · 2 DP

**Raw** 2833 · 5666 · 8498 · 11331 · 14164 · 16997 · 22662 · 31161  
**Converted** 60.0391 · 120.07819 · 180.0961 · 240.13519 · 300.17429 · 360.21339 · 480.27039 · 660.38767

Used by [0xDC68](#map-96)

### 0xA5C2

**Air mass flow** · 6 points · u16le · raw × 0.03125 · kg/h · 2 DP

**Raw** 320 · 2880 · 5760 · 8640 · 11200 · 13440  
**Converted** 10 · 90 · 180 · 270 · 350 · 420

Used by [0xB442](#map-1071)

### 0xA60E

**rpm** · 16 points · u16le · raw · rpm · 0 DP

**Points** 600 · 800 · 1000 · 1250 · 1500 · 1750 · 2000 · 2500 · 3000 · 3500 · 4000 · 4500 · 5000 · 5500 · 6000 · 6400

Used by [0xB4F2](#map-1)

### 0xA656

**E0F8 counter** · 8 points · u16le · raw · ticks · 0 DP

**Points** 0 · 5 · 25 · 400 · 430 · 450 · 650 · 700

Used by [0xB60E](#map-33), [0xBE87](#map-123), [0xCC27](#map-1106)

### 0xA69C

**Engine speed** · 8 points · u16le · raw · rpm · 0 DP

**Points** 500 · 1000 · 1500 · 2000 · 3000 · 4000 · 5000 · 6000

Used by [0xC35D](#map-42), [0xC39D](#map-72), [0xDD14](#map-55), [0xDD94](#map-156), [0xF576](#map-65), [0xF5F6](#map-66)

### 0xA6AE

**Pressure ratio** · 8 points · u16le · raw × 0.00006103515625 · ratio · 5 DP

**Raw** 16384 · 18022 · 19661 · 21299 · 22938 · 26214 · 29491 · 32768  
**Converted** 1 · 1.09998 · 1.20001 · 1.29999 · 1.40002 · 1.59998 · 1.79999 · 2

Used by [0xC307](#map-1105), [0xDE14](#map-98), [0xF7A6](#map-70)

### 0xA6C0

**Supercharger speed (est.)** · 12 points · u16le · raw · rpm · 0 DP

**Points** 1000 · 2000 · 3000 · 4000 · 5000 · 6000 · 7000 · 8000 · 9000 · 11000 · 13000 · 18000

Used by [0xDE14](#map-98), [0xF7A6](#map-70)

### 0xA6E2

**E520** · 6 points · u16le · raw · raw · 0 DP

**Points** 384 · 640 · 960 · 1920 · 2880 · 6400

Used by [0xDEE0](#map-106), [0xE9C4](#map-73)

### 0xA6F0

**Engine speed** · 4 points · u16le · raw · rpm · 0 DP

**Points** 992 · 1696 · 2816 · 4000

Used by [0xB9A6](#map-137), [0xB9B6](#map-1099)

### 0xA73C

**E1B0 centered** · 12 points · u16le · raw − 32768 · raw · 0 DP

**Raw** 32698 · 32728 · 32748 · 32758 · 32764 · 32768 · 32808 · 32818 · 32868 · 32968 · 33018 · 33068  
**Converted** -70 · -40 · -20 · -10 · -4 · 0 · 40 · 50 · 100 · 200 · 250 · 300

Used by [0xBED5](#map-124), [0xBEE1](#map-1102), [0xBEED](#map-1103), [0xBEF9](#map-1104)

### 0xA756

**rpm** · 3 points · u16le · raw · rpm · 0 DP

**Points** 200 · 400 · 600

Used by [0xEF50](#map-104)

### 0xA75E

**Air mass per stroke** · 12 points · u16le · raw × 0.021192762586805556 · mg/stk · 2 DP

**Raw** 3399 · 4249 · 7077 · 9908 · 12739 · 15570 · 18401 · 22647 · 26893 · 31140 · 35386 · 41048  
**Converted** 72.0342 · 90.04805 · 149.98118 · 209.97789 · 269.9746 · 329.97131 · 389.96802 · 479.95249 · 569.93696 · 659.94263 · 749.9271 · 869.92052

Used by [0xBC41](#map-5), [0xCA27](#map-93), [0xCAE7](#map-109)

### 0xA778

**Engine speed** · 6 points · u16le · raw · rpm · 0 DP

**Points** 400 · 650 · 750 · 1000 · 1500 · 2000

Used by [0xBD05](#map-91), [0xBD29](#map-199)

### 0xA786

**Air mass per stroke** · 6 points · u16le · raw × 0.021192762586805556 · mg/stk · 2 DP

**Raw** 4816 · 7082 · 9915 · 15580 · 22662 · 31161  
**Converted** 102.06434 · 150.08714 · 210.12624 · 330.18324 · 480.27039 · 660.38767

Used by [0xBD05](#map-91), [0xBD29](#map-199)

### 0xA7B0

**E1B0 centered** · 4 points · u16le · raw − 32768 · raw · 0 DP

**Raw** 32668 · 32688 · 32748 · 32778  
**Converted** -100 · -80 · -20 · 10

Used by [0xE03C](#map-1122)

### 0xA7CC

**CD60** · 12 points · u16le · raw · raw · 0 DP

**Points** 3840 · 5120 · 6400 · 7680 · 8960 · 10240 · 12800 · 15360 · 19200 · 23040 · 26880 · 32000

Used by [0xC0C8](#map-39), [0xE4A0](#map-87), [0xF6D6](#map-68)

### 0xA7E6

**Air mass per stroke** · 6 points · u16le · raw × 0.021192762586805556 · mg/stk · 2 DP

**Raw** 4718 · 7549 · 11795 · 17457 · 27365 · 37769  
**Converted** 99.98745 · 159.98416 · 249.96863 · 369.96206 · 579.93995 · 800.42945

Used by [0xED10](#map-155), [0xED88](#map-60), [0xEE00](#map-61)

### 0xA81C

**Nm (est.)** · 12 points · u16le · raw × 0.03125 · Nm (est.) · 2 DP

**Raw** 0 · 800 · 1600 · 2400 · 3200 · 4000 · 4800 · 5600 · 6400 · 8000 · 9600 · 11200  
**Converted** 0 · 25 · 50 · 75 · 100 · 125 · 150 · 175 · 200 · 250 · 300 · 350

Used by [0xE2FC](#map-34)

### 0xA860

**E2CE** · 8 points · u16le · raw · raw · 0 DP

**Points** 480 · 3680 · 7328 · 11008 · 14592 · 18336 · 22016 · 29344

Used by [0xC307](#map-1105)

### 0xA884

**E1EA** · 8 points · u16le · raw · raw · 0 DP

**Points** 0 · 4387 · 9301 · 20221 · 27197 · 32465 · 37357 · 45875

Used by [0xC35D](#map-42), [0xC39D](#map-72)

### 0xA896

**Axis A896** · 8 points · u16le · raw · raw · 0 DP

**Points** 0 · 5 · 15 · 30 · 50 · 100 · 149 · 250

Used by [0xE530](#map-88)

### 0xA8A8

**Axis A8A8** · 8 points · u16le · raw · raw · 0 DP

**Points** 0 · 3 · 5 · 10 · 20 · 30 · 249 · 250

Used by [0xE540](#map-1123)

### 0xA8BA

**Axis A8BA** · 8 points · u16le · raw · raw · 0 DP

**Points** 0 · 10 · 20 · 30 · 40 · 60 · 100 · 250

Used by [0xE550](#map-1124)

### 0xA8CC

**D730** · 6 points · u16le · raw · raw · 0 DP

**Points** 0 · 6400 · 12800 · 19200 · 25600 · 32000

Used by [0xE560](#map-89), [0xE5A8](#map-90)

### 0xA8DA

**rpm** · 12 points · u16le · raw · rpm · 0 DP

**Points** 400 · 500 · 600 · 700 · 750 · 800 · 900 · 1000 · 1250 · 2000 · 4000 · 6000

Used by [0xE5F0](#map-56), [0xF292](#map-53)

### 0xA8F4

**Internal value** · 12 points · u16le · raw · raw · 0 DP

**Points** 3277 · 6554 · 9830 · 13107 · 16384 · 19661 · 22938 · 26214 · 32768 · 39322 · 52429 · 65535

Used by [0xE5F0](#map-56)

### 0xA9AC

**Post-start countdown** · 4 points · u16le · raw · ticks · 0 DP

**Points** 0 · 500 · 1000 · 2000

Used by [0xC425](#map-1088)

### 0xA9EC

**Target minus B1S2** · 16 points · u16le · raw × 5 − 5115 · mV · 0 DP

**Raw** 970 · 988 · 998 · 1000 · 1007 · 1011 · 1035 · 1037 · 1052 · 1056 · 1068 · 1070 · 1089 · 1091 · 1105 · 1109  
**Converted** -265 · -175 · -125 · -115 · -80 · -60 · 60 · 70 · 145 · 165 · 225 · 235 · 330 · 340 · 410 · 430

Used by [0xC6AF](#map-179)

### 0xAA0E

**Target minus B1S2** · 16 points · u16le · raw × 5 − 5115 · mV · 0 DP

**Raw** 970 · 989 · 1000 · 1005 · 1013 · 1017 · 1018 · 1028 · 1030 · 1032 · 1041 · 1055 · 1065 · 1082 · 1103 · 1124  
**Converted** -265 · -170 · -115 · -90 · -50 · -30 · -25 · 25 · 35 · 45 · 90 · 160 · 210 · 295 · 400 · 505

Used by [0xC6BF](#map-180)

### 0xAA54

**Axis AA54** · 8 points · u16le · raw · raw · 0 DP

**Points** 0 · 3277 · 6554 · 13107 · 19661 · 26214 · 45875 · 65535

Used by [0xEB44](#map-184)

### 0xAA78

**Air mass per stroke** · 6 points · u16le · raw × 0.021192762586805556 · mg/stk · 2 DP

**Raw** 4718 · 7077 · 9436 · 11795 · 14154 · 21232  
**Converted** 99.98745 · 149.98118 · 199.97491 · 249.96863 · 299.96236 · 449.96474

Used by [0xEB54](#map-1041), [0xEB9C](#map-1042)

### 0xAABC

**Post-cat temperature** · 2 points · u16le · raw × 0.0625 · degC · 4 DP

**Raw** 0 · 15840  
**Converted** 0 · 990

Used by [0xED0C](#map-1020)

### 0xAAC2

**CCC8** · 8 points · u16le · raw · raw · 0 DP

**Points** 0 · 1800 · 2400 · 3600 · 4800 · 5400 · 6000 · 6553

Used by [0xC901](#map-47)

### 0xAAD4

**Engine speed** · 10 points · u16le · raw · rpm · 0 DP

**Points** 600 · 750 · 1000 · 1350 · 1800 · 2400 · 3000 · 4000 · 5000 · 6000

Used by [0xED10](#map-155), [0xED88](#map-60), [0xEE00](#map-61)

### 0xAB02

**rpm** · 16 points · u16le · raw · rpm · 0 DP

**Points** 700 · 850 · 1000 · 1125 · 1250 · 1375 · 1500 · 1625 · 1750 · 1875 · 2000 · 2250 · 2500 · 2750 · 3000 · 3250

Used by [0xCAE7](#map-109)

### 0xAB24

**Counter** · 6 points · u16le · raw · ticks · 0 DP

**Points** 0 · 70 · 200 · 350 · 600 · 2500

Used by [0xCBC7](#map-125)

### 0xAB32

**Counter** · 8 points · u16le · raw · ticks · 0 DP

**Points** 4 · 5 · 8 · 9 · 12 · 13 · 16 · 50

Used by [0xCBF7](#map-126)

### 0xAB44

**Correction input** · 4 points · u16le · raw · raw · 0 DP

**Points** 0 · 13107 · 26214 · 65535

Used by [0xCD67](#map-1090)

### 0xAB4E

**Base injection time** · 4 points · u16le · raw × 0.004 · ms · 3 DP

**Raw** 250 · 1250 · 2500 · 12500  
**Converted** 1 · 5 · 10 · 50

Used by [0xEFA8](#map-1086), [0xEFE6](#map-1087)

### 0xAB66

**Gauge pressure estimate** · 8 points · u16le · raw × -0.00008291873963515754 + 2.7170812603648424 · bar · 4 DP

**Raw** 25531 · 29149 · 31561 · 33974 · 36386 · 38798 · 41210 · 43019  
**Converted** 0.60008 · 0.30008 · 0.10008 · -0.1 · -0.3 · -0.5 · -0.7 · -0.85

Used by [0xEFD6](#map-936)

### 0xABA8

**Throttle area** · 16 points · u16le · raw · raw · 0 DP

**Points** 36 · 148 · 257 · 377 · 594 · 830 · 1045 · 1231 · 1751 · 2320 · 2993 · 4138 · 6684 · 12903 · 15623 · 22370

Used by [0xF01E](#map-75)

### 0xABD4

**Air mass per stroke** · 4 points · u16le · raw × 0.021192762586805556 · mg/stk · 2 DP

**Raw** 2833 · 14164 · 28328 · 41075  
**Converted** 60.0391 · 300.17429 · 600.34858 · 870.49272

Used by [0xF1BA](#map-62)

### 0xABDE

**Intermediate from E5F0** · 12 points · u16le · raw · raw · 0 DP

**Points** 0 · 6554 · 11272 · 16646 · 23200 · 29753 · 36241 · 45810 · 55902 · 65535 · 65535 · 65535

Used by [0xF292](#map-53)

### 0xABF8

**Exhaust temperature** · 6 points · u16le · raw × 0.0625 · degC · 4 DP

**Raw** 8000 · 10400 · 12000 · 13600 · 14400 · 15200  
**Converted** 500 · 650 · 750 · 850 · 900 · 950

Used by [0xD02F](#map-51)

### 0xAC06

**Exhaust temperature** · 6 points · u16le · raw × 0.0625 · degC · 4 DP

**Raw** 8000 · 10400 · 12000 · 13600 · 14400 · 15200  
**Converted** 500 · 650 · 750 · 850 · 900 · 950

Used by [0xD059](#map-52)

### 0xAC14

**CA36** · 6 points · u16le · raw · raw · 0 DP

**Points** 0 · 384 · 576 · 960 · 1536 · 1792

Used by [0xD0DB](#map-122), [0xD0E1](#map-1109)

### 0xAC22

**CA36** · 3 points · u16le · raw · raw · 0 DP

**Points** 3840 · 12800 · 32000

Used by [0xD0E7](#map-1110), [0xD0EA](#map-1111), [0xD0ED](#map-1112), [0xD0F0](#map-1113)

### 0xAC2A

**Axis AC2A** · 8 points · u16le · raw · raw · 0 DP

**Points** 0 · 3584 · 11520 · 18432 · 28928 · 39424 · 50432 · 65535

Used by [0xF576](#map-65)

### 0xAC3C

**Axis AC3C** · 10 points · u16le · raw · raw · 0 DP

**Points** 0 · 3604 · 5931 · 11174 · 21103 · 27787 · 32702 · 36078 · 41222 · 45875

Used by [0xF5F6](#map-66)

### 0xAC52

**Axis AC52** · 16 points · u16le · raw · raw · 0 DP

**Points** 0 · 2381 · 5145 · 8975 · 11285 · 13338 · 16003 · 18850 · 21884 · 24838 · 28090 · 30374 · 39381 · 45206 · 57672 · 65208

Used by [0xF696](#map-67)

### 0xAC74

**Axis AC74** · 16 points · u16le · raw · raw · 0 DP

**Points** 0 · 3110 · 5618 · 9687 · 11887 · 13901 · 16171 · 19200 · 22284 · 25693 · 28718 · 30380 · 38993 · 47993 · 57672 · 65208

Used by [0xF6B6](#map-1127)

### 0xAC96

**Axis AC96** · 16 points · u16le · raw · raw · 0 DP

**Points** 0 · 3205 · 6226 · 10224 · 12780 · 15598 · 19268 · 23265 · 27119 · 31588 · 36045 · 38142 · 46727 · 51454 · 57672 · 65535

Used by [0xF766](#map-69), [0xF786](#map-1128)

### 0xF912

**Engine speed** · 8 points · u8 · raw × 32 · rpm · 0 DP

**Raw** 16 · 31 · 47 · 63 · 94 · 125 · 156 · 188  
**Converted** 512 · 992 · 1504 · 2016 · 3008 · 4000 · 4992 · 6016

Used by [0xF999](#map-83)

### 0xF91B

**D195** · 8 points · u8 · raw · raw · 0 DP

**Points** 0 · 14 · 45 · 72 · 113 · 154 · 197 · 255

Used by [0xF999](#map-83)

### 0xF924

**Engine speed** · 8 points · u8 · raw × 32 · rpm · 0 DP

**Raw** 19 · 39 · 63 · 78 · 94 · 125 · 156 · 188  
**Converted** 608 · 1248 · 2016 · 2496 · 3008 · 4000 · 4992 · 6016

Used by [0xF9D9](#map-76)

### 0xF92D

**Load (est.)** · 8 points · u8 · raw × 5.425347222222222 · mg/stk · 2 DP

**Raw** 11 · 28 · 39 · 61 · 77 · 94 · 116 · 160  
**Converted** 59.67882 · 151.90972 · 211.58854 · 330.94618 · 417.75174 · 509.98264 · 629.34028 · 868.05556

Used by [0xF9D9](#map-76)

### 0xF936

**Engine speed** · 8 points · u8 · raw × 32 · rpm · 0 DP

**Raw** 19 · 25 · 31 · 47 · 63 · 94 · 125 · 156  
**Converted** 608 · 800 · 992 · 1504 · 2016 · 3008 · 4000 · 4992

Used by [0xFA19](#map-77)

### 0xF93F

**Bypass position** · 8 points · u8 · raw · raw · 0 DP

**Points** 0 · 7 · 13 · 25 · 37 · 74 · 122 · 176

Used by [0xFA19](#map-77)

### 0xF948

**Axis F948** · 2 points · u8 · raw · raw · 0 DP

**Points** 18 · 184

Used by [0xFA59](#map-158)

### 0xF94B

**Engine speed** · 8 points · u8 · raw × 32 · rpm · 0 DP

**Raw** 19 · 25 · 31 · 47 · 63 · 94 · 125 · 156  
**Converted** 608 · 800 · 992 · 1504 · 2016 · 3008 · 4000 · 4992

Used by [0xFA5B](#map-81)

### 0xF954

**Throttle position** · 8 points · u8 · raw · raw · 0 DP

**Points** 0 · 5 · 17 · 30 · 50 · 73 · 98 · 177

Used by [0xFA5B](#map-81)

### 0xF960

**Engine speed** · 5 points · u8 · raw × 32 · rpm · 0 DP

**Raw** 19 · 47 · 63 · 125 · 188  
**Converted** 608 · 1504 · 2016 · 4000 · 6016

Used by [0xFA9D](#map-82)

### 0xF966

**Coolant temperature** · 5 points · u8 · raw × 0.75 − 48 · degC · 2 DP

**Raw** 24 · 64 · 117 · 144 · 224  
**Converted** -30 · 0 · 39.75 · 60 · 120

Used by [0xFA9D](#map-82)

### 0xF96C

**Engine speed** · 4 points · u8 · raw × 32 · rpm · 0 DP

**Raw** 25 · 47 · 125 · 188  
**Converted** 800 · 1504 · 4000 · 6016

Used by [0xFAB6](#map-80)

### 0xF971

**Nm (est.)** · 4 points · u8 · raw × 2 · Nm (est.) · 2 DP

**Raw** 10 · 75 · 125 · 150  
**Converted** 20 · 150 · 250 · 300

Used by [0xFAB6](#map-80)

### 0xF976

**Engine speed** · 5 points · u8 · raw × 32 · rpm · 0 DP

**Raw** 31 · 39 · 63 · 125 · 188  
**Converted** 992 · 1248 · 2016 · 4000 · 6016

Used by [0xFAC6](#map-79)

### 0xF97C

**Coolant temperature** · 5 points · u8 · raw × 0.75 − 48 · degC · 2 DP

**Raw** 24 · 51 · 64 · 117 · 184  
**Converted** -30 · -9.75 · 0 · 39.75 · 90

Used by [0xFAC6](#map-79)

### 0xF982

**Engine speed** · 6 points · u8 · raw × 32 · rpm · 0 DP

**Raw** 19 · 39 · 63 · 94 · 141 · 188  
**Converted** 608 · 1248 · 2016 · 3008 · 4512 · 6016

Used by [0xFADF](#map-78)

### 0xF989

**Air mass per stroke** · 8 points · u8 · raw × 5.425347222222222 · mg/stk · 2 DP

**Raw** 11 · 19 · 28 · 50 · 77 · 94 · 116 · 160  
**Converted** 59.67882 · 103.0816 · 151.90972 · 271.26736 · 417.75174 · 509.98264 · 629.34028 · 868.05556

Used by [0xFADF](#map-78)

## Source and checks

I created the WinOLS map pack using my own English labels. The catalog groups 185 custom folders and the five entries in the default **My maps** folder by system. The empty Hexdump workspace has no calibration entries. The entry counts include aliases and the second MAF curve. Scalars are 1×1 even where the table omits size.

Earlier checks covered the address ranges, storage flags, conversions, dimensions and axis definitions of all 1,128 entries in the previous export. All 217 axis counts were checked against the reference image. The catalog includes factory breakpoints for interpretation. The KP stores links to those points.

The evidence column covers the intersection with the earlier project research. The research set and this map pack have different scopes. An address match does not establish which calibration block is active in a vehicle.

| Source                  | SHA-256                                                            |
| ----------------------- | ------------------------------------------------------------------ |
| Current English KP      | `f41a12cae216e3eb49fb3be101241b0a07901e35cedfb28c18894baff613e6c4` |
| Previous KP (checks)    | `ca770cd54a7577b99930e66dcbc89804260648951c08c6c32c40229ae4c54651` |
| Decoded reference image | `9af351946802c5503504ba304b2a906de615fd10baccaf652232f8c97468e3e0` |

[Back to systems](#systems)
