# Kepler-605

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158423850 | 5 | 2 min | 84,973 | 2460313 to 2460559 |
| Kepler | kplr007595157 | 26 | 29 min, 59 s | 669,778 | 2454965 to 2456424 |

## Kepler-605 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 36 | not recovered (fold SNR 3.51) | — | — | — | — | — | — | — | not run |
| Kepler | 365 | folded (SNR 33.1) | — | 0.01618 +0.00050 −0.00046 | 85.59 +0.24 −0.27 | 0.822 +0.017 −0.019 | 10.70 +0.40 −0.41 | 1.448 +0.031 −0.030 | 262 +16 −15 | ok, 127 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.51; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 402 transits folded at one period: T0 2455692.88068 ± 0.00128, P 3.3835440 ± 0.0000103 d, 212 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-605 b folded, Kepler](figures/Kepler-605_b_kepler_fold.svg)

## Kepler-605 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 51 | not recovered (fold SNR 3.08) | — | — | — | — | — | — | — | not run |
| Kepler | 533 | folded (SNR 15.3) | — | 0.00768 +0.00073 −0.00066 | 88.25 +1.21 −1.56 | 0.256 +0.222 −0.178 | 8.34 +0.29 −0.30 | 2.086 +0.119 −0.178 | 59 +12 −10 | ok, 91 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.08; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 574 transits folded at one period: T0 2455694.60721 ± 0.00145, P 2.3589601 ± 0.00000814 d, 75.6 ppm in the fold.

Kepler fit: 91 of 182 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-605 c folded, Kepler](figures/Kepler-605_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-605 b, Kepler-605 c subtracted; 84,515 points over 246.344 d, white noise 17780 ppm; periods 0.5 to 90.487 d; the periodogram's noise floor is SNR 4.38. Listed: 66.14808 d (15140 ppm, SNR 10.02, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 66.14808 d | 15140 | 7.56 | 10.02 | 2 | candidate (single event: one transit carries 62% of the SNR²) |
| 49.61106 d | 15140 | 7.56 | 10.02 | 2 | alias (single event: one transit carries 62% of the SNR²) |
| 26.13887 d | 20290 | 0.857 | 9.19 | 5 | threshold (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 8, 6.0σ; another planet's transit or a gap's edge?)) |
| 25.14616 d | 32430 | 0.464 | 8.505 | 3 | candidate (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 9, 7.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.6σ; odd/even depths differ by 3.5σ (42248 and 13993 ppm): an eclipsing binary at 50.2923 d?) |
| 25.68137 d | 23570 | 0.55 | 7.613 | 4 | alias (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 8, 7.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.7σ; odd/even depths differ by 3.7σ (5207 and 30909 ppm): an eclipsing binary at 51.3627 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-605 b, Kepler-605 c subtracted; 668,091 points over 1459.45 d, white noise 194.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 59.0004 d | 359.3 | 0.508 | 7.764 | 8 | alias (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 14, 10.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.0σ) |
| 80.04874 d | 151.9 | 2.37 | 6.598 | 17 | alias (single event: one transit carries 66% of the SNR²; one transit deviates (epoch 10, 6.8σ; another planet's transit or a gap's edge?)) |
| 68.8118 d | 116.4 | 3.38 | 6.06 | 17 | alias (single event: one transit carries 62% of the SNR²; one transit deviates (epoch 12, 5.6σ; another planet's transit or a gap's edge?)) |
| 62.8349 d | 123.6 | 1.93 | 5.65 | 22 | alias (single event: one transit carries 51% of the SNR²; inconsistent depths: χ²/dof 5.0; odd/even depths differ by 3.2σ; odd/even depths differ by 3.4σ (48 and 196 ppm): an eclipsing binary at 125.6698 d?) |
| 1.462315 d | 38 | 0.501 | 5.253 | 295 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

