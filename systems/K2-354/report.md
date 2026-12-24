# K2-354

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 468989066 | 8 | 30 min, 2 min, 3 min | 91,915 | 2458492 to 2461063 |
| K2 | ktwo211314705 | 1 | 29 min | 3,211 | 2457140 to 2457214 |

## K2-354 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 42 | not recovered (fold SNR 6) | — | — | — | — | — | — | — | not run |
| K2 | 19 | folded (SNR 9.92) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 6; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 20 transits folded at one period: T0 2457178.16301 ± 0.00133, P 3.7925967 ± 0.000235 d, 1660 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-354 b subtracted; 91,561 points over 2571.28 d, white noise 8199 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 19.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 90.21406 d | 41520 | 4.08 | 30.56 | 1 | alias (1 transit with data) |
| 46.09588 d | 18060 | 3.22 | 22.66 | 2 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 55, 14.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 19.3σ; odd/even depths differ by 20.4σ (38175 and 4207 ppm): an eclipsing binary at 92.1918 d?) |
| 56.31623 d | 18420 | 3.22 | 22.6 | 2 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 45, 14.0σ; another planet's transit or a gap's edge?)) |
| 78.54849 d | 18620 | 2.71 | 21.79 | 2 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 32, 14.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 19.0σ; odd/even depths differ by 19.3σ (4589 and 38412 ppm): an eclipsing binary at 157.0970 d?) |
| 99.63048 d | 19660 | 2.71 | 21.76 | 2 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 25, 13.5σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-354 b subtracted; 3,056 points over 74.576 d, white noise 578.8 ppm; periods 0.5 to 37.288 d; the periodogram's noise floor is SNR 4.29. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 29.26706 d | 7867 | 2.32 | 11.85 | 1 |  (1 transit with data) |
| 28.83895 d | 8026 | 1.94 | 11.58 | 1 |  (1 transit with data) |
| 33.23569 d | 7372 | 2.87 | 11.42 | 1 |  (1 transit with data) |
| 20.9752 d | 6821 | 2.76 | 11.16 | 1 |  (1 transit with data) |
| 31.16954 d | 4629 | 2.36 | 10.77 | 3 | alias (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 2, -6.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.3σ; odd/even depths differ by 6.6σ (7850 and 2251 ppm): an eclipsing binary at 62.3391 d?) |

![Periodogram, K2](figures/residual_k2.svg)
