# Kepler-1831

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27456723 | 4 | 2 min | 67,235 | 2460368 to 2460584 |
| Kepler | kplr011566256 | 17 | 29 min | 64,795 | 2454965 to 2456424 |

## Kepler-1831 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 17 | not recovered (fold SNR 2.28) | — | — | — | — | — | — | — | not run |
| Kepler | 231 | folded (SNR 18.9) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.28; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 250 transits folded at one period: T0 2455691.56179 ± 0.00124, P 5.7838669 ± 0.0000171 d, 339 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1831 b subtracted; 66,890 points over 216.64 d, white noise 25430 ppm; periods 0.5 to 58.675 d; the periodogram's noise floor is SNR 4.36. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5536523 d | 2743 | 0.871 | 5.997 | 170 | candidate |
| 1.740858 d | 3801 | 1.4 | 5.888 | 53 | candidate |
| 17.91736 d | 9862 | 1.68 | 5.876 | 6 | alias |
| 35.44528 d | 15710 | 1.44 | 5.846 | 3 | alias (single event: one transit carries 57% of the SNR²) |
| 9.033101 d | 9767 | 1.19 | 5.713 | 10 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1831 b subtracted; 64,596 points over 1459.45 d, white noise 411.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 85.03393 d | 340.6 | 2.12 | 6.283 | 17 | candidate |
| 40.86541 d | 240.1 | 2.03 | 6.143 | 35 | candidate |
| 1.031639 d | 89.36 | 0.342 | 5.753 | 0 |  (0 transits with data) |
| 1.624807 d | 87.62 | 0.522 | 5.56 | 0 |  (0 transits with data) |
| 0.7532781 d | 63.43 | 0.462 | 5.556 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

