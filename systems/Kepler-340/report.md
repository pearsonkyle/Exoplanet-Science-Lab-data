# Kepler-340

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 184247532 | 8 | 30 min, 10 min, 2 min | 68,578 | 2458683 to 2460559 |
| Kepler | kplr005202905 | 15 | 29 min | 52,283 | 2454954 to 2456424 |

## Kepler-340 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 16 | not recovered (fold SNR 3.28) | — | — | — | — | — | — | — | not run |
| Kepler | 75 | folded (SNR 8.92) | — | 0.01276 +0.00078 −0.00081 | 88.75 +0.68 −0.47 | 0.399 +0.134 −0.214 | 18.06 +0.74 −0.72 | 5.888 +0.238 −0.422 | 163 +21 −20 | ok, 74 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.28; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 82 transits folded at one period: T0 2455689.11854 ± 0.00674, P 14.8445576 ± 0.000236 d, 158 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-340 b folded, Kepler](figures/Kepler-340_b_kepler_fold.svg)

## Kepler-340 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 3.12) | — | — | — | — | — | — | — | not run |
| Kepler | 49 | folded (SNR 12) | — | 0.01596 +0.00072 −0.00073 | 89.08 +0.44 −0.31 | 0.386 +0.120 −0.183 | 24.17 +0.95 −0.90 | 6.751 +0.285 −0.282 | 255 +24 −23 | ok, 48 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.12; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 54 transits folded at one period: T0 2455685.02451 ± 0.00561, P 22.8246300 ± 0.000302 d, 250 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-340 c folded, Kepler](figures/Kepler-340_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-340 b, Kepler-340 c subtracted; 68,241 points over 1875.84 d, white noise 2650 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 13.7. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.46861 d | 29130 | 4.5 | 34.47 | 1 | threshold (1 transit with data; odd/even depths differ by 14.0σ (3892 and 29229 ppm): an eclipsing binary at 190.9372 d?) |
| 68.86592 d | 36090 | 0.687 | 29.67 | 1 | threshold (1 transit with data) |
| 89.11128 d | 16430 | 2.99 | 27.28 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 32.9σ; another planet's transit or a gap's edge?)) |
| 97.2123 d | 16410 | 2.99 | 27.24 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 33.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 38.7σ; odd/even depths differ by 39.0σ (2111 and 55248 ppm): an eclipsing binary at 194.4246 d?) |
| 58.47158 d | 14310 | 3.49 | 25.93 | 3 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 24.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 30.0σ; odd/even depths differ by 33.2σ (2463 and 37575 ppm): an eclipsing binary at 116.9432 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-340 b, Kepler-340 c subtracted; 52,189 points over 1470.42 d, white noise 483.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 1.52. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.5691985 d | 323.6 | 0.901 | 36.85 | 0 | threshold (0 transits with data) |
| 0.6640658 d | 322.8 | 0.937 | 34.5 | 0 | threshold (0 transits with data) |
| 0.7589299 d | 311.7 | 0.965 | 31.85 | 0 | threshold (0 transits with data) |
| 0.8537967 d | 322.3 | 0.921 | 30.36 | 0 | threshold (0 transits with data) |
| 0.9486614 d | 329.9 | 0.918 | 29.44 | 0 | threshold (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)
