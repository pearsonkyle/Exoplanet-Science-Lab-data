# Kepler-1949

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 270611599 | 2 | 2 min | 36,307 | 2460507 to 2460559 |
| Kepler | kplr007450747 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1949 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 24 | not recovered (fold SNR 2.66) | — | — | — | — | — | — | — | not run |
| Kepler | 607 | folded (SNR 9.77) | — | 0.00942 +0.00051 −0.00049 | 77.13 +1.93 −1.96 | 0.783 +0.046 −0.060 | 3.52 +0.30 −0.28 | 3.164 +0.154 −0.146 | 89 +10 −9 | ok, 586 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.66; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 652 transits folded at one period: T0 2455693.36686 ± 0.00341, P 2.2082712 ± 0.0000179 d, 65.7 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1949 b folded, Kepler](figures/Kepler-1949_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1949 b subtracted; 36,147 points over 52.6538 d, white noise 30680 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 2.89. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.513392 d | 7588 | 0.528 | 4.981 | 33 | candidate |
| 1.003114 d | 8569 | 0.29 | 4.973 | 47 | candidate |
| 2.006053 d | 8453 | 0.6 | 4.941 | 23 | candidate |
| 3.621504 d | 8504 | 1.04 | 4.914 | 13 | candidate |
| 6.669476 d | 8332 | 1.78 | 4.836 | 8 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1949 b subtracted; 64,576 points over 1459.45 d, white noise 372.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.03. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 9.817913 d | 112.6 | 1.45 | 5.347 | 124 | candidate |
| 7.561284 d | 91.48 | 1.63 | 5.205 | 168 | candidate |
| 1.917437 d | 64.42 | 0.776 | 5.088 | 0 |  (0 transits with data) |
| 0.7639177 d | 60.5 | 0.332 | 4.946 | 0 |  (0 transits with data) |
| 1.619006 d | 52.13 | 0.865 | 4.717 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

