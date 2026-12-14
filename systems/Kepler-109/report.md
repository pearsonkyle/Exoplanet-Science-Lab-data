# Kepler-109

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 122441003 | 9 | 30 min, 2 min | 147,241 | 2458683 to 2460559 |
| Kepler | kplr005094751 | 43 | 29 min, 59 s | 1,646,714 | 2454954 to 2456424 |

## Kepler-109 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 36 | part by part | — | 0.02711 +0.00126 −0.00130 | 86.71 +0.29 −0.28 | 0.632 +0.036 −0.043 | 11.00 +0.32 −0.31 | 3.710 +0.094 −0.086 | 735 +70 −69 | ok, 36 windows |
| Kepler | 203 | 198 | 6.06 | 0.01688 +0.00019 −0.00019 | 86.75 +0.26 −0.27 | 0.616 +0.030 −0.033 | 10.85 +0.32 −0.32 | 3.699 +0.036 −0.030 | 285 +6 −6 | ok, 50 windows |

TESS: too shallow to time transit by transit; each part searched for its local period and phase: T0 2458694.97488 ± null, P 6.5817781 ± 0.000142 d, 305 ppm in the fold.

Kepler fit: 50 of 198 windows fitted (one in 4), to keep the fit under 60000 points.

**All missions on one line:** 198 times over 4.0 yr; T0 2455707.847129 ± 0.000323, P 6.48163659 ± 5.9e-6 d; χ²ᵣ 1.52, scatter 8.797 min (median error 6.06 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 323 ± 989 ms/yr (ΔBIC 5.126).

![O − C of Kepler-109 b](figures/Kepler-109_b_oc.svg)

![Kepler-109 b folded, TESS](figures/Kepler-109_b_tess_fold.svg)

![Kepler-109 b folded, Kepler](figures/Kepler-109_b_kepler_fold.svg)

## Kepler-109 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | not recovered (fold SNR 4.54) | — | — | — | — | — | — | — | not run |
| Kepler | 62 | 62 | 4.82 | 0.01771 +0.00015 −0.00017 | 89.30 +0.26 −0.20 | 0.297 +0.074 −0.104 | 24.24 +0.65 −0.66 | 6.510 +0.022 −0.024 | 314 +5 −6 | ok, 31 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.54; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 54 windows (the model integrates over the longer exposure).

Kepler fit: 31 of 62 windows fitted (one in 2), to keep the fit under 60000 points.

**All missions on one line:** 62 times over 4.0 yr; T0 2455692.143668 ± 0.000489, P 21.22259893 ± 2.8e-5 d; χ²ᵣ 1.624, scatter 7.122 min (median error 4.82 min). No flag.

No period stands out in the O − C.

Period change (not significant): -13730 ± 5070 ms/yr (ΔBIC -7.794).

![O − C of Kepler-109 c](figures/Kepler-109_c_oc.svg)

![Kepler-109 c folded, Kepler](figures/Kepler-109_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-109 b, Kepler-109 c subtracted; 146,623 points over 1874.76 d, white noise 3164 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.41. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 56.66961 d | 1589 | 2.08 | 5.956 | 3 | candidate |
| 41.89505 d | 1077 | 2.26 | 5.811 | 6 | candidate |
| 62.90703 d | 903.5 | 9.45 | 5.693 | 4 | candidate |
| 2.737387 d | 588.1 | 0.439 | 5 | 69 | candidate |
| 5.229367 d | 464.2 | 1.26 | 4.816 | 41 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-109 b, Kepler-109 c subtracted; 1,641,750 points over 1470.42 d, white noise 367.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.2. Listed: 95.18656 d (67.8 ppm, SNR 10.68, 13 transits); 73.38654 d (69.1 ppm, SNR 9.431, 17 transits); 72.55129 d (50.01 ppm, SNR 9.268, 17 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.18656 d | 67.8 | 7.44 | 10.68 | 13 | threshold (single event: one transit carries 73% of the SNR²; inconsistent depths: χ²/dof 43.7; odd/even depths differ by 9.9σ; odd/even depths differ by 9.8σ (12 and 138 ppm): an eclipsing binary at 190.3731 d?) |
| 71.39206 d | 43.64 | 10.1 | 9.439 | 18 | threshold (single event: one transit carries 71% of the SNR²; inconsistent depths: χ²/dof 31.6; odd/even depths differ by 8.6σ; odd/even depths differ by 8.3σ (93 and 15 ppm): an eclipsing binary at 142.7841 d?) |
| 73.38654 d | 69.1 | 5.12 | 9.431 | 17 | threshold (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 8, 18.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.3σ; odd/even depths differ by 4.3σ (35 and 98 ppm): an eclipsing binary at 146.7731 d?) |
| 72.55129 d | 50.01 | 8.02 | 9.268 | 17 | threshold (single event: one transit carries 78% of the SNR²; inconsistent depths: χ²/dof 29.3) |
| 67.2251 d | 52.07 | 6.63 | 8.967 | 19 | threshold (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 9, 18.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.5σ; odd/even depths differ by 6.0σ (99 and 27 ppm): an eclipsing binary at 134.4502 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

