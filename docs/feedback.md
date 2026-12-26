[Home](../README.md) · [Fuel path](fuel.md) · [Catalyst monitor](diagnostics.md)

# Transients, lambda response and adaptation

Three effects can change fuel during the same event. A transient term reacts to a change in calculated pulse width. A feedback term responds to sensor state. Learned corrections can remain in use even when the controller has stopped learning.

## Transient correction

`0x703F0` compares the current base E44A to previous F69C after initialization. The curve `0xEF80` supplies the minimum change F69E. Below threshold the new input can be zero while filter history remains. At `0x70418–0x70432` the signed difference is divided by eight with truncation toward zero. Flag `44h.7` selects the increase or decrease group.

| Direction | Channel | Load gain | Coolant gain | Response curve | Load and coolant references |
| --- | --- | --- | --- | --- | --- |
| Increasing | Fast | `0xCCE7` | `0xCEFD` | `0xCBB7` | `0x70458`, `0x7046E` |
| Increasing | Slow | `0xCD27` | `0xCF3D` | `0xCBBF` | `0x704F2`, `0x70508` |
| Decreasing | Fast | `0xCC67` | `0xCE7D` | `0xCBA7` | `0x704AA`, `0x704C0` |
| Decreasing | Slow | `0xCCA7` | `0xCEBD` | `0xCBAF` | `0x70538`, `0x7054E` |

All eight surfaces use the rpm axis `0xA1F1`. X is charge `0xA219` or coolant `0xA248`. The paired calls multiply operating-point weights with the changing base pulse. “Fast coolant” means the coolant-dependent gain of the fast channel. Its raw values are not milliseconds or coolant sensor response times.

**How I told the channels apart.** The same filter helper `0x3CF8C` is called at `0x70618` and `0x7069E` with a coefficient shifted left seven places. The nominal fraction per update is `(Z << 7) / 65536 = Z / 512`. At the first rpm point of the increasing group, 246 gives 48.05% and 8 gives 1.56%. The first path can subtract another term before filtering. The update period is unknown.

The curves `0xEFA8` and `0xEFE6` use the base-time axis `0xAB4E`. Trace E458 and E45C through the thresholds into E462. The signed result E448 enters the pulse sum at `0x46F14`. `0xC425` and `0xCF7D` add post-start context. I keep `0xCD67` provisional because it writes CEBD through a different path at `0x46E92`. RAM CEBD and file `0xCEBD` are distinct.

## Lambda permission and feedback rate

At `0x58FA2–0x5902A` the ordinary path clears permission `24h.6` if `09h.6` or `0Eh.4` is set. Other checks involve E062 > 11, readiness `25h.3` and E0F8 against E30A. The latter uses `0xD546` at `0x58F28`. Active control `24h.4` has further conditions including `26h.0` clear and E30C zero. The alternate path involving `21h.8` must be considered separately.

### Following a feedback update backwards

Start at `0x59CA2–0x59CF6`, where candidate values reach E318 and are checked against E2F8 and E2F6. Both the fixed-weight and mapped branches arrive here. The subtract helper at `0x3C982` and add helper at `0x3C8BC` identify the direction of change **in E318**. This observation alone does not determine the direction of measured AFR.

| Gain | Normal selector | Test selector | Fixed subtract / add weights | Mapped subtract / add weights |
| --- | --- | --- | --- | --- |
| D00D | `0x9172` or `0x9174` | `0x9173` | `0x917C` / `0x9182` | `0xBF13` / `0xBF93` |
| D00E | `0x9176` | `0x9177` | `0x917D` / `0x9183` | `0xBF53` / `0xC000` |

* **Gain selection.** At `0x5985C`, `0Fh.7` chooses the test pair. Otherwise `2Ch.4` selects 5 or 8 for D00D, and D00E receives 10. The test pair is 9 and 11. The ordinary path copies E152 to E314. The special path scales the delay term with `0x9138`.
* **Fixed steps.** Follow the multiplies and signed saturating arithmetic at `0x59994–0x59A68`. These use the scalar weights in the fourth column. Some paths also use `0x9175`.
* **Timing.** At `0x59ABE–0x59B98`, `28h.7` selects the word surface `0xEAC4` when clear or `0xEA44` when set. The test branch scales a term and adds `0xE9FC`. Trace E304/E306 through E310/E312 into E05B. The shift and increment near `0x59BC2` show why the table units are retained as raw.
* **Mapped steps.** At `0x59BCE` E062 and E51B select an 8 × 8 grid with speed at `0x9FDA` and charge at `0x9FE3`. For E05B = 0 the code uses D00D. For E05B = 1 it can use D00E if `25h.7` is clear. The `28h.7` branch selects subtract or add. Each table output multiplies its selected gain before the arithmetic helper. For example, `0x59BF0` selects BF13, `0x59BFA` reads D00D and `0x59C0A` calls the subtract helper.

These sites separate timing from step size. I treat the common labels “integral” and “proportional” for D00D and D00E as working hypotheses. Confirm by observing repeated updates and state transitions with feedback enabled. I have not established a response time in milliseconds.

## Learning windows versus application weights

Trace `0x5917E–0x591FA` for common permissions. The ordinary branch includes active feedback, `24h.9`, coolant E06F > 164, air E071 < 151 and charge below 36,826 counts. Counter checks include `0x9170` and `0x9171`. The following comparisons are strict. Compare raw values to resolve boundaries.

| Region | Speed | Charge E51A | Flow E540, 1/32 kg/h | Test → possible write |
| --- | --- | --- | --- | --- |
| Idle | < 820 rpm | < 14,164 (300.17 mg/stk) | No additional band here | `0x5928A` → `0x59344` |
| Part low | 1,200 < rpm < 6,000 | 7,649–16,745 (162.10–354.87 mg/stk) | 928–3,200 (29–100 kg/h) | `0x59388` → `0x5941C` |
| Part upper | 1,200 < rpm < 6,000 | 24,079–36,826 (510.30–780.44 mg/stk) | 6,400–16,000 (200–500 kg/h) | `0x59448` → `0x594C8` |

For example, 2,500 rpm and 400 mg/stk imply roughly 120 kg/h at steady state. Neither part-load learning band admits that charge. However the blend at `0x59678` already gives about 13.3% weight to the upper value, from `(120 − 100) / (250 − 100)`. This percentage is a share of the correction, not extra fuel.

The blend uses `0x9674` and `0x966E`. Next `0xC989` and `0xC9A8` independently weight the additive idle and multiplicative part terms by speed. Their coefficients are divided by 256. At 1,216 rpm they read 128 and 255. They need not sum to 256. Follow E2FA, E302 and E2FE into `0x46EBE`. A separate path at `0x59542` can change E7A0 under full-load conditions with feedback inactive. It should be logged separately from normal LTFT learning.
