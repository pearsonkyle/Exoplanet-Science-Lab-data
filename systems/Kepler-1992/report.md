# Kepler-1992

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271428166 | 9 | 30 min, 2 min, 10 min | 103,964 | 2458683 to 2460559 |
| Kepler | kplr008827575 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1992 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 15 | not recovered (fold SNR 4.08) | — | — | — | — | — | — | — | not run |
| Kepler | 89 | folded (SNR 12.7) | — | 0.00995 +0.00039 −0.00044 | 88.11 +0.18 −0.17 | 0.736 +0.035 −0.049 | 22.23 +0.94 −0.83 | 3.709 +0.197 −0.162 | 99 +8 −9 | ok, 88 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.08; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 93 transits folded at one period: T0 2455695.99232 ± 0.00336, P 15.6111968 ± 0.000125 d, 79.3 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1992 b folded, Kepler](figures/Kepler-1992_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1992 b subtracted; 103,565 points over 1875.84 d, white noise 6638 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.83. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.3478 d | 3905 | 5.02 | 6.634 | 3 | candidate |
| 80.41507 d | 8590 | 1.31 | 6.474 | 2 | candidate (single event: one transit carries 51% of the SNR²) |
| 88.51691 d | 8538 | 1.01 | 6.458 | 2 | candidate (single event: one transit carries 61% of the SNR²) |
| 59.01127 d | 8538 | 1.01 | 6.458 | 2 | candidate (single event: one transit carries 61% of the SNR²) |
| 44.4986 d | 3891 | 2.18 | 6.223 | 5 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1992 b subtracted; 64,567 points over 1459.45 d, white noise 142.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.27. Listed: 10.12945 d (70.95 ppm, SNR 11.4, 133 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 10.12945 d | 70.95 | 2.72 | 11.4 | 133 | threshold |
| 5.064806 d | 38.77 | 2.99 | 9.277 | 261 | alias (inconsistent depths: χ²/dof 1.4; odd/even depths differ by 7.2σ; odd/even depths differ by 7.0σ (9 and 68 ppm): an eclipsing binary at 10.1296 d?) |
| 20.25889 d | 70.43 | 2.9 | 8.404 | 67 | alias (secondary eclipse at phase 0.501, 88% of the transit's depth (SNR 7.3): a companion that bright is a star (eclipsing binary)) |
| 3.376464 d | 30.3 | 2.72 | 8.351 | 392 | alias (inconsistent depths: χ²/dof 1.5) |
| 1.688228 d | 18.19 | 2.93 | 7.425 | 781 | alias (inconsistent depths: χ²/dof 1.4; odd/even depths differ by 3.9σ; odd/even depths differ by 4.0σ (9 and 28 ppm): an eclipsing binary at 3.3765 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

