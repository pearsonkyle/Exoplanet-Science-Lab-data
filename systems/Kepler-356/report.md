# Kepler-356

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137636895 | 8 | 30 min, 10 min, 2 min | 70,056 | 2458683 to 2460533 |
| Kepler | kplr002307415 | 18 | 29 min | 65,264 | 2454954 to 2456424 |

## Kepler-356 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 46 | not recovered (fold SNR 1.99) | — | — | — | — | — | — | — | not run |
| Kepler | 296 | folded (SNR 32.1) | — | 0.01038 +0.00029 −0.00026 | 86.46 +0.53 −0.51 | 0.561 +0.059 −0.066 | 9.10 +0.37 −0.35 | 3.279 +0.059 −0.097 | 108 +6 −5 | ok, 290 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.99; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 315 transits folded at one period: T0 2455689.96439 ± 0.00264, P 4.6126664 ± 0.0000287 d, 113 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-356 b folded, Kepler](figures/Kepler-356_b_kepler_fold.svg)

## Kepler-356 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 16 | not recovered (fold SNR 5.13) | — | — | — | — | — | — | — | not run |
| Kepler | 105 | folded (SNR 31) | — | 0.01408 +0.00028 −0.00028 | 87.52 +0.16 −0.15 | 0.791 +0.019 −0.024 | 18.25 +0.69 −0.67 | 3.493 +0.070 −0.067 | 198 +8 −8 | ok, 104 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 5.13; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 112 transits folded at one period: T0 2455688.08159 ± 0.00306, P 13.1216229 ± 0.0000947 d, 166 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-356 c folded, Kepler](figures/Kepler-356_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-356 b, Kepler-356 c subtracted; 69,670 points over 1849.77 d, white noise 3406 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 50.9. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 94.61591 d | 93140 | 4.81 | 98.73 | 1 | threshold (1 transit with data; odd/even depths differ by 76.1σ (2209 and 93093 ppm): an eclipsing binary at 189.2318 d?) |
| 68.18348 d | 94750 | 4.68 | 98.69 | 1 | threshold (1 transit with data) |
| 96.25523 d | 94760 | 4.68 | 98.64 | 1 | threshold (1 transit with data; odd/even depths differ by 54.2σ (3433 and 94631 ppm): an eclipsing binary at 192.5105 d?) |
| 83.73157 d | 36100 | 4.05 | 61 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 62.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 77.0σ; odd/even depths differ by 77.1σ (3155 and 99395 ppm): an eclipsing binary at 167.4631 d?) |
| 98.86887 d | 24140 | 4.04 | 50.36 | 3 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 73.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 84.0σ; odd/even depths differ by 84.4σ (2253 and 99466 ppm): an eclipsing binary at 197.7377 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-356 b, Kepler-356 c subtracted; 65,056 points over 1470.42 d, white noise 127.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.72726 d | 24.74 | 0.695 | 5.653 | 0 |  (0 transits with data) |
| 4.492207 d | 23.05 | 2.07 | 5.579 | 295 | unstable |
| 0.8636294 d | 16.69 | 0.684 | 5.339 | 0 |  (0 transits with data) |
| 2.316817 d | 16.34 | 1.66 | 4.984 | 567 | alias |
| 0.674528 d | 14.29 | 0.627 | 4.962 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

