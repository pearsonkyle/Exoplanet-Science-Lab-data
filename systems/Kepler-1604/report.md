# Kepler-1604

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 351911398 | 2 | 2 min | 34,770 | 2460507 to 2460559 |
| Kepler | kplr008416523 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1604 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 141 | not recovered (fold SNR 2.59) | — | — | — | — | — | — | — | not run |
| Kepler | 3853 | folded (SNR 63.4) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.59; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 4156 transits folded at one period: T0 2455694.15185 ± 0.000889, P 0.3418417 ± 7.21e-7 d, 231 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1604 b subtracted; 34,604 points over 52.6507 d, white noise 14340 ppm; periods 0.5 to 26.325 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.488392 d | 3851 | 1.22 | 5.466 | 15 | candidate |
| 1.903888 d | 3643 | 0.666 | 5.046 | 26 | candidate |
| 1.069534 d | 3135 | 0.412 | 4.648 | 48 | candidate |
| 1.220651 d | 1960 | 1.25 | 4.48 | 40 | candidate |
| 1.29591 d | 3690 | 0.343 | 4.444 | 38 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1604 b subtracted; 64,609 points over 1459.45 d, white noise 285.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.39. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.922303 d | 63.03 | 0.546 | 5.421 | 0 |  (0 transits with data) |
| 2.734833 d | 39 | 1.91 | 5.286 | 489 | residue (inconsistent depths: χ²/dof 1.3) |
| 1.491151 d | 48.63 | 0.669 | 5.259 | 0 |  (0 transits with data) |
| 0.5741694 d | 34.96 | 0.45 | 5.014 | 0 |  (0 transits with data) |
| 0.9904232 d | 40.44 | 0.535 | 4.8 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

