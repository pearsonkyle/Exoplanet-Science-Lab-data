# Kepler-312

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 274030824 | 9 | 30 min, 10 min, 2 min | 88,052 | 2458683 to 2460559 |
| Kepler | kplr006975129 | 18 | 29 min | 65,266 | 2454954 to 2456424 |

## Kepler-312 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 133 | not recovered (fold SNR 4.24) | — | — | — | — | — | — | — | not run |
| Kepler | 759 | folded (SNR 11) | — | 0.00807 +0.00056 −0.00054 | 80.58 +1.52 −1.17 | 0.677 +0.070 −0.098 | 4.14 +0.15 −0.15 | 2.502 +0.221 −0.216 | 65 +9 −8 | ok, 717 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.24; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 818 transits folded at one period: T0 2455688.25410 ± 0.0018, P 1.7724544 ± 0.00000753 d, 74 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-312 b folded, Kepler](figures/Kepler-312_b_kepler_fold.svg)

## Kepler-312 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 13 | not recovered (fold SNR 3.04) | — | — | — | — | — | — | — | not run |
| Kepler | 67 | 59 | 12 | 0.02519 +0.00057 −0.00061 | 87.51 +0.13 −0.12 | 0.883 +0.012 −0.014 | 20.33 +0.86 −0.67 | 3.864 +0.115 −0.104 | 635 +29 −30 | ok, 59 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.04; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 59 times over 4.0 yr; T0 2455612.021079 ± 0.002390, P 19.74735376 ± 1.1e-4 d; χ²ᵣ 5.791, scatter 47.59 min (median error 12 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -27.81 ± 17400 ms/yr (ΔBIC 4.078).

![O − C of Kepler-312 c](figures/Kepler-312_c_oc.svg)

**Velocities:** no useful velocities.

![Kepler-312 c folded, Kepler](figures/Kepler-312_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-312 b, Kepler-312 c subtracted; 87,677 points over 1875.84 d, white noise 3327 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 15.7. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 97.82143 d | 193900 | 0.368 | 83.35 | 0 | residue (0 transits with data) |
| 71.84258 d | 121100 | 0.368 | 61.65 | 1 | residue (1 transit with data) |
| 63.11439 d | 107600 | 0.368 | 58.36 | 1 | residue (1 transit with data) |
| 84.91271 d | 75760 | 0.368 | 49.65 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 8, 58.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 70.2σ; odd/even depths differ by 70.1σ (5542 and 237752 ppm): an eclipsing binary at 169.8254 d?) |
| 79.65618 d | 74560 | 0.368 | 48.89 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 9, 59.0σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-312 b, Kepler-312 c subtracted; 64,998 points over 1470.42 d, white noise 114.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.34. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 37.66158 d | 196.2 | 17.4 | 8.609 | 34 | residue (inconsistent depths: χ²/dof 4.0) |
| 79.00682 d | 273.7 | 15.1 | 8.403 | 18 | residue (inconsistent depths: χ²/dof 3.2) |
| 75.34277 d | 281.3 | 14.9 | 8.15 | 17 | residue (single event: one transit carries 53% of the SNR²; inconsistent depths: χ²/dof 6.1; odd/even depths differ by 4.0σ; odd/even depths differ by 4.0σ (136 and 411 ppm): an eclipsing binary at 150.6855 d?) |
| 94.78404 d | 290.3 | 12.1 | 7.268 | 16 | residue (single event: one transit carries 58% of the SNR²; inconsistent depths: χ²/dof 7.1; odd/even depths differ by 3.5σ; odd/even depths differ by 3.6σ (456 and 166 ppm): an eclipsing binary at 189.5681 d?) |
| 2.644175 d | 37.05 | 21.6 | 7.228 | 528 | residue (inconsistent depths: χ²/dof 2.1) |

![Periodogram, Kepler](figures/residual_kepler.svg)

