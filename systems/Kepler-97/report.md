# Kepler-97

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 399951991 | 12 | 30 min, 2 min | 159,074 | 2458683 to 2460559 |
| Kepler | kplr011075737 | 28 | 29 min, 59 s | 974,949 | 2454954 to 2456424 |

## Kepler-97 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 111 | not recovered (fold SNR 1.93) | — | — | — | — | — | — | — | not run |
| Kepler | 342 | folded (SNR 60.6) | — | 0.01328 +0.00035 −0.00033 | 87.29 +1.68 −1.45 | 0.385 +0.153 −0.230 | 8.09 +0.55 −0.67 | 2.296 +0.028 −0.025 | 176 +9 −9 | ok, not converged, 102 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.93; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 367 transits folded at one period: T0 2455687.71541 ± 0.00205, P 2.5866352 ± 0.0000125 d, 183 ppm in the fold.

Kepler fit: 102 of 304 windows fitted (one in 3), to keep the fit under 60000 points.

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-97 b folded, Kepler](figures/Kepler-97_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-97 b subtracted; 158,305 points over 1875.84 d, white noise 3746 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 18.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 38.69521 d | 8642 | 3.96 | 32.18 | 5 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 27, 107.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 111.7σ; odd/even depths differ by 114.1σ (118185 and 264 ppm): an eclipsing binary at 77.3904 d?) |
| 12.93474 d | 1940 | 5.03 | 23.24 | 26 | threshold (single event: one transit carries 60% of the SNR²; inconsistent depths: χ²/dof 930.9; odd/even depths differ by 4.1σ; odd/even depths differ by 4.1σ (2307 and 1615 ppm): an eclipsing binary at 25.8695 d?; secondary eclipse at phase 0.078, 67% of the transit's depth (SNR 16.6): a companion that bright is a star (eclipsing binary)) |
| 33.43824 d | 3629 | 4.45 | 22.59 | 9 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 32, 116.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 22.1σ; odd/even depths differ by 22.0σ (558 and 7667 ppm): an eclipsing binary at 66.8765 d?) |
| 34.47973 d | 4213 | 3.81 | 22.44 | 8 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 31, 113.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 44.9σ; odd/even depths differ by 44.9σ (21137 and 175 ppm): an eclipsing binary at 68.9595 d?) |
| 35.83784 d | 3443 | 4.35 | 22.24 | 9 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 29, 116.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 20.1σ; odd/even depths differ by 20.1σ (6711 and 478 ppm): an eclipsing binary at 71.6757 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-97 b subtracted; 971,843 points over 1470.43 d, white noise 486.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.36. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 77.55713 d | 195.8 | 0.886 | 6.563 | 7 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 18, 16.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.6σ; odd/even depths differ by 6.6σ (38 and 429 ppm): an eclipsing binary at 155.1143 d?) |
| 37.29118 d | 131.7 | 0.632 | 5.933 | 15 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 39, 18.4σ; another planet's transit or a gap's edge?)) |
| 93.10085 d | 52.47 | 8.23 | 5.887 | 8 | residue |
| 38.80058 d | 76.84 | 1.67 | 5.576 | 21 | residue |
| 99.79607 d | 116.1 | 1.94 | 5.558 | 8 | alias (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 10, 5.7σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

