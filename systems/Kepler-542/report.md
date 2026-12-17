# Kepler-542

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137484431 | 8 | 30 min, 10 min, 2 min | 69,819 | 2458683 to 2460559 |
| Kepler | kplr003446746 | 17 | 29 min, 59 s | 99,685 | 2454954 to 2456424 |

## Kepler-542 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 16 | not recovered (fold SNR 2.87) | — | — | — | — | — | — | — | not run |
| Kepler | 95 | folded (SNR 35.7) | — | 0.01502 +0.00038 −0.00037 | 89.20 +0.33 −0.25 | 0.358 +0.094 −0.142 | 25.82 +0.92 −1.02 | 3.708 +0.058 −0.080 | 226 +12 −11 | ok, 95 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.87; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 104 transits folded at one period: T0 2455691.38569 ± 0.0032, P 13.1449698 ± 0.0000991 d, 229 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-542 b folded, Kepler](figures/Kepler-542_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-542 b subtracted; 69,449 points over 1875.84 d, white noise 6023 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 26.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 94.4763 d | 159700 | 2.4 | 59.35 | 1 | threshold (1 transit with data) |
| 68.89873 d | 36520 | 5.81 | 36.44 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 37.1σ; another planet's transit or a gap's edge?)) |
| 81.63531 d | 38400 | 2.49 | 33.87 | 2 | threshold (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 0, 43.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 48.8σ; odd/even depths differ by 49.8σ (11386 and 158146 ppm): an eclipsing binary at 163.2706 d?) |
| 80.19283 d | 48230 | 1.76 | 33.07 | 2 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 41.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 48.0σ; odd/even depths differ by 48.1σ (8576 and 169147 ppm): an eclipsing binary at 160.3857 d?) |
| 66.22843 d | 39120 | 1.93 | 30.39 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 44.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 50.3σ; odd/even depths differ by 50.4σ (5851 and 164797 ppm): an eclipsing binary at 132.4569 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-542 b subtracted; 99,348 points over 1470.42 d, white noise 151.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.53. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 64.62696 d | 123.1 | 4.13 | 9.278 | 19 | alias (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 9, 16.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.0σ; odd/even depths differ by 4.0σ (172 and 65 ppm): an eclipsing binary at 129.2539 d?) |
| 61.51292 d | 101.6 | 5.65 | 9.103 | 20 | candidate (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 10, 17.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.0σ; odd/even depths differ by 6.0σ (31 and 165 ppm): an eclipsing binary at 123.0258 d?) |
| 69.1723 d | 114.3 | 3.83 | 8.462 | 20 | candidate (single event: one transit carries 83% of the SNR²; inconsistent depths: χ²/dof 17.8; odd/even depths differ by 6.1σ; odd/even depths differ by 6.2σ (201 and 35 ppm): an eclipsing binary at 138.3446 d?) |
| 62.43126 d | 101.4 | 4.43 | 8.381 | 22 | threshold (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 10, 16.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ; odd/even depths differ by 3.8σ (53 and 145 ppm): an eclipsing binary at 124.8625 d?) |
| 88.55711 d | 111.2 | 5.87 | 8.338 | 14 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 7, 16.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.8σ; odd/even depths differ by 6.0σ (210 and 50 ppm): an eclipsing binary at 177.1142 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

