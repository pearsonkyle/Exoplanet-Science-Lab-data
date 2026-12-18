# EPIC 211945201

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 243244680 | 5 | 2 min, 3 min | 64,267 | 2459500 to 2461063 |
| K2 | ktwo211945201 | 2 | 29 min, 59 s | 117,827 | 2457140 to 2458175 |

## EPIC 211945201 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | 5 | 4.44 | 0.04322 +0.00106 −0.00095 | 87.94 +0.09 −0.10 | 0.843 +0.014 −0.016 | 23.48 +0.79 −0.74 | 3.896 +0.088 −0.078 | 1868 +93 −81 | ok, 5 windows |
| K2 | 7 | 7 | 0.638 | 0.04163 +0.00033 −0.00039 | 88.03 +0.09 −0.07 | 0.837 +0.009 −0.012 | 24.31 +0.74 −0.60 | 3.798 +0.024 −0.022 | 1733 +27 −32 | ok, 7 windows |

**All missions on one line:** 12 times over 8.5 yr; T0 2458035.971880 ± 0.000189, P 19.49215748 ± 8.6e-6 d; χ²ᵣ 0.7786, scatter 2.292 min (median error 2.22 min). No flag.

No period stands out in the O − C.

Period change (not significant): -138.1 ± 472 ms/yr (ΔBIC 2.399).

![O − C of EPIC 211945201 b](figures/EPIC_211945201_b_oc.svg)

**K2 and TESS in one fit** (K2 7 transits, TESS 5 transits; one Rp/R★, limb darkening per band): Rp/R★ 0.04176 +0.00031 −0.00033, i 88.01 +0.06 −0.06°, P 19.492155543 d (+8.5e-6 −8.7e-6), converged. Each mission alone: K2 0.0416278 ± 0.000358, TESS 0.0432205 ± 0.001 (1.49σ apart).

**Transits and velocities in one fit** (21 velocities: Gaia RVS, 21): the sets are too coarse for this planet: K < 505.1 m/s, mass < 7.667 M Jup (95%), e held. The catalogue: K 5.7 m/s, 0.03460987 M Jup, e 0.

**Long baseline:** 12 times over 8.539 yr (K2 7, TESS 5): dP/dt -138.1 ± 472 ms/yr (ΔBIC 2.399). No flag.

![All published times of EPIC 211945201 b](figures/EPIC_211945201_b_baseline.svg)

![EPIC 211945201 b folded, TESS](figures/EPIC_211945201_b_tess_fold.svg)

![EPIC 211945201 b folded, K2](figures/EPIC_211945201_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** EPIC 211945201 b subtracted; 64,006 points over 1562.58 d, white noise 840.2 ppm; periods 0.5 to 60.663 d; the periodogram's noise floor is SNR 5.71. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 10.89483 d | 206.2 | 4.19 | 6.741 | 8 | candidate |
| 52.05941 d | 338.8 | 6.06 | 6.733 | 2 | candidate (single event: one transit carries 55% of the SNR²) |
| 48.58879 d | 337.9 | 6.08 | 6.725 | 2 | candidate (single event: one transit carries 56% of the SNR²) |
| 58.64029 d | 298.3 | 6.06 | 6.051 | 2 | untested (single event: one transit carries 67% of the SNR²) |
| 46.91223 d | 298.3 | 6.06 | 6.051 | 2 | candidate (single event: one transit carries 67% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** EPIC 211945201 b subtracted; 117,400 points over 1035.36 d, white noise 112.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.81. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 86.83121 d | 329.2 | 10.9 | 19.94 | 2 | alias (single event: one transit carries 65% of the SNR²; odd/even depths differ by 3.1σ; odd/even depths differ by 3.3σ (271 and 378 ppm): an eclipsing binary at 173.6624 d?; secondary eclipse at phase 0.025, 33% of the transit's depth (SNR 8.8): a companion that bright is a star (eclipsing binary)) |
| 95.51529 d | 332.3 | 10.8 | 19.91 | 2 | candidate (single event: one transit carries 65% of the SNR²; secondary eclipse at phase 0.023, 30% of the transit's depth (SNR 8.2): a companion that bright is a star (eclipsing binary)) |
| 79.61157 d | 309.3 | 6.49 | 18.17 | 3 | alias (single event: one transit carries 64% of the SNR²; one transit deviates (epoch 0, 5.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.9σ (62 and 327 ppm): an eclipsing binary at 159.2231 d?) |
| 83.86668 d | 310.6 | 4.01 | 14.86 | 2 | alias (single event: one transit carries 51% of the SNR²; one transit deviates (epoch 0, 3.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ; odd/even depths differ by 3.8σ (264 and 448 ppm): an eclipsing binary at 167.7334 d?) |
| 92.25335 d | 310.4 | 4.01 | 14.85 | 2 | alias (single event: one transit carries 51% of the SNR²; one transit deviates (epoch 0, 3.2σ; another planet's transit or a gap's edge?)) |

![Periodogram, K2](figures/residual_k2.svg)

