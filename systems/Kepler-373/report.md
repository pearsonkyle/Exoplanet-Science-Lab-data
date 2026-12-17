# Kepler-373

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 299218776 | 5 | 2 min | 80,708 | 2460313 to 2460559 |
| Kepler | kplr012058204 | 27 | 29 min, 59 s | 680,364 | 2454965 to 2456424 |

## Kepler-373 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 21 | not recovered (fold SNR 3.88) | — | — | — | — | — | — | — | not run |
| Kepler | 225 | folded (SNR 22.3) | — | 0.01616 +0.00059 −0.00058 | 85.51 +0.42 −0.38 | 0.755 +0.037 −0.051 | 9.62 +0.43 −0.42 | 3.006 +0.164 −0.164 | 261 +20 −18 | ok, 110 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.88; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 244 transits folded at one period: T0 2455696.42463 ± 0.00242, P 5.5352891 ± 0.0000318 d, 202 ppm in the fold.

Kepler fit: 110 of 219 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-373 b folded, Kepler](figures/Kepler-373_b_kepler_fold.svg)

## Kepler-373 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 2.73) | — | — | — | — | — | — | — | not run |
| Kepler | 75 | folded (SNR 10.3) | — | 0.01643 +0.00104 −0.00116 | 87.37 +0.13 −0.16 | 0.924 +0.016 −0.017 | 20.10 +0.90 −0.91 | 2.698 +0.189 −0.220 | 270 +35 −37 | ok, 74 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.73; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 82 transits folded at one period: T0 2455695.97881 ± 0.00222, P 16.7260896 ± 0.0000881 d, 181 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-373 c folded, Kepler](figures/Kepler-373_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-373 b, Kepler-373 c subtracted; 80,240 points over 246.343 d, white noise 13640 ppm; periods 0.5 to 74.089 d; the periodogram's noise floor is SNR 4.47. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 21.47945 d | 16520 | 0.412 | 7.835 | 4 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 10, 6.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.7σ; odd/even depths differ by 5.4σ (6180 and 28785 ppm): an eclipsing binary at 42.9589 d?) |
| 12.89462 d | 11130 | 0.496 | 7.52 | 7 | alias (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 17, 7.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.3σ; odd/even depths differ by 4.8σ (18395 and 4095 ppm): an eclipsing binary at 25.7892 d?) |
| 19.32236 d | 13070 | 0.431 | 7.009 | 5 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 11, 7.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.2σ; odd/even depths differ by 5.2σ (24130 and 4644 ppm): an eclipsing binary at 38.6447 d?) |
| 5.157223 d | 4669 | 0.667 | 6.544 | 23 | unstable (single event: one transit carries 66% of the SNR²; one transit deviates (epoch 44, 7.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.0σ (2383 and 6705 ppm): an eclipsing binary at 10.3144 d?) |
| 16.28928 d | 9138 | 0.48 | 6.442 | 8 | unstable (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 14, 8.4σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-373 b, Kepler-373 c subtracted; 678,511 points over 1459.46 d, white noise 323.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.28. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.354981 d | 69.24 | 0.838 | 5.427 | 129 | alias |
| 2.368015 d | 51.26 | 1.03 | 5.308 | 222 | alias |
| 0.7607823 d | 51.79 | 0.328 | 5.297 | 570 | alias |
| 28.59051 d | 132.7 | 1.71 | 5.234 | 45 | alias |
| 4.437897 d | 62.33 | 1.27 | 5.206 | 199 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

