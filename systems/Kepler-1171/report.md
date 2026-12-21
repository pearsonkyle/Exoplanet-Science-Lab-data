# Kepler-1171

Built 2026-12-21 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 138888759 | 9 | 30 min, 2 min | 142,049 | 2458683 to 2460559 |
| Kepler | kplr003458028 | 26 | 29 min, 59 s | 712,447 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 9 sectors; 5-95 % range 2.256 ppt. ZTF: none (south of its sky, or too bright).

## Kepler-1171 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 149 | part by part | — | 0.01723 +0.00144 −0.00128 | 79.36 +2.00 −1.82 | 0.609 +0.073 −0.095 | 3.29 +0.17 −0.15 | 2.826 +0.123 −0.166 | 297 +52 −43 | ok, 76 windows |
| Kepler | 713 | folded (SNR 20.7) | — | 0.01143 +0.00090 −0.00089 | 82.59 +4.44 −3.27 | 0.429 +0.158 −0.253 | 3.29 +0.15 −0.16 | 3.117 +0.223 −0.226 | 131 +21 −19 | ok, 119 windows |

TESS: too shallow to time transit by transit; each part searched for its local period and phase: T0 2459433.50596 ± null, P 1.4424303 ± 0.000085 d, 186 ppm in the fold.

Kepler: too shallow to time transit by transit; all 753 transits folded at one period: T0 2455688.36808 ± 0.00262, P 1.4425905 ± 0.00000889 d, 151 ppm in the fold.

TESS fit: 76 of 152 windows fitted (one in 2), to keep the fit under 60000 points.

Kepler fit: 119 of 712 windows fitted (one in 6), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (38 velocities: Gaia RVS, 38): the sets are too coarse for this planet: K < 2594 m/s, mass < 19.93 M Jup (95%), e held.

![Kepler-1171 b folded, TESS](figures/Kepler-1171_b_tess_fold.svg)

![Kepler-1171 b folded, Kepler](figures/Kepler-1171_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1171 b subtracted; 141,463 points over 1875.32 d, white noise 2257 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 10.7. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 86.89945 d | 2268 | 16 | 19.26 | 3 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 8, 15.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 18.2σ; odd/even depths differ by 18.6σ (376 and 4736 ppm): an eclipsing binary at 173.7989 d?) |
| 94.15038 d | 1561 | 17.4 | 16.5 | 3 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 7, 18.7σ; another planet's transit or a gap's edge?)) |
| 75.32031 d | 1561 | 17.4 | 16.5 | 3 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 9, 18.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 22.1σ; odd/even depths differ by 22.1σ (4886 and 246 ppm): an eclipsing binary at 150.6406 d?) |
| 80.70005 d | 1533 | 17.4 | 16.29 | 3 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 8, 18.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 11.4σ; odd/even depths differ by 11.3σ (70 and 2315 ppm): an eclipsing binary at 161.4001 d?) |
| 49.12065 d | 1355 | 17.4 | 15.12 | 4 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 14, 19.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 13.2σ; odd/even depths differ by 13.3σ (232 and 2618 ppm): an eclipsing binary at 98.2413 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1171 b subtracted; 709,655 points over 1470.43 d, white noise 277.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 1.64. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.269635 d | 237.1 | 6.85 | 36.11 | 460 | variability (secondary eclipse at phase 0.357, 65% of the transit's depth (SNR 23.5): a companion that bright is a star (eclipsing binary)) |
| 0.7565259 d | 150.9 | 4.91 | 34.56 | 1366 | variability |
| 4.539194 d | 227.9 | 8.59 | 27.41 | 232 | alias (secondary eclipse at phase 0.512, 94% of the transit's depth (SNR 25.4): a companion that bright is a star (eclipsing binary)) |
| 1.513063 d | 146 | 6.03 | 25.92 | 689 | alias (secondary eclipse at phase 0.470, 93% of the transit's depth (SNR 24.0): a companion that bright is a star (eclipsing binary)) |
| 6.808788 d | 221.6 | 9.82 | 23.24 | 153 | alias (secondary eclipse at phase 0.330, 98% of the transit's depth (SNR 22.6): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-1171 b subtracted; 851,111 points over 5605.61 d, white noise 289.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.77. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.269637 d | 234.5 | 6.85 | 42.67 | 555 | variability (secondary eclipse at phase 0.357, 65% of the transit's depth (SNR 27.6): a companion that bright is a star (eclipsing binary)) |
| 0.7565308 d | 151.2 | 4.91 | 41.06 | 1649 | variability |
| 4.539155 d | 227.8 | 8.59 | 32.86 | 282 | alias (secondary eclipse at phase 0.512, 92% of the transit's depth (SNR 29.7): a companion that bright is a star (eclipsing binary)) |
| 1.513052 d | 146.7 | 6.03 | 31.03 | 834 | alias (secondary eclipse at phase 0.470, 91% of the transit's depth (SNR 28.1): a companion that bright is a star (eclipsing binary)) |
| 6.808661 d | 218 | 9.82 | 27.15 | 186 | alias (secondary eclipse at phase 0.671, 98% of the transit's depth (SNR 27.0): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

