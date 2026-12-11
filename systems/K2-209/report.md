# K2-209

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 257436461 | 3 | 2 min | 40,047 | 2459448 to 2460233 |
| K2 | ktwo220241529 | 1 | 29 min | 3,387 | 2457392 to 2457471 |

## K2-209 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 29 | not recovered (fold SNR 4.86) | — | — | — | — | — | — | — | not run |
| K2 | 34 | folded (SNR 11.2) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.86; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 37 transits folded at one period: T0 2457431.68655 ± 0.00122, P 2.0808670 ± 0.000112 d, 119 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-209 b subtracted; 39,871 points over 785.283 d, white noise 1091 ppm; periods 0.5 to 39.336 d; the periodogram's noise floor is SNR 4.66. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 27.86345 d | 989.6 | 3.13 | 10.88 | 3 | candidate (single event: one transit carries 55% of the SNR²; one transit deviates (epoch 1, 4.0σ; another planet's transit or a gap's edge?)) |
| 38.12941 d | 1658 | 1.24 | 9.791 | 2 | alias (single event: one transit carries 66% of the SNR²) |
| 16.96466 d | 861 | 1.04 | 7.628 | 5 | alias (single event: one transit carries 69% of the SNR²; one transit deviates (epoch 2, 5.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.3σ; odd/even depths differ by 4.5σ (273 and 1304 ppm): an eclipsing binary at 33.9293 d?) |
| 20.8373 d | 1302 | 0.986 | 7.523 | 3 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 2, 3.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.3σ; odd/even depths differ by 4.3σ (652 and 2136 ppm): an eclipsing binary at 41.6746 d?) |
| 10.43296 d | 514.1 | 2.26 | 7.329 | 6 | candidate (single event: one transit carries 72% of the SNR²; one transit deviates (epoch 4, 6.1σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-209 b subtracted; 3,289 points over 78.376 d, white noise 52.68 ppm; periods 0.5 to 39.188 d; the periodogram's noise floor is SNR 6.53. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 37.62146 d | 1452 | 1.67 | 28.69 | 1 |  (1 transit with data) |
| 32.74471 d | 1403 | 1.89 | 28.51 | 1 |  (1 transit with data; odd/even depths differ by 16.3σ (1411 and 89 ppm): an eclipsing binary at 65.4894 d?) |
| 34.25761 d | 1418 | 1.91 | 28.51 | 1 | residue (1 transit with data) |
| 32.2959 d | 1368 | 1.88 | 28.41 | 1 |  (1 transit with data) |
| 38.93984 d | 1391 | 2 | 28.29 | 1 | residue (1 transit with data) |

![Periodogram, K2](figures/residual_k2.svg)

