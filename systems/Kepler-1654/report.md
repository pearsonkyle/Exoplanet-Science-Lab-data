# Kepler-1654

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr008410697 | 18 | 29 min | 65,261 | 2454954 to 2456424 |

## Kepler-1654 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 2 | 2 | 8.7 | 0.06915 +0.00061 −0.00063 | 89.99 +0.01 −0.02 | 0.065 +0.072 −0.047 | 337.16 +2.61 −3.03 | 19.441 +0.131 −0.134 | 4781 +85 −86 | ok, 2 windows |

**Timing:** 2 times: too few for a line.

**Velocities:** no useful velocities.

![Kepler-1654 b folded, Kepler](figures/Kepler-1654_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1654 b subtracted; 64,991 points over 1470.42 d, white noise 152.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.27. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 73.09046 d | 112.3 | 3.51 | 7.489 | 18 | threshold (single event: one transit carries 64% of the SNR²; one transit deviates (epoch 7, 6.8σ; another planet's transit or a gap's edge?)) |
| 82.13084 d | 106.4 | 3.94 | 7.073 | 16 | candidate (single event: one transit carries 65% of the SNR²; one transit deviates (epoch 6, 6.9σ; another planet's transit or a gap's edge?)) |
| 63.52434 d | 112.7 | 2.51 | 6.925 | 22 | candidate |
| 92.45716 d | 125.1 | 2.96 | 6.656 | 14 | candidate (single event: one transit carries 72% of the SNR²; one transit deviates (epoch 5, 6.5σ; another planet's transit or a gap's edge?)) |
| 75.94462 d | 103.3 | 3.01 | 6.548 | 20 | candidate (one transit deviates (epoch 4, 4.7σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

