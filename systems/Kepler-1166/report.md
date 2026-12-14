# Kepler-1166

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 406951266 | 7 | 2 min | 116,656 | 2460313 to 2460584 |
| Kepler | kplr012256520 | 17 | 29 min | 64,796 | 2454965 to 2456424 |

## Kepler-1166 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 2.24) | — | — | — | — | — | — | — | not run |
| Kepler | 39 | folded (SNR 15.4) | — | 0.01551 +0.00083 −0.00077 | 89.50 +0.31 −0.25 | 0.439 +0.171 −0.261 | 50.27 +4.01 −4.54 | 4.607 +0.266 −0.284 | 241 +26 −23 | ok, 38 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.24; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 44 transits folded at one period: T0 2455707.76658 ± 0.00374, P 33.2407544 ± 0.000295 d, 255 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1166 b folded, Kepler](figures/Kepler-1166_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1166 b subtracted; 115,993 points over 271.471 d, white noise 14190 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.34. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 40.81875 d | 49070 | 0.434 | 14.71 | 2 | alias (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 1, -6.2σ; another planet's transit or a gap's edge?)) |
| 57.7321 d | 38280 | 0.536 | 13.89 | 2 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 2, -6.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.3σ; odd/even depths differ by 8.4σ (60756 and 14210 ppm): an eclipsing binary at 115.4642 d?) |
| 43.08861 d | 36350 | 0.448 | 13.79 | 3 | alias (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 5, 7.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.0σ; odd/even depths differ by 8.1σ (52537 and 8295 ppm): an eclipsing binary at 86.1772 d?) |
| 26.68833 d | 26040 | 0.382 | 11.06 | 4 | alias (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 8, 10.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.2σ; odd/even depths differ by 5.9σ (5405 and 35666 ppm): an eclipsing binary at 53.3767 d?) |
| 27.21346 d | 19680 | 0.507 | 10.97 | 5 | alias (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 8, 11.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 10.1σ; odd/even depths differ by 10.1σ (7048 and 45394 ppm): an eclipsing binary at 54.4269 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1166 b subtracted; 64,576 points over 1459.45 d, white noise 267.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.26. Listed: 7.251047 d (98.82 ppm, SNR 10.13, 181 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.251047 d | 98.82 | 2.69 | 10.13 | 181 | threshold |
| 14.50226 d | 108.9 | 2.63 | 7.8 | 90 | alias |
| 28.53769 d | 170.6 | 1.73 | 6.928 | 43 | candidate (single event: one transit carries 61% of the SNR²; one transit deviates (epoch 33, 9.1σ; another planet's transit or a gap's edge?)) |
| 57.0754 d | 240.2 | 1.7 | 6.896 | 22 | candidate (single event: one transit carries 73% of the SNR²; one transit deviates (epoch 16, 8.6σ; another planet's transit or a gap's edge?)) |
| 29.00436 d | 129.1 | 2.7 | 6.685 | 46 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

