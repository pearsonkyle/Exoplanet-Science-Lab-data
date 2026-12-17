# Kepler-520

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 138097531 | 8 | 10 min, 2 min | 87,340 | 2459391 to 2460559 |
| Kepler | kplr006289257 | 23 | 29 min, 59 s | 399,486 | 2454954 to 2456424 |

## Kepler-520 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | not recovered (fold SNR 3.44) | — | — | — | — | — | — | — | not run |
| Kepler | 64 | folded (SNR 35.6) | — | 0.01397 +0.00033 −0.00032 | 88.60 +0.14 −0.13 | 0.715 +0.033 −0.039 | 29.21 +1.55 −1.35 | 3.695 +0.069 −0.053 | 195 +9 −9 | ok, 63 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.44; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 71 transits folded at one period: T0 2455697.86425 ± 0.0032, P 19.6740510 ± 0.000148 d, 167 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-520 b folded, Kepler](figures/Kepler-520_b_kepler_fold.svg)

## Kepler-520 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 38 | not recovered (fold SNR 3.08) | — | — | — | — | — | — | — | not run |
| Kepler | 243 | folded (SNR 33.5) | — | 0.00925 +0.00023 −0.00023 | 88.81 +0.78 −0.71 | 0.247 +0.139 −0.159 | 11.98 +0.43 −0.45 | 3.224 +0.113 −0.095 | 85 +4 −4 | ok, 238 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.08; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 264 transits folded at one period: T0 2455688.87155 ± 0.00287, P 5.2110339 ± 0.0000352 d, 85.1 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-520 c folded, Kepler](figures/Kepler-520_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-520 b, Kepler-520 c subtracted; 86,907 points over 1168.56 d, white noise 2729 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.96. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.21549 d | 25430 | 0.292 | 14.21 | 0 |  (0 transits with data) |
| 93.24093 d | 25200 | 0.292 | 14.06 | 0 |  (0 transits with data) |
| 70.17961 d | 25880 | 0.292 | 13.9 | 0 |  (0 transits with data) |
| 74.59163 d | 23870 | 0.322 | 13.52 | 0 |  (0 transits with data) |
| 27.75989 d | 6746 | 0.292 | 8.633 | 3 | candidate (odd/even depths differ by 8.0σ (15193 and 2201 ppm): an eclipsing binary at 55.5198 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-520 b, Kepler-520 c subtracted; 398,413 points over 1470.42 d, white noise 91.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 96.97124 d | 100.4 | 2.84 | 6.739 | 8 | candidate |
| 4.289824 d | 20.78 | 1.69 | 6.444 | 287 | candidate |
| 10.22043 d | 21.36 | 3.56 | 6.146 | 119 | alias (one transit deviates (epoch 62, 5.8σ; another planet's transit or a gap's edge?)) |
| 2.978712 d | 31.54 | 0.483 | 6.075 | 82 | alias |
| 26.28053 d | 25.69 | 5.59 | 5.968 | 50 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

