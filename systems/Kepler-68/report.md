# Kepler-68

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 417676622 | 11 | 2 min | 187,573 | 2458683 to 2460559 |
| Kepler | kplr011295426 | 42 | 29 min, 59 s | 1,580,512 | 2454954 to 2456424 |

## Kepler-68 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 51 | folded (SNR 19) | — | 0.01779 +0.00048 −0.00045 | 87.13 +0.41 −0.32 | 0.529 +0.044 −0.058 | 10.55 +0.36 −0.31 | 3.402 +0.059 −0.049 | 316 +17 −16 | ok, 51 windows |
| Kepler | 228 | 222 | 1.57 | 0.01749 +0.00017 −0.00016 | 87.19 +0.40 −0.32 | 0.513 +0.042 −0.057 | 10.54 +0.37 −0.31 | 3.437 +0.009 −0.008 | 306 +6 −6 | ok, not converged, 45 windows |

TESS: too shallow to time transit by transit; all 59 transits folded at one period: T0 2459622.79034 ± 0.00298, P 5.3987527 ± 0.0000297 d, 279 ppm in the fold.

Kepler fit: 45 of 222 windows fitted (one in 5), to keep the fit under 60000 points.

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 222 times over 4.0 yr; T0 2455811.272724 ± 0.000073, P 5.39875159 ± 1.1e-6 d; χ²ᵣ 1.099, scatter 2.476 min (median error 1.57 min). No flag.

No period stands out in the O − C.

Period change (not significant): -331.5 ± 182 ms/yr (ΔBIC 1.741).

![O − C of Kepler-68 b](figures/Kepler-68_b_oc.svg)

**Transits and velocities in one fit** (261 velocities: HIRES · Weiss 2024, 94; HARPN HARPN · DRS 3.3.12, 167; left out as too coarse for this planet: Gaia RVS): K 3.15 +0.23 −0.24 m/s, mass 0.0283 +0.0022 −0.0022 M Jup (9.0 M⊕), e 0.047 +0.041 −0.031 (consistent with zero: under 0.115 at 95%). The catalogue: K 2.83 m/s, 0.02526521 M Jup, e 0.09. Also fitted as velocity signals: Kepler-68 d (K 17.2 m/s), Kepler-68 e (K 3.9 m/s), Kepler-68 c (K 0.3 m/s).

![Kepler-68 b folded, TESS](figures/Kepler-68_b_tess_fold.svg)

![Kepler-68 b folded, Kepler](figures/Kepler-68_b_kepler_fold.svg)

## Kepler-68 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 29 | not recovered (fold SNR 1.97) | — | — | — | — | — | — | — | not run |
| Kepler | 127 | folded (SNR 26.2) | — | 0.00729 +0.00024 −0.00023 | 87.10 +0.17 −0.15 | 0.782 +0.018 −0.019 | 15.48 +0.55 −0.48 | 3.014 +0.052 −0.049 | 53 +4 −3 | ok, 63 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.97; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 138 transits folded at one period: T0 2455689.75752 ± 0.00267, P 9.6050492 ± 0.0000605 d, 47.1 ppm in the fold.

Kepler fit: 63 of 126 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no posterior.

![Kepler-68 c folded, Kepler](figures/Kepler-68_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-68 b, Kepler-68 c subtracted; 186,778 points over 1875.85 d, white noise 838.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.48. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 90.72493 d | 502.6 | 3.74 | 7.945 | 2 | candidate (single event: one transit carries 57% of the SNR²) |
| 86.14785 d | 435.9 | 2.68 | 6.988 | 3 | alias (single event: one transit carries 64% of the SNR²) |
| 93.56899 d | 374.3 | 5.24 | 6.97 | 2 | alias (single event: one transit carries 62% of the SNR²) |
| 72.43518 d | 356.3 | 2.45 | 6.543 | 4 | candidate (single event: one transit carries 51% of the SNR²) |
| 14.98173 d | 166.1 | 2.76 | 6.449 | 17 | candidate (one transit deviates (epoch 47, 4.2σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-68 b, Kepler-68 c subtracted; 1,574,062 points over 1470.43 d, white noise 119.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.51. Listed: 58.78546 d (50.48 ppm, SNR 10.57, 22 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 85.54947 d | 45.78 | 5.84 | 12.08 | 14 | residue (single event: one transit carries 54% of the SNR²; inconsistent depths: χ²/dof 60.2; odd/even depths differ by 11.7σ; odd/even depths differ by 11.7σ (96 and 7 ppm): an eclipsing binary at 171.0989 d?) |
| 90.12621 d | 33.31 | 7.9 | 11.06 | 14 | residue (single event: one transit carries 90% of the SNR²; inconsistent depths: χ²/dof 36.7; odd/even depths differ by 5.3σ; odd/even depths differ by 5.4σ (19 and 52 ppm): an eclipsing binary at 180.2524 d?) |
| 47.24086 d | 79.19 | 0.915 | 11.06 | 21 | alias (single event: one transit carries 97% of the SNR²; inconsistent depths: χ²/dof 107.4; odd/even depths differ by 5.5σ; odd/even depths differ by 5.6σ (116 and 35 ppm): an eclipsing binary at 94.4817 d?) |
| 37.19889 d | 89.43 | 0.591 | 10.95 | 25 | alias (single event: one transit carries 96% of the SNR²; inconsistent depths: χ²/dof 130.2) |
| 74.45967 d | 33.43 | 7.41 | 10.71 | 15 | residue (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 8, 20.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.5σ; odd/even depths differ by 5.5σ (19 and 53 ppm): an eclipsing binary at 148.9193 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

