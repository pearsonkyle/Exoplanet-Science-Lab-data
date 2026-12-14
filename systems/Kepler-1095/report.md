# Kepler-1095

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 138096962 | 4 | 2 min | 72,733 | 2460313 to 2460559 |
| Kepler | kplr006047072 | 17 | 29 min | 64,798 | 2454965 to 2456424 |

## Kepler-1095 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 25 | not recovered (fold SNR 3.81) | — | — | — | — | — | — | — | not run |
| Kepler | 316 | folded (SNR 20.7) | — | 0.01209 +0.00070 −0.00065 | 87.29 +1.31 −1.12 | 0.583 +0.139 −0.244 | 12.21 +1.77 −1.47 | 2.164 +0.182 −0.086 | 146 +17 −15 | ok, 188 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.81; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 338 transits folded at one period: T0 2455692.21417 ± 0.00182, P 4.2710049 ± 0.0000184 d, 153 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1095 b folded, Kepler](figures/Kepler-1095_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1095 b subtracted; 72,387 points over 246.344 d, white noise 19430 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 4.27. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.776498 d | 6450 | 0.996 | 6.128 | 14 | candidate |
| 3.629072 d | 3709 | 1.12 | 5.28 | 29 | candidate |
| 1.868018 d | 4619 | 0.336 | 5.043 | 55 | candidate |
| 1.951092 d | 2984 | 0.775 | 4.753 | 51 | candidate |
| 1.198264 d | 2128 | 0.921 | 4.74 | 84 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1095 b subtracted; 64,599 points over 1459.45 d, white noise 237.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 18.23407 d | 85.67 | 2.22 | 5.74 | 71 | candidate |
| 6.394354 d | 64.44 | 1.24 | 5.457 | 101 | alias |
| 2.810981 d | 54.01 | 0.711 | 5.295 | 0 |  (0 transits with data) |
| 3.396683 d | 45.35 | 1.15 | 5.145 | 131 | candidate |
| 2.374519 d | 36.57 | 1.24 | 5.128 | 299 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

