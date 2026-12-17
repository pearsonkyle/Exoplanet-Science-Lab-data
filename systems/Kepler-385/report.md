# Kepler-385

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27082352 | 4 | 2 min | 64,672 | 2460368 to 2460584 |
| Kepler | kplr011968463 | 22 | 29 min, 59 s | 568,037 | 2455185 to 2456424 |

## Kepler-385 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 3.12) | — | — | — | — | — | — | — | not run |
| Kepler | 106 | folded (SNR 21.9) | — | 0.01808 +0.00048 −0.00051 | 89.40 +0.42 −0.53 | 0.174 +0.146 −0.121 | 16.59 +0.59 −0.65 | 4.592 +0.177 −0.151 | 327 +17 −18 | ok, 106 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.12; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 115 transits folded at one period: T0 2455809.33709 ± 0.00389, P 10.0436994 ± 0.000109 d, 326 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-385 b folded, Kepler](figures/Kepler-385_b_kepler_fold.svg)

## Kepler-385 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 2.45) | — | — | — | — | — | — | — | not run |
| Kepler | 68 | folded (SNR 19.4) | — | 0.01803 +0.00053 −0.00049 | 89.63 +0.25 −0.37 | 0.137 +0.132 −0.094 | 21.23 +0.70 −0.67 | 5.477 +0.129 −0.206 | 325 +19 −17 | ok, 67 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.45; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 78 transits folded at one period: T0 2455811.39172 ± 0.00469, P 15.1620508 ± 0.000199 d, 332 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-385 c folded, Kepler](figures/Kepler-385_c_kepler_fold.svg)

## Kepler-385 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.43) | — | — | — | — | — | — | — | not run |
| Kepler | 18 | folded (SNR 10.4) | — | 0.01771 +0.00085 −0.00085 | 89.51 +0.19 −0.14 | 0.469 +0.105 −0.169 | 54.26 +3.14 −2.74 | 7.200 +0.239 −0.354 | 314 +31 −29 | ok, 18 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.43; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 22 transits folded at one period: T0 2455785.93907 ± 0.00718, P 56.4156415 ± 0.00113 d, 301 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-385 d folded, Kepler](figures/Kepler-385_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-385 b, Kepler-385 c, Kepler-385 d subtracted; 64,318 points over 216.64 d, white noise 43830 ppm; periods 0.5 to 58.675 d; the periodogram's noise floor is SNR 4.38. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 48.80585 d | 17900 | 5.18 | 6.384 | 2 | alias (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 0, 4.3σ; another planet's transit or a gap's edge?)) |
| 14.59107 d | 6586 | 6.18 | 5.803 | 7 | unstable (single event: one transit carries 61% of the SNR²; one transit deviates (epoch 1, 6.3σ; another planet's transit or a gap's edge?)) |
| 45.72685 d | 19520 | 1.75 | 5.612 | 3 | candidate (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 0, 4.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.1σ; odd/even depths differ by 3.1σ (8995 and 30803 ppm): an eclipsing binary at 91.4537 d?) |
| 49.36778 d | 21790 | 2.87 | 5.476 | 2 | candidate (single event: one transit carries 55% of the SNR²) |
| 11.47735 d | 4577 | 7.56 | 5.374 | 9 | alias (single event: one transit carries 63% of the SNR²; one transit deviates (epoch 1, 6.2σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-385 b, Kepler-385 c, Kepler-385 d subtracted; 566,458 points over 1238.55 d, white noise 441.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.09. Listed: 0.6467437 d (96.16 ppm, SNR 11.38, 567 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6467437 d | 96.16 | 0.933 | 11.38 | 567 | threshold |
| 6.063255 d | 149 | 3.18 | 10.65 | 172 | threshold |
| 27.90481 d | 231.5 | 5.31 | 10.32 | 40 | threshold |
| 1.293486 d | 112.3 | 0.954 | 9.499 | 284 | alias |
| 0.9701268 d | 82.72 | 1.03 | 8.412 | 446 | threshold (odd/even depths differ by 3.2σ; odd/even depths differ by 3.0σ (53 and 113 ppm): an eclipsing binary at 1.9403 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

