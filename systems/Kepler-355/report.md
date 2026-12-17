# Kepler-355

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 279915745 | 2 | 2 min | 29,953 | 2460480 to 2460533 |
| Kepler | kplr007265298 | 19 | 29 min, 59 s | 427,274 | 2455185 to 2456424 |

## Kepler-355 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.38) | — | — | — | — | — | — | — | not run |
| Kepler | 100 | folded (SNR 10.5) | — | 0.01174 +0.00060 −0.00066 | 88.48 +0.68 −0.48 | 0.438 +0.115 −0.188 | 16.35 +0.84 −0.73 | 4.675 +0.269 −0.197 | 138 +14 −15 | ok, 99 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.38; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 105 transits folded at one period: T0 2455802.09351 ± 0.00464, P 11.0318166 ± 0.000143 d, 131 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-355 b folded, Kepler](figures/Kepler-355_b_kepler_fold.svg)

## Kepler-355 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 3.24) | — | — | — | — | — | — | — | not run |
| Kepler | 43 | folded (SNR 25.3) | — | 0.02010 +0.00053 −0.00050 | 89.46 +0.34 −0.31 | 0.273 +0.137 −0.168 | 28.86 +0.96 −1.32 | 6.689 +0.140 −0.167 | 404 +21 −20 | ok, 43 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.24; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 47 transits folded at one period: T0 2455805.09870 ± 0.00562, P 25.7628198 ± 0.000405 d, 409 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-355 c folded, Kepler](figures/Kepler-355_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-355 b, Kepler-355 c subtracted; 29,753 points over 53.2488 d, white noise 22050 ppm; periods 0.5 to 26.624 d; the periodogram's noise floor is SNR 3.36. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.50977 d | 10110 | 4.29 | 7.669 | 3 | candidate (single event: one transit carries 82% of the SNR²) |
| 13.18654 d | 9115 | 4.7 | 7.226 | 3 | candidate (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 3, 3.2σ; another planet's transit or a gap's edge?)) |
| 12.5101 d | 6789 | 5.44 | 6.604 | 5 | candidate (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 4, 3.9σ; another planet's transit or a gap's edge?)) |
| 8.998271 d | 5562 | 5.28 | 6.197 | 5 | alias (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 5, 4.7σ; another planet's transit or a gap's edge?)) |
| 5.50481 d | 4777 | 5.07 | 6.196 | 8 | alias (single event: one transit carries 79% of the SNR²; one transit deviates (epoch 9, 5.2σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-355 b, Kepler-355 c subtracted; 426,177 points over 1238.54 d, white noise 354.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.928869 d | 206.8 | 0.346 | 6.604 | 54 | candidate |
| 7.460806 d | 136.5 | 0.892 | 5.644 | 35 | candidate |
| 3.988333 d | 103.8 | 0.787 | 5.628 | 69 | candidate |
| 7.70466 d | 128 | 0.978 | 5.607 | 35 | alias (odd/even depths differ by 3.7σ (215 and 45 ppm): an eclipsing binary at 15.4093 d?) |
| 2.331704 d | 70.18 | 0.954 | 5.473 | 116 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

