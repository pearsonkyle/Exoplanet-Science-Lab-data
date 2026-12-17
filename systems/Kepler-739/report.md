# Kepler-739

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159225155 | 2 | 2 min | 31,103 | 2460480 to 2460559 |
| Kepler | kplr009766437 | 17 | 29 min | 64,791 | 2454965 to 2456424 |

## Kepler-739 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 3.58) | — | — | — | — | — | — | — | not run |
| Kepler | 110 | folded (SNR 57.3) | — | 0.03103 +0.00064 −0.00073 | 88.30 +0.32 −0.26 | 0.589 +0.056 −0.080 | 19.79 +1.20 −1.02 | 4.098 +0.053 −0.049 | 963 +40 −45 | ok, 109 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.58; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 117 transits folded at one period: T0 2455693.05149 ± 0.00339, P 12.5324615 ± 0.000101 d, 933 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-739 b folded, Kepler](figures/Kepler-739_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-739 b subtracted; 30,927 points over 79.3181 d, white noise 41060 ppm; periods 0.5 to 29.305 d; the periodogram's noise floor is SNR 3.06. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 18.96856 d | 12930 | 5.73 | 6.325 | 3 | alias (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 1, 2.9σ; another planet's transit or a gap's edge?)) |
| 1.252107 d | 9750 | 0.453 | 5.462 | 34 | candidate |
| 0.7693772 d | 10070 | 0.25 | 5.445 | 57 | candidate |
| 3.513139 d | 10070 | 1.17 | 5.191 | 12 | candidate |
| 2.318288 d | 6865 | 1.31 | 5.153 | 21 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-739 b subtracted; 64,553 points over 1459.45 d, white noise 417.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.15. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 9.61738 d | 210.7 | 0.677 | 6.007 | 0 |  (0 transits with data) |
| 3.347279 d | 133.6 | 0.491 | 5.611 | 0 |  (0 transits with data) |
| 40.96215 d | 222.9 | 2.09 | 5.576 | 33 | candidate |
| 6.102733 d | 170.5 | 0.544 | 5.542 | 0 |  (0 transits with data) |
| 6.393262 d | 122.4 | 1.04 | 5.407 | 23 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

