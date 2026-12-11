# K2-316

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 73943566 | 1 | 2 min | 12,605 | 2460775 to 2460800 |
| K2 | ktwo249384674 | 1 | 29 min | 3,778 | 2457989 to 2458077 |

## K2-316 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 17 | not recovered (fold SNR 3.45) | — | — | — | — | — | — | — | not run |
| K2 | 50 | not recovered (fold SNR 7) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.45; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 7; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## K2-316 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 3.44) | — | — | — | — | — | — | — | not run |
| K2 | 16 | folded (SNR 9.08) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.44; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 16 transits folded at one period: T0 2458031.00291 ± 0.00107, P 5.2686858 ± 0.000222 d, 2450 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-316 b, K2-316 c subtracted; 12,535 points over 24.2441 d, white noise 17630 ppm; periods 0.5 to 11.646 d; the periodogram's noise floor is SNR 3.27. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 9.615534 d | 11990 | 0.921 | 5.233 | 3 | candidate (single event: one transit carries 55% of the SNR²) |
| 8.502567 d | 7492 | 3.15 | 5.195 | 2 | candidate (single event: one transit carries 79% of the SNR²) |
| 0.553065 d | 10270 | 0.112 | 5.11 | 31 | candidate |
| 6.834435 d | 11790 | 0.88 | 5.03 | 3 | candidate (single event: one transit carries 71% of the SNR²) |
| 2.174652 d | 11690 | 0.327 | 4.976 | 8 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-316 b, K2-316 c subtracted; 3,664 points over 87.8365 d, white noise 903.5 ppm; periods 0.5 to 43.918 d; the periodogram's noise floor is SNR 8.75. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 23.62879 d | 22140 | 2.91 | 43.01 | 2 | residue (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 2, -4.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.1σ) |
| 27.39558 d | 29340 | 3.04 | 41.59 | 1 | residue (1 transit with data) |
| 41.65288 d | 30860 | 1.92 | 37.94 | 1 | residue (1 transit with data) |
| 38.56243 d | 20800 | 1.85 | 37.51 | 2 | residue (single event: one transit carries 77% of the SNR²; one transit deviates (epoch 2, -5.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.0σ; odd/even depths differ by 18.8σ (32396 and 11575 ppm): an eclipsing binary at 77.1249 d?) |
| 33.56492 d | 36140 | 0.959 | 37 | 0 | residue (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)

