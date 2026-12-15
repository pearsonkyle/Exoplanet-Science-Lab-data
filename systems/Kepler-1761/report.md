# Kepler-1761

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 48421337 | 8 | 2 min | 134,484 | 2459391 to 2460559 |
| Kepler | kplr011337141 | 14 | 29 min | 51,503 | 2454965 to 2456424 |

## Kepler-1761 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 47 | not recovered (fold SNR 2.94) | — | — | — | — | — | — | — | not run |
| Kepler | 265 | folded (SNR 19.9) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.94; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 283 transits folded at one period: T0 2455692.46749 ± 0.00132, P 4.0435446 ± 0.0000127 d, 303 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1761 b subtracted; 133,840 points over 1168.55 d, white noise 11330 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 73.20253 d | 7212 | 1.94 | 7.27 | 3 | candidate (single event: one transit carries 56% of the SNR²) |
| 99.81961 d | 7484 | 2.29 | 6.999 | 2 | alias (single event: one transit carries 66% of the SNR²) |
| 91.50131 d | 7484 | 2.29 | 6.999 | 2 | alias (single event: one transit carries 66% of the SNR²) |
| 6.790978 d | 2719 | 0.866 | 5.495 | 25 | candidate |
| 8.299236 d | 3110 | 0.64 | 5.385 | 25 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1761 b subtracted; 51,344 points over 1459.45 d, white noise 373.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.53. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 61.49638 d | 255.8 | 4.28 | 7.262 | 17 | candidate (inconsistent depths: χ²/dof 5.0) |
| 5.793542 d | 101.2 | 2.09 | 6.757 | 187 | candidate (inconsistent depths: χ²/dof 1.5) |
| 2.341629 d | 61.31 | 1.9 | 6.069 | 458 | candidate (inconsistent depths: χ²/dof 1.4) |
| 1.93116 d | 42.23 | 3.09 | 5.871 | 551 | alias (inconsistent depths: χ²/dof 1.6) |
| 3.131932 d | 67.63 | 1.85 | 5.646 | 333 | candidate (inconsistent depths: χ²/dof 1.4) |

![Periodogram, Kepler](figures/residual_kepler.svg)

