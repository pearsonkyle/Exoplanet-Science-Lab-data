# K2-349

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 347812320 | 1 | 2 min | 10,157 | 2460775 to 2460799 |
| K2 | ktwo212420823 | 1 | 29 min | 3,237 | 2457218 to 2457296 |

## K2-349 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.22) | — | — | — | — | — | — | — | not run |
| K2 | 8 | folded (SNR 8.47) | — | 0.03528 +0.00112 −0.00057 | 89.57 +0.30 −0.38 | 0.222 +0.192 −0.152 | 29.35 +1.43 −1.36 | 2.342 +0.139 −0.145 | 1245 +80 −40 | ok, 5 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.22; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 9 transits folded at one period: T0 2457255.27307 ± 0.00374, P 9.0377921 ± 0.0015 d, 806 ppm in the fold.

K2 fit: rprs sits at the edge of its prior.

**Timing:** no transit could be timed one by one.

![K2-349 b folded, K2](figures/K2-349_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-349 b subtracted; 10,067 points over 23.4275 d, white noise 10420 ppm; periods 0.5 to 9.4175 d; the periodogram's noise floor is SNR 3.26. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.491577 d | 8593 | 0.347 | 5.891 | 6 | candidate (single event: one transit carries 56% of the SNR²) |
| 4.976498 d | 6500 | 0.861 | 5.664 | 4 | alias (single event: one transit carries 66% of the SNR²; one transit deviates (epoch 4, 2.9σ; another planet's transit or a gap's edge?)) |
| 2.044461 d | 7077 | 0.347 | 5.589 | 8 | candidate (single event: one transit carries 50% of the SNR²) |
| 5.617204 d | 7352 | 0.826 | 5.554 | 4 | candidate (single event: one transit carries 76% of the SNR²) |
| 3.131478 d | 4608 | 1.26 | 5.421 | 5 | candidate (single event: one transit carries 52% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-349 b subtracted; 3,116 points over 78.2947 d, white noise 330.7 ppm; periods 0.5 to 39.147 d; the periodogram's noise floor is SNR 7.31. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 36.42829 d | 6767 | 4.73 | 30.09 | 1 | residue (1 transit with data) |
| 37.31591 d | 6991 | 2.88 | 29.87 | 1 | residue (1 transit with data) |
| 33.02228 d | 6513 | 2.9 | 29.77 | 1 | residue (1 transit with data) |
| 27.75074 d | 7492 | 1.95 | 29.23 | 1 | residue (1 transit with data) |
| 31.43288 d | 7564 | 2.41 | 29.22 | 1 | residue (1 transit with data) |

![Periodogram, K2](figures/residual_k2.svg)

