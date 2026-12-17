# Kepler-239

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 138641300 | 2 | 2 min | 36,547 | 2460507 to 2460559 |
| Kepler | kplr005456651 | 14 | 29 min, 59 s | 195,656 | 2454965 to 2456391 |

## Kepler-239 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 4.05) | — | — | — | — | — | — | — | not run |
| Kepler | 69 | folded (SNR 38.7) | — | 0.02936 +0.00056 −0.00062 | 88.75 +0.17 −0.15 | 0.560 +0.046 −0.057 | 25.58 +1.02 −1.00 | 3.033 +0.044 −0.037 | 862 +33 −36 | ok, 66 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.05; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 81 transits folded at one period: T0 2455672.66747 ± 0.00258, P 11.7630584 ± 0.0000737 d, 827 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-239 b folded, Kepler](figures/Kepler-239_b_kepler_fold.svg)

## Kepler-239 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 2.88) | — | — | — | — | — | — | — | not run |
| Kepler | 16 | folded (SNR 17.6) | — | 0.03068 +0.00116 −0.00113 | 89.34 +0.04 −0.04 | 0.837 +0.018 −0.023 | 72.36 +2.72 −2.55 | 3.571 +0.141 −0.118 | 941 +73 −68 | ok, 16 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.88; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 20 transits folded at one period: T0 2455696.25887 ± 0.0029, P 56.2281909 ± 0.000396 d, 725 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-239 c folded, Kepler](figures/Kepler-239_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-239 b, Kepler-239 c subtracted; 36,386 points over 52.6538 d, white noise 48990 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 10.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 21.19988 d | 747300 | 0.524 | 53.04 | 1 |  (1 transit with data) |
| 20.65603 d | 755200 | 0.511 | 52.86 | 1 | threshold (1 transit with data) |
| 23.46516 d | 400200 | 0.492 | 39.18 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 1, 25.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 35.7σ; odd/even depths differ by 35.8σ (772826 and 44575 ppm): an eclipsing binary at 46.9303 d?) |
| 18.86652 d | 404400 | 0.472 | 38.38 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, -25.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 36.5σ; odd/even depths differ by 36.5σ (788756 and 21511 ppm): an eclipsing binary at 37.7330 d?) |
| 13.43354 d | 261600 | 0.537 | 32.59 | 3 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 2, 34.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 41.8σ; odd/even depths differ by 41.9σ (27154 and 742061 ppm): an eclipsing binary at 26.8671 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-239 b, Kepler-239 c subtracted; 194,999 points over 1426.42 d, white noise 391.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.37. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.27836 d | 241.9 | 0.9 | 6.168 | 10 | candidate |
| 52.11859 d | 284.5 | 2.23 | 5.392 | 15 | unstable (one transit deviates (epoch 20, 4.9σ; another planet's transit or a gap's edge?)) |
| 99.69606 d | 341.5 | 2.32 | 5.377 | 9 | candidate |
| 52.84925 d | 544.3 | 0.548 | 5.026 | 1 |  (1 transit with data) |
| 83.18939 d | 391.1 | 1.41 | 5.021 | 10 | alias (single event: one transit carries 62% of the SNR²; one transit deviates (epoch 11, 4.4σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

