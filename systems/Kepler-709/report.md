# Kepler-709

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 63122858 | 2 | 2 min | 36,214 | 2460507 to 2460559 |
| Kepler | kplr006863998 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-709 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 3.2) | — | — | — | — | — | — | — | not run |
| Kepler | 81 | folded (SNR 69.5) | — | 0.03190 +0.00063 −0.00047 | 89.61 +0.26 −0.23 | 0.222 +0.123 −0.145 | 32.83 +0.71 −1.11 | 3.774 +0.044 −0.051 | 1017 +40 −30 | ok, 81 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.2; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 91 transits folded at one period: T0 2455688.86079 ± 0.00317, P 16.0851833 ± 0.000121 d, 1170 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-709 b folded, Kepler](figures/Kepler-709_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-709 b subtracted; 36,051 points over 52.6537 d, white noise 25820 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.844219 d | 16380 | 0.122 | 5.587 | 27 | candidate |
| 0.8312659 d | 6173 | 0.387 | 5.569 | 59 | candidate |
| 2.729672 d | 9302 | 0.572 | 5.568 | 18 | candidate |
| 4.572665 d | 11140 | 0.583 | 5.546 | 12 | candidate |
| 1.530278 d | 5745 | 0.683 | 5.226 | 34 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-709 b subtracted; 64,557 points over 1459.45 d, white noise 361.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.38. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 17.32568 d | 104.7 | 4.23 | 6.637 | 77 | unstable (one transit deviates (epoch 73, 7.5σ; another planet's transit or a gap's edge?)) |
| 12.00275 d | 98.76 | 3.18 | 6.368 | 110 | alias (inconsistent depths: χ²/dof 2.2) |
| 8.512114 d | 106.1 | 1.89 | 6.2 | 160 | candidate |
| 3.926801 d | 138.6 | 0.497 | 6.033 | 0 |  (0 transits with data) |
| 14.73443 d | 194 | 1 | 6.007 | 4 | unstable |

![Periodogram, Kepler](figures/residual_kepler.svg)

