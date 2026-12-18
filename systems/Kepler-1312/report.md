# Kepler-1312

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137899873 | 8 | 2 min | 147,605 | 2459391 to 2460559 |
| Kepler | kplr005794570 | 18 | 29 min | 65,267 | 2454954 to 2456424 |

## Kepler-1312 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 38 | not recovered (fold SNR 4.49) | — | — | — | — | — | — | — | not run |
| Kepler | 248 | folded (SNR 19.1) | — | 0.02194 +0.00076 −0.00084 | 87.27 +0.26 −0.24 | 0.682 +0.041 −0.050 | 14.36 +0.51 −0.46 | 2.209 +0.097 −0.091 | 481 +34 −36 | ok, 245 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.49; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 268 transits folded at one period: T0 2455690.11583 ± 0.00162, P 5.4483189 ± 0.0000208 d, 471 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 1.901 +0.215 −0.168 g/cm³, every a/R★ from it): Rp/R★ 0.02186 +0.00075 −0.00080, i 87.31 +0.25 −0.24°, b 0.678 +0.044 −0.050, a/R★ 14.40 +0.52 −0.44.

**Transits and velocities in one fit** (39 velocities: Gaia RVS, 39): the sets are too coarse for this planet: K < 1933 m/s, mass < 16.62 M Jup (95%), e held.

![Kepler-1312 b folded, Kepler](figures/Kepler-1312_b_kepler_fold.svg)

## Kepler-1312 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 183 | not recovered (fold SNR 2.66) | — | — | — | — | — | — | — | not run |
| Kepler | 1203 | folded (SNR 13.7) | — | 0.00977 +0.00053 −0.00059 | 82.53 +1.27 −0.98 | 0.648 +0.072 −0.101 | 4.99 +0.18 −0.16 | 1.339 +0.114 −0.105 | 95 +11 −11 | ok, 1191 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.66; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 1295 transits folded at one period: T0 2455689.21343 ± 0.000815, P 1.1161205 ± 0.00000214 d, 97.2 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (Kepler; one stellar density, 1.901 +0.215 −0.168 g/cm³, every a/R★ from it): Rp/R★ 0.00946 +0.00079 −0.00079, i 82.61 +1.94 −1.19°, b 0.647 +0.094 −0.166, a/R★ 5.00 +0.18 −0.15.

**Transits and velocities in one fit** (36 velocities: Gaia RVS, 36): the sets are too coarse for this planet: K < 1911 m/s, mass < 9.629 M Jup (95%), e held.

![Kepler-1312 c folded, Kepler](figures/Kepler-1312_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1312 b, Kepler-1312 c subtracted; 147,072 points over 1168.55 d, white noise 3463 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.46. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 71.37092 d | 3348 | 7.43 | 9.792 | 2 | candidate (single event: one transit carries 72% of the SNR²) |
| 81.92903 d | 4032 | 5.31 | 9.673 | 2 | candidate (single event: one transit carries 78% of the SNR²) |
| 53.01059 d | 2955 | 5.31 | 8.836 | 4 | alias (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 0, 3.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.8σ; odd/even depths differ by 4.8σ (1850 and 5256 ppm): an eclipsing binary at 106.0212 d?) |
| 92.77988 d | 2202 | 7.44 | 8.489 | 4 | alias (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 0, 4.4σ; another planet's transit or a gap's edge?)) |
| 61.85325 d | 2202 | 7.44 | 8.489 | 4 | candidate (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 0, 4.4σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1312 b, Kepler-1312 c subtracted; 64,949 points over 1470.42 d, white noise 98.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.33. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.37117 d | 161 | 10.1 | 17.08 | 990 | threshold (inconsistent depths: χ²/dof 1.5) |
| 0.9412015 d | 120.8 | 9.72 | 15.17 | 1447 | threshold (inconsistent depths: χ²/dof 1.4) |
| 2.742467 d | 163.8 | 9.91 | 12.17 | 496 | alias (inconsistent depths: χ²/dof 1.3; secondary eclipse at phase 0.477, 95% of the transit's depth (SNR 11.5): a companion that bright is a star (eclipsing binary)) |
| 1.882347 d | 128.2 | 10.3 | 11.71 | 723 | alias (inconsistent depths: χ²/dof 1.5; secondary eclipse at phase 0.493, 79% of the transit's depth (SNR 9.3): a companion that bright is a star (eclipsing binary)) |
| 59.93265 d | 832.7 | 7.61 | 11.37 | 22 | residue (inconsistent depths: χ²/dof 6.6; secondary eclipse at phase 0.175, 70% of the transit's depth (SNR 7.9): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

