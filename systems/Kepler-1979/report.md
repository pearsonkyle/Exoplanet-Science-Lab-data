# Kepler-1979

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 122142813 | 3 | 2 min | 51,038 | 2460313 to 2460533 |
| Kepler | kplr003229150 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1979 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 1.95) | — | — | — | — | — | — | — | not run |
| Kepler | 74 | folded (SNR 22.9) | — | 0.08481 +0.00497 −0.00069 | 86.01 +0.08 −0.14 | 1.024 +0.007 −0.002 | 14.85 +0.17 −0.61 | 3.413 +0.150 −0.092 | 7193 +867 −117 | ok, not converged, 73 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.95; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 78 transits folded at one period: T0 2455686.37433 ± 0.00345, P 18.5085889 ± 0.000151 d, 504 ppm in the fold.

Kepler fit: The sampler stopped before it converged (max calls reached): the uncertainties are approximate.

Kepler fit: rprs sits at the edge of its prior.

Kepler fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1979 b folded, Kepler](figures/Kepler-1979_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1979 b subtracted; 50,724 points over 220.276 d, white noise 34960 ppm; periods 0.5 to 46.467 d; the periodogram's noise floor is SNR 4.48. Listed: 2.024061 d (10310 ppm, SNR 16.08, 34 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.024061 d | 10310 | 4.21 | 16.08 | 34 | threshold (inconsistent depths: χ²/dof 4.4) |
| 1.012224 d | 5725 | 4.32 | 12.83 | 70 | alias (inconsistent depths: χ²/dof 4.1; odd/even depths differ by 9.8σ; odd/even depths differ by 9.0σ (2116 and 10106 ppm): an eclipsing binary at 2.0244 d?) |
| 4.04856 d | 12350 | 3.59 | 12.75 | 18 | alias (inconsistent depths: χ²/dof 4.4; secondary eclipse at phase 0.499, 81% of the transit's depth (SNR 9.9): a companion that bright is a star (eclipsing binary)) |
| 6.072917 d | 13890 | 3.35 | 10.91 | 11 | alias (one transit deviates (epoch 33, 3.0σ; another planet's transit or a gap's edge?); secondary eclipse at phase 0.333, 86% of the transit's depth (SNR 9.5): a companion that bright is a star (eclipsing binary)) |
| 8.09824 d | 13920 | 3.39 | 10.17 | 9 | alias (one transit deviates (epoch 25, 2.3σ; another planet's transit or a gap's edge?); secondary eclipse at phase 0.747, 81% of the transit's depth (SNR 7.7): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1979 b subtracted; 64,570 points over 1459.45 d, white noise 480.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.25. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 44.70609 d | 347.3 | 3.25 | 9.334 | 32 | threshold |
| 89.41531 d | 511.4 | 2.21 | 8.414 | 17 | alias |
| 22.3529 d | 269.2 | 2.38 | 8.402 | 59 | alias (one transit deviates (epoch 47, -4.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.0σ; odd/even depths differ by 3.9σ (136 and 388 ppm): an eclipsing binary at 44.7058 d?) |
| 3.180639 d | 79.1 | 2.29 | 6.511 | 423 | candidate |
| 14.90262 d | 167.3 | 2.26 | 6.334 | 89 | alias (inconsistent depths: χ²/dof 1.8; odd/even depths differ by 3.2σ) |

![Periodogram, Kepler](figures/residual_kepler.svg)

