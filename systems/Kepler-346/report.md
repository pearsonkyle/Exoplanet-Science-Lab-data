# Kepler-346

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158660363 | 2 | 2 min | 30,290 | 2460480 to 2460559 |
| Kepler | kplr009518318 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-346 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 4.01) | — | — | — | — | — | — | — | not run |
| Kepler | 208 | folded (SNR 35.4) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.01; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 223 transits folded at one period: T0 2455693.95194 ± 0.00131, P 6.5110996 ± 0.0000202 d, 608 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Kepler-346 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 0.74) | — | — | — | — | — | — | — | not run |
| Kepler | 55 | folded (SNR 26) | — | 0.03070 +0.00099 −0.00096 | 88.78 +0.07 −0.08 | 0.870 +0.014 −0.014 | 41.05 +1.82 −1.82 | 2.452 +0.064 −0.055 | 943 +62 −58 | ok, 44 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 0.74; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 61 transits folded at one period: T0 2455696.16304 ± 0.00197, P 23.8516161 ± 0.000111 d, 724 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-346 c folded, Kepler](figures/Kepler-346_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-346 b, Kepler-346 c subtracted; 30,115 points over 79.3179 d, white noise 30380 ppm; periods 0.5 to 29.305 d; the periodogram's noise floor is SNR 3.02. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 26.57621 d | 18510 | 6.13 | 7.551 | 2 | unstable (single event: one transit carries 84% of the SNR²) |
| 22.03868 d | 17220 | 6.19 | 6.804 | 2 | unstable (single event: one transit carries 100% of the SNR²) |
| 14.06752 d | 7878 | 6.37 | 6.269 | 4 | alias (single event: one transit carries 77% of the SNR²; one transit deviates (epoch 0, 3.9σ; another planet's transit or a gap's edge?)) |
| 14.51835 d | 8012 | 5.46 | 5.73 | 4 | candidate (single event: one transit carries 64% of the SNR²) |
| 3.62805 d | 3606 | 5.74 | 4.811 | 12 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-346 b, Kepler-346 c subtracted; 64,576 points over 1459.45 d, white noise 362 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 98.03255 d | 302.2 | 4.36 | 7.696 | 13 | alias (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 5, 12.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.0σ; odd/even depths differ by 5.9σ (545 and 87 ppm): an eclipsing binary at 196.0651 d?) |
| 86.60297 d | 315 | 3.86 | 7.665 | 13 | alias (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 5, 12.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.3σ; odd/even depths differ by 3.7σ (488 and 181 ppm): an eclipsing binary at 173.2059 d?) |
| 66.55019 d | 224.5 | 4.72 | 7.49 | 21 | threshold (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 7, 12.7σ; another planet's transit or a gap's edge?)) |
| 77.54205 d | 290.4 | 3.43 | 7.342 | 16 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 6, 11.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ; odd/even depths differ by 3.8σ (149 and 450 ppm): an eclipsing binary at 155.0841 d?) |
| 73.32193 d | 278.3 | 3.36 | 7.286 | 18 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 6, 11.9σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

