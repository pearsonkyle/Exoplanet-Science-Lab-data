# Kepler-801

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158171839 | 2 | 2 min | 34,705 | 2460507 to 2460559 |
| Kepler | kplr008547140 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-801 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 3.72) | — | — | — | — | — | — | — | not run |
| Kepler | 118 | folded (SNR 47.1) | — | 0.02580 +0.00031 −0.00032 | 89.89 +0.08 −0.12 | 0.046 +0.049 −0.033 | 23.59 +0.18 −0.21 | 3.787 +0.031 −0.028 | 666 +16 −16 | ok, 117 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.72; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 128 transits folded at one period: T0 2455690.08299 ± 0.00337, P 11.4192835 ± 0.0000913 d, 688 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-801 b folded, Kepler](figures/Kepler-801_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-801 b subtracted; 34,536 points over 52.6507 d, white noise 19710 ppm; periods 0.5 to 26.325 d; the periodogram's noise floor is SNR 3.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.929749 d | 8537 | 0.508 | 5.79 | 17 | candidate |
| 0.6416159 d | 5964 | 0.219 | 5.631 | 76 | candidate |
| 8.352925 d | 14130 | 0.571 | 5.506 | 5 | alias |
| 3.160125 d | 8684 | 0.443 | 5.205 | 15 | candidate |
| 0.8010827 d | 4351 | 0.442 | 5.165 | 59 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-801 b subtracted; 64,600 points over 1459.45 d, white noise 376.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.32. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 87.60319 d | 363.9 | 2.11 | 6.488 | 15 | candidate |
| 86.05666 d | 283.6 | 2.66 | 6.202 | 16 | candidate (single event: one transit carries 52% of the SNR²) |
| 9.025805 d | 140.9 | 1.12 | 5.874 | 46 | alias |
| 3.831976 d | 104.8 | 0.73 | 5.391 | 0 |  (0 transits with data) |
| 5.433122 d | 81.01 | 1.67 | 5.334 | 241 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

