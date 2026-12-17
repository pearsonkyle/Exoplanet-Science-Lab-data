# Kepler-325

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 267671250 | 3 | 2 min | 46,491 | 2460480 to 2460559 |
| Kepler | kplr011709244 | 22 | 29 min, 59 s | 412,362 | 2454965 to 2456424 |

## Kepler-325 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 15 | not recovered (fold SNR 2.72) | — | — | — | — | — | — | — | not run |
| Kepler | 278 | folded (SNR 49.3) | — | 0.03020 +0.00073 −0.00070 | 86.87 +0.23 −0.22 | 0.747 +0.025 −0.028 | 13.67 +0.55 −0.50 | 1.804 +0.030 −0.030 | 912 +44 −42 | ok, 58 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.72; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 298 transits folded at one period: T0 2455695.01075 ± 0.00149, P 4.5444306 ± 0.000016 d, 760 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-325 b folded, Kepler](figures/Kepler-325_b_kepler_fold.svg)

## Kepler-325 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 2.65) | — | — | — | — | — | — | — | not run |
| Kepler | 92 | folded (SNR 21.6) | — | 0.02740 +0.00174 −0.00170 | 88.15 +0.10 −0.10 | 0.878 +0.019 −0.022 | 27.18 +1.04 −1.06 | 1.915 +0.101 −0.095 | 751 +99 −90 | ok, 18 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.65; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 107 transits folded at one period: T0 2455691.41366 ± 0.00147, P 12.7622946 ± 0.0000446 d, 596 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-325 c folded, Kepler](figures/Kepler-325_c_kepler_fold.svg)

## Kepler-325 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.16) | — | — | — | — | — | — | — | not run |
| Kepler | 33 | folded (SNR 18.5) | — | 0.02810 +0.00085 −0.00083 | 89.22 +0.06 −0.06 | 0.774 +0.027 −0.033 | 56.86 +2.35 −2.42 | 3.515 +0.132 −0.097 | 790 +49 −46 | ok, 33 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.16; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 36 transits folded at one period: T0 2455702.61475 ± 0.00277, P 38.7149171 ± 0.000254 d, 638 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-325 d folded, Kepler](figures/Kepler-325_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-325 b, Kepler-325 c, Kepler-325 d subtracted; 46,230 points over 79.3182 d, white noise 19720 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 18.06088 d | 8396 | 3.87 | 7.486 | 4 | candidate (single event: one transit carries 58% of the SNR²; inconsistent depths: χ²/dof 13.9) |
| 23.3832 d | 5356 | 7.15 | 6.464 | 4 | alias (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 1, 4.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.1σ; odd/even depths differ by 5.0σ (14072 and 2866 ppm): an eclipsing binary at 46.7664 d?) |
| 18.2343 d | 12080 | 1.46 | 6.301 | 4 | candidate (single event: one transit carries 58% of the SNR²; one transit deviates (epoch 0, 3.4σ; another planet's transit or a gap's edge?)) |
| 4.397804 d | 4764 | 2.05 | 5.567 | 14 | unstable |
| 3.93139 d | 4198 | 1.91 | 5.204 | 17 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-325 b, Kepler-325 c, Kepler-325 d subtracted; 411,261 points over 1459.45 d, white noise 390.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.33. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.56436 d | 110.7 | 8.88 | 9.013 | 92 | residue (inconsistent depths: χ²/dof 4.4) |
| 90.46186 d | 345.1 | 5.55 | 8.637 | 14 | alias (single event: one transit carries 75% of the SNR²; inconsistent depths: χ²/dof 15.7; odd/even depths differ by 4.0σ; odd/even depths differ by 3.7σ (237 and 532 ppm): an eclipsing binary at 180.9237 d?) |
| 20.95517 d | 113.8 | 8.14 | 7.352 | 63 | candidate (inconsistent depths: χ²/dof 2.8) |
| 6.985633 d | 73.26 | 6.49 | 7.117 | 183 | alias (inconsistent depths: χ²/dof 2.3) |
| 6.835213 d | 63.42 | 7 | 6.478 | 186 | alias (inconsistent depths: χ²/dof 3.5) |

![Periodogram, Kepler](figures/residual_kepler.svg)

