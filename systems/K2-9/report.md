# K2-9

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 82050863 | 2 | 2 min | 31,137 | 2459553 to 2460285 |
| K2 | ktwo201465501 | 1 | 29 min | 3,422 | 2456810 to 2456890 |

## K2-9 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 4.17) | — | — | — | — | — | — | — | not run |
| K2 | 4 | not recovered (fold SNR 6.71) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.17; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.71; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-9 b subtracted; 31,021 points over 732.448 d, white noise 13680 ppm; periods 0.5 to 32.207 d; the periodogram's noise floor is SNR 4.51. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 12.06957 d | 10270 | 0.675 | 5.977 | 4 | candidate (single event: one transit carries 52% of the SNR²) |
| 16.56138 d | 11060 | 0.581 | 5.976 | 4 | unstable |
| 4.006403 d | 6504 | 0.595 | 5.921 | 11 | candidate |
| 1.525737 d | 8963 | 0.109 | 5.697 | 29 | candidate |
| 12.57977 d | 11870 | 0.451 | 5.645 | 4 | candidate (single event: one transit carries 50% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-9 b subtracted; 3,354 points over 79.9293 d, white noise 1458 ppm; periods 0.5 to 39.965 d; the periodogram's noise floor is SNR 4.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 34.08378 d | 6713 | 2.97 | 10.32 | 1 | residue (1 transit with data) |
| 24.60701 d | 7803 | 0.815 | 10.05 | 0 |  (0 transits with data) |
| 32.14653 d | 4938 | 1.77 | 9.755 | 3 | threshold (single event: one transit carries 64% of the SNR²) |
| 28.03416 d | 4925 | 2.78 | 9.605 | 2 | residue (single event: one transit carries 76% of the SNR²; one transit deviates (epoch 0, 2.7σ; another planet's transit or a gap's edge?)) |
| 29.06683 d | 4420 | 1.87 | 8.749 | 3 | alias |

![Periodogram, K2](figures/residual_k2.svg)

