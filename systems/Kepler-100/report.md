# Kepler-100

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159654016 | 9 | 30 min, 2 min | 149,969 | 2458683 to 2460559 |
| Kepler | kplr006521045 | 46 | 29 min, 59 s | 1,787,464 | 2454954 to 2456424 |

## Kepler-100 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 36 | not recovered (fold SNR 3.16) | — | — | — | — | — | — | — | not run |
| Kepler | 185 | folded (SNR 30.7) | — | 0.00764 +0.00027 −0.00030 | 87.96 +0.87 −0.61 | 0.378 +0.100 −0.153 | 10.60 +0.39 −0.38 | 4.637 +0.151 −0.142 | 58 +4 −5 | ok, 47 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.16; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 199 transits folded at one period: T0 2455689.31890 ± 0.00394, P 6.8870609 ± 0.0000639 d, 60.7 ppm in the fold.

Kepler fit: 47 of 185 windows fitted (one in 4), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

![Kepler-100 b folded, Kepler](figures/Kepler-100_b_kepler_fold.svg)

## Kepler-100 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 19 | folded (SNR 7.79) | — | 0.01550 +0.00102 −0.00098 | 89.23 +0.50 −0.60 | 0.212 +0.161 −0.139 | 15.74 +0.57 −0.51 | 6.098 +0.275 −0.260 | 240 +33 −29 | ok, 19 windows |
| Kepler | 98 | 95 | 6.27 | 0.01389 +0.00015 −0.00016 | 89.49 +0.34 −0.46 | 0.139 +0.121 −0.091 | 15.62 +0.15 −0.37 | 6.291 +0.028 −0.026 | 193 +4 −4 | ok, 24 windows |

TESS: too shallow to time transit by transit; all 23 transits folded at one period: T0 2459620.94253 ± 0.0081, P 12.8158711 ± 0.000192 d, 232 ppm in the fold.

Kepler fit: 24 of 95 windows fitted (one in 4), to keep the fit under 60000 points.

**All missions on one line:** 95 times over 4.0 yr; T0 2455686.453349 ± 0.000605, P 12.81591482 ± 2.1e-5 d; χ²ᵣ 2.488, scatter 11.53 min (median error 6.27 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 1844 ± 3600 ms/yr (ΔBIC 3.902).

![O − C of Kepler-100 c](figures/Kepler-100_c_oc.svg)

![Kepler-100 c folded, TESS](figures/Kepler-100_c_tess_fold.svg)

![Kepler-100 c folded, Kepler](figures/Kepler-100_c_kepler_fold.svg)

## Kepler-100 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 6 | not recovered (fold SNR 2.88) | — | — | — | — | — | — | — | not run |
| Kepler | 38 | folded (SNR 19.9) | — | 0.00937 +0.00040 −0.00040 | 88.61 +0.11 −0.10 | 0.757 +0.037 −0.035 | 31.32 +1.12 −1.10 | 5.801 +0.196 −0.406 | 88 +8 −7 | ok, 19 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.88; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 39 transits folded at one period: T0 2455693.64504 ± 0.00518, P 35.3332163 ± 0.000431 d, 74.7 ppm in the fold.

Kepler fit: 19 of 38 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

![Kepler-100 d folded, Kepler](figures/Kepler-100_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-100 b, Kepler-100 c, Kepler-100 d subtracted; 149,394 points over 1875.82 d, white noise 1492 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.29. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 77.69983 d | 508.8 | 7.03 | 6.27 | 2 | alias (single event: one transit carries 64% of the SNR²) |
| 95.82299 d | 534 | 5.96 | 6.107 | 2 | candidate (single event: one transit carries 65% of the SNR²) |
| 98.88892 d | 453.2 | 7.03 | 6.011 | 3 | candidate (single event: one transit carries 65% of the SNR²) |
| 80.69324 d | 489.7 | 4.62 | 5.737 | 3 | candidate |
| 5.4911 d | 225.5 | 1.16 | 5.075 | 39 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-100 b, Kepler-100 c, Kepler-100 d subtracted; 1,780,247 points over 1470.43 d, white noise 209.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.16. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 82.51196 d | 127.1 | 0.822 | 9.407 | 17 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 17, 41.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.3σ; odd/even depths differ by 6.7σ (223 and 42 ppm): an eclipsing binary at 165.0239 d?) |
| 67.27879 d | 84.41 | 1.47 | 8.627 | 20 | alias (single event: one transit carries 93% of the SNR²; inconsistent depths: χ²/dof 48.8; odd/even depths differ by 5.2σ; odd/even depths differ by 5.4σ (138 and 32 ppm): an eclipsing binary at 134.5576 d?) |
| 19.51999 d | 48.1 | 1.05 | 7.738 | 63 | candidate (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 75, 38.0σ; another planet's transit or a gap's edge?)) |
| 65.04878 d | 61.01 | 2.44 | 7.707 | 20 | alias (single event: one transit carries 82% of the SNR²; inconsistent depths: χ²/dof 32.7; odd/even depths differ by 6.7σ; odd/even depths differ by 6.9σ (8 and 118 ppm): an eclipsing binary at 130.0976 d?) |
| 19.84305 d | 32.65 | 1.94 | 6.736 | 62 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

