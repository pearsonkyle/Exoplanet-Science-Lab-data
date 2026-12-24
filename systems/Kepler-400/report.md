# Kepler-400

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 122707140 | 9 | 30 min, 10 min, 2 min | 88,475 | 2458683 to 2460559 |
| Kepler | kplr005272233 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-400 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 26 | not recovered (fold SNR 3.49) | — | — | — | — | — | — | — | not run |
| Kepler | 143 | folded (SNR 25.4) | — | 0.01379 +0.00089 −0.00073 | 87.98 +1.06 −1.00 | 0.608 +0.145 −0.269 | 17.25 +3.12 −2.96 | 3.237 +0.103 −0.083 | 190 +25 −20 | ok, 142 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.49; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 161 transits folded at one period: T0 2455697.51780 ± 0.0025, P 9.0243987 ± 0.0000536 d, 174 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-400 b folded, Kepler](figures/Kepler-400_b_kepler_fold.svg)

## Kepler-400 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | not recovered (fold SNR 3.81) | — | — | — | — | — | — | — | not run |
| Kepler | 78 | folded (SNR 13.5) | — | 0.01192 +0.00074 −0.00080 | 88.34 +0.78 −0.55 | 0.754 +0.088 −0.237 | 26.16 +7.29 −4.39 | 3.402 +0.152 −0.117 | 142 +18 −18 | ok, 75 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.81; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 84 transits folded at one period: T0 2455700.28047 ± 0.0029, P 17.3408746 ± 0.000119 d, 120 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-400 c folded, Kepler](figures/Kepler-400_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-400 b, Kepler-400 c subtracted; 88,049 points over 1875.84 d, white noise 6190 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.44. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 84.29213 d | 196700 | 0.309 | 31.3 | 0 |  (0 transits with data) |
| 98.73246 d | 87880 | 0.309 | 21.17 | 0 |  (0 transits with data) |
| 81.18967 d | 37970 | 0.456 | 19.31 | 3 | residue (single event: one transit carries 55% of the SNR²; one transit deviates (epoch 22, -13.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 14.1σ; odd/even depths differ by 15.4σ (107759 and 28721 ppm): an eclipsing binary at 162.3793 d?; odd/even transits offset by -15.6 min (26.2σ): an eccentric eclipsing binary at 162.3793 d?) |
| 66.45461 d | 51470 | 0.309 | 18.11 | 1 |  (1 transit with data) |
| 71.42047 d | 50650 | 0.309 | 17.99 | 1 |  (1 transit with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-400 b, Kepler-400 c subtracted; 64,551 points over 1459.45 d, white noise 139.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.33. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.32474 d | 163.6 | 5.41 | 9.216 | 12 | threshold (single event: one transit carries 75% of the SNR²; inconsistent depths: χ²/dof 21.3) |
| 89.57336 d | 114 | 8.46 | 8.532 | 13 | residue (single event: one transit carries 76% of the SNR²; inconsistent depths: χ²/dof 22.1) |
| 69.18033 d | 82.5 | 10.7 | 8.372 | 20 | residue (single event: one transit carries 71% of the SNR²; inconsistent depths: χ²/dof 16.2) |
| 48.29819 d | 93.48 | 5.37 | 8.132 | 29 | threshold (single event: one transit carries 67% of the SNR²; inconsistent depths: χ²/dof 10.8) |
| 52.09062 d | 78.89 | 7.57 | 7.905 | 26 | residue (single event: one transit carries 76% of the SNR²; inconsistent depths: χ²/dof 10.2; odd/even depths differ by 3.7σ; odd/even depths differ by 3.7σ (41 and 115 ppm): an eclipsing binary at 104.1812 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)
