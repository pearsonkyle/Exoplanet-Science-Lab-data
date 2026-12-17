# Kepler-218

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271662623 | 9 | 30 min, 10 min, 2 min | 84,553 | 2458683 to 2460559 |
| Kepler | kplr009597345 | 29 | 29 min, 59 s | 960,555 | 2454965 to 2456391 |

## Kepler-218 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 65 | not recovered (fold SNR 2.71) | — | — | — | — | — | — | — | not run |
| Kepler | 334 | folded (SNR 40.4) | — | 0.01285 +0.00031 −0.00032 | 89.22 +0.53 −0.78 | 0.124 +0.122 −0.085 | 9.17 +0.18 −0.21 | 3.022 +0.050 −0.057 | 165 +8 −8 | ok, 110 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.71; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 353 transits folded at one period: T0 2455677.82837 ± 0.00268, P 3.6193088 ± 0.0000235 d, 169 ppm in the fold.

Kepler fit: 110 of 329 windows fitted (one in 3), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-218 b folded, Kepler](figures/Kepler-218_b_kepler_fold.svg)

## Kepler-218 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 2.62) | — | — | — | — | — | — | — | not run |
| Kepler | 22 | 21 | 8.36 | 0.02619 +0.00052 −0.00051 | 89.50 +0.13 −0.10 | 0.439 +0.067 −0.099 | 50.51 +2.14 −1.82 | 6.271 +0.086 −0.091 | 686 +28 −26 | ok, 21 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.62; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 11 windows (the model integrates over the longer exposure).

**All missions on one line:** 21 times over 3.5 yr; T0 2455767.714411 ± 0.001780, P 44.69948817 ± 1.9e-4 d; χ²ᵣ 2.902, scatter 11.53 min (median error 8.36 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -38890 ± 34800 ms/yr (ΔBIC -0.5874).

![O − C of Kepler-218 c](figures/Kepler-218_c_oc.svg)

**Velocities:** no useful velocities.

![Kepler-218 c folded, Kepler](figures/Kepler-218_c_kepler_fold.svg)

## Kepler-218 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 2.2) | — | — | — | — | — | — | — | not run |
| Kepler | 9 | 9 | 7.67 | 0.02373 +0.00041 −0.00043 | 89.90 +0.07 −0.07 | 0.183 +0.122 −0.120 | 99.62 +1.86 −2.67 | 9.588 +0.101 −0.099 | 563 +20 −20 | ok, 9 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.2; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 9 times over 3.4 yr; T0 2455834.326563 ± 0.001750, P 124.52484649 ± 4.8e-4 d; χ²ᵣ 0.7077, scatter 7.584 min (median error 7.67 min). No flag.

Period change (not significant): 49110 ± 115000 ms/yr (ΔBIC 2.014).

![O − C of Kepler-218 d](figures/Kepler-218_d_oc.svg)

**Velocities:** no useful velocities.

![Kepler-218 d folded, Kepler](figures/Kepler-218_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-218 b, Kepler-218 c, Kepler-218 d subtracted; 84,099 points over 1875.84 d, white noise 7347 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.97. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 97.56187 d | 16410 | 3.99 | 11.14 | 2 | candidate (single event: one transit carries 86% of the SNR²; odd/even depths differ by 3.1σ; odd/even depths differ by 3.1σ (20054 and 10498 ppm): an eclipsing binary at 195.1237 d?) |
| 75.11607 d | 7797 | 4.34 | 10.33 | 3 | alias (single event: one transit carries 70% of the SNR²; one transit deviates (epoch 9, 6.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.9σ; odd/even depths differ by 7.1σ (19103 and 5340 ppm): an eclipsing binary at 150.2321 d?) |
| 69.54896 d | 7575 | 6.6 | 10.1 | 2 | candidate (single event: one transit carries 50% of the SNR²) |
| 70.42224 d | 7023 | 5.12 | 9.947 | 3 | alias (single event: one transit carries 70% of the SNR²; inconsistent depths: χ²/dof 30.8) |
| 13.57523 d | 2892 | 4.22 | 8.477 | 14 | candidate (single event: one transit carries 53% of the SNR²; inconsistent depths: χ²/dof 11.4) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-218 b, Kepler-218 c, Kepler-218 d subtracted; 957,885 points over 1426.42 d, white noise 837.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.320099 d | 36.29 | 0.528 | 5.939 | 487 | candidate |
| 3.401308 d | 29.16 | 1.93 | 5.719 | 352 | alias |
| 1.738149 d | 35.34 | 0.684 | 5.706 | 368 | candidate |
| 35.11357 d | 75.71 | 2.93 | 5.701 | 34 | candidate |
| 2.118627 d | 23.18 | 1.79 | 5.528 | 560 | candidate (one transit deviates (epoch 520, 3.8σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

