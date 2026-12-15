# Kepler-1498

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164785771 | 2 | 2 min | 34,728 | 2460507 to 2460559 |
| Kepler | kplr008738775 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1498 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.81) | — | — | — | — | — | — | — | not run |
| Kepler | 27 | folded (SNR 7.32) | — | 0.01182 +0.00080 −0.00078 | 89.83 +0.12 −0.18 | 0.186 +0.195 −0.126 | 62.76 +3.71 −3.21 | 5.735 +0.357 −0.431 | 140 +20 −18 | ok, 27 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.81; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 31 transits folded at one period: T0 2455694.27169 ± 0.00933, P 48.0526717 ± 0.00106 d, 139 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1498 b folded, Kepler](figures/Kepler-1498_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1498 b subtracted; 34,559 points over 52.6507 d, white noise 19440 ppm; periods 0.5 to 26.325 d; the periodogram's noise floor is SNR 3.06. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.271676 d | 5680 | 0.497 | 5.664 | 37 | candidate |
| 7.627631 d | 10820 | 0.761 | 5.348 | 6 | candidate |
| 1.680277 d | 6340 | 0.424 | 5.09 | 28 | candidate |
| 0.9569921 d | 5284 | 0.325 | 5.077 | 52 | candidate |
| 2.593462 d | 3802 | 1.82 | 5.036 | 18 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1498 b subtracted; 64,572 points over 1459.45 d, white noise 317.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 19.92597 d | 118.9 | 2.28 | 5.687 | 66 | candidate |
| 23.91201 d | 177.9 | 1.11 | 5.559 | 14 | alias |
| 8.108852 d | 90.94 | 1.45 | 5.461 | 144 | candidate |
| 9.876179 d | 105.2 | 1.26 | 5.458 | 76 | candidate |
| 0.8387899 d | 53.56 | 0.398 | 5.326 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

