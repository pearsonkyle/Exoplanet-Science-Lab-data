# KOI-1783

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159051209 | 12 | 2 min, 10 min | 129,936 | 2458683 to 2460559 |
| Kepler | kplr010005758 | 16 | 29 min, 59 s | 113,176 | 2454965 to 2456424 |

## KOI-1783.01

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 4.6) | — | — | — | — | — | — | — | not run |
| Kepler | 8 | 8 | 2.06 | 0.07362 +0.00149 −0.00135 | 89.45 +0.02 −0.01 | 0.917 +0.006 −0.009 | 96.29 +1.80 −1.51 | 5.959 +0.098 −0.070 | 5420 +222 −197 | ok, 8 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.6; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 8 times over 3.3 yr; T0 2455674.674134 ± 0.001190, P 134.47861938 ± 4.4e-4 d; χ²ᵣ 6.447, scatter 4.076 min (median error 2.06 min). Flags: excess scatter.

Period change (not significant): 54380 ± 69600 ms/yr (ΔBIC -1.858).

![O − C of KOI-1783.01](figures/KOI-1783.01_oc.svg)

![KOI-1783.01 folded, Kepler](figures/KOI-1783.01_kepler_fold.svg)

## KOI-1783.02

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 2.39) | — | — | — | — | — | — | — | not run |
| Kepler | 5 | 4 | 5.82 | 0.04274 +0.00082 −0.00078 | 89.71 +0.01 −0.01 | 0.824 +0.013 −0.013 | 161.07 +4.18 −4.02 | 8.612 +0.147 −0.155 | 1827 +71 −66 | ok, 4 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.39; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 4 times over 3.1 yr; T0 2455317.892257 ± 0.017300, P 284.06331289 ± 1.2e-2 d; χ²ᵣ 62.87, scatter 33.12 min (median error 5.82 min). No flag.

![O − C of KOI-1783.02](figures/KOI-1783.02_oc.svg)

![KOI-1783.02 folded, Kepler](figures/KOI-1783.02_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** KOI-1783.01, KOI-1783.02 subtracted; 129,276 points over 1875.85 d, white noise 8806 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.62. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 91.31482 d | 6694 | 4.01 | 6.98 | 2 | candidate (single event: one transit carries 72% of the SNR²) |
| 98.41838 d | 4680 | 3.69 | 5.868 | 3 | candidate (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 7, 4.0σ; another planet's transit or a gap's edge?)) |
| 72.72658 d | 4573 | 4.37 | 5.835 | 3 | alias |
| 63.33119 d | 5553 | 1.74 | 5.768 | 4 | candidate (single event: one transit carries 56% of the SNR²) |
| 65.68732 d | 4169 | 3.11 | 5.764 | 4 | candidate (single event: one transit carries 67% of the SNR²; one transit deviates (epoch 10, 3.8σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** KOI-1783.01, KOI-1783.02 subtracted; 112,765 points over 1459.45 d, white noise 169.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.161134 d | 42.58 | 0.515 | 5.515 | 16 | alias |
| 5.792646 d | 34.03 | 2.14 | 5.506 | 216 | alias |
| 34.34062 d | 93.3 | 1.65 | 5.34 | 35 | alias |
| 1.671695 d | 35.26 | 0.504 | 5.169 | 22 | alias |
| 3.578827 d | 39.79 | 0.843 | 5.126 | 11 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

