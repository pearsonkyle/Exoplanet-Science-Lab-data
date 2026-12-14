# Kepler-1146

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158322622 | 2 | 2 min | 29,584 | 2460480 to 2460559 |
| Kepler | kplr010328458 | 17 | 29 min | 64,791 | 2454965 to 2456424 |

## Kepler-1146 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 18 | not recovered (fold SNR 2.79) | — | — | — | — | — | — | — | not run |
| Kepler | 573 | folded (SNR 17.7) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.79; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 612 transits folded at one period: T0 2455694.00536 ± 0.00143, P 2.3522847 ± 0.00000797 d, 256 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1146 b subtracted; 29,421 points over 79.3179 d, white noise 38420 ppm; periods 0.5 to 29.305 d; the periodogram's noise floor is SNR 3.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 12.94439 d | 13450 | 2.84 | 6.163 | 4 | candidate |
| 1.635436 d | 16790 | 0.264 | 5.767 | 26 | candidate |
| 6.118558 d | 11570 | 2.02 | 5.65 | 6 | candidate |
| 1.695603 d | 9594 | 0.774 | 5.453 | 24 | candidate |
| 0.8577664 d | 8959 | 0.396 | 5.121 | 48 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1146 b subtracted; 64,590 points over 1459.45 d, white noise 563.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 21.27118 d | 264.9 | 1.53 | 5.835 | 59 | candidate |
| 8.883877 d | 196.5 | 1.06 | 5.623 | 19 | candidate |
| 1.916503 d | 150.7 | 0.371 | 5.5 | 0 |  (0 transits with data) |
| 2.367926 d | 169.1 | 0.356 | 5.477 | 0 |  (0 transits with data) |
| 10.02888 d | 142 | 2.2 | 5.41 | 129 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

