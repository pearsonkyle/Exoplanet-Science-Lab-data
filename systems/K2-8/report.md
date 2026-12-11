# K2-8

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 38114658 | 3 | 2 min | 47,114 | 2459527 to 2460285 |
| K2 | ktwo201445392 | 1 | 29 min | 3,403 | 2456810 to 2456890 |

## K2-8 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 2.2) | — | — | — | — | — | — | — | not run |
| K2 | 8 | 7 | 7.48 | 0.03803 +0.00158 −0.00156 | 88.47 +0.25 −0.20 | 0.668 +0.057 −0.087 | 24.94 +1.53 −1.27 | 2.535 +0.117 −0.126 | 1446 +122 −116 | ok, 7 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.2; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 7 times over 0.2 yr; T0 2456834.317417 ± 0.003260, P 10.35506555 ± 2.0e-3 d; χ²ᵣ 3.026, scatter 23.24 min (median error 7.48 min). No flag.

![O − C of K2-8 b](figures/K2-8_b_oc.svg)

![K2-8 b folded, K2](figures/K2-8_b_k2_fold.svg)

## K2-8 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 14 | not recovered (fold SNR 2.32) | — | — | — | — | — | — | — | not run |
| K2 | 15 | folded (SNR 12) | — | 0.03353 +0.00698 −0.00315 | 87.95 +1.22 −0.99 | 0.548 +0.271 −0.324 | 15.45 +0.87 −0.84 | 2.198 +0.304 −0.584 | 1124 +517 −201 | ok, 1 window |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.32; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 16 transits folded at one period: T0 2456848.51107 ± 0.00102, P 5.0640714 ± 0.000224 d, 1040 ppm in the fold.

K2 fit: rprs sits at the edge of its prior.

**Timing:** no transit could be timed one by one.

![K2-8 c folded, K2](figures/K2-8_c_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-8 b, K2-8 c subtracted; 46,951 points over 758.925 d, white noise 12430 ppm; periods 0.5 to 44.944 d; the periodogram's noise floor is SNR 4.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.123729 d | 4003 | 0.243 | 5.861 | 55 | candidate |
| 6.552861 d | 4930 | 0.683 | 5.645 | 12 | candidate |
| 1.603203 d | 3046 | 0.464 | 5.4 | 42 | candidate |
| 1.158905 d | 2554 | 0.493 | 5.338 | 55 | candidate |
| 4.975126 d | 3063 | 1.47 | 5.334 | 13 | residue |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-8 b, K2-8 c subtracted; 3,330 points over 79.8066 d, white noise 325.1 ppm; periods 0.5 to 39.903 d; the periodogram's noise floor is SNR 3.99. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 27.83751 d | 2735 | 1.42 | 14.71 | 2 | residue (single event: one transit carries 57% of the SNR²; one transit deviates (epoch 1, -5.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.1σ; odd/even depths differ by 7.4σ (578 and 3645 ppm): an eclipsing binary at 55.6750 d?) |
| 25.26331 d | 3160 | 1.27 | 12.74 | 0 | residue (0 transits with data) |
| 21.85271 d | 4419 | 0.776 | 12.42 | 0 | residue (0 transits with data) |
| 19.65623 d | 4466 | 0.963 | 12.41 | 0 |  (0 transits with data) |
| 19.89014 d | 4781 | 0.775 | 12.4 | 0 | residue (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)

