# Kepler-318

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 274198407 | 10 | 30 min, 2 min, 3 min | 139,877 | 2458683 to 2460559 |
| Kepler | kplr009909735 | 15 | 29 min, 59 s | 86,135 | 2454954 to 2456424 |

## Kepler-318 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 53 | folded (SNR 10.2) | — | 0.04123 +0.00230 −0.00231 | 88.07 +0.77 −0.54 | 0.408 +0.103 −0.158 | 12.13 +0.43 −0.42 | 2.813 +0.107 −0.107 | 1700 +195 −185 | ok, 52 windows |
| Kepler | 220 | 213 | 4.89 | 0.03676 +0.00057 −0.00052 | 88.10 +0.53 −0.48 | 0.399 +0.083 −0.099 | 12.05 +0.47 −0.46 | 2.831 +0.024 −0.024 | 1351 +42 −38 | ok, 213 windows |

TESS: too shallow to time transit by transit; all 63 transits folded at one period: T0 2459620.48010 ± 0.00281, P 4.6626911 ± 0.0000242 d, 1660 ppm in the fold.

**All missions on one line:** 213 times over 4.0 yr; T0 2455563.910208 ± 0.000343, P 4.66271402 ± 3.9e-6 d; χ²ᵣ 3.024, scatter 16.49 min (median error 4.89 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -619.1 ± 682 ms/yr (ΔBIC 2.868).

![O − C of Kepler-318 b](figures/Kepler-318_b_oc.svg)

**Velocities:** no useful velocities.

![Kepler-318 b folded, TESS](figures/Kepler-318_b_tess_fold.svg)

![Kepler-318 b folded, Kepler](figures/Kepler-318_b_kepler_fold.svg)

## Kepler-318 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 22 | not recovered (fold SNR 4.33) | — | — | — | — | — | — | — | not run |
| Kepler | 86 | folded (SNR 31.9) | — | 0.03094 +0.00077 −0.00073 | 87.98 +0.13 −0.12 | 0.785 +0.021 −0.027 | 22.27 +0.83 −0.74 | 2.708 +0.076 −0.066 | 957 +49 −44 | ok, 80 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.33; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 94 transits folded at one period: T0 2455686.80531 ± 0.00171, P 11.8150540 ± 0.0000477 d, 905 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-318 c folded, Kepler](figures/Kepler-318_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-318 b, Kepler-318 c subtracted; 139,328 points over 1875.84 d, white noise 7132 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.44. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.61467 d | 10400 | 2.56 | 10.42 | 3 | alias (single event: one transit carries 82% of the SNR²; odd/even depths differ by 3.3σ; odd/even depths differ by 3.2σ (13260 and 6850 ppm): an eclipsing binary at 191.2293 d?) |
| 68.85519 d | 11730 | 1.84 | 10.21 | 2 | alias (single event: one transit carries 88% of the SNR²) |
| 86.55213 d | 10260 | 1.99 | 10.01 | 2 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 12, -2.6σ; another planet's transit or a gap's edge?)) |
| 89.48662 d | 9378 | 2.16 | 9.751 | 3 | alias (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 18, 3.0σ; another planet's transit or a gap's edge?)) |
| 82.23147 d | 8227 | 1.68 | 9.146 | 2 | alias (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 19, 3.7σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-318 b, Kepler-318 c subtracted; 85,703 points over 1470.43 d, white noise 143.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.79. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 21.44871 d | 231.3 | 22.5 | 12.17 | 49 | alias (inconsistent depths: χ²/dof 3.8; secondary eclipse at phase 0.342, 64% of the transit's depth (SNR 7.9): a companion that bright is a star (eclipsing binary)) |
| 60.52143 d | 545.3 | 7.33 | 9.822 | 16 | residue (single event: one transit carries 52% of the SNR²; inconsistent depths: χ²/dof 18.7; odd/even depths differ by 4.0σ; odd/even depths differ by 4.0σ (319 and 765 ppm): an eclipsing binary at 121.0429 d?) |
| 79.33529 d | 569.3 | 8.88 | 9.731 | 13 | residue (single event: one transit carries 66% of the SNR²; inconsistent depths: χ²/dof 14.1; odd/even depths differ by 3.4σ; odd/even depths differ by 3.5σ (349 and 755 ppm): an eclipsing binary at 158.6706 d?) |
| 90.8423 d | 600 | 4.63 | 8.642 | 11 | alias (single event: one transit carries 56% of the SNR²; inconsistent depths: χ²/dof 27.9; odd/even depths differ by 3.9σ; odd/even depths differ by 3.7σ (956 and 436 ppm): an eclipsing binary at 181.6846 d?; odd/even transits offset by 125.3 min (3.4σ): an eccentric eclipsing binary at 181.6846 d?) |
| 58.76229 d | 425.9 | 9.32 | 8.167 | 15 | residue (single event: one transit carries 63% of the SNR²; inconsistent depths: χ²/dof 14.9) |

![Periodogram, Kepler](figures/residual_kepler.svg)
