# Kepler-391

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 290032428 | 14 | 30 min, 10 min, 3 min, 2 min | 145,019 | 2458683 to 2460584 |
| Kepler | kplr012306058 | 18 | 29 min | 65,265 | 2454954 to 2456424 |

## Kepler-391 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 47 | not recovered (fold SNR 1.93) | — | — | — | — | — | — | — | not run |
| Kepler | 180 | folded (SNR 13.8) | — | 0.00789 +0.00032 −0.00034 | 84.42 +0.83 −0.73 | 0.619 +0.052 −0.074 | 6.34 +0.27 −0.27 | 7.174 +0.275 −0.244 | 62 +5 −5 | ok, 178 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.93; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 196 transits folded at one period: T0 2455690.39211 ± 0.00618, P 7.4168113 ± 0.000108 d, 54.2 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-391 b folded, Kepler](figures/Kepler-391_b_kepler_fold.svg)

## Kepler-391 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 16 | not recovered (fold SNR 2.04) | — | — | — | — | — | — | — | not run |
| Kepler | 64 | folded (SNR 11.9) | — | 0.00865 +0.00039 −0.00039 | 87.16 +0.41 −0.37 | 0.620 +0.053 −0.067 | 12.51 +0.53 −0.52 | 9.980 +0.358 −0.368 | 75 +7 −7 | ok, 64 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.04; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 72 transits folded at one period: T0 2455696.91408 ± 0.00865, P 20.4854311 ± 0.000417 d, 67 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-391 c folded, Kepler](figures/Kepler-391_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-391 b, Kepler-391 c subtracted; 144,209 points over 1900.97 d, white noise 3541 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.44. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 70.19067 d | 7293 | 1 | 11.18 | 3 | candidate (odd/even depths differ by 3.7σ (3043 and 9151 ppm): an eclipsing binary at 140.3813 d?) |
| 88.76506 d | 3037 | 7.8 | 9.501 | 2 | candidate (single event: one transit carries 65% of the SNR²) |
| 58.43332 d | 1520 | 7.37 | 8.42 | 6 | candidate (single event: one transit carries 53% of the SNR²; one transit deviates (epoch 19, 4.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.8σ; odd/even depths differ by 4.9σ (3804 and 1185 ppm): an eclipsing binary at 116.8666 d?) |
| 81.14282 d | 2600 | 4.47 | 7.082 | 3 | alias (single event: one transit carries 92% of the SNR²) |
| 74.43713 d | 1651 | 6.24 | 7.021 | 5 | alias (single event: one transit carries 79% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-391 b, Kepler-391 c subtracted; 65,064 points over 1470.42 d, white noise 138.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.8. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.173943 d | 19.3 | 1.34 | 5.435 | 806 | candidate |
| 6.461437 d | 29.49 | 2.78 | 5.039 | 210 | residue |
| 5.55757 d | 17.76 | 5.52 | 4.667 | 246 | residue |
| 2.223134 d | 12.78 | 4.1 | 4.546 | 605 | candidate |
| 1.74605 d | 12.13 | 3.54 | 4.513 | 771 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

