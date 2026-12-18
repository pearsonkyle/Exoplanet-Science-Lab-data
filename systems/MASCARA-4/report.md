# MASCARA-4

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 371443216 | 6 | 30 min, 2 min | 73,984 | 2458571 to 2460775 |

## MASCARA-4 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 48 | 48 | 0.327 | 0.08743 +0.00017 −0.00018 | 86.18 +0.20 −0.19 | 0.373 +0.016 −0.017 | 5.60 +0.04 −0.04 | 3.966 +0.005 −0.004 | 7644 +30 −31 | ok, 48 windows |

**All missions on one line:** 48 times over 6.0 yr; T0 2459722.993183 ± 0.000041, P 2.82406815 ± 1.6e-7 d; χ²ᵣ 1.43, scatter 0.4575 min (median error 0.327 min). No flag.

No period stands out in the O − C.

Period change (not significant): -6.194 ± 15.2 ms/yr (ΔBIC 3.633).

![O − C of MASCARA-4 b](figures/MASCARA-4_b_oc.svg)

**Transits and velocities in one fit** (329 velocities: Gaia RVS, 42; ESPRESSO19 SINGLEHR21 · DRS 3.3.10, 287): K 1371.00 +168.00 −165.00 m/s, mass 12.2400 +1.5400 −1.4700 M Jup (3890.0 M⊕), e 0.470 +0.041 −0.040, ω 186.2 +7.1 −3.8°. The catalogue: K 165.9 m/s, 1.675 M Jup, e 0.

![MASCARA-4 b folded, TESS](figures/MASCARA-4_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** MASCARA-4 b subtracted; 73,697 points over 2203.84 d, white noise 391.9 ppm; periods 0.5 to 93.553 d; the periodogram's noise floor is SNR 5.63. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 51.18073 d | 634.4 | 4.5 | 11.89 | 3 | candidate (single event: one transit carries 81% of the SNR²; one transit deviates (epoch 15, 4.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.8σ; odd/even depths differ by 5.8σ (1020 and 383 ppm): an eclipsing binary at 102.3615 d?) |
| 76.43127 d | 897.6 | 7.44 | 11.74 | 2 | alias (single event: one transit carries 94% of the SNR²; odd/even depths differ by 4.6σ (401 and 1008 ppm): an eclipsing binary at 152.8625 d?; odd/even transits offset by -132.3 min (3.2σ): an eccentric eclipsing binary at 152.8625 d?) |
| 78.66832 d | 665.3 | 4.88 | 11.39 | 2 | candidate (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 9, 4.0σ; another planet's transit or a gap's edge?)) |
| 83.29587 d | 665.5 | 4.88 | 11.39 | 2 | untested (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 9, 4.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.6σ; odd/even depths differ by 5.7σ (1009 and 347 ppm): an eclipsing binary at 166.5917 d?) |
| 88.50186 d | 665.6 | 4.88 | 11.39 | 2 | candidate (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 8, 4.0σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

