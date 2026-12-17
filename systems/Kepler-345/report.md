# Kepler-345

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271546191 | 8 | 30 min, 10 min, 2 min | 83,175 | 2458683 to 2460559 |
| Kepler | kplr009412760 | 25 | 29 min, 59 s | 577,861 | 2454965 to 2456424 |

## Kepler-345 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 26 | not recovered (fold SNR 3.21) | — | — | — | — | — | — | — | not run |
| Kepler | 169 | folded (SNR 11.7) | — | 0.01107 +0.00095 −0.00097 | 88.23 +0.34 −0.26 | 0.675 +0.078 −0.106 | 21.90 +1.14 −1.06 | 1.949 +0.164 −0.168 | 123 +22 −20 | ok, 52 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.21; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 184 transits folded at one period: T0 2455697.54061 ± 0.00158, P 7.4156047 ± 0.0000279 d, 110 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-345 b folded, Kepler](figures/Kepler-345_b_kepler_fold.svg)

## Kepler-345 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 22 | not recovered (fold SNR 3.26) | — | — | — | — | — | — | — | not run |
| Kepler | 131 | folded (SNR 27.2) | — | 0.02234 +0.00102 −0.00108 | 88.01 +0.13 −0.13 | 0.886 +0.018 −0.021 | 25.53 +1.27 −1.23 | 1.441 +0.064 −0.069 | 499 +46 −47 | ok, 36 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.26; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 146 transits folded at one period: T0 2455693.21369 ± 0.00113, P 9.3873936 ± 0.0000251 d, 339 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-345 c folded, Kepler](figures/Kepler-345_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-345 b, Kepler-345 c subtracted; 82,763 points over 1875.84 d, white noise 6687 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.29. Listed: 76.9504 d (18160 ppm, SNR 12.2, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 76.9504 d | 18160 | 1.01 | 12.2 | 2 | threshold (single event: one transit carries 58% of the SNR²) |
| 57.7128 d | 18160 | 1.01 | 12.2 | 2 | alias (single event: one transit carries 58% of the SNR²) |
| 46.1705 d | 13190 | 0.933 | 11.09 | 4 | alias (single event: one transit carries 54% of the SNR²; inconsistent depths: χ²/dof 10.6; odd/even depths differ by 3.8σ; odd/even depths differ by 3.8σ (20273 and 10374 ppm): an eclipsing binary at 92.3410 d?) |
| 68.69053 d | 11430 | 1.82 | 10.22 | 3 | candidate (single event: one transit carries 74% of the SNR²; odd/even depths differ by 3.5σ (16505 and 8326 ppm): an eclipsing binary at 137.3811 d?) |
| 94.30874 d | 16340 | 1.82 | 10.08 | 2 | alias (single event: one transit carries 86% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-345 b, Kepler-345 c subtracted; 575,905 points over 1459.46 d, white noise 188.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.42. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 51.88966 d | 93.94 | 7.22 | 8.734 | 26 | threshold (inconsistent depths: χ²/dof 5.6) |
| 79.79121 d | 128.5 | 6.24 | 8.489 | 16 | threshold (inconsistent depths: χ²/dof 5.0; odd/even depths differ by 4.7σ; odd/even depths differ by 4.7σ (65 and 210 ppm): an eclipsing binary at 159.5824 d?) |
| 68.58138 d | 88.61 | 10.7 | 7.963 | 17 | threshold (inconsistent depths: χ²/dof 6.9) |
| 11.34711 d | 82.58 | 1.63 | 6.746 | 105 | alias |
| 6.447052 d | 24.21 | 6.29 | 5.798 | 197 | candidate (inconsistent depths: χ²/dof 1.6) |

![Periodogram, Kepler](figures/residual_kepler.svg)

