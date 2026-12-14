# Kepler-1068

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr009656252 | 15 | 29 min | 59,099 | 2455093 to 2456424 |

## Kepler-1068 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 71 | folded (SNR 34.8) | — | 0.03025 +0.00192 −0.00109 | 88.96 +0.66 −0.72 | 0.497 +0.206 −0.294 | 27.30 +3.33 −4.49 | 4.275 +0.087 −0.079 | 915 +120 −65 | ok, 70 windows |

Kepler: too shallow to time transit by transit; all 79 transits folded at one period: T0 2455757.29229 ± 0.00344, P 16.9233915 ± 0.000151 d, 892 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1068 b folded, Kepler](figures/Kepler-1068_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1068 b subtracted; 58,890 points over 1330.71 d, white noise 544.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.25. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 25.33039 d | 216.7 | 3.53 | 6.46 | 46 | alias (single event: one transit carries 55% of the SNR²; one transit deviates (epoch 2, 7.7σ; another planet's transit or a gap's edge?)) |
| 50.66085 d | 297.5 | 3.67 | 6.377 | 23 | candidate (single event: one transit carries 65% of the SNR²; one transit deviates (epoch 1, 7.3σ; another planet's transit or a gap's edge?)) |
| 68.13247 d | 278.2 | 5.87 | 6.322 | 16 | candidate (single event: one transit carries 77% of the SNR²; one transit deviates (epoch 0, 8.3σ; another planet's transit or a gap's edge?)) |
| 91.21649 d | 306 | 5.96 | 6.219 | 13 | alias (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 0, 8.3σ; another planet's transit or a gap's edge?)) |
| 11.57555 d | 205.5 | 1.5 | 5.986 | 100 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

