# Kepler-392

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158796434 | 9 | 30 min, 2 min, 10 min | 128,134 | 2458683 to 2460506 |
| Kepler | kplr007673841 | 18 | 29 min | 65,262 | 2454954 to 2456424 |

## Kepler-392 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 44 | not recovered (fold SNR 2.57) | — | — | — | — | — | — | — | not run |
| Kepler | 248 | folded (SNR 14.8) | — | 0.00744 +0.00030 −0.00030 | 88.29 +1.01 −0.79 | 0.324 +0.133 −0.192 | 10.73 +0.38 −0.36 | 3.621 +0.136 −0.181 | 55 +5 −4 | ok, 245 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.57; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 273 transits folded at one period: T0 2455690.46493 ± 0.00309, P 5.3418247 ± 0.0000389 d, 53.2 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-392 b folded, Kepler](figures/Kepler-392_b_kepler_fold.svg)

## Kepler-392 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 23 | not recovered (fold SNR 2.37) | — | — | — | — | — | — | — | not run |
| Kepler | 130 | folded (SNR 10.3) | — | 0.00959 +0.00060 −0.00058 | 87.04 +0.18 −0.15 | 0.858 +0.024 −0.029 | 16.68 +0.62 −0.65 | 2.552 +0.171 −0.183 | 92 +12 −11 | ok, 80 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.37; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 140 transits folded at one period: T0 2455687.35306 ± 0.00235, P 10.4232145 ± 0.0000577 d, 62.8 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-392 c folded, Kepler](figures/Kepler-392_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-392 b, Kepler-392 c subtracted; 127,624 points over 1822.93 d, white noise 6530 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.62. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.40533 d | 2357 | 7.05 | 6.966 | 3 | alias (single event: one transit carries 55% of the SNR²) |
| 88.90646 d | 2783 | 5.48 | 6.563 | 2 | candidate (single event: one transit carries 57% of the SNR²) |
| 92.47022 d | 5062 | 2.57 | 6.507 | 2 | candidate (single event: one transit carries 51% of the SNR²) |
| 69.1169 d | 3387 | 2.17 | 6.436 | 4 | candidate |
| 64.3955 d | 4274 | 1.84 | 6.282 | 3 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-392 b, Kepler-392 c subtracted; 65,030 points over 1470.42 d, white noise 133.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.878397 d | 33.08 | 4.32 | 8.558 | 175 | threshold |
| 15.75705 d | 36.26 | 3.89 | 6.244 | 86 | alias |
| 3.181758 d | 17.6 | 2.95 | 5.903 | 428 | candidate |
| 3.939271 d | 20.29 | 2.63 | 5.761 | 342 | alias (odd/even depths differ by 5.9σ; odd/even depths differ by 5.9σ (-1 and 41 ppm): an eclipsing binary at 7.8785 d?) |
| 2.626187 d | 16.24 | 2.55 | 5.548 | 510 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

