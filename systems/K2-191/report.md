# K2-191

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 335102224 | 1 | 2 min | 10,340 | 2460775 to 2460799 |
| K2 | ktwo212496592 | 2 | 29 min | 6,255 | 2457217 to 2458247 |

## K2-191 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 2.65) | — | — | — | — | — | — | — | not run |
| K2 | 49 | folded (SNR 15.5) | — | 0.01432 +0.00140 −0.00149 | 88.97 +0.71 −1.25 | 0.168 +0.213 −0.116 | 9.48 +0.38 −0.33 | 2.287 +0.101 −0.173 | 205 +42 −41 | ok, 7 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.65; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 52 transits folded at one period: T0 2457731.25169 ± 0.00147, P 2.8585992 ± 0.0000142 d, 287 ppm in the fold.

**Timing:** no transit could be timed one by one.

![K2-191 b folded, K2](figures/K2-191_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-191 b subtracted; 10,249 points over 23.69 d, white noise 4222 ppm; periods 0.5 to 9.3281 d; the periodogram's noise floor is SNR 3.64. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.412423 d | 2427 | 1.41 | 6.637 | 4 | candidate (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 5, 4.6σ; another planet's transit or a gap's edge?)) |
| 2.206609 d | 2908 | 0.559 | 6.108 | 6 | candidate (single event: one transit carries 71% of the SNR²) |
| 0.9791062 d | 1817 | 0.525 | 5.75 | 15 | candidate (single event: one transit carries 59% of the SNR²) |
| 0.8505099 d | 2173 | 0.29 | 5.658 | 18 | candidate |
| 2.606226 d | 1158 | 2.37 | 5.442 | 7 | candidate (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 9, 6.7σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-191 b subtracted; 6,090 points over 1029.02 d, white noise 155.7 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 7.09. Listed: 57.58052 d (1102 ppm, SNR 13.15, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 87.60093 d | 2437 | 2.86 | 23.49 | 1 | alias (1 transit with data) |
| 74.12387 d | 2440 | 2.86 | 23.48 | 1 | alias (1 transit with data) |
| 64.24069 d | 2442 | 2.86 | 23.46 | 1 | alias (1 transit with data) |
| 96.36103 d | 2445 | 2.86 | 23.33 | 1 | untested (1 transit with data) |
| 80.30086 d | 2445 | 2.86 | 23.33 | 1 | alias (1 transit with data) |

![Periodogram, K2](figures/residual_k2.svg)

