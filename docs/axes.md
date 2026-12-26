[Home](../README.md) · [Map index](catalog.md)

# Axis breakpoints

The heading is the first data value in block 1. The count immediately precedes it. Converted values follow storage order, rounded to five decimal places. Estimated units use the same assumptions I describe in the [calculation notes](method.md). Group letters compare bytes across the five blocks. Implicit indices are listed only in the map index. This page covers the axes of the traced and candidate entries; the full set of 217 axes referenced by the map pack is in the catalog's [axis register](catalog.md#axis-register).

## 0x9AF9

**Coolant temperature** (degC) · 8 points · 8 bit · count at `0x9AF8` · `AAAAA`

-30, -20.25, -9.75, 0, 15, 39.75, 80.25, 110.25

Used by `0xC9C7`, `0xCBC7`, `0xEF50`

## 0x9B2D

**E042 state** (code) · 9 points · 8 bit · count at `0x9B2C` · `AAAAA`

0, 1, 2, 3, 4, 5, 6, 7, 8

Used by `0xADA4`, `0xADAD`, `0xB2C8`, `0xB2D1`, `0xD254`, `0xD266`

## 0x9BA6

**Engine speed** (rpm) · 10 points · 8 bit · count at `0x9BA5` · `AAAAA`

800, 1216, 1696, 2528, 3008, 3520, 4000, 4512, 5024, 5504

Used by `0xB208`

## 0x9C54

**Coolant temperature** (degC) · 6 points · 8 bit · count at `0x9C53` · `AAAAA`

-30, -15, 0, 20.25, 39.75, 70.5

Used by `0xB1A8`, `0xB1CC`, `0xB236`, `0xB25A`

## 0x9C5B

**Internal value** (raw) · 6 points · 8 bit · count at `0x9C5A` · `AAAAA`

0, 1, 2, 3, 4, 6

Used by `0xB1A8`, `0xB212`, `0xB21E`, `0xB22A`, `0xB236`

## 0x9C62

**Internal value** (raw) · 6 points · 8 bit · count at `0x9C61` · `AAABA`

0, 1, 2, 3, 4, 5

Used by `0xB1CC`, `0xB218`, `0xB224`, `0xB230`, `0xB25A`

## 0x9C69

**Internal value** (raw) · 6 points · 8 bit · count at `0x9C68` · `AAAAA`

1, 2, 3, 4, 5, 6

Used by `0xB1F0`, `0xB1F6`, `0xB1FC`, `0xB202`

## 0x9C79

**Internal value** (raw) · 3 points · 8 bit · count at `0x9C78` · `AAAAA`

1, 2, 3

Used by `0xB27E`

## 0x9C7D

**Internal value** (raw) · 8 points · 8 bit · count at `0x9C7C` · `AAAAA`

1, 2, 3, 4, 5, 6, 7, 8

Used by `0xB27E`

## 0x9C95

**Coolant temperature** (degC) · 6 points · 8 bit · count at `0x9C94` · `AAAAA`

-30, -6.75, 9.75, 20.25, 30, 60

Used by `0xD546`

## 0x9CE5

**Engine speed** (rpm) · 8 points · 8 bit · count at `0x9CE4` · `AAAAA`

800, 1504, 2016, 2400, 3008, 4000, 4992, 6016

Used by `0xD642`, `0xEC0C`, `0xEC8C`

## 0x9CEE

**Air mass per stroke** (mg/stk) · 8 points · 8 bit · count at `0x9CED` · `AAAAA`

81.38021, 108.50694, 151.90972, 200.73785, 298.3941, 396.05035, 596.78819, 857.20486

Used by `0xD642`, `0xEC0C`, `0xEC8C`

## 0x9D08

**Engine speed** (rpm) · 4 points · 8 bit · count at `0x9D07` · `AAAAA`

800, 2016, 3008, 4000

Used by `0xD88E`

## 0x9D1F

**Battery voltage** (V (est.)) · 8 points · 8 bit · count at `0x9D1E` · `AAAAA`

6.01505, 7.23845, 9.1755, 11.0106, 13.0496, 13.96715, 17.02565, 18.9627

Used by `0xEE78`

## 0x9D44

**Angle difference** (deg) · 16 points · 8 bit · count at `0x9D43` · `AAAAA`

0, 5.625, 10.875, 15.375, 18.75, 21.75, 24, 26.25, 28.5, 30.375, 32.25, 34.125, 35.625, 37.5, 40.125, 43.125

Used by `0xDBB0`

## 0x9D5E

**Intake air temperature** (degC) · 4 points · 8 bit · count at `0x9D5D` · `AAAAA`

-30, 0, 30, 80.25

Used by `0xDBD0`

## 0x9D63

**Coolant temperature** (degC) · 4 points · 8 bit · count at `0x9D62` · `AAAAA`

-30, 0, 20.25, 80.25

Used by `0xDBD0`

## 0x9D7E

**Normalized B1S2 deviation** (x) · 6 points · 8 bit · count at `0x9D7D` · `AAAAA`

0.09375, 0.20312, 0.39062, 0.59375, 0.79688, 1

Used by `0xB436`

## 0x9D85

**Normalized B1S2 deviation** (x) · 6 points · 8 bit · count at `0x9D84` · `AAAAA`

0, 0.40625, 1, 1.20312, 1.40625, 1.98438

Used by `0xDCE8`

## 0x9D9C

**Engine speed** (rpm) · 8 points · 8 bit · count at `0x9D9B` · `AAAAA`

704, 992, 1504, 2016, 3008, 4000, 4992, 6016

Used by `0xB464`, `0xB494`

## 0x9DA5

**Air mass per stroke** (mg/stk) · 6 points · 8 bit · count at `0x9DA4` · `AAAAA`

119.35764, 238.71528, 330.94618, 477.43056, 596.78819, 716.14583

Used by `0xB464`, `0xB494`

## 0x9DB6

**E07C** (raw) · 16 points · 8 bit · count at `0x9DB5` · `AAAAA`

1, 4, 8, 12, 16, 20, 25, 31, 42, 52, 63, 74, 84, 106, 134, 171

Used by `0xB4F2`

## 0x9E16

**Engine speed** (rpm) · 8 points · 8 bit · count at `0x9E15` · `AAAAA`

800, 1600, 2240, 3200, 4000, 4512, 4992, 6016

Used by `0xB6BA`

## 0x9EA7

**Coolant temperature** (degC) · 4 points · 8 bit · count at `0x9EA6` · `AAAAA`

-20.25, 0, 39.75, 80.25

Used by `0xB93A`

## 0x9EBB

**Engine speed** (rpm) · 8 points · 8 bit · count at `0x9EBA` · `AAABA`

800, 992, 1216, 1312, 1504, 2016, 3008, 4000

Used by `0xB952`

## 0x9EC4

**Air mass per stroke** (mg/stk) · 8 points · 8 bit · count at `0x9EC3` · `AAAAA`

65.10417, 92.2309, 119.35764, 151.90972, 179.03646, 298.3941, 477.43056, 716.14583

Used by `0xB952`

## 0x9ECD

**Coolant temperature** (degC) · 8 points · 8 bit · count at `0x9ECC` · `AAAAA`

-30, -20.25, -9.75, 0, 20.25, 30, 60, 84.75

Used by `0xB992`

## 0x9EE3

**Engine speed** (rpm) · 12 points · 8 bit · count at `0x9EE2` · `AAAAA`

608, 800, 1248, 2016, 2496, 3008, 3488, 4000, 4512, 4992, 5504, 6016

Used by `0xB9C5`, `0xBA49`, `0xF3B2`

## 0x9EF0

**Air mass per stroke** (mg/stk) · 11 points · 8 bit · count at `0x9EEF` · `AAAAA`

59.67882, 103.0816, 151.90972, 211.58854, 271.26736, 330.94618, 417.75174, 509.98264, 629.34028, 748.69792, 868.05556

Used by `0xB9C5`, `0xBA49`, `0xF3B2`

## 0x9EFC

**D039** (raw) · 8 points · 8 bit · count at `0x9EFB` · `AAAAA`

19, 39, 63, 94, 125, 141, 156, 188

Used by `0xBACD`

## 0x9F05

**D040** (raw) · 8 points · 8 bit · count at `0x9F04` · `AAAAA`

11, 22, 50, 84, 125, 147, 165, 184

Used by `0xBACD`

## 0x9F0E

**E01B ratio** (%) · 16 points · 8 bit · count at `0x9F0D` · `AAAAA`

21.09375, 26.95312, 32.03125, 37.10938, 42.96875, 48.4375, 54.29688, 60.15625, 65.625, 70.70312, 75.78125, 82.03125, 89.0625, 94.53125, 98.04688, 99.60938

Used by `0xBB35`

## 0x9F28

**Coolant temperature** (degC) · 6 points · 8 bit · count at `0x9F27` · `AAAAA`

-20.25, 0, 39.75, 84.75, 110.25, 125.25

Used by `0xBB4D`

## 0x9F2F

**E071 intake air estimate** (degC) · 6 points · 8 bit · count at `0x9F2E` · `AAAAA`

-20.25, 0, 20.25, 39.75, 60, 80.25

Used by `0xBB4D`

## 0x9FD2

**B1S1 period index CEA5** (raw) · 4 points · 8 bit · count at `0x9FD1` · `AAAAA`

16, 32, 45, 64

Used by `0xE080`

## 0x9FDA

**Engine speed** (rpm) · 8 points · 8 bit · count at `0x9FD9` · `AAAAA`

704, 896, 1216, 1600, 2208, 3200, 4416, 4992

Used by `0xBF13`, `0xBF53`, `0xBF93`, `0xC000`, `0xEA44`, `0xEAC4`

## 0x9FE3

**Air mass per stroke** (mg/stk) · 8 points · 8 bit · count at `0x9FE2` · `AAAAA`

70.52951, 119.35764, 179.03646, 238.71528, 298.3941, 358.07292, 477.43056, 596.78819

Used by `0xBF13`, `0xBF53`, `0xBF93`, `0xC000`, `0xEA44`, `0xEAC4`

## 0xA03A

**Engine speed** (rpm) · 6 points · 8 bit · count at `0xA039` · `AAAAA`

1216, 1504, 2016, 2496, 3008, 3552

Used by `0xE0F0`, `0xE0FC`, `0xE120`, `0xE12C`

## 0xA041

**Engine speed** (rpm) · 6 points · 8 bit · count at `0xA040` · `AAAAA`

992, 1216, 2240, 4000, 4512, 5504

Used by `0xE108`, `0xE114`

## 0xA048

**Engine speed** (rpm) · 8 points · 8 bit · count at `0xA047` · `AAAAA`

800, 1248, 1760, 2240, 3008, 4000, 4992, 6016

Used by `0xC244`

## 0xA076

**Engine speed** (rpm) · 12 points · 8 bit · count at `0xA075` · `AAAAA`

704, 864, 896, 1248, 1504, 1760, 2016, 2400, 3488, 3616, 4000, 4992

Used by `0xE240`

## 0xA083

**Coolant temperature** (degC) · 5 points · 8 bit · count at `0xA082` · `AAAAA`

-9.75, 9.75, 30, 60, 84.75

Used by `0xE240`

## 0xA089

**Engine speed** (rpm) · 12 points · 8 bit · count at `0xA088` · `AAAAA`

640, 704, 736, 832, 1088, 1216, 1504, 2016, 2496, 3008, 4000, 4992

Used by `0xE2B8`

## 0xA0A6

**Engine speed** (rpm) · 12 points · 8 bit · count at `0xA0A5` · `AAAAA`

416, 640, 736, 992, 1504, 2016, 2496, 3008, 3488, 4000, 4992, 6016

Used by `0xE2FC`

## 0xA0CC

**Engine speed** (rpm) · 6 points · 8 bit · count at `0xA0CB` · `AAAAA`

992, 2016, 3008, 4000, 4992, 6016

Used by `0xC2DE`

## 0xA103

**Engine speed** (rpm) · 8 points · 8 bit · count at `0xA102` · `AAAAA`

800, 1216, 1696, 2240, 3200, 4000, 4992, 6016

Used by `0xC347`, `0xC34F`

## 0xA162

**Engine speed** (rpm) · 6 points · 8 bit · count at `0xA161` · `AAAAA`

1216, 1600, 2208, 2496, 2688, 3200

Used by `0xE9FC`, `0xF4BA`, `0xF502`

## 0xA169

**Air mass per stroke** (mg/stk) · 6 points · 8 bit · count at `0xA168` · `AAAAA`

92.2309, 151.90972, 211.58854, 271.26736, 330.94618, 417.75174

Used by `0xE9FC`, `0xF4BA`, `0xF502`

## 0xA173

**Engine speed** (rpm) · 6 points · 8 bit · count at `0xA172` · `AAAAA`

992, 1504, 2016, 2496, 3008, 4000

Used by `0xEB54`, `0xEB9C`

## 0xA1AD

**Engine speed** (rpm) · 6 points · 8 bit · count at `0xA1AC` · `AAAAA`

512, 736, 832, 1216, 1504, 2016

Used by `0xC989`, `0xC9A8`

## 0xA1BA

**Intake air temperature** (degC) · 4 points · 8 bit · count at `0xA1B9` · `AAAAA`

-30, 0, 50.25, 99.75

Used by `0xC9C7`

## 0xA1BF

**Engine speed** (rpm) · 8 points · 8 bit · count at `0xA1BE` · `AAAAA`

736, 992, 1248, 1504, 1760, 2016, 3008, 4000

Used by `0xC9E7`

## 0xA1C8

**Air mass per stroke** (mg/stk) · 8 points · 8 bit · count at `0xA1C7` · `AAAAA`

59.67882, 119.35764, 179.03646, 238.71528, 298.3941, 417.75174, 596.78819, 775.82465

Used by `0xC9E7`

## 0xA1F1

**Engine speed** (rpm) · 8 points · 8 bit · count at `0xA1F0` · `AAAAA`

608, 992, 1216, 1504, 2016, 3008, 4000, 6016

Used by `0xCBA7`, `0xCBAF`, `0xCBB7`, `0xCBBF`, `0xCC67`, `0xCCA7`, `0xCCE7`, `0xCD27`, `0xCE7D`, `0xCEBD`, `0xCEFD`, `0xCF3D`

## 0xA1FA

**Coolant temperature** (degC) · 6 points · 8 bit · count at `0xA1F9` · `AAAAA`

-30, -20.25, 0, 20.25, 39.75, 60

Used by `0xCBF7`

## 0xA201

**Coolant temperature** (degC) · 4 points · 8 bit · count at `0xA200` · `AAAAA`

-30, 0, 30, 80.25

Used by `0xEF80`

## 0xA219

**Air mass per stroke** (mg/stk) · 8 points · 8 bit · count at `0xA218` · `AAAAA`

59.67882, 97.65625, 157.33507, 195.3125, 271.26736, 358.07292, 450.30382, 596.78819

Used by `0xCC67`, `0xCCA7`, `0xCCE7`, `0xCD27`

## 0xA222

**Air mass per stroke** (mg/stk) · 12 points · 8 bit · count at `0xA221` · `AAAAA`

401.47569, 450.30382, 488.28125, 569.66146, 645.61632, 699.86979, 748.69792, 797.52604, 846.35417, 944.01042, 998.26389, 1047.09201

Used by `0xCD6B`

## 0xA248

**Coolant temperature** (degC) · 8 points · 8 bit · count at `0xA247` · `AAAAA`

-30, -20.25, -9.75, 0, 9.75, 30, 60, 80.25

Used by `0xCE7D`, `0xCEBD`, `0xCEFD`, `0xCF3D`

## 0xA251

**Coolant at start** (degC) · 4 points · 8 bit · count at `0xA250` · `AAAAA`

-30, 0, 20.25, 80.25

Used by `0xCF7D`

## 0xA286

**Engine speed** (rpm) · 6 points · 8 bit · count at `0xA285` · `AAAAA`

800, 1216, 2240, 3008, 4000, 6016

Used by `0xF15E`

## 0xA2CA

**Engine speed** (rpm) · 4 points · 8 bit · count at `0xA2C9` · `AAAAA`

800, 1504, 4000, 6016

Used by `0xF282`

## 0xA2CF

**Nm (est.)** (Nm (est.)) · 4 points · 8 bit · count at `0xA2CE` · `AAAAA`

20, 150, 250, 300

Used by `0xF28A`

## 0xA300

**Engine speed** (rpm) · 4 points · 8 bit · count at `0xA2FF` · `AAAAA`

1216, 1600, 2400, 3808

Used by `0xF54A`

## 0xA305

**Air mass per stroke** (mg/stk) · 4 points · 8 bit · count at `0xA304` · `AAAAA`

151.90972, 238.71528, 298.3941, 417.75174

Used by `0xF54A`

## 0xA352

**Engine speed** (rpm) · 6 points · 8 bit · count at `0xA351` · `AAABA`

992, 1504, 1984, 4000, 5504, 6016

Used by `0xD158`

## 0xA359

**Air mass per stroke** (mg/stk) · 4 points · 8 bit · count at `0xA358` · `AAABA`

179.03646, 298.3941, 477.43056, 716.14583

Used by `0xD158`

## 0xA362

**Air mass flow** (kg/h) · 6 points · 16 bit · count at `0xA360` · `AAAAA`

15, 25, 45, 80, 130, 250

Used by `0xD1E0`, `0xD1EC`, `0xD1F8`, `0xD204`

## 0xA392

**rpm** (rpm) · 16 points · 16 bit · count at `0xA390` · `AAAAA`

400, 700, 1000, 1250, 1500, 1750, 2000, 2500, 3000, 3500, 4000, 4500, 5000, 5500, 6000, 6500

Used by `0xB2A6`, `0xBC41`, `0xCA27`, `0xCD6B`, `0xE0C4`

## 0xA3B4

**Air mass flow** (kg/h) · 6 points · 16 bit · count at `0xA3B2` · `AAAAA`

50, 100, 150, 200, 300, 400

Used by `0xB2EE`, `0xB2F4`

## 0xA3CC

**CD62 or CD8C** (raw) · 16 points · 16 bit · count at `0xA3CA` · `ABAAB`

64, 128, 192, 256, 320, 384, 512, 640, 832, 1024, 1344, 1664, 2048, 2432, 2816, 3200

Used by `0xB368`

## 0xA3EE

**CD60** (raw) · 8 points · 16 bit · count at `0xA3EC` · `AAAAA`

3840, 5120, 6400, 8960, 12800, 19200, 25600, 32000

Used by `0xB368`

## 0xA400

**CD1C** (raw) · 6 points · 16 bit · count at `0xA3FE` · `AAAAA`

94, 188, 375, 563, 938, 1875

Used by `0xD6C2`

## 0xA4F0

**Air mass flow** (kg/h) · 6 points · 16 bit · count at `0xA4EE` · `AAAAA`

10, 90, 180, 270, 400, 500

Used by `0xB3FA`

## 0xA56C

**Engine speed** (rpm) · 12 points · 16 bit · count at `0xA56A` · `AAAAA`

0, 700, 1000, 1500, 1750, 2000, 2500, 3000, 3500, 4000, 5000, 6000

Used by `0xDBF0`, `0xDC14`, `0xDC2C`, `0xDC50`

## 0xA586

**Atmospheric pressure** (hPa) · 6 points · 16 bit · count at `0xA584` · `AAAAA`

600, 700, 800, 900, 1000, 1100

Used by `0xDC08`, `0xDC44`

## 0xA5C2

**Air mass flow** (kg/h) · 6 points · 16 bit · count at `0xA5C0` · `AAAAA`

10, 90, 180, 270, 350, 420

Used by `0xB442`

## 0xA60E

**rpm** (rpm) · 16 points · 16 bit · count at `0xA60C` · `ABABB`

600, 800, 1000, 1250, 1500, 1750, 2000, 2500, 3000, 3500, 4000, 4500, 5000, 5500, 6000, 6400

Used by `0xB4F2`

## 0xA756

**rpm** (rpm) · 3 points · 16 bit · count at `0xA754` · `AAAAA`

200, 400, 600

Used by `0xEF50`

## 0xA75E

**Air mass per stroke** (mg/stk) · 12 points · 16 bit · count at `0xA75C` · `AAAAA`

72.0342, 90.04805, 149.98118, 209.97789, 269.9746, 329.97131, 389.96802, 479.95249, 569.93696, 659.94263, 749.9271, 869.92052

Used by `0xBC41`, `0xCA27`, `0xCAE7`

## 0xA81C

**Nm (est.)** (Nm (est.)) · 12 points · 16 bit · count at `0xA81A` · `AAAAA`

0, 25, 50, 75, 100, 125, 150, 175, 200, 250, 300, 350

Used by `0xE2FC`

## 0xA8DA

**rpm** (rpm) · 12 points · 16 bit · count at `0xA8D8` · `AAAAA`

400, 500, 600, 700, 750, 800, 900, 1000, 1250, 2000, 4000, 6000

Used by `0xE5F0`, `0xF292`

## 0xA8F4

**Internal value** (raw) · 12 points · 16 bit · count at `0xA8F2` · `AAAAA`

3277, 6554, 9830, 13107, 16384, 19661, 22938, 26214, 32768, 39322, 52429, 65535

Used by `0xE5F0`

## 0xA91C

**Internal value** (raw) · 12 points · 16 bit · count at `0xA91A` · `ABACB`

280, 328, 374, 483, 699, 1107, 1790, 2796, 4474, 11185, 17896, 22370

Used by `0xE840`

## 0xA9AC

**Post-start countdown** (ticks) · 4 points · 16 bit · count at `0xA9AA` · `AAAAA`

0, 500, 1000, 2000

Used by `0xC425`

## 0xA9EC

**Target minus B1S2** (mV) · 16 points · 16 bit · count at `0xA9EA` · `AAAAA`

-265, -175, -125, -115, -80, -60, 60, 70, 145, 165, 225, 235, 330, 340, 410, 430

Used by `0xC6AF`

## 0xAA0E

**Target minus B1S2** (mV) · 16 points · 16 bit · count at `0xAA0C` · `AAAAA`

-265, -170, -115, -90, -50, -30, -25, 25, 35, 45, 90, 160, 210, 295, 400, 505

Used by `0xC6BF`

## 0xAA78

**Air mass per stroke** (mg/stk) · 6 points · 16 bit · count at `0xAA76` · `AAAAA`

99.98745, 149.98118, 199.97491, 249.96863, 299.96236, 449.96474

Used by `0xEB54`, `0xEB9C`

## 0xAABC

**Post-cat temperature** (degC) · 2 points · 16 bit · count at `0xAABA` · `AAAAA`

0, 990

Used by `0xED0C`

## 0xAB02

**rpm** (rpm) · 16 points · 16 bit · count at `0xAB00` · `AAAAA`

700, 850, 1000, 1125, 1250, 1375, 1500, 1625, 1750, 1875, 2000, 2250, 2500, 2750, 3000, 3250

Used by `0xCAE7`

## 0xAB24

**Counter** (ticks) · 6 points · 16 bit · count at `0xAB22` · `AAAAA`

0, 70, 200, 350, 600, 2500

Used by `0xCBC7`

## 0xAB32

**Counter** (ticks) · 8 points · 16 bit · count at `0xAB30` · `AAAAA`

4, 5, 8, 9, 12, 13, 16, 50

Used by `0xCBF7`

## 0xAB44

**Correction input** (raw) · 4 points · 16 bit · count at `0xAB42` · `AAAAA`

0, 13107, 26214, 65535

Used by `0xCD67`

## 0xAB4E

**Base injection time** (ms) · 4 points · 16 bit · count at `0xAB4C` · `AAAAA`

1, 5, 10, 50

Used by `0xEFA8`, `0xEFE6`

## 0xAB66

**Gauge pressure estimate** (bar) · 8 points · 16 bit · count at `0xAB64` · `AAAAA`

0.60008, 0.30008, 0.10008, -0.1, -0.3, -0.5, -0.7, -0.85

Used by `0xEFD6`

## 0xABDE

**Intermediate from E5F0** (raw) · 12 points · 16 bit · count at `0xABDC` · `AAAAA`

0, 6554, 11272, 16646, 23200, 29753, 36241, 45810, 55902, 65535, 65535, 65535

Used by `0xF292`

## 0xF912

**Engine speed** (rpm) · 8 points · 8 bit · count at `0xF911` · `AAAAA`

512, 992, 1504, 2016, 3008, 4000, 4992, 6016

Used by `0xF999`

## 0xF91B

**D195** (raw) · 8 points · 8 bit · count at `0xF91A` · `AAAAA`

0, 14, 45, 72, 113, 154, 197, 255

Used by `0xF999`

## 0xF96C

**Engine speed** (rpm) · 4 points · 8 bit · count at `0xF96B` · `AAAAA`

800, 1504, 4000, 6016

Used by `0xFAB6`

## 0xF971

**Nm (est.)** (Nm (est.)) · 4 points · 8 bit · count at `0xF970` · `AAAAA`

20, 150, 250, 300

Used by `0xFAB6`

## 0xF982

**Engine speed** (rpm) · 6 points · 8 bit · count at `0xF981` · `AAAAA`

608, 1248, 2016, 3008, 4512, 6016

Used by `0xFADF`

## 0xF989

**Air mass per stroke** (mg/stk) · 8 points · 8 bit · count at `0xF988` · `AAAAA`

59.67882, 103.0816, 151.90972, 271.26736, 417.75174, 509.98264, 629.34028, 868.05556

Used by `0xFADF`
