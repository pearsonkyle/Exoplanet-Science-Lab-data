# CoRoT-2

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 391958006 | 2 | 2 min | 24,202 | 2459770 to 2460533 |

## CoRoT-2 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 18 | 18 | 0.673 | 0.16464 +0.00102 −0.00111 | 88.94 +0.68 −0.80 | 0.122 +0.091 −0.078 | 6.72 +0.05 −0.08 | 2.275 +0.013 −0.011 | 27108 +338 −366 | ok, 18 windows |

**All missions on one line:** 18 times over 2.1 yr; T0 2460203.814869 ± 0.000112, P 1.74299689 ± 5.4e-7 d; χ²ᵣ 0.8928, scatter 0.7783 min (median error 0.673 min). No flag.

No period stands out in the O − C.

Period change (not significant): 755.3 ± 2110 ms/yr (ΔBIC 2.762).

![O − C of CoRoT-2 b](figures/CoRoT-2_b_oc.svg)

**Transits and velocities in one fit** (51 velocities: SOPHIE · Alonso 2008, 10; HARPS03 · DRS 3.3.6, 24; CORALIE · Alonso 2008, 3; HARPS15 · DRS 3.3.6, 14; left out as too coarse for this planet: Gaia RVS): K 600.00 +26.30 −29.40 m/s, mass 3.4880 +0.2330 −0.2370 M Jup (1108.0 M⊕), e 0.032 +0.024 −0.021 (consistent with zero: under 0.0727 at 95%). The catalogue: K 603 m/s, 3.47 M Jup, e 0.0143.

**Long baseline:** 135 times over 19.07 yr (literature 117, TESS 18): dP/dt -38.35 ± 12.5 ms/yr (ΔBIC -4.459). No flag; Q′★ above 5.7e+3 (95%) if the planet raises the tide.

![All published times of CoRoT-2 b](figures/CoRoT-2_b_baseline.svg)

![CoRoT-2 b folded, TESS](figures/CoRoT-2_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** CoRoT-2 b subtracted; 24,037 points over 763.235 d, white noise 3116 ppm; periods 0.5 to 25.507 d; the periodogram's noise floor is SNR 5.36. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 17.50706 d | 9286 | 5.77 | 14.09 | 2 | residue (single event: one transit carries 62% of the SNR²) |
| 12.48515 d | 7314 | 5.26 | 12.25 | 4 | residue (single event: one transit carries 72% of the SNR²; one transit deviates (epoch 60, -4.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.3σ; odd/even depths differ by 4.4σ (9678 and 4513 ppm): an eclipsing binary at 24.9703 d?) |
| 13.36239 d | 10300 | 6.29 | 12.17 | 2 | residue (single event: one transit carries 82% of the SNR²; odd/even depths differ by 3.3σ (6239 and 11221 ppm): an eclipsing binary at 26.7248 d?) |
| 24.94518 d | 9260 | 4.88 | 11.83 | 2 | residue (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 29, -3.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ) |
| 13.60156 d | 8675 | 7.44 | 11.35 | 3 | residue (single event: one transit carries 79% of the SNR²; one transit deviates (epoch 0, -3.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.7σ; odd/even depths differ by 5.3σ (10177 and 3119 ppm): an eclipsing binary at 27.2031 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

