# Kepler-1958

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 121943923 | 2 | 2 min | 32,107 | 2460480 to 2460533 |
| Kepler | kplr006276791 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-1958 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 4.31) | — | — | — | — | — | — | — | not run |
| Kepler | 139 | folded (SNR 12.7) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.31; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 156 transits folded at one period: T0 2455696.51646 ± 0.00136, P 9.3286795 ± 0.0000302 d, 318 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1958 b subtracted; 31,882 points over 53.249 d, white noise 41350 ppm; periods 0.5 to 26.624 d; the periodogram's noise floor is SNR 3.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.41463 d | 23020 | 3.8 | 5.715 | 2 | candidate (single event: one transit carries 71% of the SNR²) |
| 0.6215122 d | 6458 | 0.683 | 5.563 | 75 | candidate |
| 2.682095 d | 10630 | 1.2 | 5.54 | 16 | candidate |
| 8.072983 d | 21360 | 0.941 | 5.537 | 5 | candidate |
| 1.243001 d | 9020 | 0.674 | 5.478 | 38 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1958 b subtracted; 64,593 points over 1459.45 d, white noise 457.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.23. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.301815 d | 132.7 | 2.37 | 8.838 | 251 | threshold |
| 10.60368 d | 150.8 | 2.34 | 7.106 | 126 | alias |
| 15.90548 d | 168.1 | 2.66 | 6.851 | 83 | alias |
| 2.650845 d | 67.45 | 2.2 | 6.139 | 506 | alias (odd/even depths differ by 6.0σ; odd/even depths differ by 6.0σ (134 and 2 ppm): an eclipsing binary at 5.3017 d?) |
| 21.20756 d | 178.7 | 2.42 | 6.011 | 63 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

