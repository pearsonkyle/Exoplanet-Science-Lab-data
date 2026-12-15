# Kepler-1532

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 168812474 | 2 | 2 min | 36,547 | 2460507 to 2460559 |
| Kepler | kplr005895158 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-1532 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 47 | not recovered (fold SNR 1.92) | — | — | — | — | — | — | — | not run |
| Kepler | 1219 | folded (SNR 21.6) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.92; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 1309 transits folded at one period: T0 2455693.85262 ± 0.0011, P 1.0936644 ± 0.00000287 d, 179 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1532 b subtracted; 36,402 points over 52.6539 d, white noise 25370 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.09. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.434127 d | 8478 | 0.983 | 5.503 | 12 | candidate |
| 0.9765215 d | 8042 | 0.245 | 5.446 | 53 | candidate |
| 0.6256642 d | 5132 | 0.357 | 5.214 | 81 | candidate |
| 0.9223884 d | 8774 | 0.182 | 5.206 | 54 | candidate |
| 5.562206 d | 10350 | 0.733 | 5.08 | 9 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1532 b subtracted; 64,545 points over 1459.45 d, white noise 316.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.54. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.312744 d | 113.8 | 10.7 | 14.48 | 1032 | threshold (inconsistent depths: χ²/dof 1.7) |
| 6.56155 d | 297.3 | 7.39 | 14.32 | 204 | threshold (inconsistent depths: χ²/dof 1.7; secondary eclipse at phase 0.227, 88% of the transit's depth (SNR 12.6): a companion that bright is a star (eclipsing binary)) |
| 1.642799 d | 103.8 | 14.8 | 13.9 | 836 | threshold (inconsistent depths: χ²/dof 1.4) |
| 0.8196286 d | 101.5 | 7.1 | 13.72 | 1648 | residue (inconsistent depths: χ²/dof 1.3) |
| 0.9370648 d | 104.1 | 6.27 | 12.74 | 1436 | threshold (inconsistent depths: χ²/dof 1.5) |

![Periodogram, Kepler](figures/residual_kepler.svg)

