# Kepler-130

Built 2026-12-13 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 121603794 | 9 | 30 min, 2 min | 146,976 | 2458683 to 2460533 |
| Kepler | kplr005088536 | 29 | 29 min, 59 s | 844,981 | 2454954 to 2456424 |

## Kepler-130 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 27 | not recovered (fold SNR 2.57) | — | — | — | — | — | — | — | not run |
| Kepler | 130 | folded (SNR 25.3) | — | 0.00881 +0.00025 −0.00025 | 87.56 +0.23 −0.22 | 0.638 +0.038 −0.045 | 15.03 +0.51 −0.51 | 3.361 +0.081 −0.076 | 78 +5 −4 | ok, 68 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.57; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 151 transits folded at one period: T0 2455690.95010 ± 0.00295, P 8.4574337 ± 0.0000587 d, 65.2 ppm in the fold.

Kepler fit: 68 of 135 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-130 b folded, Kepler](figures/Kepler-130_b_kepler_fold.svg)

## Kepler-130 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 6.82) | — | — | — | — | — | — | — | not run |
| Kepler | 40 | 39 | 2.97 | 0.02333 +0.00018 −0.00017 | 89.27 +0.13 −0.12 | 0.425 +0.054 −0.065 | 33.26 +1.00 −0.99 | 5.882 +0.019 −0.017 | 544 +8 −8 | ok, 39 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.82; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 19 windows (the model integrates over the longer exposure).

**All missions on one line:** 39 times over 3.9 yr; T0 2455812.855804 ± 0.000381, P 27.50868090 ± 2.5e-5 d; χ²ᵣ 1.991, scatter 4.475 min (median error 2.97 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -3838 ± 4700 ms/yr (ΔBIC 2.336).

![O − C of Kepler-130 c](figures/Kepler-130_c_oc.svg)

**Velocities:** no useful velocities.

![Kepler-130 c folded, Kepler](figures/Kepler-130_c_kepler_fold.svg)

## Kepler-130 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 1.79) | — | — | — | — | — | — | — | not run |
| Kepler | 12 | folded (SNR 11.8) | — | 0.01269 +0.00384 −0.00196 | 89.22 +0.04 −0.03 | 0.971 +0.017 −0.020 | 71.02 +2.48 −2.33 | 2.730 +0.514 −0.454 | 161 +112 −46 | ok, 6 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.79; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 16 transits folded at one period: T0 2455646.78607 ± 0.00169, P 87.5180568 ± 0.000349 d, 127 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-130 d folded, Kepler](figures/Kepler-130_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-130 b, Kepler-130 c, Kepler-130 d subtracted; 146,390 points over 1849.77 d, white noise 2561 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.48. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 54.42101 d | 2401 | 1.73 | 10.11 | 4 | candidate (single event: one transit carries 69% of the SNR²; one transit deviates (epoch 20, 3.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.9σ; odd/even depths differ by 3.9σ (1751 and 3741 ppm): an eclipsing binary at 108.8420 d?) |
| 88.43389 d | 2280 | 3.13 | 10.11 | 3 | residue (single event: one transit carries 72% of the SNR²; one transit deviates (epoch 12, 3.6σ; another planet's transit or a gap's edge?)) |
| 58.95593 d | 2280 | 3.13 | 10.11 | 3 | candidate (single event: one transit carries 72% of the SNR²; one transit deviates (epoch 18, 3.6σ; another planet's transit or a gap's edge?)) |
| 99.46291 d | 3791 | 3.68 | 10.11 | 2 | alias (single event: one transit carries 87% of the SNR²) |
| 83.41601 d | 3083 | 2.42 | 9.373 | 3 | unstable (single event: one transit carries 92% of the SNR²; odd/even depths differ by 4.5σ (3778 and 1175 ppm): an eclipsing binary at 166.8320 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-130 b, Kepler-130 c, Kepler-130 d subtracted; 841,576 points over 1470.43 d, white noise 287.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.5. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 94.47585 d | 172.5 | 0.82 | 10.76 | 7 | alias (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 15, 28.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.4σ; odd/even depths differ by 8.5σ (325 and 50 ppm): an eclipsing binary at 188.9517 d?) |
| 95.38024 d | 173.2 | 0.835 | 10.06 | 8 | alias (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 15, 26.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.2σ; odd/even depths differ by 7.0σ (313 and 69 ppm): an eclipsing binary at 190.7605 d?) |
| 74.46168 d | 144.1 | 0.905 | 9.993 | 8 | alias (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 19, 26.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.6σ; odd/even depths differ by 5.9σ (234 and 67 ppm): an eclipsing binary at 148.9234 d?) |
| 32.29605 d | 61.23 | 1.42 | 8.625 | 39 | alias (single event: one transit carries 80% of the SNR²; inconsistent depths: χ²/dof 14.7) |
| 73.44739 d | 70.23 | 2.59 | 8.616 | 18 | threshold (single event: one transit carries 87% of the SNR²; inconsistent depths: χ²/dof 30.6; odd/even depths differ by 4.4σ; odd/even depths differ by 4.4σ (35 and 106 ppm): an eclipsing binary at 146.8948 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

