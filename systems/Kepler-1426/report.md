# Kepler-1426

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 26656435 | 2 | 2 min | 33,416 | 2460507 to 2460559 |
| Kepler | kplr011508644 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1426 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 2.94) | — | — | — | — | — | — | — | not run |
| Kepler | 92 | folded (SNR 10) | — | 0.01259 +0.00063 −0.00063 | 89.29 +0.48 −0.65 | 0.289 +0.216 −0.187 | 23.01 +1.57 −2.06 | 4.528 +0.219 −0.192 | 158 +16 −15 | ok, 91 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.94; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 103 transits folded at one period: T0 2455693.47251 ± 0.00432, P 14.2564157 ± 0.000146 d, 146 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1426 b folded, Kepler](figures/Kepler-1426_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1426 b subtracted; 33,253 points over 52.654 d, white noise 27500 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.02. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.140938 d | 8263 | 1.7 | 5.886 | 9 | candidate |
| 10.28035 d | 9588 | 1.87 | 5.319 | 5 | alias |
| 4.609325 d | 11310 | 0.536 | 5.063 | 11 | candidate |
| 1.189564 d | 5962 | 0.489 | 4.917 | 41 | candidate |
| 2.381353 d | 7829 | 0.614 | 4.904 | 19 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1426 b subtracted; 64,564 points over 1459.45 d, white noise 354.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 11.8488 d | 147.3 | 0.966 | 5.452 | 0 |  (0 transits with data) |
| 6.757823 d | 76.13 | 2.05 | 5.404 | 195 | candidate |
| 4.068198 d | 92.81 | 0.734 | 5.137 | 0 |  (0 transits with data) |
| 1.176454 d | 56.37 | 0.574 | 5.097 | 0 |  (0 transits with data) |
| 2.034107 d | 64.7 | 0.748 | 5.073 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

