# Kepler-277

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 120961424 | 8 | 30 min, 10 min, 2 min | 66,744 | 2458683 to 2460533 |
| Kepler | kplr003939150 | 23 | 29 min, 59 s | 491,253 | 2454954 to 2456424 |

## Kepler-277 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 3.44) | — | — | — | — | — | — | — | not run |
| Kepler | 72 | folded (SNR 38.4) | — | 0.01353 +0.00023 −0.00023 | 89.37 +0.45 −0.60 | 0.183 +0.158 −0.128 | 16.61 +0.32 −0.72 | 7.931 +0.076 −0.068 | 183 +6 −6 | ok, 71 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.44; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 77 transits folded at one period: T0 2455685.39329 ± 0.00698, P 17.3241783 ± 0.000285 d, 185 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-277 b folded, Kepler](figures/Kepler-277_b_kepler_fold.svg)

## Kepler-277 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 4.36) | — | — | — | — | — | — | — | not run |
| Kepler | 36 | folded (SNR 30) | — | 0.01582 +0.00040 −0.00041 | 88.47 +0.18 −0.22 | 0.693 +0.048 −0.052 | 25.90 +1.52 −1.61 | 7.242 +0.158 −0.150 | 250 +13 −13 | ok, 36 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.36; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 40 transits folded at one period: T0 2455704.52857 ± 0.00625, P 33.0064810 ± 0.000486 d, 215 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-277 c folded, Kepler](figures/Kepler-277_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-277 b, Kepler-277 c subtracted; 66,349 points over 1849.77 d, white noise 5236 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.72. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 97.72455 d | 4615 | 7.32 | 10.26 | 2 | candidate (single event: one transit carries 85% of the SNR²) |
| 76.78097 d | 4592 | 7.32 | 10.21 | 2 | alias (single event: one transit carries 85% of the SNR²) |
| 74.46757 d | 4901 | 7.32 | 10.13 | 2 | candidate (single event: one transit carries 89% of the SNR²) |
| 69.57974 d | 4231 | 8.51 | 10.07 | 2 | candidate (single event: one transit carries 89% of the SNR²) |
| 53.74779 d | 3917 | 7.26 | 9.613 | 3 | candidate (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 19, -3.4σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-277 b, Kepler-277 c subtracted; 489,968 points over 1470.43 d, white noise 149.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.07. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 98.8177 d | 253.6 | 1.55 | 8.24 | 10 | candidate (single event: one transit carries 76% of the SNR²; one transit deviates (epoch 14, 11.1σ; another planet's transit or a gap's edge?)) |
| 64.52091 d | 139.9 | 2.26 | 7.497 | 18 | threshold (single event: one transit carries 67% of the SNR²; one transit deviates (epoch 15, 8.1σ; another planet's transit or a gap's edge?)) |
| 8.530488 d | 36.13 | 2.19 | 5.4 | 143 | alias |
| 10.04266 d | 45.63 | 1.59 | 5.379 | 122 | alias |
| 4.848352 d | 28.69 | 1.97 | 5.36 | 249 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

