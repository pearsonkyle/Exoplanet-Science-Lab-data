# Kepler-381

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164884235 | 11 | 2 min | 190,690 | 2458683 to 2460559 |
| Kepler | kplr008013439 | 28 | 29 min, 59 s | 680,824 | 2454954 to 2456424 |

## Kepler-381 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 47 | not recovered (fold SNR 3.02) | — | — | — | — | — | — | — | not run |
| Kepler | 223 | folded (SNR 26.6) | — | 0.00569 +0.00016 −0.00018 | 87.44 +0.65 −0.50 | 0.436 +0.069 −0.099 | 9.75 +0.34 −0.34 | 4.008 +0.084 −0.081 | 32 +2 −2 | ok, 112 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.02; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 242 transits folded at one period: T0 2455688.26258 ± 0.00339, P 5.6290171 ± 0.000045 d, 32.7 ppm in the fold.

Kepler fit: 112 of 223 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-381 b folded, Kepler](figures/Kepler-381_b_kepler_fold.svg)

## Kepler-381 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 21 | not recovered (fold SNR 2.15) | — | — | — | — | — | — | — | not run |
| Kepler | 94 | folded (SNR 18.4) | — | 0.00692 +0.00021 −0.00024 | 87.28 +0.14 −0.14 | 0.821 +0.019 −0.022 | 17.24 +0.57 −0.53 | 3.465 +0.122 −0.122 | 48 +3 −3 | ok, 93 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.15; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 103 transits folded at one period: T0 2455689.20332 ± 0.00289, P 13.3916039 ± 0.0000912 d, 38.4 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-381 c folded, Kepler](figures/Kepler-381_c_kepler_fold.svg)

## Kepler-381 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 31 | not recovered (fold SNR 3.44) | — | — | — | — | — | — | — | not run |
| Kepler | 155 | folded (SNR 17.5) | — | 0.00719 +0.00051 −0.00049 | 85.71 +0.17 −0.17 | 0.937 +0.011 −0.012 | 12.54 +0.40 −0.43 | 1.859 +0.141 −0.133 | 52 +8 −7 | ok, 54 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.44; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 165 transits folded at one period: T0 2455689.22497 ± 0.00148, P 8.2563316 ± 0.0000288 d, 38.6 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-381 d folded, Kepler](figures/Kepler-381_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-381 b, Kepler-381 c, Kepler-381 d subtracted; 189,903 points over 1875.85 d, white noise 1159 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.74. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 94.19843 d | 668.4 | 3.54 | 6.677 | 2 | candidate (single event: one transit carries 55% of the SNR²) |
| 65.24624 d | 710 | 3.25 | 6.277 | 2 | candidate (single event: one transit carries 67% of the SNR²) |
| 96.34689 d | 604.8 | 2.99 | 5.71 | 2 | alias (single event: one transit carries 77% of the SNR²) |
| 83.40807 d | 460 | 4.96 | 5.709 | 2 | candidate (single event: one transit carries 65% of the SNR²) |
| 87.37988 d | 400.1 | 4.21 | 5.469 | 3 | candidate (single event: one transit carries 58% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-381 b, Kepler-381 c, Kepler-381 d subtracted; 677,426 points over 1470.43 d, white noise 39.65 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.58. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 84.60779 d | 378.2 | 0.6 | 31.6 | 5 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 17, 71.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 35.0σ; odd/even depths differ by 25.5σ (630 and 10 ppm): an eclipsing binary at 169.2156 d?) |
| 92.0136 d | 304.4 | 0.882 | 30.92 | 6 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 15, 69.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 34.7σ; odd/even depths differ by 26.2σ (574 and 47 ppm): an eclipsing binary at 184.0272 d?) |
| 78.21112 d | 294 | 0.849 | 30.18 | 6 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 18, 70.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 33.6σ; odd/even depths differ by 21.5σ (46 and 473 ppm): an eclipsing binary at 156.4222 d?) |
| 67.72206 d | 252.2 | 0.677 | 27.49 | 7 | residue (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 21, 72.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 29.5σ; odd/even depths differ by 21.7σ (439 and 38 ppm): an eclipsing binary at 135.4441 d?) |
| 65.37982 d | 222.7 | 0.867 | 26.44 | 7 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 22, 73.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 27.5σ; odd/even depths differ by 23.1σ (22 and 409 ppm): an eclipsing binary at 130.7596 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

