# Kepler-1497

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 272275278 | 2 | 2 min | 34,739 | 2460507 to 2460559 |
| Kepler | kplr009230021 | 14 | 29 min | 54,965 | 2455185 to 2456424 |

## Kepler-1497 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 3.35) | — | — | — | — | — | — | — | not run |
| Kepler | 131 | folded (SNR 13.6) | — | 0.01485 +0.00061 −0.00055 | 89.27 +0.49 −0.65 | 0.211 +0.172 −0.142 | 16.34 +0.84 −0.89 | 4.012 +0.174 −0.164 | 220 +19 −16 | ok, 130 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.35; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 141 transits folded at one period: T0 2455807.65157 ± 0.00344, P 8.7417945 ± 0.000084 d, 212 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1497 b folded, Kepler](figures/Kepler-1497_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1497 b subtracted; 34,561 points over 52.6541 d, white noise 30530 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 2.91. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.831032 d | 10420 | 0.745 | 4.986 | 14 | candidate |
| 4.290091 d | 13760 | 0.557 | 4.893 | 10 | candidate |
| 0.8512284 d | 4734 | 0.806 | 4.782 | 57 | candidate |
| 1.566657 d | 6155 | 0.868 | 4.729 | 30 | alias |
| 1.617821 d | 6868 | 0.687 | 4.693 | 30 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1497 b subtracted; 54,784 points over 1238.54 d, white noise 424.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 15.82788 d | 224.9 | 2.39 | 8.395 | 74 | threshold |
| 31.65862 d | 210.1 | 3.26 | 6.407 | 36 | alias |
| 22.95958 d | 220.5 | 1.95 | 6.081 | 47 | candidate |
| 5.276222 d | 78.98 | 3.31 | 5.937 | 216 | alias |
| 44.43389 d | 164.7 | 6.19 | 5.916 | 26 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

