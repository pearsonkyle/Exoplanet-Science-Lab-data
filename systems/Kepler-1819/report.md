# Kepler-1819

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 272596372 | 2 | 2 min | 32,324 | 2460507 to 2460559 |
| Kepler | kplr009963265 | 14 | 29 min | 51,732 | 2454965 to 2456424 |

## Kepler-1819 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 3.05) | — | — | — | — | — | — | — | not run |
| Kepler | 68 | folded (SNR 21.3) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.05; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 74 transits folded at one period: T0 2455697.62762 ± 0.000868, P 16.4869368 ± 0.000034 d, 836 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1819 b subtracted; 32,149 points over 52.6541 d, white noise 35810 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.892974 d | 9267 | 0.94 | 5.499 | 17 | candidate |
| 7.129362 d | 17960 | 0.574 | 5.337 | 7 | candidate |
| 2.114521 d | 6856 | 1.18 | 5.164 | 22 | candidate |
| 10.04397 d | 13610 | 1.33 | 4.851 | 5 | candidate |
| 0.6482837 d | 4500 | 0.748 | 4.84 | 70 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1819 b subtracted; 51,556 points over 1459.45 d, white noise 403.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.23. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.769327 d | 155.3 | 0.78 | 4.963 | 0 |  (0 transits with data) |
| 69.79369 d | 215.4 | 3.24 | 4.913 | 16 | candidate (one transit deviates (epoch 16, 3.7σ; another planet's transit or a gap's edge?)) |
| 12.26512 d | 189.9 | 0.808 | 4.896 | 0 |  (0 transits with data) |
| 36.32516 d | 233.5 | 1.53 | 4.729 | 28 | candidate |
| 10.9172 d | 145.6 | 1.02 | 4.54 | 4 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

