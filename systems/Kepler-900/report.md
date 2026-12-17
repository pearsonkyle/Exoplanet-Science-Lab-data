# Kepler-900

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 272278496 | 2 | 2 min | 33,429 | 2460507 to 2460559 |
| Kepler | kplr010022908 | 14 | 29 min | 51,731 | 2454965 to 2456424 |

## Kepler-900 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 1.87) | — | — | — | — | — | — | — | not run |
| Kepler | 157 | folded (SNR 32.1) | — | 0.02169 +0.00062 −0.00061 | 88.32 +0.19 −0.19 | 0.586 +0.047 −0.049 | 20.02 +0.73 −0.74 | 2.231 +0.043 −0.043 | 471 +27 −26 | ok, 75 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.87; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 169 transits folded at one period: T0 2455695.55865 ± 0.00181, P 6.9912864 ± 0.00003 d, 456 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-900 b folded, Kepler](figures/Kepler-900_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-900 b subtracted; 33,253 points over 52.6541 d, white noise 21770 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 2.98. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.00781 d | 6773 | 0.638 | 5.226 | 16 | candidate |
| 0.7745022 d | 5426 | 0.261 | 5.171 | 60 | candidate |
| 0.5506479 d | 3613 | 0.432 | 5.153 | 81 | candidate |
| 1.661667 d | 7187 | 0.299 | 4.947 | 27 | candidate |
| 1.633811 d | 3103 | 1.59 | 4.938 | 28 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-900 b subtracted; 51,562 points over 1459.45 d, white noise 314.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.5. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 75.76114 d | 260.7 | 3.31 | 6.435 | 12 | alias (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 2, 9.1σ; another planet's transit or a gap's edge?)) |
| 89.89875 d | 265.9 | 2.78 | 6.333 | 13 | candidate (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 2, 9.0σ; another planet's transit or a gap's edge?)) |
| 94.24368 d | 308.4 | 1.96 | 6.228 | 13 | alias (single event: one transit carries 76% of the SNR²; one transit deviates (epoch 2, 8.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.5σ; odd/even depths differ by 4.5σ (120 and 567 ppm): an eclipsing binary at 188.4874 d?) |
| 38.66352 d | 250.8 | 1.44 | 6 | 20 | candidate (single event: one transit carries 65% of the SNR²; one transit deviates (epoch 4, 7.3σ; another planet's transit or a gap's edge?)) |
| 74.5825 d | 292.8 | 1.95 | 5.966 | 14 | candidate (single event: one transit carries 76% of the SNR²; one transit deviates (epoch 2, 8.4σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

