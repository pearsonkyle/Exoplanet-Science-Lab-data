# EPIC 246851721

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 411839167 | 6 | 2 min, 3 min | 93,572 | 2459174 to 2461062 |
| K2 | ktwo246851721 | 1 | 29 min | 3,431 | 2457822 to 2457901 |

## EPIC 246851721 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 24 | 22 | 2.02 | 0.07194 +0.00044 −0.00040 | 86.17 +0.20 −0.17 | 0.651 +0.017 −0.020 | 9.77 +0.20 −0.18 | 4.129 +0.026 −0.024 | 5176 +64 −58 | ok, 22 windows |
| K2 | 12 | 12 | 1.15 | 0.07198 +0.00044 −0.00042 | 86.26 +0.23 −0.22 | 0.644 +0.023 −0.025 | 9.88 +0.23 −0.23 | 4.111 +0.024 −0.025 | 5181 +63 −60 | ok, 12 windows |

**All missions on one line:** 34 times over 8.8 yr; T0 2458575.840860 ± 0.000256, P 6.18026680 ± 1.5e-6 d; χ²ᵣ 2.133, scatter 3.541 min (median error 1.95 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -178.6 ± 115 ms/yr (ΔBIC -1.652).

![O − C of EPIC 246851721 b](figures/EPIC_246851721_b_oc.svg)

**TESS and K2 in one fit** (TESS 22 transits, K2 12 transits; one Rp/R★, limb darkening per band): Rp/R★ 0.07205 +0.00033 −0.00035, i 86.20 +0.17 −0.16°, P 6.1802666547 d (+9.6e-7 −9.4e-7), converged. Each mission alone: TESS 0.0719437 ± 0.000424, K2 0.0719802 ± 0.000427 (0.06σ apart).

**Transits and velocities in one fit** (34 velocities: Gaia RVS, 34): the sets are too coarse for this planet: K < 2781 m/s, mass < 29.87 M Jup (95%), e held. The catalogue: K 270 m/s, 3 M Jup.

**Long baseline:** 34 times over 8.85 yr (K2 12, TESS 22): dP/dt -178.6 ± 112 ms/yr (ΔBIC 0.9817). No flag.

![All published times of EPIC 246851721 b](figures/EPIC_246851721_b_baseline.svg)

![EPIC 246851721 b folded, TESS](figures/EPIC_246851721_b_tess_fold.svg)

![EPIC 246851721 b folded, K2](figures/EPIC_246851721_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** EPIC 246851721 b subtracted; 93,170 points over 1887.48 d, white noise 1645 ppm; periods 0.5 to 84.653 d; the periodogram's noise floor is SNR 6.84. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 71.22735 d | 2034 | 10.6 | 18.34 | 2 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 4, 9.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 13.2σ; odd/even depths differ by 13.0σ (676 and 3575 ppm): an eclipsing binary at 142.4547 d?) |
| 59.83098 d | 2033 | 10.6 | 18.32 | 2 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 5, 9.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 13.2σ; odd/even depths differ by 13.0σ (3575 and 676 ppm): an eclipsing binary at 119.6620 d?) |
| 73.05396 d | 2118 | 9.6 | 18.23 | 2 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 4, 9.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 12.7σ; odd/even depths differ by 12.8σ (726 and 3702 ppm): an eclipsing binary at 146.1079 d?) |
| 59.00512 d | 2118 | 9.6 | 18.23 | 2 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 5, 9.2σ; another planet's transit or a gap's edge?)) |
| 54.79047 d | 2118 | 9.6 | 18.23 | 2 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 5, 9.2σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** EPIC 246851721 b subtracted; 3,344 points over 79.0711 d, white noise 100.3 ppm; periods 0.5 to 39.536 d; the periodogram's noise floor is SNR 3.69. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 28.1613 d | 2379 | 2 | 15.1 | 1 | threshold (1 transit with data) |
| 14.08737 d | 1140 | 1.35 | 11.73 | 4 | alias (single event: one transit carries 65% of the SNR²; inconsistent depths: χ²/dof 48.6; odd/even depths differ by 11.8σ) |
| 18.78253 d | 1205 | 1.75 | 11.28 | 3 | alias (single event: one transit carries 67% of the SNR²; one transit deviates (epoch 2, -7.6σ; another planet's transit or a gap's edge?)) |
| 20.56787 d | 1356 | 1.8 | 11.08 | 2 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 1, -5.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.7σ; odd/even depths differ by 5.0σ (463 and 1703 ppm): an eclipsing binary at 41.1357 d?) |
| 23.9804 d | 1456 | 2.44 | 10.72 | 2 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 1, -4.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.5σ; odd/even depths differ by 7.2σ (535 and 2371 ppm): an eclipsing binary at 47.9608 d?) |

![Periodogram, K2](figures/residual_k2.svg)

