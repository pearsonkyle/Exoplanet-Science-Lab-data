# Kepler-194

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 63070427 | 2 | 2 min | 33,680 | 2460507 to 2460559 |
| Kepler | kplr010600261 | 17 | 29 min | 64,814 | 2454965 to 2456424 |

## Kepler-194 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 22 | not recovered (fold SNR 2.2) | — | — | — | — | — | — | — | not run |
| Kepler | 649 | folded (SNR 26.5) | — | 0.01235 +0.00036 −0.00036 | 88.18 +1.27 −1.48 | 0.202 +0.161 −0.142 | 6.37 +0.20 −0.23 | 2.485 +0.072 −0.105 | 153 +9 −9 | ok, 485 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.2; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 685 transits folded at one period: T0 2455694.17294 ± 0.00199, P 2.0922646 ± 0.00000988 d, 170 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-194 b folded, Kepler](figures/Kepler-194_b_kepler_fold.svg)

## Kepler-194 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 3.16) | — | — | — | — | — | — | — | not run |
| Kepler | 78 | folded (SNR 39) | — | 0.02226 +0.00034 −0.00037 | 89.51 +0.32 −0.30 | 0.228 +0.126 −0.145 | 26.52 +0.64 −1.06 | 4.961 +0.041 −0.033 | 496 +15 −16 | ok, 78 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.16; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 84 transits folded at one period: T0 2455702.26369 ± 0.00431, P 17.3079770 ± 0.000177 d, 493 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-194 c folded, Kepler](figures/Kepler-194_c_kepler_fold.svg)

## Kepler-194 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.69) | — | — | — | — | — | — | — | not run |
| Kepler | 25 | folded (SNR 18.7) | — | 0.01945 +0.00052 −0.00058 | 89.72 +0.17 −0.15 | 0.274 +0.130 −0.162 | 56.06 +1.76 −2.44 | 7.053 +0.115 −0.109 | 378 +20 −22 | ok, 25 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.69; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 28 transits folded at one period: T0 2455684.49731 ± 0.00618, P 52.8153053 ± 0.000775 d, 351 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-194 d folded, Kepler](figures/Kepler-194_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-194 b, Kepler-194 c, Kepler-194 d subtracted; 33,518 points over 52.6539 d, white noise 17290 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.03. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 17.63306 d | 31850 | 0.431 | 7.747 | 2 | residue (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 2, 3.1σ; another planet's transit or a gap's edge?)) |
| 6.069398 d | 12880 | 0.475 | 5.603 | 6 | candidate (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 6, 3.9σ; another planet's transit or a gap's edge?)) |
| 11.62437 d | 10200 | 0.993 | 5.389 | 4 | alias |
| 2.45777 d | 5069 | 0.788 | 5.28 | 20 | candidate (single event: one transit carries 65% of the SNR²; one transit deviates (epoch 15, 5.7σ; another planet's transit or a gap's edge?)) |
| 1.169285 d | 4914 | 0.358 | 4.954 | 41 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-194 b, Kepler-194 c, Kepler-194 d subtracted; 64,611 points over 1459.45 d, white noise 310.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.15. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 20.55593 d | 200 | 0.866 | 6.23 | 0 |  (0 transits with data) |
| 3.785338 d | 75.53 | 0.91 | 5.462 | 0 |  (0 transits with data) |
| 2.045816 d | 41.14 | 1.61 | 5.39 | 635 | alias |
| 1.982811 d | 77.41 | 0.42 | 5.31 | 0 |  (0 transits with data) |
| 1.348534 d | 53.53 | 0.451 | 4.762 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

