# Kepler-1666

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 273685548 | 2 | 2 min | 32,504 | 2460507 to 2460559 |
| Kepler | kplr009605514 | 14 | 29 min, 59 s | 85,664 | 2454965 to 2456424 |

## Kepler-1666 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 3.36) | — | — | — | — | — | — | — | not run |
| Kepler | 40 | folded (SNR 20.4) | — | 0.01966 +0.00059 −0.00056 | 89.38 +0.33 −0.26 | 0.354 +0.125 −0.177 | 32.79 +1.63 −1.88 | 5.745 +0.137 −0.118 | 387 +23 −22 | ok, 39 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.36; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 45 transits folded at one period: T0 2455693.90764 ± 0.00494, P 25.8478179 ± 0.000303 d, 383 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1666 b folded, Kepler](figures/Kepler-1666_b_kepler_fold.svg)

## Kepler-1666 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 3.34) | — | — | — | — | — | — | — | not run |
| Kepler | 23 | folded (SNR 21.4) | — | 0.02228 +0.00057 −0.00062 | 89.60 +0.25 −0.21 | 0.313 +0.136 −0.188 | 44.44 +1.87 −2.53 | 6.812 +0.100 −0.093 | 496 +26 −27 | ok, 23 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.34; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 30 transits folded at one period: T0 2455712.24591 ± 0.00605, P 40.7157060 ± 0.000585 d, 463 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1666 c folded, Kepler](figures/Kepler-1666_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1666 b, Kepler-1666 c subtracted; 32,329 points over 52.6542 d, white noise 37300 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 2.97. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 16.16027 d | 33230 | 0.555 | 6.322 | 2 | alias (single event: one transit carries 76% of the SNR²) |
| 5.714142 d | 15670 | 0.608 | 5.823 | 9 | candidate (single event: one transit carries 64% of the SNR²) |
| 13.40007 d | 12420 | 2.31 | 5.627 | 4 | candidate |
| 4.904175 d | 14490 | 0.615 | 5.607 | 9 | candidate (single event: one transit carries 63% of the SNR²) |
| 11.94698 d | 12480 | 1.36 | 5.316 | 5 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1666 b, Kepler-1666 c subtracted; 85,302 points over 1459.46 d, white noise 348.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.34. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 66.79002 d | 302.8 | 3.94 | 8.437 | 16 | alias |
| 31.83454 d | 219.1 | 1.67 | 5.788 | 32 | alias |
| 86.83689 d | 204.4 | 2.76 | 4.412 | 13 | alias |
| 32.77219 d | 146.8 | 1.91 | 4.211 | 33 | alias |
| 32.29108 d | 117.5 | 3.36 | 4.203 | 30 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

