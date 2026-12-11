# K2-60

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 206284139 | 2 | 2 min | 25,738 | 2459448 to 2460829 |
| K2 | ktwo206038483 | 1 | 29 min | 3,119 | 2456977 to 2457046 |

## K2-60 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 12 | 11 | 4.87 | 0.06308 +0.00132 −0.00124 | 88.33 +1.09 −1.22 | 0.227 +0.150 −0.145 | 7.75 +0.23 −0.32 | 3.075 +0.051 −0.047 | 3979 +169 −155 | ok, 11 windows |
| K2 | 23 | 23 | 0.729 | 0.06307 +0.00079 −0.00050 | 88.27 +1.10 −1.13 | 0.234 +0.138 −0.146 | 7.75 +0.16 −0.33 | 3.084 +0.016 −0.015 | 3978 +100 −62 | ok, 23 windows |

**All missions on one line:** 34 times over 10.5 yr; T0 2457051.120245 ± 0.000123, P 3.00264041 ± 9.7e-7 d; χ²ᵣ 1.387, scatter 3.153 min (median error 0.959 min). No flag.

No period stands out in the O − C.

Period change (not significant): -75.59 ± 111 ms/yr (ΔBIC 2.878).

![O − C of K2-60 b](figures/K2-60_b_oc.svg)

![K2-60 b folded, TESS](figures/K2-60_b_tess_fold.svg)

![K2-60 b folded, K2](figures/K2-60_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-60 b subtracted; 25,621 points over 1380.83 d, white noise 3609 ppm; periods 0.5 to 24.671 d; the periodogram's noise floor is SNR 4.02. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.937896 d | 2148 | 0.616 | 5.99 | 8 | candidate |
| 5.469545 d | 1364 | 1.67 | 5.472 | 6 | candidate (single event: one transit carries 62% of the SNR²) |
| 1.22986 d | 897.7 | 0.738 | 5.327 | 30 | candidate |
| 1.366944 d | 1209 | 0.401 | 4.913 | 26 | candidate |
| 3.08697 d | 501.4 | 4.34 | 4.854 | 13 | residue |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-60 b subtracted; 3,072 points over 69.0797 d, white noise 103.2 ppm; periods 0.5 to 34.54 d; the periodogram's noise floor is SNR 5.58. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 31.78305 d | 1055 | 5.13 | 21.75 | 2 | residue (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, -9.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 11.1σ; odd/even depths differ by 11.5σ (1407 and 197 ppm): an eclipsing binary at 63.5661 d?) |
| 20.42409 d | 599.2 | 5.17 | 20.49 | 4 | residue (single event: one transit carries 70% of the SNR²; inconsistent depths: χ²/dof 142.0; odd/even depths differ by 19.8σ; odd/even depths differ by 19.6σ (26 and 1159 ppm): an eclipsing binary at 40.8482 d?) |
| 27.32504 d | 1566 | 1.83 | 18.56 | 1 |  (1 transit with data) |
| 14.49308 d | 500.3 | 5.45 | 17.44 | 4 | residue (single event: one transit carries 85% of the SNR²; inconsistent depths: χ²/dof 130.9; odd/even depths differ by 6.5σ; odd/even depths differ by 6.6σ (307 and 683 ppm): an eclipsing binary at 28.9862 d?) |
| 13.62335 d | 431.2 | 5.34 | 17.39 | 6 | residue (single event: one transit carries 71% of the SNR²; inconsistent depths: χ²/dof 107.4; odd/even depths differ by 4.1σ; odd/even depths differ by 4.0σ (537 and 340 ppm): an eclipsing binary at 27.2467 d?) |

![Periodogram, K2](figures/residual_k2.svg)

