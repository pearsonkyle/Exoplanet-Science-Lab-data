# Kepler-104

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158553540 | 10 | 30 min, 10 min, 2 min | 101,486 | 2458683 to 2460559 |
| Kepler | kplr006678383 | 42 | 29 min, 59 s | 1,617,839 | 2454954 to 2456424 |

## Kepler-104 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 23 | not recovered (fold SNR 2.89) | — | — | — | — | — | — | — | not run |
| Kepler | 102 | 99 | 3.57 | 0.02102 +0.00068 −0.00073 | 87.82 +1.16 −0.71 | 0.593 +0.109 −0.267 | 15.61 +2.74 −1.71 | 4.649 +0.042 −0.049 | 442 +29 −30 | ok, 33 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.89; 7.1 and above the same search at other phases are needed).

Kepler fit: 33 of 99 windows fitted (one in 3), to keep the fit under 60000 points.

**All missions on one line:** 99 times over 4.0 yr; T0 2455656.266601 ± 0.000245, P 11.42755605 ± 7.2e-6 d; χ²ᵣ 1.124, scatter 4.261 min (median error 3.57 min). No flag.

No period stands out in the O − C.

Period change (not significant): -1409 ± 1220 ms/yr (ΔBIC 3.104).

![O − C of Kepler-104 b](figures/Kepler-104_b_oc.svg)

![Kepler-104 b folded, Kepler](figures/Kepler-104_b_kepler_fold.svg)

## Kepler-104 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 13 | not recovered (fold SNR 3.08) | — | — | — | — | — | — | — | not run |
| Kepler | 46 | 46 | 4.05 | 0.02023 +0.00037 −0.00038 | 88.93 +0.37 −0.32 | 0.520 +0.100 −0.148 | 27.76 +2.42 −2.23 | 5.722 +0.032 −0.029 | 409 +15 −15 | ok, 46 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.08; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 44 windows (the model integrates over the longer exposure).

**All missions on one line:** 46 times over 4.0 yr; T0 2455652.096042 ± 0.000752, P 23.66834740 ± 4.5e-5 d; χ²ᵣ 3.43, scatter 10.24 min (median error 4.05 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -9649 ± 7540 ms/yr (ΔBIC -1.787).

![O − C of Kepler-104 c](figures/Kepler-104_c_oc.svg)

![Kepler-104 c folded, Kepler](figures/Kepler-104_c_kepler_fold.svg)

## Kepler-104 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 2.73) | — | — | — | — | — | — | — | not run |
| Kepler | 22 | 22 | 3.7 | 0.02296 +0.00061 −0.00046 | 89.42 +0.34 −0.26 | 0.488 +0.141 −0.265 | 48.27 +5.63 −5.20 | 7.356 +0.060 −0.046 | 527 +29 −21 | ok, 22 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.73; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 22 windows (the model integrates over the longer exposure).

**All missions on one line:** 22 times over 3.5 yr; T0 2455776.908384 ± 0.000588, P 51.75518673 ± 8.2e-5 d; χ²ᵣ 1.381, scatter 4.488 min (median error 3.7 min). No flag.

No period stands out in the O − C.

Period change (not significant): -26740 ± 14800 ms/yr (ΔBIC -1.404).

![O − C of Kepler-104 d](figures/Kepler-104_d_oc.svg)

![Kepler-104 d folded, Kepler](figures/Kepler-104_d_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-104 b, Kepler-104 c, Kepler-104 d subtracted; 100,939 points over 1875.84 d, white noise 2573 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.94. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.99182 d | 2696 | 2.19 | 7.582 | 4 | candidate |
| 86.11981 d | 1287 | 7.23 | 6.82 | 4 | candidate |
| 96.52765 d | 1539 | 7.23 | 6.468 | 3 | candidate (single event: one transit carries 62% of the SNR²) |
| 14.47102 d | 627.8 | 6.93 | 6.063 | 16 | candidate |
| 8.054438 d | 1200 | 0.72 | 5.538 | 29 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-104 b, Kepler-104 c, Kepler-104 d subtracted; 1,613,245 points over 1470.43 d, white noise 431.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.22. Listed: 88.34592 d (70.31 ppm, SNR 10.18, 10 transits); 76.16254 d (53.37 ppm, SNR 9.405, 15 transits); 93.69147 d (97.08 ppm, SNR 9.206, 13 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 88.34592 d | 70.31 | 8.46 | 10.18 | 10 | threshold (single event: one transit carries 90% of the SNR²; inconsistent depths: χ²/dof 42.6; odd/even depths differ by 4.7σ; odd/even depths differ by 4.7σ (39 and 104 ppm): an eclipsing binary at 176.6918 d?) |
| 76.16254 d | 53.37 | 8.05 | 9.405 | 15 | threshold (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 11, 18.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.6σ; odd/even depths differ by 4.7σ (83 and 29 ppm): an eclipsing binary at 152.3251 d?) |
| 93.69147 d | 97.08 | 2.98 | 9.206 | 13 | threshold (single event: one transit carries 62% of the SNR²; inconsistent depths: χ²/dof 27.7; odd/even depths differ by 8.6σ; odd/even depths differ by 8.3σ (196 and 20 ppm): an eclipsing binary at 187.3829 d?) |
| 71.28795 d | 45.46 | 9.28 | 8.864 | 16 | threshold (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 12, 18.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.9σ; odd/even depths differ by 3.8σ (25 and 64 ppm): an eclipsing binary at 142.5759 d?) |
| 53.41565 d | 40.14 | 7.76 | 8.019 | 20 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 17, 19.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.7σ; odd/even depths differ by 4.4σ (61 and 17 ppm): an eclipsing binary at 106.8313 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

