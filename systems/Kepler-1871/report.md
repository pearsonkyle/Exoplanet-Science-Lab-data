# Kepler-1871

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137634508 | 1 | 2 min | 17,275 | 2460313 to 2460340 |
| Kepler | kplr003346154 | 17 | 29 min | 64,795 | 2454965 to 2456424 |

## Kepler-1871 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | not recovered (fold SNR 2.59) | — | — | — | — | — | — | — | not run |
| Kepler | 648 | folded (SNR 29.9) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.59; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 736 transits folded at one period: T0 2455694.52237 ± 0.00072, P 1.9527146 ± 0.00000334 d, 307 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1871 b subtracted; 17,165 points over 26.6622 d, white noise 17400 ppm; periods 0.5 to 13.331 d; the periodogram's noise floor is SNR 3.15. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6265607 d | 5302 | 0.314 | 4.916 | 38 | candidate |
| 1.265286 d | 5710 | 0.515 | 4.804 | 19 | candidate |
| 1.543359 d | 2269 | 3.53 | 4.739 | 17 | candidate |
| 0.7726313 d | 2398 | 1.64 | 4.693 | 31 | alias |
| 7.244409 d | 10400 | 0.701 | 4.655 | 4 | candidate (single event: one transit carries 56% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1871 b subtracted; 64,606 points over 1459.45 d, white noise 305.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.26. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 42.75758 d | 202.9 | 1.49 | 5.491 | 29 | candidate |
| 0.6744779 d | 59.77 | 0.245 | 5.419 | 0 |  (0 transits with data) |
| 1.364362 d | 52.79 | 0.56 | 5.064 | 0 |  (0 transits with data) |
| 2.514081 d | 43.38 | 1.49 | 4.981 | 507 | candidate |
| 1.317342 d | 66.29 | 0.329 | 4.971 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

