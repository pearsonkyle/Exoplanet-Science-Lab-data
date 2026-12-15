# Kepler-1720

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 272839596 | 4 | 2 min | 68,325 | 2460313 to 2460559 |
| Kepler | kplr010155434 | 16 | 29 min, 59 s | 338,963 | 2454965 to 2456424 |

## Kepler-1720 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 1.89) | — | — | — | — | — | — | — | not run |
| Kepler | 67 | folded (SNR 39.7) | — | 0.02566 +0.00072 −0.00074 | 88.73 +0.17 −0.17 | 0.630 +0.051 −0.060 | 28.46 +1.56 −1.29 | 2.765 +0.067 −0.082 | 659 +37 −38 | ok, 58 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.89; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 76 transits folded at one period: T0 2455699.77392 ± 0.00203, P 12.7063061 ± 0.0000611 d, 683 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1720 b folded, Kepler](figures/Kepler-1720_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1720 b subtracted; 67,957 points over 246.344 d, white noise 19880 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 4.36. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 30.61176 d | 13350 | 0.891 | 5.822 | 3 | candidate |
| 6.006454 d | 6794 | 0.601 | 5.672 | 17 | candidate |
| 5.461163 d | 5497 | 0.992 | 5.611 | 16 | candidate |
| 3.997193 d | 4408 | 0.972 | 5.525 | 24 | candidate |
| 21.23933 d | 8980 | 1.06 | 5.328 | 5 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1720 b subtracted; 338,034 points over 1459.46 d, white noise 280.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.89. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.64405 d | 1423 | 0.433 | 10.84 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 14, 11.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 15.9σ; odd/even depths differ by 14.9σ (340 and 5251 ppm): an eclipsing binary at 199.2881 d?) |
| 98.4384 d | 1241 | 0.515 | 10.84 | 2 | residue (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 14, 11.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 15.8σ; odd/even depths differ by 8.5σ (324 and 2328 ppm): an eclipsing binary at 196.8768 d?) |
| 84.72797 d | 1127 | 0.343 | 10.3 | 2 | residue (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 17, 9.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 14.0σ; odd/even depths differ by 19.8σ (7663 and 437 ppm): an eclipsing binary at 169.4559 d?) |
| 46.42965 d | 1146 | 0.281 | 10.06 | 5 | residue (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 31, 17.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.3σ; odd/even depths differ by 8.8σ (2242 and 295 ppm): an eclipsing binary at 92.8593 d?) |
| 67.79527 d | 1048 | 0.426 | 9.727 | 2 | residue (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 21, 11.6σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

