# Kepler-1384

Built 2026-12-13 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 184418214 | 4 | 2 min | 72,535 | 2459420 to 2460367 |
| Kepler | kplr004483138 | 11 | 29 min | 41,989 | 2455185 to 2456424 |

## Kepler-1384 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 2.35) | — | — | — | — | — | — | — | not run |
| Kepler | 58 | folded (SNR 16.6) | — | 0.01859 +0.00065 −0.00074 | 89.59 +0.27 −0.31 | 0.234 +0.156 −0.154 | 32.14 +1.36 −1.59 | 3.586 +0.131 −0.129 | 345 +25 −27 | ok, 57 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.35; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 64 transits folded at one period: T0 2455808.14958 ± 0.00309, P 15.3624870 ± 0.000133 d, 350 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1384 b folded, Kepler](figures/Kepler-1384_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1384 b subtracted; 72,264 points over 947.444 d, white noise 45670 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 5.15. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.52312 d | 11830 | 0.357 | 5.927 | 64 | candidate |
| 6.699411 d | 15790 | 0.747 | 5.527 | 15 | candidate |
| 7.146879 d | 18070 | 0.492 | 5.318 | 16 | candidate |
| 7.942894 d | 15610 | 0.86 | 5.259 | 12 | candidate |
| 0.9501724 d | 4772 | 1.04 | 5.246 | 106 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1384 b subtracted; 41,853 points over 1238.54 d, white noise 379.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.29. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 11.00505 d | 137.9 | 2.36 | 6.164 | 79 | candidate |
| 7.068041 d | 115.2 | 2.03 | 5.811 | 117 | candidate |
| 14.13658 d | 218.3 | 1.18 | 5.784 | 19 | unstable |
| 8.440008 d | 180.9 | 0.87 | 5.531 | 0 |  (0 transits with data) |
| 10.29661 d | 106.3 | 2.93 | 5.526 | 86 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

