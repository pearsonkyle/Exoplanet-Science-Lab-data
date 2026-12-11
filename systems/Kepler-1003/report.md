# Kepler-1003

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 63074840 | 4 | 2 min | 71,282 | 2460313 to 2460559 |
| Kepler | kplr008689793 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1003 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 28 | not recovered (fold SNR 3.28) | — | — | — | — | — | — | — | not run |
| Kepler | 377 | folded (SNR 37.6) | — | 0.01378 +0.00095 −0.00082 | 86.26 +2.35 −1.97 | 0.608 +0.159 −0.338 | 9.33 +1.80 −1.67 | 2.347 +0.187 −0.124 | 190 +27 −22 | ok, 100 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.28; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 406 transits folded at one period: T0 2455693.54978 ± 0.00195, P 3.5548618 ± 0.0000165 d, 198 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1003 b folded, Kepler](figures/Kepler-1003_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1003 b subtracted; 70,901 points over 246.344 d, white noise 11600 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 4.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 22.59288 d | 3914 | 2.9 | 6.343 | 5 | candidate |
| 64.44568 d | 6797 | 1.98 | 5.76 | 2 | alias (single event: one transit carries 73% of the SNR²) |
| 18.38977 d | 3278 | 2.95 | 5.533 | 6 | candidate (single event: one transit carries 59% of the SNR²) |
| 0.943434 d | 842.4 | 2.21 | 5.482 | 110 | candidate |
| 23.14144 d | 3667 | 2.52 | 4.974 | 4 | alias (single event: one transit carries 74% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1003 b subtracted; 64,592 points over 1459.45 d, white noise 191 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.521068 d | 67.61 | 1.05 | 5.753 | 10 | alias |
| 3.267293 d | 55.72 | 0.579 | 5.604 | 0 |  (0 transits with data) |
| 46.88205 d | 101.2 | 2.18 | 5.381 | 30 | candidate |
| 6.282391 d | 33.75 | 2.52 | 5.037 | 205 | candidate |
| 1.561373 d | 49.65 | 0.256 | 4.808 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

