# IRAS 04125+2902

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 56658270 | 8 | 30 min, 2 min, 3 min | 89,226 | 2458816 to 2461062 |

## IRAS 04125+2902 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 19 | 10 | 21.1 | 0.07375 +0.00167 −0.00168 | 89.21 +0.55 −0.75 | 0.133 +0.120 −0.092 | 9.55 +0.32 −0.30 | 7.500 +0.226 −0.215 | 5439 +249 −245 | ok, 10 windows |

TESS: the transits wander by more than a window; the windows were placed by the times measured so far (1 pass).

**All missions on one line:** 10 times over 3.2 yr; T0 2459952.730562 ± 0.051000, P 8.83623102 ± 1.1e-3 d; χ²ᵣ 107.2, scatter 235.8 min (median error 21.1 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 458900 ± 215000 ms/yr (ΔBIC -486.1).

![O − C of IRAS 04125+2902 b](figures/IRAS_04125_2902_b_oc.svg)

![IRAS 04125+2902 b folded, TESS](figures/IRAS_04125_2902_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** IRAS 04125+2902 b subtracted; 88,634 points over 2245.73 d, white noise 5618 ppm; periods 0.5 to 90.487 d; the periodogram's noise floor is SNR 10.7. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 43.88354 d | 13070 | 9.07 | 15.11 | 3 | residue (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 41, 5.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.5σ; odd/even depths differ by 6.7σ (19086 and 7461 ppm): an eclipsing binary at 87.7671 d?) |
| 84.66557 d | 18490 | 5.47 | 14.67 | 2 | threshold (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 16, -5.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.3σ; odd/even depths differ by 7.2σ (25384 and 6548 ppm): an eclipsing binary at 169.3311 d?) |
| 51.26844 d | 15260 | 4.26 | 14.49 | 4 | threshold (single event: one transit carries 84% of the SNR²; inconsistent depths: χ²/dof 39.2) |
| 76.22114 d | 14360 | 6.48 | 14.37 | 2 | threshold (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 23, 6.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.4σ; odd/even depths differ by 8.4σ (23577 and 6812 ppm): an eclipsing binary at 152.4423 d?) |
| 87.94747 d | 14360 | 6.48 | 14.37 | 2 | threshold (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 20, 6.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.4σ; odd/even depths differ by 8.4σ (6812 and 23575 ppm): an eclipsing binary at 175.8949 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

