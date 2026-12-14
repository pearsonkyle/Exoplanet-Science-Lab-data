# Kepler-1291

Built 2026-12-13 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 122063936 | 2 | 2 min | 33,781 | 2460480 to 2460533 |
| Kepler | kplr004915638 | 16 | 29 min | 63,170 | 2455003 to 2456424 |

## Kepler-1291 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 2.52) | — | — | — | — | — | — | — | not run |
| Kepler | 155 | folded (SNR 11.8) | — | 0.01567 +0.00070 −0.00068 | 89.50 +0.35 −0.45 | 0.187 +0.159 −0.130 | 21.10 +0.77 −0.78 | 3.089 +0.106 −0.112 | 246 +22 −21 | ok, 152 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.52; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 164 transits folded at one period: T0 2455714.79950 ± 0.00282, P 8.6304514 ± 0.0000594 d, 236 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1291 b folded, Kepler](figures/Kepler-1291_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1291 b subtracted; 33,575 points over 53.249 d, white noise 54030 ppm; periods 0.5 to 26.624 d; the periodogram's noise floor is SNR 3.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.890799 d | 23730 | 0.459 | 5.661 | 17 | alias |
| 0.5781257 d | 10400 | 0.428 | 5.299 | 82 | candidate |
| 5.26354 d | 24080 | 0.673 | 4.814 | 8 | candidate |
| 0.5926895 d | 16200 | 0.152 | 4.792 | 78 | candidate |
| 2.632859 d | 13270 | 1.06 | 4.697 | 16 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1291 b subtracted; 62,972 points over 1421.19 d, white noise 564 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 36.52417 d | 293.1 | 2.55 | 6.164 | 33 | candidate |
| 4.462795 d | 219.5 | 0.497 | 5.83 | 0 |  (0 transits with data) |
| 4.57986 d | 246.4 | 0.38 | 5.787 | 0 |  (0 transits with data) |
| 2.39936 d | 131 | 0.56 | 5.17 | 0 |  (0 transits with data) |
| 1.698313 d | 113.3 | 0.532 | 5.147 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

