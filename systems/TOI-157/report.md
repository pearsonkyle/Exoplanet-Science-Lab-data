# TOI-157

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 140691463 | 43 | 30 min, 2 min | 570,850 | 2458325 to 2461046 |

## TOI-157 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 467 | 464 | 1.47 | 0.11392 +0.00049 −0.00054 | 82.83 +0.18 −0.18 | 0.778 +0.010 −0.010 | 6.23 +0.09 −0.08 | 2.059 +0.010 −0.010 | 12977 +112 −124 | ok, 155 windows |

TESS fit: 155 of 464 windows fitted (one in 3), to keep the fit under 60000 points.

**All missions on one line:** 464 times over 7.4 yr; T0 2459631.469435 ± 0.000048, P 2.08453963 ± 1.2e-7 d; χ²ᵣ 0.9325, scatter 1.541 min (median error 1.47 min). No flag.

No period stands out in the O − C.

Period change (not significant): 0.4791 ± 10.6 ms/yr (ΔBIC 6.138).

![O − C of TOI-157 b](figures/TOI-157_b_oc.svg)

**Transits and velocities in one fit** (22 velocities: CORALIE14 CORALIE · DRS 3.3.12, 22; left out as too coarse for this planet: Gaia RVS): K 196.60 +17.50 −17.00 m/s, mass 1.2060 +0.1040 −0.1140 M Jup (383.2 M⊕), e 0.034 +0.033 −0.023 (consistent with zero: under 0.0921 at 95%). The catalogue: K 192 m/s, 1.18 M Jup, e 0.

![TOI-157 b folded, TESS](figures/TOI-157_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-157 b subtracted; 568,416 points over 2720.49 d, white noise 2914 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.08454 d | 141.5 | 4.35 | 9.993 | 469 | residue (inconsistent depths: χ²/dof 1.9) |
| 4.169079 d | 138.9 | 4.63 | 7.147 | 235 | residue (inconsistent depths: χ²/dof 2.1) |
| 64.40582 d | 473.8 | 4.7 | 6.691 | 17 | candidate (single event: one transit carries 58% of the SNR²; inconsistent depths: χ²/dof 7.7) |
| 14.23192 d | 188.7 | 4.88 | 5.568 | 76 | alias (one transit deviates (epoch 190, 9.2σ; another planet's transit or a gap's edge?)) |
| 14.40866 d | 461.4 | 0.758 | 5.275 | 57 | candidate (one transit deviates (epoch 188, 5.7σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

