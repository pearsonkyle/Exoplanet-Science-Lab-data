# Kepler-1033

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164560648 | 1 | 2 min | 16,564 | 2460507 to 2460533 |
| Kepler | kplr008543100 | 16 | 29 min | 63,168 | 2455003 to 2456424 |

## Kepler-1033 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 3.74) | — | — | — | — | — | — | — | not run |
| Kepler | 170 | folded (SNR 26.9) | — | 0.02235 +0.00051 −0.00050 | 89.28 +0.51 −0.62 | 0.193 +0.153 −0.132 | 15.23 +0.51 −0.68 | 3.783 +0.105 −0.084 | 499 +23 −22 | ok, 167 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.74; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 187 transits folded at one period: T0 2455715.97052 ± 0.00324, P 7.5604980 ± 0.0000597 d, 503 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1033 b folded, Kepler](figures/Kepler-1033_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1033 b subtracted; 16,470 points over 26.5818 d, white noise 41730 ppm; periods 0.5 to 13.291 d; the periodogram's noise floor is SNR 2.89. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.7423132 d | 16040 | 0.299 | 5.7 | 32 | candidate |
| 1.727609 d | 18940 | 0.472 | 5.594 | 14 | candidate |
| 1.118096 d | 18980 | 0.313 | 5.45 | 20 | candidate |
| 2.227668 d | 31240 | 0.194 | 5.24 | 11 | candidate |
| 3.712785 d | 23540 | 0.564 | 4.982 | 6 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1033 b subtracted; 62,938 points over 1421.2 d, white noise 580.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 46.26508 d | 503.4 | 1.07 | 5.968 | 7 | candidate |
| 93.05812 d | 461.3 | 2.28 | 5.617 | 14 | candidate |
| 4.38871 d | 179.5 | 0.673 | 5.453 | 0 |  (0 transits with data) |
| 3.722445 d | 170.6 | 0.61 | 5.404 | 0 |  (0 transits with data) |
| 0.9081623 d | 108.1 | 0.326 | 5.044 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

