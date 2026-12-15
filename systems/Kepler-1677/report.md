# Kepler-1677

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 274198958 | 10 | 30 min, 10 min, 3 min, 2 min | 94,327 | 2458683 to 2460559 |
| Kepler | kplr010094670 | 14 | 29 min | 51,735 | 2454965 to 2456424 |

## Kepler-1677 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | not recovered (fold SNR 2.33) | — | — | — | — | — | — | — | not run |
| Kepler | 48 | folded (SNR 30) | — | 0.01989 +0.00054 −0.00048 | 88.50 +0.14 −0.14 | 0.778 +0.031 −0.034 | 29.71 +1.60 −1.53 | 3.738 +0.105 −0.096 | 395 +22 −19 | ok, 45 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.33; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 55 transits folded at one period: T0 2455687.97114 ± 0.00311, P 22.0640313 ± 0.000163 d, 340 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1677 b folded, Kepler](figures/Kepler-1677_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1677 b subtracted; 93,832 points over 1875.84 d, white noise 6567 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.77. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 69.42807 d | 4486 | 4.39 | 6.45 | 3 | alias (single event: one transit carries 54% of the SNR²) |
| 97.44387 d | 5443 | 4.39 | 6.446 | 2 | alias (single event: one transit carries 62% of the SNR²) |
| 87.527 d | 4966 | 4.05 | 6.401 | 3 | candidate (single event: one transit carries 59% of the SNR²) |
| 88.70335 d | 7926 | 4.04 | 6.387 | 2 | candidate (single event: one transit carries 63% of the SNR²) |
| 84.56266 d | 5879 | 2.24 | 6.283 | 3 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1677 b subtracted; 51,566 points over 1459.45 d, white noise 175 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 50.82476 d | 93.98 | 2.6 | 4.851 | 21 | candidate |
| 13.31822 d | 55.61 | 1.82 | 4.803 | 81 | candidate |
| 4.352507 d | 31.39 | 1.95 | 4.795 | 243 | candidate |
| 72.00137 d | 103.7 | 2.69 | 4.792 | 16 | candidate |
| 20.44909 d | 68.52 | 1.77 | 4.659 | 53 | unstable |

![Periodogram, Kepler](figures/residual_kepler.svg)

