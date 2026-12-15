# Kepler-1438

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 121946404 | 3 | 2 min | 52,498 | 2460480 to 2460559 |
| Kepler | kplr005440317 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1438 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 33 | not recovered (fold SNR 1.78) | — | — | — | — | — | — | — | not run |
| Kepler | 578 | folded (SNR 10.4) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.78; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 621 transits folded at one period: T0 2455693.23484 ± 0.00157, P 2.3194122 ± 0.00000866 d, 81.8 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1438 b subtracted; 52,213 points over 79.3178 d, white noise 26100 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.9203764 d | 4595 | 2.3 | 10.26 | 80 | threshold (secondary eclipse at phase 0.502, 79% of the transit's depth (SNR 8.1): a companion that bright is a star (eclipsing binary)) |
| 0.6898919 d | 3825 | 2.42 | 10.17 | 107 | threshold (secondary eclipse at phase 0.317, 89% of the transit's depth (SNR 9.1): a companion that bright is a star (eclipsing binary)) |
| 1.149935 d | 5218 | 1.46 | 8.596 | 63 | threshold (secondary eclipse at phase 0.413, 91% of the transit's depth (SNR 7.9): a companion that bright is a star (eclipsing binary)) |
| 1.380737 d | 4223 | 2.52 | 8.224 | 55 | threshold |
| 1.841028 d | 5073 | 2.35 | 7.964 | 39 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1438 b subtracted; 64,560 points over 1459.45 d, white noise 299.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 34.69229 d | 214.8 | 1.2 | 6.13 | 20 | candidate |
| 0.8734127 d | 46.6 | 0.426 | 5.056 | 0 |  (0 transits with data) |
| 0.5250711 d | 40.29 | 0.332 | 4.976 | 0 |  (0 transits with data) |
| 1.412086 d | 64.17 | 0.353 | 4.96 | 0 |  (0 transits with data) |
| 2.133589 d | 67.53 | 0.482 | 4.919 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

