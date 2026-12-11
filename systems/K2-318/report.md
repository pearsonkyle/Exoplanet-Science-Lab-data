# K2-318

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 335322931 | 1 | 2 min | 12,454 | 2460775 to 2460800 |
| K2 | ktwo249826231 | 1 | 29 min | 3,795 | 2457989 to 2458077 |

## K2-318 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.62) | — | — | — | — | — | — | — | not run |
| K2 | 13 | not recovered (fold SNR 4.2) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.62; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.2; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-318 b subtracted; 12,384 points over 24.2495 d, white noise 9920 ppm; periods 0.5 to 11.648 d; the periodogram's noise floor is SNR 3.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.404514 d | 8043 | 0.753 | 5.934 | 3 | unstable (single event: one transit carries 65% of the SNR²) |
| 9.305187 d | 7820 | 0.754 | 5.78 | 3 | candidate (single event: one transit carries 69% of the SNR²) |
| 3.612818 d | 8008 | 0.396 | 5.521 | 5 | candidate (single event: one transit carries 59% of the SNR²) |
| 8.201982 d | 9304 | 0.666 | 5.349 | 2 | candidate (single event: one transit carries 79% of the SNR²) |
| 5.391795 d | 8653 | 0.772 | 5.24 | 2 | candidate (single event: one transit carries 84% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-318 b subtracted; 3,703 points over 87.8364 d, white noise 281.8 ppm; periods 0.5 to 43.918 d; the periodogram's noise floor is SNR 15. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 42.95532 d | 15790 | 3.97 | 88.01 | 1 | residue (1 transit with data) |
| 41.66489 d | 16160 | 3.06 | 82.02 | 1 | residue (1 transit with data) |
| 39.22837 d | 16190 | 2.83 | 78.58 | 1 | residue (1 transit with data; odd/even depths differ by 53.1σ (417 and 16095 ppm): an eclipsing binary at 78.4567 d?) |
| 30.96172 d | 15910 | 2.54 | 77.8 | 1 | residue (1 transit with data) |
| 39.74578 d | 16300 | 2.55 | 77.68 | 1 | residue (1 transit with data) |

![Periodogram, K2](figures/residual_k2.svg)

