# Kepler-1479

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 377781254 | 11 | 30 min, 2 min | 152,418 | 2458683 to 2460559 |
| Kepler | kplr011651712 | 14 | 29 min | 51,504 | 2454965 to 2456424 |

## Kepler-1479 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 19 | not recovered (fold SNR 4.41) | — | — | — | — | — | — | — | not run |
| Kepler | 74 | folded (SNR 25.9) | — | 0.02018 +0.00074 −0.00072 | 87.57 +0.13 −0.15 | 0.884 +0.016 −0.016 | 20.80 +0.85 −0.87 | 2.715 +0.116 −0.109 | 407 +30 −29 | ok, 62 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.41; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 81 transits folded at one period: T0 2455700.09571 ± 0.00209, P 14.5326528 ± 0.0000721 d, 287 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1479 b folded, Kepler](figures/Kepler-1479_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1479 b subtracted; 151,638 points over 1875.84 d, white noise 7400 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.27. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.35642 d | 7348 | 2.76 | 8.594 | 2 | candidate (single event: one transit carries 73% of the SNR²; one transit deviates (epoch 0, 5.4σ; another planet's transit or a gap's edge?)) |
| 97.43952 d | 9558 | 1.2 | 8.032 | 2 | candidate (single event: one transit carries 77% of the SNR²; one transit deviates (epoch 0, 5.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.6σ; odd/even depths differ by 5.5σ (6445 and 23096 ppm): an eclipsing binary at 194.8790 d?) |
| 71.45565 d | 9558 | 1.2 | 8.032 | 2 | candidate (single event: one transit carries 77% of the SNR²; one transit deviates (epoch 0, 5.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.6σ; odd/even depths differ by 5.5σ (6445 and 23096 ppm): an eclipsing binary at 142.9113 d?) |
| 92.31885 d | 8920 | 1.96 | 7.967 | 2 | candidate (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 0, 5.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.8σ; odd/even depths differ by 6.0σ (5102 and 20779 ppm): an eclipsing binary at 184.6377 d?) |
| 94.31859 d | 3836 | 8.24 | 7.888 | 2 | candidate (single event: one transit carries 56% of the SNR²; one transit deviates (epoch 0, 3.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.6σ; odd/even depths differ by 3.7σ (3075 and 7913 ppm): an eclipsing binary at 188.6372 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1479 b subtracted; 51,335 points over 1459.45 d, white noise 185.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.7419189 d | 32.15 | 0.481 | 5.728 | 0 |  (0 transits with data) |
| 3.825275 d | 57.86 | 0.699 | 5.398 | 0 |  (0 transits with data) |
| 11.47148 d | 54.99 | 2.19 | 5.391 | 95 | candidate |
| 0.5579178 d | 27.25 | 0.439 | 5.312 | 0 |  (0 transits with data) |
| 2.676093 d | 42.99 | 0.826 | 5.237 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

