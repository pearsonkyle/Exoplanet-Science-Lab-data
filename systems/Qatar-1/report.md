# Qatar-1

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 236887394 | 23 | 30 min, 2 min | 308,867 | 2458711 to 2460663 |

## Qatar-1 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 348 | 346 | 0.696 | 0.14452 +0.00074 −0.00079 | 84.48 +0.15 −0.13 | 0.616 +0.011 −0.012 | 6.41 +0.06 −0.05 | 1.646 +0.006 −0.006 | 20885 +213 −228 | ok, not converged, 173 windows |

TESS fit: 173 of 346 windows fitted (one in 2), to keep the fit under 60000 points.

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 346 times over 5.3 yr; T0 2459826.764874 ± 0.000027, P 1.42002451 ± 5.9e-8 d; χ²ᵣ 0.9405, scatter 0.7769 min (median error 0.696 min). No flag.

No period stands out in the O − C.

Period change (not significant): 6.515 ± 7.2 ms/yr (ΔBIC 5.028).

![O − C of Qatar-1 b](figures/Qatar-1_b_oc.svg)

**Transits and velocities in one fit** (7 velocities: HARPN HARPN · DRS 0.3.7, 7; left out as too coarse for this planet: Gaia RVS, HARPN · Covino 2013): K 262.30 +14.30 −12.40 m/s, mass 1.2940 +0.0840 −0.0750 M Jup (411.2 M⊕), e held. The catalogue: K 261.6 m/s, 1.294 M Jup, e 0.

**Long baseline:** 426 times over 13.75 yr (literature 80, TESS 346): dP/dt 3.814 ± 0.938 ms/yr (ΔBIC -10.48). No flag; Q′★ above 5.7e+24 (95%) if the planet raises the tide.

![All published times of Qatar-1 b](figures/Qatar-1_b_baseline.svg)

![Qatar-1 b folded, TESS](figures/Qatar-1_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Qatar-1 b subtracted; 307,408 points over 1951.38 d, white noise 2847 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.420036 d | 210.9 | 4.06 | 11.98 | 353 | residue (inconsistent depths: χ²/dof 3.9) |
| 80.29454 d | 1462 | 5.25 | 10.91 | 5 | alias (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 22, 7.6σ; another planet's transit or a gap's edge?)) |
| 84.50046 d | 889.2 | 7.3 | 9.846 | 7 | threshold (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 21, 10.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.0σ; odd/even depths differ by 6.0σ (1297 and 176 ppm): an eclipsing binary at 169.0009 d?) |
| 77.94146 d | 1084 | 4.79 | 9.011 | 7 | alias (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 23, 8.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.3σ; odd/even depths differ by 4.3σ (1458 and 357 ppm): an eclipsing binary at 155.8829 d?) |
| 56.34601 d | 745.9 | 5.93 | 8.966 | 10 | alias (single event: one transit carries 75% of the SNR²; inconsistent depths: χ²/dof 20.0) |

![Periodogram, TESS](figures/residual_tess.svg)

