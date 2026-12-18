# Kepler-1342

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 272942844 | 2 | 2 min | 36,547 | 2460507 to 2460559 |
| Kepler | kplr007769819 | 14 | 29 min | 54,968 | 2455185 to 2456424 |

## Kepler-1342 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 21 | not recovered (fold SNR 1.75) | — | — | — | — | — | — | — | not run |
| Kepler | 517 | folded (SNR 20.7) | — | 0.01541 +0.00061 −0.00061 | 87.00 +1.33 −0.90 | 0.437 +0.108 −0.188 | 8.33 +0.37 −0.39 | 1.871 +0.089 −0.088 | 237 +19 −18 | ok, 512 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.75; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 552 transits folded at one period: T0 2455804.57628 ± 0.00156, P 2.2157130 ± 0.00000967 d, 237 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1342 b folded, Kepler](figures/Kepler-1342_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1342 b subtracted; 36,398 points over 52.654 d, white noise 55610 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.9605639 d | 16630 | 0.325 | 5.997 | 53 | candidate |
| 1.92116 d | 20460 | 0.357 | 5.439 | 26 | alias |
| 3.695239 d | 15870 | 0.938 | 5.159 | 15 | candidate |
| 4.217617 d | 15660 | 1.06 | 5.072 | 13 | candidate |
| 1.612865 d | 14390 | 0.454 | 4.77 | 32 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1342 b subtracted; 54,794 points over 1238.54 d, white noise 438.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.26. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 67.64772 d | 344.5 | 2.91 | 6.934 | 17 | candidate |
| 55.64932 d | 355.8 | 2.13 | 6.624 | 20 | candidate |
| 4.076684 d | 134.3 | 0.88 | 5.948 | 0 |  (0 transits with data) |
| 6.336108 d | 140.2 | 1.22 | 5.902 | 87 | candidate |
| 1.375739 d | 142.8 | 0.257 | 5.889 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

