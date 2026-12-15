# Kepler-1618

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271546110 | 8 | 30 min, 10 min, 2 min | 82,820 | 2458683 to 2460559 |
| Kepler | kplr009412623 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1618 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 33 | part by part | — | 0.03857 +0.00033 −0.00073 | 88.40 +1.06 −1.37 | 0.284 +0.235 −0.188 | 10.07 +0.65 −0.67 | 4.551 +0.453 −0.448 | 1488 +26 −55 | ok, 36 windows |
| Kepler | 220 | folded (SNR 9.08) | — | 0.00714 +0.00048 −0.00054 | 86.62 +1.14 −0.83 | 0.584 +0.110 −0.191 | 9.82 +0.58 −0.62 | 3.928 +0.389 −0.382 | 51 +7 −7 | ok, 215 windows |

TESS: too shallow to time transit by transit; each part searched for its local period and phase: T0 2458697.67371 ± null, P 6.1265286 ± 0.000544 d, 1380 ppm in the fold.

Kepler: too shallow to time transit by transit; all 237 transits folded at one period: T0 2455691.76888 ± 0.00326, P 6.1083365 ± 0.0000473 d, 58.5 ppm in the fold.

TESS fit: rprs sits at the edge of its prior.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1618 b folded, TESS](figures/Kepler-1618_b_tess_fold.svg)

![Kepler-1618 b folded, Kepler](figures/Kepler-1618_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1618 b subtracted; 81,432 points over 1874.51 d, white noise 6119 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.97. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 61.72681 d | 42320 | 1.31 | 13.38 | 2 | alias (single event: one transit carries 77% of the SNR²; one transit deviates (epoch 26, 5.7σ; another planet's transit or a gap's edge?)) |
| 84.46826 d | 42190 | 1.31 | 13.37 | 2 | alias (single event: one transit carries 77% of the SNR²; one transit deviates (epoch 19, 5.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.9σ; odd/even depths differ by 7.1σ (74325 and 26527 ppm): an eclipsing binary at 168.9365 d?) |
| 94.40571 d | 41490 | 1.31 | 13.33 | 2 | candidate (single event: one transit carries 77% of the SNR²; one transit deviates (epoch 17, 5.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.0σ; odd/even depths differ by 7.1σ (74325 and 26527 ppm): an eclipsing binary at 188.8114 d?) |
| 80.55295 d | 19940 | 2.62 | 8.89 | 2 | alias (single event: one transit carries 73% of the SNR²) |
| 21.87699 d | 2347 | 2.62 | 4.713 | 11 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1618 b subtracted; 64,604 points over 1459.45 d, white noise 146.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.77. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 11.15891 d | 44.6 | 5.85 | 6.519 | 118 | candidate |
| 18.61765 d | 56.67 | 5.13 | 6.271 | 74 | candidate |
| 5.579094 d | 36.74 | 3.16 | 6.081 | 236 | alias |
| 9.308954 d | 37.17 | 5.25 | 5.833 | 145 | alias |
| 2.889566 d | 31.45 | 1.23 | 5.242 | 230 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

