# Kepler-1440

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 279917282 | 10 | 2 min | 166,925 | 2459391 to 2460559 |
| Kepler | kplr010908248 | 14 | 29 min | 51,502 | 2454965 to 2456424 |

## Kepler-1440 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 3.33) | — | — | — | — | — | — | — | not run |
| Kepler | 28 | folded (SNR 7.88) | — | 0.01009 +0.00104 −0.00095 | 88.65 +0.24 −0.19 | 0.748 +0.084 −0.125 | 31.66 +1.48 −1.29 | 6.554 +1.101 −1.017 | 102 +22 −18 | ok, 28 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.33; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 33 transits folded at one period: T0 2455705.26087 ± 0.00734, P 39.8614105 ± 0.000695 d, 102 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1440 b folded, Kepler](figures/Kepler-1440_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1440 b subtracted; 166,188 points over 1168.55 d, white noise 9074 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 93.41421 d | 5647 | 9.53 | 9.449 | 2 | alias (single event: one transit carries 79% of the SNR²) |
| 83.95711 d | 3257 | 8.08 | 8.789 | 4 | candidate (single event: one transit carries 52% of the SNR²; one transit deviates (epoch 4, 3.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.7σ; odd/even depths differ by 4.0σ (1699 and 4883 ppm): an eclipsing binary at 167.9142 d?) |
| 95.14089 d | 4182 | 6.33 | 8.683 | 3 | candidate (single event: one transit carries 73% of the SNR²; one transit deviates (epoch 3, 3.8σ; another planet's transit or a gap's edge?)) |
| 90.28695 d | 5093 | 4.48 | 8.386 | 2 | candidate (single event: one transit carries 66% of the SNR²) |
| 91.58025 d | 6345 | 3.51 | 8.258 | 2 | candidate (single event: one transit carries 56% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1440 b subtracted; 51,310 points over 1459.45 d, white noise 204.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 87.17736 d | 251.8 | 1.79 | 7.087 | 11 | candidate (single event: one transit carries 68% of the SNR²; one transit deviates (epoch 6, 6.1σ; another planet's transit or a gap's edge?)) |
| 74.85375 d | 182.4 | 2.45 | 6.306 | 13 | candidate (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 7, 6.5σ; another planet's transit or a gap's edge?)) |
| 70.15033 d | 160.8 | 2.62 | 6.205 | 15 | candidate (single event: one transit carries 76% of the SNR²; one transit deviates (epoch 7, 6.7σ; another planet's transit or a gap's edge?)) |
| 25.25436 d | 111.4 | 1.8 | 6.106 | 42 | candidate (single event: one transit carries 52% of the SNR²; one transit deviates (epoch 22, 7.6σ; another planet's transit or a gap's edge?)) |
| 48.17012 d | 108.6 | 3.47 | 5.911 | 22 | alias (single event: one transit carries 71% of the SNR²; one transit deviates (epoch 11, 7.5σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

