# Kepler-1409

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 267745858 | 5 | 2 min | 81,612 | 2460368 to 2460584 |
| Kepler | kplr012405333 | 17 | 29 min | 64,795 | 2454965 to 2456424 |

## Kepler-1409 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 149 | not recovered (fold SNR 2.32) | — | — | — | — | — | — | — | not run |
| Kepler | 1737 | folded (SNR 13.5) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.32; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 1865 transits folded at one period: T0 2455694.04515 ± 0.00102, P 0.7648639 ± 0.00000186 d, 115 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1409 b subtracted; 81,157 points over 216.64 d, white noise 24560 ppm; periods 0.5 to 84.653 d; the periodogram's noise floor is SNR 3.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.554744 d | 6396 | 1.27 | 6.153 | 15 | candidate |
| 5.695926 d | 4875 | 1.36 | 5.637 | 21 | candidate |
| 4.847233 d | 5755 | 0.763 | 5.414 | 25 | candidate |
| 0.5036747 d | 3181 | 0.283 | 5.394 | 223 | candidate |
| 6.047014 d | 6090 | 0.821 | 5.297 | 20 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1409 b subtracted; 64,604 points over 1459.45 d, white noise 460.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.8631754 d | 34.54 | 7.26 | 8.949 | 1568 | threshold (inconsistent depths: χ²/dof 1.3) |
| 0.686699 d | 36.5 | 5.44 | 8.667 | 1958 | threshold (inconsistent depths: χ²/dof 1.1) |
| 1.726404 d | 57.58 | 3.33 | 6.443 | 778 | alias |
| 1.373473 d | 45.4 | 3.88 | 6.083 | 971 | alias |
| 2.588883 d | 85.93 | 1.65 | 5.694 | 503 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

