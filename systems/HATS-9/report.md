# HATS-9

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 12611594 | 1 | 2 min | 15,001 | 2460804 to 2460828 |
| K2 | ktwo217671466 | 1 | 59 s | 109,857 | 2457301 to 2457383 |

## HATS-9 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | 11 | 4.78 | 0.08103 +0.00160 −0.00175 | 86.38 +2.13 −1.47 | 0.271 +0.104 −0.156 | 4.32 +0.11 −0.13 | 3.583 +0.055 −0.055 | 6566 +263 −280 | ok, 11 windows |
| K2 | 43 | 41 | 0.615 | 0.08371 +0.00041 −0.00036 | 87.44 +1.21 −0.83 | 0.199 +0.061 −0.093 | 4.45 +0.06 −0.06 | 3.539 +0.008 −0.008 | 7007 +69 −60 | ok, 41 windows |

K2 fit: Short cadence binned to 300 s in 41 windows (the model integrates over the longer exposure).

**All missions on one line:** 52 times over 9.7 yr; T0 2457374.956780 ± 0.000094, P 1.91531047 ± 7.7e-7 d; χ²ᵣ 2.116, scatter 4.587 min (median error 0.992 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -33.51 ± 189 ms/yr (ΔBIC 3.884).

![O − C of HATS-9 b](figures/HATS-9_b_oc.svg)

![HATS-9 b folded, TESS](figures/HATS-9_b_tess_fold.svg)

![HATS-9 b folded, K2](figures/HATS-9_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HATS-9 b subtracted; 14,931 points over 24.6366 d, white noise 5551 ppm; periods 0.5 to 12.318 d; the periodogram's noise floor is SNR 2.81. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.888666 d | 3681 | 1.14 | 5.145 | 3 | candidate (single event: one transit carries 66% of the SNR²) |
| 1.800286 d | 1873 | 0.915 | 5.05 | 13 | residue |
| 0.8908184 d | 2178 | 0.315 | 4.771 | 25 | candidate |
| 1.459283 d | 2258 | 0.466 | 4.667 | 15 | unstable |
| 1.093077 d | 1608 | 0.599 | 4.324 | 20 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** HATS-9 b subtracted; 108,177 points over 81.3144 d, white noise 733.8 ppm; periods 0.5 to 40.657 d; the periodogram's noise floor is SNR 14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 33.30824 d | 11690 | 4.12 | 60.44 | 2 | residue (single event: one transit carries 100% of the SNR²; odd/even depths differ by 3.3σ (4352 and 11699 ppm): an eclipsing binary at 66.6165 d?) |
| 27.91149 d | 11570 | 4.22 | 60.35 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 1, -4.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.4σ; odd/even depths differ by 36.7σ (271 and 11624 ppm): an eclipsing binary at 55.8230 d?) |
| 29.88311 d | 11450 | 3.98 | 59.42 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 1, -9.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.7σ; odd/even depths differ by 9.6σ (892 and 11780 ppm): an eclipsing binary at 59.7662 d?) |
| 39.68655 d | 11080 | 4.37 | 59.17 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 1, -10.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 10.6σ; odd/even depths differ by 37.5σ (97 and 11476 ppm): an eclipsing binary at 79.3731 d?) |
| 31.83106 d | 10860 | 4.41 | 58.65 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 1, -12.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 12.4σ; odd/even depths differ by 12.5σ (345 and 11426 ppm): an eclipsing binary at 63.6621 d?) |

![Periodogram, K2](figures/residual_k2.svg)

