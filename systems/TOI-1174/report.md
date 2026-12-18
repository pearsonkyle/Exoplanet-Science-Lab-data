# TOI-1174

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 154089169 | 10 | 2 min | 153,174 | 2458683 to 2460395 |

## TOI-1174 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 24 | 21 | 6.96 | 0.02991 +0.00059 −0.00061 | 89.50 +0.35 −0.40 | 0.200 +0.143 −0.139 | 22.69 +0.48 −0.85 | 3.042 +0.038 −0.043 | 895 +36 −36 | ok, 21 windows |

**All missions on one line:** 21 times over 4.7 yr; T0 2459531.683816 ± 0.001760, P 8.95347694 ± 2.5e-5 d; χ²ᵣ 2.618, scatter 13 min (median error 6.96 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 6142 ± 3400 ms/yr (ΔBIC -5.505).

![O − C of TOI-1174 b](figures/TOI-1174_b_oc.svg)

**Transits and velocities in one fit** (39 velocities: Gaia RVS, 39): the sets are too coarse for this planet: K < 222.1 m/s, mass < 2.114 M Jup (95%), e held.

![TOI-1174 b folded, TESS](figures/TOI-1174_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1174 b subtracted; 152,525 points over 1711.38 d, white noise 1140 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.97. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 89.11494 d | 886.5 | 3.75 | 9.001 | 2 | candidate (single event: one transit carries 52% of the SNR²) |
| 60.57254 d | 471.3 | 6.75 | 8.684 | 3 | candidate (single event: one transit carries 58% of the SNR²; one transit deviates (epoch 3, -4.2σ; another planet's transit or a gap's edge?)) |
| 90.85881 d | 469 | 6.75 | 8.646 | 3 | alias (single event: one transit carries 58% of the SNR²; one transit deviates (epoch 2, -4.2σ; another planet's transit or a gap's edge?)) |
| 80.76339 d | 468.2 | 6.75 | 8.634 | 3 | alias (single event: one transit carries 58% of the SNR²; one transit deviates (epoch 2, -4.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.1σ; odd/even depths differ by 3.4σ (731 and 347 ppm): an eclipsing binary at 161.5268 d?) |
| 83.62191 d | 757.8 | 3.15 | 8.359 | 3 | candidate (single event: one transit carries 67% of the SNR²; odd/even depths differ by 3.7σ; odd/even depths differ by 3.7σ (1023 and 347 ppm): an eclipsing binary at 167.2438 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

