# PH2

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 416279912 | 16 | 30 min, 2 min, 3 min | 197,330 | 2458683 to 2460584 |
| Kepler | kplr012735740 | 18 | 29 min | 65,264 | 2454954 to 2456424 |

## PH2 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | 1 | 3.31 | 0.08748 +0.00135 −0.00169 | 89.94 +0.04 −0.05 | 0.185 +0.125 −0.127 | 191.41 +3.99 −5.24 | 10.812 +0.149 −0.131 | 7652 +238 −293 | ok, 1 window |
| Kepler | 5 | 5 | 0.475 | 0.09050 +0.00054 −0.00048 | 89.89 +0.02 −0.02 | 0.316 +0.042 −0.052 | 186.74 +2.73 −2.52 | 10.829 +0.029 −0.026 | 8191 +98 −86 | ok, 5 windows |

**All missions on one line:** 6 times over 14.7 yr; T0 2455761.123028 ± 0.000289, P 282.52562780 ± 1.6e-4 d; χ²ᵣ 3.655, scatter 2.799 min (median error 0.515 min). No flag.

![O − C of PH2 b](figures/PH2_b_oc.svg)

**Kepler and TESS in one fit** (Kepler 5 transits, TESS 1 transits; one Rp/R★, limb darkening per band): Rp/R★ 0.09044 +0.00044 −0.00047, i 89.89 +0.02 −0.02°, P 282.52563543 d (+7.9e-5 −8.3e-5), converged. Each mission alone: Kepler 0.0905042 ± 0.000509, TESS 0.087477 ± 0.00152 (1.89σ apart).

**Transits and velocities in one fit** (39 velocities: Gaia RVS, 39): the sets are too coarse for this planet: K < 1934 m/s, mass < 59.77 M Jup (95%), e held. The catalogue: K 9 m/s, 0.274 M Jup, e 0.215.

![PH2 b folded, TESS](figures/PH2_b_tess_fold.svg)

![PH2 b folded, Kepler](figures/PH2_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** PH2 b subtracted; 196,195 points over 1900.97 d, white noise 3470 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.61. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 88.35535 d | 4400 | 5.99 | 8.227 | 2 | alias (single event: one transit carries 99% of the SNR²; odd/even depths differ by 3.3σ (1163 and 4438 ppm): an eclipsing binary at 176.7107 d?) |
| 86.87774 d | 2350 | 1.93 | 7.859 | 4 | candidate (single event: one transit carries 64% of the SNR²; one transit deviates (epoch 18, 3.2σ; another planet's transit or a gap's edge?)) |
| 91.51585 d | 6202 | 3.34 | 7.817 | 1 |  (1 transit with data) |
| 79.66883 d | 2071 | 1.43 | 7.416 | 6 | alias (single event: one transit carries 62% of the SNR²; one transit deviates (epoch 20, 4.2σ; another planet's transit or a gap's edge?)) |
| 97.59471 d | 2555 | 2.19 | 7.035 | 2 | candidate (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 16, 2.9σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** PH2 b subtracted; 65,027 points over 1470.42 d, white noise 104.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.25. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 70.63103 d | 136.7 | 1.26 | 7.634 | 11 | residue (one transit deviates (epoch 19, 2.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.9σ; odd/even depths differ by 5.7σ (252 and 46 ppm): an eclipsing binary at 141.2621 d?) |
| 58.98429 d | 116.1 | 1.37 | 7.426 | 19 | candidate (single event: one transit carries 64% of the SNR²; one transit deviates (epoch 16, 8.1σ; another planet's transit or a gap's edge?)) |
| 77.93724 d | 82.5 | 3.48 | 7.071 | 17 | alias (single event: one transit carries 54% of the SNR²; inconsistent depths: χ²/dof 10.1; odd/even depths differ by 3.2σ; odd/even depths differ by 3.1σ (43 and 117 ppm): an eclipsing binary at 155.8745 d?) |
| 47.77648 d | 77.25 | 2.29 | 6.954 | 28 | alias |
| 66.90072 d | 67.28 | 4.35 | 6.942 | 19 | candidate (single event: one transit carries 63% of the SNR²; one transit deviates (epoch 19, 7.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.1σ) |

![Periodogram, Kepler](figures/residual_kepler.svg)

