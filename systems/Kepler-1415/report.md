# Kepler-1415

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164834500 | 3 | 2 min | 46,074 | 2460480 to 2460559 |
| Kepler | kplr010585738 | 14 | 29 min | 51,502 | 2454965 to 2456424 |

## Kepler-1415 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 101 | not recovered (fold SNR 3.69) | — | — | — | — | — | — | — | not run |
| Kepler | 1662 | folded (SNR 15.5) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.69; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 1759 transits folded at one period: T0 2455694.03061 ± 0.000897, P 0.6364231 ± 0.00000136 d, 162 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1415 b subtracted; 45,820 points over 79.3178 d, white noise 41960 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.23. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 27.74756 d | 21630 | 3.48 | 6.194 | 2 | candidate (single event: one transit carries 77% of the SNR²) |
| 11.89033 d | 11740 | 3.62 | 6.152 | 6 | candidate (single event: one transit carries 64% of the SNR²) |
| 0.954301 d | 10000 | 0.427 | 5.792 | 66 | residue |
| 3.242067 d | 19670 | 0.411 | 5.791 | 18 | candidate |
| 0.544701 d | 9621 | 0.256 | 5.637 | 114 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1415 b subtracted; 51,335 points over 1459.45 d, white noise 553.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.26476 d | 470.1 | 2.59 | 6.03 | 12 | candidate |
| 1.348444 d | 128.9 | 0.477 | 5.623 | 0 |  (0 transits with data) |
| 2.55748 d | 149.7 | 0.543 | 5.167 | 0 |  (0 transits with data) |
| 1.754572 d | 123 | 0.542 | 5.129 | 0 |  (0 transits with data) |
| 0.750806 d | 65.53 | 0.789 | 5.056 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

