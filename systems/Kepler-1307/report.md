# Kepler-1307

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 63453366 | 1 | 2 min | 16,952 | 2460507 to 2460533 |
| Kepler | kplr009893318 | 9 | 29 min | 31,075 | 2454965 to 2456424 |

## Kepler-1307 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.72) | — | — | — | — | — | — | — | not run |
| Kepler | 36 | folded (SNR 13.5) | — | 0.02002 +0.00080 −0.00076 | 89.74 +0.18 −0.24 | 0.159 +0.144 −0.113 | 35.01 +1.39 −1.24 | 3.932 +0.131 −0.157 | 401 +33 −30 | ok, 36 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.72; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 40 transits folded at one period: T0 2455698.88792 ± 0.00347, P 18.0161346 ± 0.000148 d, 379 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1307 b folded, Kepler](figures/Kepler-1307_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1307 b subtracted; 16,853 points over 26.5848 d, white noise 33980 ppm; periods 0.5 to 13.292 d; the periodogram's noise floor is SNR 2.83. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.948756 d | 17950 | 0.358 | 5.253 | 11 | candidate |
| 3.995227 d | 23190 | 0.455 | 5.168 | 5 | candidate |
| 5.751771 d | 19810 | 0.722 | 4.971 | 4 | candidate |
| 0.6495399 d | 11730 | 0.251 | 4.963 | 33 | alias |
| 1.822044 d | 12810 | 0.461 | 4.6 | 13 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1307 b subtracted; 30,966 points over 1459.45 d, white noise 423.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.23. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.182705 d | 121.7 | 0.39 | 5.302 | 0 |  (0 transits with data) |
| 11.80494 d | 253.6 | 0.858 | 5.183 | 0 |  (0 transits with data) |
| 99.99459 d | 408.8 | 2.89 | 4.925 | 6 | candidate |
| 1.12632 d | 76.32 | 0.767 | 4.74 | 0 |  (0 transits with data) |
| 0.5257907 d | 57.15 | 0.577 | 4.525 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

