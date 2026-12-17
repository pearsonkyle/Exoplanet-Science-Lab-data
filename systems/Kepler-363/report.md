# Kepler-363

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 258349590 | 9 | 30 min, 2 min | 125,620 | 2458683 to 2460533 |
| Kepler | kplr006021193 | 17 | 29 min, 59 s | 274,237 | 2454954 to 2456391 |

## Kepler-363 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 64 | not recovered (fold SNR 2.62) | — | — | — | — | — | — | — | not run |
| Kepler | 260 | folded (SNR 10.6) | — | 0.00718 +0.00037 −0.00042 | 84.45 +0.94 −0.68 | 0.637 +0.059 −0.093 | 6.58 +0.27 −0.25 | 3.290 +0.238 −0.176 | 52 +5 −6 | ok, 257 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.62; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 288 transits folded at one period: T0 2455672.54444 ± 0.00317, P 3.6145968 ± 0.0000276 d, 46.9 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-363 b folded, Kepler](figures/Kepler-363_b_kepler_fold.svg)

## Kepler-363 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 32 | not recovered (fold SNR 3.51) | — | — | — | — | — | — | — | not run |
| Kepler | 130 | folded (SNR 17.8) | — | 0.01022 +0.00028 −0.00032 | 87.22 +0.48 −0.45 | 0.522 +0.061 −0.073 | 10.76 +0.47 −0.42 | 4.638 +0.097 −0.099 | 104 +6 −7 | ok, 126 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.51; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 141 transits folded at one period: T0 2455674.94285 ± 0.00415, P 7.5423416 ± 0.0000754 d, 95.6 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-363 c folded, Kepler](figures/Kepler-363_c_kepler_fold.svg)

## Kepler-363 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 20 | not recovered (fold SNR 2.35) | — | — | — | — | — | — | — | not run |
| Kepler | 82 | folded (SNR 24.1) | — | 0.01165 +0.00028 −0.00025 | 89.32 +0.47 −0.51 | 0.170 +0.121 −0.116 | 14.42 +0.28 −0.40 | 6.294 +0.089 −0.103 | 136 +7 −6 | ok, 82 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.35; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 90 transits folded at one period: T0 2455667.16671 ± 0.00565, P 11.9320865 ± 0.000162 d, 131 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-363 d folded, Kepler](figures/Kepler-363_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-363 b, Kepler-363 c, Kepler-363 d subtracted; 125,051 points over 1849.77 d, white noise 5467 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.9. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 72.87892 d | 2119 | 7.35 | 7.89 | 4 | alias (single event: one transit carries 60% of the SNR²) |
| 91.09488 d | 2107 | 9.48 | 7.698 | 3 | candidate (single event: one transit carries 65% of the SNR²) |
| 84.08141 d | 2793 | 2.68 | 7.247 | 4 | candidate (single event: one transit carries 59% of the SNR²) |
| 88.8952 d | 2450 | 6.77 | 7.036 | 2 | alias (single event: one transit carries 76% of the SNR²) |
| 60.72754 d | 2050 | 6.19 | 6.961 | 3 | alias (single event: one transit carries 68% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-363 b, Kepler-363 c, Kepler-363 d subtracted; 273,361 points over 1437.38 d, white noise 155.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.35. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.77763 d | 262.4 | 2.05 | 8.289 | 9 | threshold (single event: one transit carries 80% of the SNR²; inconsistent depths: χ²/dof 23.7; odd/even depths differ by 7.0σ; odd/even depths differ by 7.1σ (640 and 130 ppm): an eclipsing binary at 199.5553 d?) |
| 49.86147 d | 180.3 | 1.67 | 7.529 | 18 | alias (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 23, 12.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.1σ; odd/even depths differ by 3.1σ (254 and 105 ppm): an eclipsing binary at 99.7229 d?) |
| 33.26427 d | 83.15 | 3.19 | 6.255 | 30 | alias (single event: one transit carries 66% of the SNR²; inconsistent depths: χ²/dof 6.4) |
| 63.10794 d | 113.8 | 2.51 | 5.455 | 15 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 18, 11.6σ; another planet's transit or a gap's edge?)) |
| 26.69577 d | 79.66 | 2.13 | 5.23 | 34 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 43, 13.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.7σ; odd/even depths differ by 3.7σ (132 and 18 ppm): an eclipsing binary at 53.3915 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

