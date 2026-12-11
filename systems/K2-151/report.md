# K2-151

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 376936928 | 3 | 2 min | 41,180 | 2459448 to 2460233 |
| K2 | ktwo220621087 | 1 | 29 min | 3,238 | 2457392 to 2457471 |

## K2-151 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 16 | not recovered (fold SNR 4.57) | — | — | — | — | — | — | — | not run |
| K2 | 16 | 16 | 5.05 | 0.02865 +0.00073 −0.00079 | 88.78 +0.43 −0.30 | 0.382 +0.087 −0.132 | 17.89 +0.44 −0.41 | 1.564 +0.053 −0.050 | 821 +42 −44 | ok, 16 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.57; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 16 times over 0.2 yr; T0 2457429.756753 ± 0.000865, P 3.83570594 ± 1.4e-4 d; χ²ᵣ 1.215, scatter 6.533 min (median error 5.05 min). No flag.

No period stands out in the O − C.

![O − C of K2-151 b](figures/K2-151_b_oc.svg)

![K2-151 b folded, K2](figures/K2-151_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-151 b subtracted; 41,011 points over 784.959 d, white noise 9428 ppm; periods 0.5 to 39.336 d; the periodogram's noise floor is SNR 13.1. Listed: 26.69071 d (81940 ppm, SNR 42.21, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 26.23117 d | 119900 | 3.51 | 48.75 | 1 | alias (1 transit with data) |
| 38.65646 d | 118900 | 3.51 | 48.74 | 1 | alias (1 transit with data; odd/even depths differ by 34.6σ (122290 and 10635 ppm): an eclipsing binary at 77.3129 d?; odd/even transits offset by 110.0 min (8.4σ): an eccentric eclipsing binary at 77.3129 d?) |
| 25.58428 d | 118800 | 3.51 | 48.74 | 1 | alias (1 transit with data) |
| 25.32665 d | 118000 | 3.51 | 48.73 | 1 | alias (1 transit with data; odd/even depths differ by 34.7σ (122468 and 10626 ppm): an eclipsing binary at 50.6533 d?; odd/even transits offset by 109.7 min (8.6σ): an eccentric eclipsing binary at 50.6533 d?) |
| 37.70243 d | 117000 | 2.95 | 48.54 | 1 | alias (1 transit with data; odd/even depths differ by 30.2σ (118230 and 7664 ppm): an eclipsing binary at 75.4049 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-151 b subtracted; 3,117 points over 78.2741 d, white noise 156.6 ppm; periods 0.5 to 39.137 d; the periodogram's noise floor is SNR 4.07. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 27.26508 d | 1654 | 1.24 | 12.64 | 1 |  (1 transit with data) |
| 25.86173 d | 1538 | 1.71 | 12.57 | 1 |  (1 transit with data) |
| 32.48212 d | 1649 | 1.44 | 12.39 | 1 |  (1 transit with data) |
| 25.36748 d | 1570 | 1.44 | 12.33 | 1 |  (1 transit with data) |
| 27.60249 d | 1328 | 1.91 | 12.05 | 1 |  (1 transit with data) |

![Periodogram, K2](figures/residual_k2.svg)

