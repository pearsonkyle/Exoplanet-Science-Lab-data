# K2-266

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 374180079 | 6 | 2 min | 94,685 | 2459256 to 2460745 |

## K2-266 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 196 | not recovered (fold SNR 2.95) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.95; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## K2-266 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 16 | not recovered (fold SNR 2.8) | — | — | — | — | — | — | — | not run |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.8; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

## K2-266 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | 7 | 6.18 | 0.03768 +0.00095 −0.00094 | 89.82 +0.12 −0.17 | 0.088 +0.082 −0.061 | 29.24 +0.71 −0.61 | 3.782 +0.078 −0.099 | 1420 +73 −70 | ok, 7 windows |

**All missions on one line:** 7 times over 3.3 yr; T0 2460017.276422 ± 0.002500, P 14.69834288 ± 7.8e-5 d; χ²ᵣ 2.274, scatter 8.449 min (median error 6.18 min). No flag.

![O − C of K2-266 d](figures/K2-266_d_oc.svg)

![K2-266 d folded, TESS](figures/K2-266_d_tess_fold.svg)

## K2-266 e

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | 8 | 8.61 | 0.03503 +0.00102 −0.00099 | 89.72 +0.18 −0.22 | 0.181 +0.133 −0.117 | 37.93 +0.95 −1.16 | 3.807 +0.107 −0.098 | 1227 +72 −68 | ok, 8 windows |

**All missions on one line:** 8 times over 4.1 yr; T0 2459906.329555 ± 0.004660, P 19.48304877 ± 1.9e-4 d; χ²ᵣ 5.475, scatter 20.17 min (median error 8.61 min). Flags: excess scatter.

Period change (not significant): -51200 ± 34800 ms/yr (ΔBIC -9.764).

![O − C of K2-266 e](figures/K2-266_e_oc.svg)

![K2-266 e folded, TESS](figures/K2-266_e_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-266 b, K2-266 c, K2-266 d, K2-266 e subtracted; 94,319 points over 1489.6 d, white noise 1533 ppm; periods 0.5 to 84.653 d; the periodogram's noise floor is SNR 9.7. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 68.38277 d | 4164 | 4.47 | 21.4 | 2 | threshold (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 4, -4.8σ; another planet's transit or a gap's edge?)) |
| 65.11375 d | 3373 | 4.87 | 20.46 | 2 | threshold (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 4, -6.5σ; another planet's transit or a gap's edge?)) |
| 46.85191 d | 2763 | 2.28 | 19.71 | 3 | alias (single event: one transit carries 70% of the SNR²; inconsistent depths: χ²/dof 67.0; odd/even depths differ by 9.2σ; odd/even depths differ by 9.1σ (936 and 3652 ppm): an eclipsing binary at 93.7038 d?) |
| 70.27287 d | 2670 | 2.09 | 18.78 | 3 | alias (single event: one transit carries 71% of the SNR²; inconsistent depths: χ²/dof 66.9; odd/even depths differ by 10.3σ; odd/even depths differ by 10.3σ (443 and 3644 ppm): an eclipsing binary at 140.5457 d?) |
| 40.15391 d | 2685 | 1.93 | 18.52 | 3 | threshold (single event: one transit carries 71% of the SNR²; inconsistent depths: χ²/dof 71.0; odd/even depths differ by 9.7σ; odd/even depths differ by 10.5σ (1697 and 5097 ppm): an eclipsing binary at 80.3078 d?; odd/even transits offset by 20.3 min (4.3σ): an eccentric eclipsing binary at 80.3078 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

