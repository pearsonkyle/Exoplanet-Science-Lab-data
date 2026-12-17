# Kepler-417

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 270705374 | 4 | 2 min | 73,460 | 2460313 to 2460559 |
| Kepler | kplr007207061 | 22 | 29 min, 59 s | 568,040 | 2455185 to 2456424 |

## Kepler-417 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 2.08) | — | — | — | — | — | — | — | not run |
| Kepler | 85 | folded (SNR 24.3) | — | 0.02681 +0.00071 −0.00074 | 89.18 +0.41 −0.29 | 0.410 +0.112 −0.188 | 28.67 +1.88 −1.73 | 3.093 +0.038 −0.043 | 719 +38 −39 | ok, 84 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.08; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 94 transits folded at one period: T0 2455799.18723 ± 0.00265, P 12.3308917 ± 0.0000915 d, 691 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-417 b folded, Kepler](figures/Kepler-417_b_kepler_fold.svg)

## Kepler-417 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 2.54) | — | — | — | — | — | — | — | not run |
| Kepler | 68 | folded (SNR 28.2) | — | 0.02877 +0.00072 −0.00074 | 89.48 +0.32 −0.28 | 0.302 +0.143 −0.183 | 33.65 +1.33 −1.88 | 3.555 +0.063 −0.066 | 828 +42 −42 | ok, 68 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.54; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 74 transits folded at one period: T0 2455808.34130 ± 0.00303, P 15.9425264 ± 0.000135 d, 834 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-417 c folded, Kepler](figures/Kepler-417_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-417 b, Kepler-417 c subtracted; 73,101 points over 246.344 d, white noise 49500 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 4.28. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.663809 d | 9308 | 2.44 | 5.734 | 17 | candidate |
| 2.143439 d | 11780 | 0.531 | 5.711 | 50 | candidate |
| 1.922506 d | 10700 | 0.535 | 5.251 | 51 | candidate |
| 2.872277 d | 9670 | 0.92 | 5.227 | 36 | candidate |
| 4.981271 d | 14780 | 0.703 | 5.217 | 20 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-417 b, Kepler-417 c subtracted; 566,694 points over 1238.55 d, white noise 645.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.25. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 82.16323 d | 526 | 2.6 | 6.526 | 12 | residue (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 13, 8.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.7σ; odd/even depths differ by 3.7σ (878 and 278 ppm): an eclipsing binary at 164.3265 d?) |
| 93.6835 d | 526.9 | 2.41 | 6.033 | 11 | residue (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 11, 7.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.4σ; odd/even depths differ by 3.6σ (923 and 282 ppm): an eclipsing binary at 187.3670 d?) |
| 0.6207506 d | 97.26 | 0.385 | 5.472 | 588 | alias |
| 4.263196 d | 220.7 | 0.483 | 5.291 | 84 | candidate |
| 2.387852 d | 140.1 | 0.651 | 5.217 | 151 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

