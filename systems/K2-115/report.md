# K2-115

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 7020254 | 6 | 2 min | 94,077 | 2458492 to 2460286 |
| K2 | ktwo211442297 | 2 | 29 min, 59 s | 73,663 | 2457140 to 2458302 |

## K2-115 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | 9 | 2.78 | 0.12110 +0.00148 −0.00155 | 88.92 +0.08 −0.08 | 0.641 +0.031 −0.032 | 35.67 +1.01 −0.91 | 3.817 +0.054 −0.046 | 14666 +360 −374 | ok, 9 windows |
| K2 | 5 | 5 | 4.82 | 0.11527 +0.00292 −0.00318 | 89.23 +0.16 −0.14 | 0.456 +0.067 −0.086 | 35.31 +1.12 −1.09 | 4.278 +0.092 −0.099 | 13287 +683 −724 | ok, 5 windows |

**All missions on one line:** 14 times over 8.5 yr; T0 2459103.367633 ± 0.002850, P 20.27289452 ± 6.0e-5 d; χ²ᵣ 24.83, scatter 17.22 min (median error 2.99 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 590.4 ± 3730 ms/yr (ΔBIC 2.018).

![O − C of K2-115 b](figures/K2-115_b_oc.svg)

![K2-115 b folded, TESS](figures/K2-115_b_tess_fold.svg)

![K2-115 b folded, K2](figures/K2-115_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-115 b subtracted; 93,754 points over 1793.91 d, white noise 5488 ppm; periods 0.5 to 90.487 d; the periodogram's noise floor is SNR 6.98. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 79.32367 d | 4921 | 3.26 | 10.48 | 2 | candidate (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 9, -3.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.6σ; odd/even depths differ by 4.6σ (2623 and 6962 ppm): an eclipsing binary at 158.6473 d?) |
| 85.93398 d | 4921 | 3.26 | 10.48 | 2 | candidate (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 8, -3.4σ; another planet's transit or a gap's edge?)) |
| 25.18145 d | 2385 | 4 | 10.46 | 5 | unstable (single event: one transit carries 61% of the SNR²; inconsistent depths: χ²/dof 21.7) |
| 24.8493 d | 2249 | 3.64 | 10.03 | 6 | unstable (single event: one transit carries 64% of the SNR²; inconsistent depths: χ²/dof 18.3) |
| 22.20968 d | 2241 | 3.84 | 9.624 | 5 | residue (inconsistent depths: χ²/dof 12.3) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-115 b subtracted; 72,938 points over 1162.24 d, white noise 511.1 ppm; periods 0.5 to 74.089 d; the periodogram's noise floor is SNR 17.7. Listed: 72.0274 d (16360 ppm, SNR 70.28, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 72.0274 d | 16360 | 1.34 | 70.28 | 2 | candidate (single event: one transit carries 52% of the SNR²; one transit deviates (epoch 0, 17.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 20.2σ; odd/even depths differ by 22.8σ (13578 and 26380 ppm): an eclipsing binary at 144.0548 d?; odd/even transits offset by -3.4 min (4.1σ): an eccentric eclipsing binary at 144.0548 d?) |
| 67.52568 d | 16360 | 1.34 | 70.28 | 2 | alias (single event: one transit carries 52% of the SNR²; one transit deviates (epoch 0, 17.4σ; another planet's transit or a gap's edge?)) |
| 63.55359 d | 16360 | 1.34 | 70.28 | 2 | alias (single event: one transit carries 52% of the SNR²; one transit deviates (epoch 0, 17.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 20.2σ; odd/even depths differ by 22.8σ (13578 and 26380 ppm): an eclipsing binary at 127.1072 d?; odd/even transits offset by -3.4 min (4.1σ): an eccentric eclipsing binary at 127.1072 d?) |
| 60.02283 d | 16360 | 1.34 | 70.28 | 2 | alias (single event: one transit carries 52% of the SNR²; one transit deviates (epoch 0, 17.4σ; another planet's transit or a gap's edge?)) |
| 56.86373 d | 16360 | 1.34 | 70.28 | 2 | alias (single event: one transit carries 52% of the SNR²; one transit deviates (epoch 0, 17.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 20.2σ; odd/even depths differ by 22.8σ (13578 and 26380 ppm): an eclipsing binary at 113.7275 d?; odd/even transits offset by -3.4 min (4.1σ): an eccentric eclipsing binary at 113.7275 d?) |

![Periodogram, K2](figures/residual_k2.svg)

