# Kepler-332

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158272257 | 11 | 30 min, 10 min, 2 min | 84,279 | 2458683 to 2460559 |
| Kepler | kplr010328393 | 17 | 29 min | 64,791 | 2454965 to 2456424 |

## Kepler-332 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 37 | not recovered (fold SNR 4.1) | — | — | — | — | — | — | — | not run |
| Kepler | 175 | folded (SNR 34.3) | — | 0.01543 +0.00042 −0.00044 | 88.60 +0.25 −0.20 | 0.507 +0.060 −0.080 | 20.77 +0.80 −0.67 | 2.475 +0.062 −0.091 | 238 +13 −13 | ok, 134 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.1; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 190 transits folded at one period: T0 2455693.52006 ± 0.00206, P 7.6263057 ± 0.0000372 d, 238 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-332 b folded, Kepler](figures/Kepler-332_b_kepler_fold.svg)

## Kepler-332 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 18 | not recovered (fold SNR 3.75) | — | — | — | — | — | — | — | not run |
| Kepler | 81 | folded (SNR 19.4) | — | 0.01302 +0.00046 −0.00045 | 89.45 +0.32 −0.21 | 0.331 +0.114 −0.187 | 34.20 +1.29 −1.16 | 3.393 +0.142 −0.096 | 169 +12 −12 | ok, 81 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.75; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 91 transits folded at one period: T0 2455697.04254 ± 0.00293, P 15.9956552 ± 0.000111 d, 164 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-332 c folded, Kepler](figures/Kepler-332_c_kepler_fold.svg)

## Kepler-332 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 3.01) | — | — | — | — | — | — | — | not run |
| Kepler | 40 | folded (SNR 15.3) | — | 0.01247 +0.00044 −0.00047 | 89.80 +0.14 −0.15 | 0.200 +0.143 −0.133 | 56.34 +1.42 −1.66 | 4.579 +0.095 −0.119 | 155 +11 −12 | ok, 39 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.01; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 42 transits folded at one period: T0 2455706.01919 ± 0.00405, P 34.2113232 ± 0.000329 d, 159 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-332 d folded, Kepler](figures/Kepler-332_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-332 b, Kepler-332 c, Kepler-332 d subtracted; 83,831 points over 1875.84 d, white noise 6666 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.01. Listed: 94.93219 d (9862 ppm, SNR 12.54, 3 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 91.23276 d | 12310 | 3.4 | 12.59 | 2 | alias (single event: one transit carries 81% of the SNR²) |
| 94.93219 d | 9862 | 3.39 | 12.54 | 3 | candidate (single event: one transit carries 67% of the SNR²; one transit deviates (epoch 7, -5.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.4σ; odd/even depths differ by 4.4σ (6899 and 13866 ppm): an eclipsing binary at 189.8644 d?) |
| 92.85326 d | 13560 | 2.88 | 12.35 | 2 | alias (single event: one transit carries 84% of the SNR²) |
| 78.95414 d | 11370 | 3.39 | 11.39 | 2 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 13, -3.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.7σ; odd/even depths differ by 3.7σ (5839 and 13866 ppm): an eclipsing binary at 157.9083 d?) |
| 98.14826 d | 9009 | 3.09 | 11.15 | 4 | candidate (single event: one transit carries 77% of the SNR²; inconsistent depths: χ²/dof 15.2; odd/even depths differ by 3.5σ; odd/even depths differ by 3.5σ (5684 and 11408 ppm): an eclipsing binary at 196.2965 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-332 b, Kepler-332 c, Kepler-332 d subtracted; 64,542 points over 1459.45 d, white noise 178.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.57. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 61.57373 d | 114.2 | 4 | 7.286 | 20 | candidate (inconsistent depths: χ²/dof 5.2) |
| 94.17867 d | 93.18 | 7.75 | 6.976 | 15 | residue (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 14, 9.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.8σ; odd/even depths differ by 4.6σ (33 and 157 ppm): an eclipsing binary at 188.3573 d?) |
| 4.929116 d | 59.48 | 0.819 | 6.211 | 0 |  (0 transits with data) |
| 1.235048 d | 18.83 | 1.83 | 5.967 | 1068 | alias (inconsistent depths: χ²/dof 1.3) |
| 1.176735 d | 26.22 | 0.901 | 5.942 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)
