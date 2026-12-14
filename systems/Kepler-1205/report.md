# Kepler-1205

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 122443195 | 3 | 2 min | 52,709 | 2460480 to 2460559 |
| Kepler | kplr006200235 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-1205 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 65 | not recovered (fold SNR 3.21) | — | — | — | — | — | — | — | not run |
| Kepler | 1233 | folded (SNR 32.8) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.21; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 1326 transits folded at one period: T0 2455694.16484 ± 0.00117, P 1.0783904 ± 0.00000301 d, 241 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1205 b subtracted; 52,436 points over 79.3179 d, white noise 48450 ppm; periods 0.5 to 39.659 d; the periodogram's noise floor is SNR 3.15. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 36.75078 d | 21980 | 4.46 | 6.67 | 2 | candidate (single event: one transit carries 83% of the SNR²) |
| 18.67014 d | 14180 | 4.13 | 5.617 | 4 | alias (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 0, 3.8σ; another planet's transit or a gap's edge?)) |
| 15.07955 d | 25850 | 1.05 | 5.601 | 5 | candidate (single event: one transit carries 58% of the SNR²) |
| 13.81953 d | 27630 | 1.1 | 5.54 | 4 | candidate |
| 21.10068 d | 10540 | 6.25 | 5.46 | 4 | alias (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 0, 4.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.3σ; odd/even depths differ by 3.3σ (4268 and 16938 ppm): an eclipsing binary at 42.2014 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1205 b subtracted; 64,569 points over 1459.45 d, white noise 361.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.05. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.196672 d | 63.32 | 8.97 | 15.61 | 1132 | threshold (inconsistent depths: χ²/dof 1.8) |
| 2.393495 d | 73.79 | 6.29 | 10.79 | 561 | alias (inconsistent depths: χ²/dof 1.6; secondary eclipse at phase 0.493, 99% of the transit's depth (SNR 10.8): a companion that bright is a star (eclipsing binary)) |
| 3.601302 d | 91.3 | 5.58 | 10.3 | 372 | threshold (inconsistent depths: χ²/dof 1.7) |
| 0.9814756 d | 31.75 | 11.8 | 9.899 | 1385 | threshold (inconsistent depths: χ²/dof 1.4) |
| 0.9003515 d | 37.83 | 6.37 | 9.089 | 1492 | threshold (inconsistent depths: χ²/dof 1.7) |

![Periodogram, Kepler](figures/residual_kepler.svg)

