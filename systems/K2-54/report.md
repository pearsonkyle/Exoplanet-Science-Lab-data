# K2-54

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 12822545 | 5 | 2 min, 3 min | 68,233 | 2458354 to 2460933 |
| K2 | ktwo205916793 | 1 | 29 min | 3,022 | 2456977 to 2457046 |

## K2-54 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 3.05) | — | — | — | — | — | — | — | not run |
| K2 | 7 | not recovered (fold SNR 5.44) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.05; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.44; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-54 b subtracted; 67,872 points over 2579.21 d, white noise 7935 ppm; periods 0.5 to 81.878 d; the periodogram's noise floor is SNR 38.8. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 40.27008 d | 95950 | 3.14 | 74.72 | 1 |  (1 transit with data) |
| 75.69072 d | 36240 | 3.19 | 48.85 | 2 | untested (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 24, 46.3σ; another planet's transit or a gap's edge?)) |
| 67.28064 d | 36240 | 3.19 | 48.85 | 2 | untested (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 27, 46.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 56.9σ; odd/even depths differ by 56.9σ (95127 and 5946 ppm): an eclipsing binary at 134.5613 d?) |
| 76.9967 d | 37930 | 2.94 | 47.33 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 23, 45.8σ; another planet's transit or a gap's edge?)) |
| 68.44151 d | 37930 | 2.94 | 47.33 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 26, 45.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 57.4σ; odd/even depths differ by 57.4σ (3226 and 98929 ppm): an eclipsing binary at 136.8830 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-54 b subtracted; 2,916 points over 68.8754 d, white noise 582.2 ppm; periods 0.5 to 34.438 d; the periodogram's noise floor is SNR 5.87. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 27.79704 d | 17310 | 1.7 | 22.9 | 1 | threshold (1 transit with data) |
| 29.76023 d | 17140 | 1.74 | 22.77 | 1 | alias (1 transit with data) |
| 29.23179 d | 15060 | 2.25 | 22.44 | 1 | alias (1 transit with data; odd/even depths differ by 12.1σ (15411 and 1288 ppm): an eclipsing binary at 58.4636 d?) |
| 31.72627 d | 15720 | 1.95 | 21.92 | 1 | alias (1 transit with data) |
| 32.27527 d | 12330 | 3.86 | 21.81 | 1 | alias (1 transit with data; odd/even depths differ by 12.3σ (12339 and 778 ppm): an eclipsing binary at 64.5505 d?) |

![Periodogram, K2](figures/residual_k2.svg)

