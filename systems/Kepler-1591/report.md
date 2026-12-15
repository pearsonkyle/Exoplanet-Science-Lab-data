# Kepler-1591

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 272491028 | 3 | 2 min | 55,395 | 2460340 to 2460559 |
| Kepler | kplr008573193 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1591 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 1.73) | — | — | — | — | — | — | — | not run |
| Kepler | 166 | folded (SNR 9.92) | — | 0.00907 +0.00057 −0.00060 | 87.20 +1.15 −0.69 | 0.568 +0.104 −0.222 | 11.49 +0.71 −0.64 | 4.497 +0.498 −0.295 | 82 +11 −11 | ok, 160 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.73; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 177 transits folded at one period: T0 2455696.03138 ± 0.00453, P 8.1850956 ± 0.000088 d, 76.7 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1591 b folded, Kepler](figures/Kepler-1591_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1591 b subtracted; 55,149 points over 219.426 d, white noise 19250 ppm; periods 0.5 to 49.67 d; the periodogram's noise floor is SNR 4.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.968379 d | 7915 | 0.562 | 5.309 | 14 | candidate |
| 6.133956 d | 6588 | 0.934 | 5.183 | 12 | residue |
| 2.033623 d | 1511 | 4.69 | 5.004 | 39 | alias |
| 2.282084 d | 4088 | 0.733 | 4.87 | 34 | candidate |
| 0.6645911 d | 2526 | 0.533 | 4.77 | 118 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1591 b subtracted; 64,552 points over 1459.45 d, white noise 257.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 19.80748 d | 329.1 | 0.337 | 7.727 | 0 |  (0 transits with data) |
| 6.09134 d | 81.43 | 0.933 | 5.688 | 0 |  (0 transits with data) |
| 9.903845 d | 79.05 | 1.59 | 5.677 | 133 | alias |
| 5.947866 d | 61.74 | 1.34 | 5.228 | 155 | candidate |
| 0.5080746 d | 30.41 | 0.471 | 5.218 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

