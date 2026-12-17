# Kepler-586

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 275490218 | 4 | 2 min | 71,049 | 2460313 to 2460559 |
| Kepler | kplr009157634 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-586 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 47 | not recovered (fold SNR 4.27) | — | — | — | — | — | — | — | not run |
| Kepler | 630 | folded (SNR 148) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.27; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 684 transits folded at one period: T0 2455694.39402 ± 0.0016, P 2.1047185 ± 0.00000801 d, 815 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-586 b subtracted; 70,661 points over 246.344 d, white noise 14760 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 4.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.286744 d | 2528 | 2.26 | 5.699 | 19 | candidate |
| 16.06257 d | 5709 | 1.22 | 5.343 | 6 | candidate (single event: one transit carries 55% of the SNR²) |
| 9.580225 d | 2679 | 3.1 | 5.202 | 10 | candidate |
| 0.548151 d | 1157 | 0.914 | 5.092 | 179 | candidate |
| 2.563898 d | 1704 | 1.8 | 5.007 | 40 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-586 b subtracted; 64,599 points over 1459.45 d, white noise 224.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.23. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.9733106 d | 37.98 | 0.399 | 5.012 | 0 |  (0 transits with data) |
| 0.8149266 d | 37.66 | 0.336 | 5.001 | 0 |  (0 transits with data) |
| 2.590896 d | 28.97 | 1.7 | 4.852 | 504 | alias |
| 0.9261633 d | 40.48 | 0.303 | 4.822 | 0 |  (0 transits with data) |
| 1.217644 d | 32.69 | 0.609 | 4.778 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

