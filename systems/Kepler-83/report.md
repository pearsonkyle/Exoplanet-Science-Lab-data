# Kepler-83

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 123416515 | 5 | 2 min | 81,240 | 2458683 to 2460533 |
| Kepler | kplr007870390 | 30 | 29 min, 59 s | 909,609 | 2454965 to 2456424 |

## Kepler-83 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | not recovered (fold SNR 3.29) | — | — | — | — | — | — | — | not run |
| Kepler | 119 | folded (SNR 51) | — | 0.04374 +0.00107 −0.00241 | 87.64 +0.86 −0.38 | 0.795 +0.038 −0.155 | 19.19 +5.14 −1.80 | 2.636 +0.075 −0.108 | 1913 +95 −205 | ok, not converged, 116 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.29; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 130 transits folded at one period: T0 2455692.64619 ± 0.0021, P 9.7704500 ± 0.0000486 d, 1550 ppm in the fold.

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-83 b folded, Kepler](figures/Kepler-83_b_kepler_fold.svg)

## Kepler-83 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 3.94) | — | — | — | — | — | — | — | not run |
| Kepler | 58 | folded (SNR 28.8) | — | 0.03270 +0.00148 −0.00109 | 89.54 +0.30 −0.56 | 0.352 +0.290 −0.226 | 43.14 +3.14 −7.25 | 3.420 +0.140 −0.098 | 1070 +99 −70 | ok, 58 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.94; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 64 transits folded at one period: T0 2455704.22020 ± 0.00288, P 20.0902474 ± 0.000138 d, 1050 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-83 c folded, Kepler](figures/Kepler-83_c_kepler_fold.svg)

## Kepler-83 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 21 | not recovered (fold SNR 3.82) | — | — | — | — | — | — | — | not run |
| Kepler | 223 | folded (SNR 36.6) | — | 0.02881 +0.00098 −0.00088 | 89.09 +0.59 −0.91 | 0.281 +0.216 −0.180 | 17.41 +0.74 −1.74 | 2.243 +0.054 −0.044 | 830 +57 −50 | ok, not converged, 58 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.82; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 243 transits folded at one period: T0 2455693.21580 ± 0.00188, P 5.1698028 ± 0.000023 d, 848 ppm in the fold.

Kepler fit: 58 of 115 windows fitted (one in 2), to keep the fit under 60000 points.

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-83 d folded, Kepler](figures/Kepler-83_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-83 b, Kepler-83 c, Kepler-83 d subtracted; 80,825 points over 1849.78 d, white noise 28660 ppm; periods 0.5 to 74.089 d; the periodogram's noise floor is SNR 6.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 68.39861 d | 9353 | 4.37 | 6.444 | 4 | untested |
| 4.663396 d | 6959 | 1.26 | 6.042 | 22 | unstable |
| 11.39976 d | 11120 | 0.908 | 5.947 | 11 | candidate |
| 34.97472 d | 7513 | 7.15 | 5.929 | 3 | candidate (single event: one transit carries 69% of the SNR²) |
| 36.93694 d | 14630 | 1.33 | 5.541 | 4 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-83 b, Kepler-83 c, Kepler-83 d subtracted; 907,339 points over 1459.46 d, white noise 2841 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.47. Listed: 85.19285 d (1049 ppm, SNR 11.7, 15 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 85.19285 d | 1049 | 2.21 | 11.7 | 15 | threshold (single event: one transit carries 79% of the SNR²; inconsistent depths: χ²/dof 55.4) |
| 42.59833 d | 596.5 | 2.22 | 9.447 | 29 | alias (single event: one transit carries 78% of the SNR²; inconsistent depths: χ²/dof 30.7; odd/even depths differ by 5.9σ; odd/even depths differ by 5.9σ (212 and 962 ppm): an eclipsing binary at 85.1967 d?) |
| 90.20417 d | 915.2 | 2.27 | 9.132 | 12 | threshold (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 11, 24.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.2σ) |
| 70.08343 d | 812.9 | 1.9 | 8.919 | 16 | threshold (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 14, 25.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.1σ; odd/even depths differ by 4.1σ (481 and 1235 ppm): an eclipsing binary at 140.1669 d?) |
| 98.18542 d | 839.4 | 2.31 | 8.87 | 13 | threshold (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 10, 25.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.1σ; odd/even depths differ by 7.0σ (284 and 1617 ppm): an eclipsing binary at 196.3708 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

