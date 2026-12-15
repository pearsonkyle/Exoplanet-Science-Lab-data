# Kepler-1459

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 123448077 | 5 | 2 min | 81,878 | 2460313 to 2460559 |
| Kepler | kplr009447166 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1459 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 4.02) | — | — | — | — | — | — | — | not run |
| Kepler | 20 | folded (SNR 9.19) | — | 0.01455 +0.00096 −0.00098 | 89.61 +0.12 −0.07 | 0.541 +0.089 −0.152 | 79.28 +2.96 −2.82 | 5.174 +0.440 −0.287 | 212 +29 −28 | ok, 20 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.02; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 23 transits folded at one period: T0 2455690.57601 ± 0.00576, P 62.8708943 ± 0.00086 d, 205 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1459 b folded, Kepler](figures/Kepler-1459_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1459 b subtracted; 81,405 points over 246.346 d, white noise 10850 ppm; periods 0.5 to 87.521 d; the periodogram's noise floor is SNR 4.28. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.208035 d | 2098 | 0.46 | 5.647 | 94 | candidate |
| 52.35154 d | 6371 | 1.74 | 5.634 | 3 | candidate (single event: one transit carries 52% of the SNR²) |
| 3.08491 d | 2526 | 0.836 | 5.609 | 35 | candidate |
| 2.872061 d | 1265 | 2.66 | 5.588 | 42 | candidate |
| 13.21149 d | 5489 | 0.862 | 5.561 | 7 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1459 b subtracted; 64,543 points over 1459.45 d, white noise 282.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.15. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 60.34739 d | 196.3 | 2.08 | 6.094 | 23 | unstable |
| 15.69665 d | 136.5 | 1.08 | 5.859 | 16 | alias |
| 1.423857 d | 90.97 | 0.22 | 5.829 | 0 |  (0 transits with data) |
| 10.34375 d | 129.2 | 0.733 | 5.722 | 0 |  (0 transits with data) |
| 54.15681 d | 239.4 | 1.09 | 5.65 | 4 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

