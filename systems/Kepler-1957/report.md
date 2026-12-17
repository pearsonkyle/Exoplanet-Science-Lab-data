# Kepler-1957

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 26961214 | 4 | 2 min | 67,807 | 2460313 to 2460559 |
| Kepler | kplr010604592 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1957 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 41 | not recovered (fold SNR 2.06) | — | — | — | — | — | — | — | not run |
| Kepler | 611 | folded (SNR 12.1) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.06; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 659 transits folded at one period: T0 2455695.27176 ± 0.0013, P 2.1866039 ± 0.00000675 d, 94.5 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1957 b subtracted; 67,450 points over 246.343 d, white noise 17500 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 4.32. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 55.83087 d | 10400 | 1.9 | 6.163 | 2 | candidate (single event: one transit carries 57% of the SNR²) |
| 12.52007 d | 6481 | 0.963 | 5.343 | 8 | candidate |
| 1.515736 d | 1746 | 1.51 | 5.13 | 63 | candidate |
| 1.011624 d | 2492 | 0.46 | 4.906 | 93 | candidate |
| 2.023563 d | 1817 | 1.67 | 4.715 | 46 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1957 b subtracted; 64,567 points over 1459.45 d, white noise 289.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.31. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 48.83797 d | 237.9 | 1.41 | 6.353 | 24 | candidate (odd/even depths differ by 3.3σ) |
| 1.766492 d | 50.84 | 0.712 | 4.995 | 0 |  (0 transits with data) |
| 2.527664 d | 29.65 | 2.81 | 4.906 | 531 | candidate |
| 1.613727 d | 57.16 | 0.494 | 4.905 | 0 |  (0 transits with data) |
| 1.519459 d | 49.84 | 0.57 | 4.753 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

