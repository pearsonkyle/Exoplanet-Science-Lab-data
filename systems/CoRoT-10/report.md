# CoRoT-10

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 405010127 | 2 | 2 min | 24,253 | 2459770 to 2460533 |

## CoRoT-10 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | 2 | 5.98 | 0.24027 +0.08691 −0.07805 | 87.87 +0.27 −0.23 | 1.024 +0.104 −0.121 | 25.60 +1.10 −1.05 | 3.588 +0.176 −0.196 | 57732 +49316 −31414 | ok, 2 windows |

TESS fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**Timing:** 2 times: too few for a line.

**Transits and velocities in one fit** (35 velocities: HARPS03 · DRS 3.3.6, 32; HARPS15 EGGS · DRS 3.3.6, 3; left out as too coarse for this planet: Gaia RVS): K 239.90 +38.50 −35.70 m/s, mass 2.1770 +0.3260 −0.3120 M Jup (692.0 M⊕), e 0.532 +0.079 −0.097, ω 207.6 +24.4 −17.5°. The catalogue: K 301 m/s, 2.75 M Jup, e 0.53.

![CoRoT-10 b folded, TESS](figures/CoRoT-10_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** CoRoT-10 b subtracted; 24,084 points over 763.235 d, white noise 18200 ppm; periods 0.5 to 25.507 d; the periodogram's noise floor is SNR 4.26. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.9165159 d | 3266 | 1.46 | 6.051 | 37 | candidate |
| 2.563778 d | 5635 | 1.37 | 6.044 | 13 | candidate |
| 1.28406 d | 3245 | 1.84 | 5.881 | 27 | candidate |
| 3.117774 d | 7207 | 1 | 5.842 | 11 | candidate |
| 0.8856817 d | 5433 | 0.504 | 5.784 | 37 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

