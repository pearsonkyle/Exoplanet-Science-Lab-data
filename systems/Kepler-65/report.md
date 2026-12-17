# Kepler-65

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 121731834 | 10 | 2 min | 181,732 | 2458683 to 2460559 |
| Kepler | kplr005866724 | 46 | 29 min, 59 s | 1,787,487 | 2454954 to 2456424 |

## Kepler-65 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 117 | not recovered (fold SNR 6.42) | — | — | — | — | — | — | — | not run |
| Kepler | 586 | folded (SNR 70.4) | — | 0.00894 +0.00022 −0.00024 | 88.16 +1.29 −1.51 | 0.167 +0.134 −0.116 | 5.21 +0.14 −0.15 | 3.132 +0.083 −0.061 | 80 +4 −4 | ok, not converged, 65 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.42; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 625 transits folded at one period: T0 2455688.39365 ± 0.00274, P 2.1549094 ± 0.0000139 d, 85.6 ppm in the fold.

Kepler fit: 65 of 585 windows fitted (one in 9), to keep the fit under 60000 points.

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-65 b folded, Kepler](figures/Kepler-65_b_kepler_fold.svg)

## Kepler-65 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 45 | folded (SNR 11.4) | — | 0.01676 +0.00071 −0.00073 | 88.48 +0.92 −0.87 | 0.275 +0.144 −0.165 | 10.29 +0.37 −0.33 | 4.227 +0.167 −0.170 | 281 +24 −24 | ok, 45 windows |
| Kepler | 218 | 216 | 2.37 | 0.01687 +0.00014 −0.00014 | 87.61 +0.57 −0.42 | 0.430 +0.058 −0.089 | 10.34 +0.42 −0.35 | 3.999 +0.011 −0.012 | 285 +5 −5 | ok, 44 windows |

TESS: too shallow to time transit by transit; all 50 transits folded at one period: T0 2459623.69274 ± 0.00395, P 5.8599802 ± 0.0000427 d, 261 ppm in the fold.

Kepler fit: 44 of 216 windows fitted (one in 5), to keep the fit under 60000 points.

**All missions on one line:** 216 times over 4.0 yr; T0 2455744.412140 ± 0.000130, P 5.85993895 ± 2.0e-6 d; χ²ᵣ 1.535, scatter 3.334 min (median error 2.37 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -254.1 ± 345 ms/yr (ΔBIC 4.543).

![O − C of Kepler-65 c](figures/Kepler-65_c_oc.svg)

**Velocities:** no useful velocities.

![Kepler-65 c folded, TESS](figures/Kepler-65_c_tess_fold.svg)

![Kepler-65 c folded, Kepler](figures/Kepler-65_c_kepler_fold.svg)

## Kepler-65 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 32 | not recovered (fold SNR 2.84) | — | — | — | — | — | — | — | not run |
| Kepler | 153 | 132 | 11.3 | 0.01036 +0.00019 −0.00017 | 87.61 +0.37 −0.32 | 0.534 +0.052 −0.067 | 12.82 +0.50 −0.47 | 4.158 +0.073 −0.058 | 107 +4 −4 | ok, 33 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.84; 7.1 and above the same search at other phases are needed).

Kepler fit: 33 of 132 windows fitted (one in 4), to keep the fit under 60000 points.

**All missions on one line:** 132 times over 3.9 yr; T0 2455710.933861 ± 0.000941, P 8.13125043 ± 1.9e-5 d; χ²ᵣ 2.802, scatter 19.89 min (median error 11.3 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 896.1 ± 3480 ms/yr (ΔBIC 4.698).

![O − C of Kepler-65 d](figures/Kepler-65_d_oc.svg)

**Velocities:** no useful velocities.

![Kepler-65 d folded, Kepler](figures/Kepler-65_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-65 b, Kepler-65 c, Kepler-65 d subtracted; 180,980 points over 1875.85 d, white noise 1452 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.52. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 85.98901 d | 634.6 | 4.32 | 7.547 | 3 | candidate (single event: one transit carries 69% of the SNR²) |
| 69.06482 d | 730.7 | 4.32 | 7.149 | 2 | alias (single event: one transit carries 81% of the SNR²) |
| 62.96097 d | 583.6 | 6.51 | 6.934 | 3 | candidate (single event: one transit carries 80% of the SNR²; odd/even depths differ by 3.3σ (979 and 388 ppm): an eclipsing binary at 125.9219 d?) |
| 97.33791 d | 980.8 | 2.2 | 6.755 | 2 | alias (single event: one transit carries 77% of the SNR²) |
| 80.09618 d | 517.3 | 5.09 | 6.733 | 3 | candidate (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 22, 3.3σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-65 b, Kepler-65 c, Kepler-65 d subtracted; 1,781,108 points over 1470.43 d, white noise 192.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.01. Listed: 85.57764 d (157.2 ppm, SNR 12.24, 13 transits); 55.81197 d (92.46 ppm, SNR 9.636, 22 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 85.57764 d | 157.2 | 0.828 | 12.24 | 13 | threshold (single event: one transit carries 96% of the SNR²; inconsistent depths: χ²/dof 187.5; odd/even depths differ by 7.9σ; odd/even depths differ by 8.1σ (281 and 70 ppm): an eclipsing binary at 171.1553 d?) |
| 55.81197 d | 92.46 | 0.872 | 9.636 | 22 | threshold (single event: one transit carries 96% of the SNR²; inconsistent depths: χ²/dof 110.7; odd/even depths differ by 7.3σ; odd/even depths differ by 7.1σ (31 and 167 ppm): an eclipsing binary at 111.6239 d?) |
| 8.130869 d | 14.26 | 6.92 | 8.89 | 153 | residue (inconsistent depths: χ²/dof 2.3) |
| 38.7216 d | 50.24 | 1.71 | 8.14 | 33 | threshold (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 37, 37.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.6σ; odd/even depths differ by 3.3σ (75 and 34 ppm): an eclipsing binary at 77.4432 d?) |
| 35.15365 d | 38.29 | 3.06 | 8.124 | 35 | threshold (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 41, 31.9σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

