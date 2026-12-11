# KOI-94

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 273231214 | 9 | 2 min | 163,273 | 2458683 to 2460559 |
| Kepler | kplr006462863 | 24 | 29 min, 59 s | 876,947 | 2454965 to 2456424 |

## KOI-94 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 61 | not recovered (fold SNR 4.36) | — | — | — | — | — | — | — | not run |
| Kepler | 171 | folded (SNR 36.5) | — | 0.01014 +0.00040 −0.00037 | 87.61 +1.59 −1.77 | 0.310 +0.184 −0.200 | 7.28 +0.40 −0.52 | 3.739 +0.140 −0.106 | 103 +8 −7 | ok, 43 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.36; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 183 transits folded at one period: T0 2455694.53720 ± 0.0032, P 3.7431806 ± 0.0000284 d, 111 ppm in the fold.

Kepler fit: 43 of 171 windows fitted (one in 4), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

![KOI-94 b folded, Kepler](figures/KOI-94_b_kepler_fold.svg)

## KOI-94 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 22 | not recovered (fold SNR 6.71) | — | — | — | — | — | — | — | not run |
| Kepler | 60 | 60 | 2.23 | 0.02617 +0.00027 −0.00025 | 88.55 +0.58 −0.45 | 0.369 +0.093 −0.140 | 14.62 +0.68 −0.65 | 5.219 +0.016 −0.016 | 685 +14 −13 | ok, 60 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.71; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 57 windows (the model integrates over the longer exposure).

**All missions on one line:** 60 times over 4.0 yr; T0 2455731.937424 ± 0.000507, P 10.42367956 ± 1.3e-5 d; χ²ᵣ 7.558, scatter 7.378 min (median error 2.23 min). Flags: excess scatter, periodic candidate.

Strongest period in the O − C: 155.12 d, half-amplitude 6.896 ± 0.377 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 1.01e-16.

![O − C of KOI-94 c](figures/KOI-94_c_oc.svg)

![KOI-94 c folded, Kepler](figures/KOI-94_c_kepler_fold.svg)

## KOI-94 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | 9 | 5.04 | 0.07331 +0.00144 −0.00180 | 88.78 +0.62 −0.39 | 0.509 +0.108 −0.232 | 23.93 +2.53 −1.96 | 6.760 +0.114 −0.114 | 5374 +214 −261 | ok, 9 windows |
| Kepler | 31 | 31 | 0.394 | 0.06981 +0.00014 −0.00016 | 89.29 +0.06 −0.05 | 0.322 +0.019 −0.023 | 26.03 +0.20 −0.18 | 6.694 +0.007 −0.007 | 4874 +20 −22 | ok, 31 windows |

Kepler fit: Short cadence binned to 300 s in 29 windows (the model integrates over the longer exposure).

**All missions on one line:** 40 times over 15.3 yr; T0 2455703.059739 ± 0.000113, P 22.34297212 ± 5.4e-6 d; χ²ᵣ 4.789, scatter 1.513 min (median error 0.475 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 43.27 ± 207 ms/yr (ΔBIC 3.48).

![O − C of KOI-94 d](figures/KOI-94_d_oc.svg)

![KOI-94 d folded, TESS](figures/KOI-94_d_tess_fold.svg)

![KOI-94 d folded, Kepler](figures/KOI-94_d_kepler_fold.svg)

## KOI-94 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | 3 | 18.8 | 0.04826 +0.00180 −0.00191 | 89.57 +0.29 −0.27 | 0.324 +0.170 −0.210 | 43.41 +2.38 −3.15 | 9.482 +0.273 −0.262 | 2329 +177 −181 | ok, 3 windows |
| Kepler | 12 | 12 | 1.45 | 0.04174 +0.00038 −0.00039 | 89.45 +0.12 −0.11 | 0.445 +0.066 −0.085 | 45.92 +1.89 −1.82 | 8.517 +0.033 −0.030 | 1742 +32 −32 | ok, 12 windows |

Kepler fit: Short cadence binned to 300 s in 11 windows (the model integrates over the longer exposure).

**All missions on one line:** 15 times over 15.2 yr; T0 2455809.040592 ± 0.001480, P 54.31998959 ± 1.7e-4 d; χ²ᵣ 29.61, scatter 27.24 min (median error 1.58 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -2606 ± 7190 ms/yr (ΔBIC -1.187).

![O − C of KOI-94 e](figures/KOI-94_e_oc.svg)

![KOI-94 e folded, TESS](figures/KOI-94_e_tess_fold.svg)

![KOI-94 e folded, Kepler](figures/KOI-94_e_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** KOI-94 b, KOI-94 c, KOI-94 d, KOI-94 e subtracted; 162,702 points over 1875.85 d, white noise 3762 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.06. Listed: 93.60155 d (21250 ppm, SNR 18.77, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 93.60155 d | 21250 | 1.34 | 18.77 | 2 | threshold (single event: one transit carries 98% of the SNR²; odd/even depths differ by 9.5σ (21529 and 6681 ppm): an eclipsing binary at 187.2031 d?; odd/even transits offset by 47.3 min (11.4σ): an eccentric eclipsing binary at 187.2031 d?) |
| 83.74875 d | 21040 | 1.34 | 18.71 | 2 | alias (single event: one transit carries 98% of the SNR²; odd/even depths differ by 9.6σ (21529 and 6639 ppm): an eclipsing binary at 167.4975 d?; odd/even transits offset by 47.2 min (11.4σ): an eccentric eclipsing binary at 167.4975 d?) |
| 86.30769 d | 9014 | 1.34 | 13.18 | 2 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 18, 10.8σ; another planet's transit or a gap's edge?)) |
| 69.18581 d | 6395 | 1.34 | 12.78 | 3 | alias (single event: one transit carries 86% of the SNR²; inconsistent depths: χ²/dof 120.5; odd/even depths differ by 14.5σ; odd/even depths differ by 14.4σ (21530 and 3077 ppm): an eclipsing binary at 138.3716 d?) |
| 88.40409 d | 6507 | 1.34 | 12.63 | 3 | alias (single event: one transit carries 86% of the SNR²; inconsistent depths: χ²/dof 122.5) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** KOI-94 b, KOI-94 c, KOI-94 d, KOI-94 e subtracted; 873,702 points over 1459.46 d, white noise 373.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.03. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 94.12002 d | 125.8 | 4.76 | 10.44 | 7 | candidate (single event: one transit carries 55% of the SNR²; inconsistent depths: χ²/dof 17.6) |
| 39.6348 d | 153.8 | 0.833 | 8.865 | 16 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 36, 26.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.6σ; odd/even depths differ by 4.9σ (69 and 240 ppm): an eclipsing binary at 79.2696 d?) |
| 54.36556 d | 66.93 | 6.74 | 8.441 | 12 | residue (single event: one transit carries 53% of the SNR²; inconsistent depths: χ²/dof 17.9) |
| 75.31491 d | 144.6 | 1.73 | 8.13 | 9 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 19, 21.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.1σ; odd/even depths differ by 5.2σ (233 and 50 ppm): an eclipsing binary at 150.6298 d?) |
| 59.13876 d | 63.69 | 6.94 | 7.481 | 10 | residue (single event: one transit carries 58% of the SNR²; inconsistent depths: χ²/dof 17.2) |

![Periodogram, Kepler](figures/residual_kepler.svg)

