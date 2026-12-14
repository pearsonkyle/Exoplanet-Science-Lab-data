# Kepler-1238

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 169931288 | 1 | 2 min | 18,817 | 2460340 to 2460367 |
| Kepler | kplr005036705 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-1238 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 4.05) | — | — | — | — | — | — | — | not run |
| Kepler | 320 | folded (SNR 13.8) | — | 0.01090 +0.00061 −0.00051 | 86.75 +2.18 −2.87 | 0.430 +0.242 −0.276 | 7.55 +0.73 −1.29 | 3.842 +0.148 −0.152 | 119 +14 −11 | ok, 316 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.05; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 348 transits folded at one period: T0 2455694.41614 ± 0.00333, P 4.1479041 ± 0.0000328 d, 107 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1238 b folded, Kepler](figures/Kepler-1238_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1238 b subtracted; 18,728 points over 27.6585 d, white noise 24530 ppm; periods 0.5 to 13.829 d; the periodogram's noise floor is SNR 2.92. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5593317 d | 6419 | 0.367 | 4.895 | 45 | candidate |
| 2.748391 d | 9370 | 0.864 | 4.875 | 9 | alias |
| 1.597439 d | 6978 | 0.878 | 4.811 | 16 | candidate |
| 0.7710409 d | 7733 | 0.318 | 4.757 | 34 | candidate |
| 1.046579 d | 5380 | 0.886 | 4.752 | 25 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1238 b subtracted; 64,576 points over 1459.45 d, white noise 342.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.153503 d | 66.99 | 3.91 | 6.325 | 169 | candidate |
| 27.3682 d | 126.9 | 2.82 | 5.469 | 48 | candidate |
| 3.563378 d | 72.91 | 0.956 | 5.072 | 0 |  (0 transits with data) |
| 2.052846 d | 60.61 | 0.716 | 4.794 | 0 |  (0 transits with data) |
| 2.701022 d | 54.54 | 1.06 | 4.622 | 76 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

