# Kepler-1416

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 268160061 | 4 | 2 min | 74,282 | 2460313 to 2460559 |
| Kepler | kplr008051946 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-1416 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 70 | not recovered (fold SNR 2.58) | — | — | — | — | — | — | — | not run |
| Kepler | 901 | folded (SNR 10.9) | — | 0.00647 +0.00029 −0.00029 | 87.11 +2.08 −2.61 | 0.196 +0.175 −0.140 | 3.86 +0.26 −0.19 | 2.894 +0.207 −0.183 | 42 +4 −4 | ok, 884 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.58; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 960 transits folded at one period: T0 2455693.79181 ± 0.00261, P 1.4951412 ± 0.00000927 d, 39.7 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1416 b folded, Kepler](figures/Kepler-1416_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1416 b subtracted; 73,955 points over 246.344 d, white noise 14010 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 4.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 23.20789 d | 4679 | 3.86 | 6.269 | 4 | candidate |
| 11.98384 d | 2349 | 5.5 | 5.388 | 8 | candidate |
| 1.033168 d | 2144 | 0.533 | 5.357 | 100 | candidate |
| 0.5165877 d | 2441 | 0.204 | 5.288 | 197 | candidate |
| 2.484897 d | 3724 | 0.353 | 4.902 | 42 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1416 b subtracted; 64,597 points over 1459.45 d, white noise 227.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.23. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 14.22599 d | 89.73 | 1.45 | 5.841 | 90 | candidate |
| 83.71118 d | 105.8 | 5.92 | 5.599 | 16 | residue (one transit deviates (epoch 2, 4.6σ; another planet's transit or a gap's edge?)) |
| 1.031164 d | 44.91 | 0.311 | 5.013 | 0 |  (0 transits with data) |
| 1.710961 d | 36.06 | 0.726 | 4.758 | 0 |  (0 transits with data) |
| 1.489734 d | 27.07 | 1.09 | 4.741 | 184 | residue |

![Periodogram, Kepler](figures/residual_kepler.svg)

