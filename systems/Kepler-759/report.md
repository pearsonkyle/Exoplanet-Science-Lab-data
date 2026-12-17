# Kepler-759

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 122298563 | 2 | 2 min | 34,478 | 2460480 to 2460559 |
| Kepler | kplr006037187 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-759 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.64) | — | — | — | — | — | — | — | not run |
| Kepler | 31 | folded (SNR 20.8) | — | 0.01786 +0.00060 −0.00061 | 89.48 +0.35 −0.29 | 0.462 +0.168 −0.294 | 50.88 +5.52 −6.39 | 5.663 +0.220 −0.118 | 319 +22 −21 | ok, 31 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.64; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 35 transits folded at one period: T0 2455686.52244 ± 0.00506, P 41.8060446 ± 0.000502 d, 301 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-759 b folded, Kepler](figures/Kepler-759_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-759 b subtracted; 34,287 points over 79.3179 d, white noise 24950 ppm; periods 0.5 to 32.713 d; the periodogram's noise floor is SNR 3.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.26833 d | 14600 | 0.785 | 5.674 | 5 | candidate |
| 14.4663 d | 13530 | 1.51 | 5.587 | 3 | candidate |
| 0.7133229 d | 4071 | 0.724 | 5.455 | 65 | candidate |
| 4.666893 d | 9272 | 0.78 | 5.292 | 11 | candidate |
| 4.249476 d | 9536 | 0.698 | 5.167 | 11 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-759 b subtracted; 64,560 points over 1459.45 d, white noise 245.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.022145 d | 99.52 | 0.475 | 5.796 | 0 |  (0 transits with data) |
| 12.07403 d | 96.6 | 1.16 | 5.709 | 40 | candidate |
| 21.54616 d | 117.4 | 1.41 | 5.416 | 49 | candidate |
| 37.74241 d | 110.4 | 2.27 | 5.322 | 38 | candidate |
| 3.023367 d | 52.63 | 0.802 | 5.184 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

