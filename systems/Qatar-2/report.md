# Qatar-2

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 2521105 | 1 | 2 min | 11,235 | 2460775 to 2460799 |
| K2 | ktwo212756297 | 1 | 59 s | 15,478 | 2457217 to 2457228 |

## Qatar-2 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | 11 | 0.686 | 0.16373 +0.00242 −0.00205 | 88.07 +1.23 −1.03 | 0.215 +0.108 −0.136 | 6.38 +0.10 −0.15 | 1.842 +0.016 −0.015 | 26809 +799 −669 | ok, 11 windows |
| K2 | 8 | 8 | 0.105 | 0.16275 +0.00076 −0.00068 | 89.12 +0.53 −0.54 | 0.100 +0.060 −0.059 | 6.48 +0.03 −0.03 | 1.835 +0.005 −0.004 | 26487 +248 −222 | ok, 8 windows |

**All missions on one line:** 19 times over 9.8 yr; T0 2457341.124736 ± 0.000026, P 1.33711658 ± 5.6e-8 d; χ²ᵣ 0.8109, scatter 0.3908 min (median error 0.659 min). No flag.

No period stands out in the O − C.

Period change (not significant): 136.1 ± 234 ms/yr (ΔBIC 2.605).

![O − C of Qatar-2 b](figures/Qatar-2_b_oc.svg)

**K2 and TESS in one fit** (K2 8 transits, TESS 11 transits; one Rp/R★, limb darkening per band): Rp/R★ 0.16272 +0.00082 −0.00062, i 89.08 +0.60 −0.55°, P 1.3371165846 d (+5.6e-8 −5.4e-8), converged. Each mission alone: K2 0.162748 ± 0.000722, TESS 0.163733 ± 0.00224 (0.42σ apart).

**Transits and velocities in one fit** (46 velocities: TRES · Bryan 2012, 43; HARPS15 · DRS 3.3.6, 3; left out as too coarse for this planet: Gaia RVS): K 590.10 +20.40 −17.30 m/s, mass 2.6310 +0.1040 −0.0890 M Jup (836.1 M⊕), e 0.027 +0.023 −0.018 (consistent with zero: under 0.0674 at 95%). The catalogue: K 558.7 m/s, 2.494 M Jup, e 0.

**Long baseline:** 52 times over 14.19 yr (literature 33, K2 8, TESS 11): dP/dt 1.366 ± 1.81 ms/yr (ΔBIC 3.381). No flag; Q′★ above 2.7e+5 (95%) if the planet raises the tide.

![All published times of Qatar-2 b](figures/Qatar-2_b_baseline.svg)

![Qatar-2 b folded, TESS](figures/Qatar-2_b_tess_fold.svg)

![Qatar-2 b folded, K2](figures/Qatar-2_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Qatar-2 b subtracted; 11,159 points over 23.711 d, white noise 3969 ppm; periods 0.5 to 10.52 d; the periodogram's noise floor is SNR 3.03. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.027441 d | 2808 | 0.345 | 5.724 | 8 | unstable |
| 4.992081 d | 2898 | 0.506 | 5.042 | 4 | candidate |
| 4.171602 d | 2313 | 0.627 | 5.015 | 5 | candidate |
| 8.867908 d | 3365 | 0.487 | 4.972 | 3 | candidate |
| 0.5064084 d | 919.5 | 0.629 | 4.894 | 30 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** Qatar-2 b subtracted; 15,417 points over 10.7794 d, white noise 613.8 ppm; periods 0.5 to 5.3897 d; the periodogram's noise floor is SNR 6.92. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.410969 d | 1061 | 6.54 | 12.26 | 3 | residue (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 0, 8.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 10.4σ; odd/even depths differ by 10.2σ (74 and 1853 ppm): an eclipsing binary at 8.8219 d?) |
| 5.501529 d | 1125 | 6.41 | 11.96 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 8.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 11.7σ; odd/even depths differ by 10.6σ (219 and 2254 ppm): an eclipsing binary at 11.0031 d?) |
| 3.521584 d | 834.3 | 5.35 | 9.874 | 3 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 10.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.6σ; odd/even depths differ by 7.0σ (50 and 1294 ppm): an eclipsing binary at 7.0432 d?) |
| 1.759898 d | 578 | 5.16 | 9.701 | 7 | residue (single event: one transit carries 80% of the SNR²; inconsistent depths: χ²/dof 39.1; odd/even depths differ by 4.2σ; odd/even depths differ by 4.2σ (844 and 337 ppm): an eclipsing binary at 3.5198 d?) |
| 2.188801 d | 593.9 | 6.53 | 9.68 | 5 | residue (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 0, 12.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.7σ; odd/even depths differ by 6.7σ (130 and 957 ppm): an eclipsing binary at 4.3776 d?) |

![Periodogram, K2](figures/residual_k2.svg)

