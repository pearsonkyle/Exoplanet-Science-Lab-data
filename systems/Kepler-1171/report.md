# Kepler-1171

Built 2026-12-12 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 138888759 | 9 | 30 min, 2 min | 142,049 | 2458683 to 2460559 |
| Kepler | kplr003458028 | 26 | 29 min, 59 s | 712,447 | 2454954 to 2456424 |

## Kepler-1171 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 149 | part by part | — | 0.02447 +0.00125 −0.00128 | 84.54 +3.76 −4.88 | 0.176 +0.145 −0.121 | 1.78 +0.13 −0.08 | 6.644 +0.301 −0.483 | 599 +63 −61 | ok, 76 windows |
| Kepler | 713 | folded (SNR 20.7) | — | 0.01228 +0.00092 −0.00086 | 81.80 +5.36 −6.08 | 0.466 +0.222 −0.287 | 3.18 +0.40 −0.45 | 3.109 +0.278 −0.212 | 151 +23 −20 | ok, 119 windows |

TESS: too shallow to time transit by transit; each part searched for its local period and phase: T0 2459433.50596 ± null, P 1.4424303 ± 0.000085 d, 186 ppm in the fold.

Kepler: too shallow to time transit by transit; all 753 transits folded at one period: T0 2455688.36808 ± 0.00262, P 1.4425905 ± 0.00000889 d, 151 ppm in the fold.

TESS fit: 76 of 151 windows fitted (one in 2), to keep the fit under 60000 points.

Kepler fit: 119 of 709 windows fitted (one in 6), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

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
| 2.269475 d | 201.1 | 12.7 | 41.21 | 463 | threshold (secondary eclipse at phase 0.349, 38% of the transit's depth (SNR 15.6): a companion that bright is a star (eclipsing binary)) |
| 0.7565259 d | 128.3 | 8.29 | 36.89 | 1372 | threshold |
| 4.538923 d | 201 | 12.8 | 29.5 | 233 | alias (secondary eclipse at phase 0.490, 95% of the transit's depth (SNR 27.7): a companion that bright is a star (eclipsing binary)) |
| 1.513063 d | 130.3 | 8.27 | 26.56 | 691 | alias (secondary eclipse at phase 0.493, 97% of the transit's depth (SNR 25.5): a companion that bright is a star (eclipsing binary)) |
| 6.808551 d | 198.7 | 13.5 | 24.34 | 153 | residue (secondary eclipse at phase 0.673, 95% of the transit's depth (SNR 23.0): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

