# Kepler-1099

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 299033164 | 3 | 2 min | 46,118 | 2460480 to 2460559 |
| Kepler | kplr010854546 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1099 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 31 | not recovered (fold SNR 3.34) | — | — | — | — | — | — | — | not run |
| Kepler | 625 | folded (SNR 41.7) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.34; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 663 transits folded at one period: T0 2455693.74110 ± 0.0013, P 2.1684510 ± 0.00000669 d, 397 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1099 b subtracted; 45,854 points over 79.3181 d, white noise 24400 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.59. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 26.82261 d | 31500 | 4.13 | 10.35 | 2 | candidate (single event: one transit carries 97% of the SNR²) |
| 34.24212 d | 32030 | 3.87 | 10.15 | 1 |  (1 transit with data; odd/even depths differ by 4.5σ (633 and 32076 ppm): an eclipsing binary at 68.4842 d?) |
| 0.5637635 d | 2849 | 2.2 | 8.113 | 114 | threshold (inconsistent depths: χ²/dof 2.1) |
| 0.7506031 d | 2685 | 2.77 | 7.722 | 88 | candidate (inconsistent depths: χ²/dof 2.0) |
| 3.2013 d | 5485 | 2.27 | 6.739 | 20 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1099 b subtracted; 64,601 points over 1459.45 d, white noise 357.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.21. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 43.9374 d | 161.6 | 3.47 | 5.72 | 30 | candidate |
| 15.3279 d | 159.9 | 1.22 | 5.598 | 43 | candidate |
| 1.30932 d | 49.7 | 0.918 | 5.261 | 0 |  (0 transits with data) |
| 0.9958444 d | 62.81 | 0.386 | 4.955 | 0 |  (0 transits with data) |
| 1.051786 d | 95.71 | 0.175 | 4.907 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

