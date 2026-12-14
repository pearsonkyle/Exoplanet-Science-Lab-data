# Kepler-1211

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120578889 | 2 | 2 min | 32,658 | 2460480 to 2460533 |
| Kepler | kplr005602588 | 12 | 29 min | 48,549 | 2455003 to 2456391 |

## Kepler-1211 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 2.85) | — | — | — | — | — | — | — | not run |
| Kepler | 93 | folded (SNR 16.9) | — | 0.02065 +0.00069 −0.00065 | 89.39 +0.41 −0.56 | 0.215 +0.172 −0.143 | 19.94 +0.87 −1.07 | 4.168 +0.156 −0.133 | 427 +29 −26 | ok, 92 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.85; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 102 transits folded at one period: T0 2455700.08393 ± 0.00345, P 11.0180291 ± 0.0000949 d, 422 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1211 b folded, Kepler](figures/Kepler-1211_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1211 b subtracted; 32,427 points over 53.2487 d, white noise 56920 ppm; periods 0.5 to 26.624 d; the periodogram's noise floor is SNR 3.52. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.885309 d | 19400 | 1.35 | 5.854 | 10 | candidate |
| 2.798021 d | 21140 | 0.814 | 5.842 | 14 | candidate |
| 2.931121 d | 22460 | 0.571 | 5.727 | 16 | alias |
| 3.274168 d | 21740 | 0.698 | 5.688 | 15 | candidate |
| 5.841194 d | 14990 | 2.18 | 5.651 | 10 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1211 b subtracted; 48,401 points over 1388.15 d, white noise 590.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.31. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.157095 d | 107.9 | 2.76 | 6.676 | 314 | candidate |
| 7.227812 d | 117.5 | 4.08 | 5.765 | 135 | candidate |
| 6.314181 d | 132.1 | 2.31 | 5.381 | 161 | alias |
| 3.613951 d | 77.84 | 3.85 | 5.292 | 274 | candidate |
| 1.578552 d | 63.93 | 2.19 | 5.008 | 633 | alias (odd/even depths differ by 4.0σ; odd/even depths differ by 4.1σ (13 and 118 ppm): an eclipsing binary at 3.1571 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

