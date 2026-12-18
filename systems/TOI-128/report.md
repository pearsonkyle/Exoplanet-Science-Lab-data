# TOI-128

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 391949880 | 21 | 2 min, 3 min | 334,546 | 2458325 to 2460907 |

## TOI-128.01

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 98 | 78 | 4.85 | 0.02194 +0.00029 −0.00027 | 85.66 +0.33 −0.33 | 0.802 +0.020 −0.025 | 10.60 +0.53 −0.50 | 2.265 +0.019 −0.017 | 481 +13 −12 | ok, not converged, 78 windows |

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 78 times over 7.1 yr; T0 2459731.225000 ± 0.000330, P 4.94047578 ± 1.9e-6 d; χ²ᵣ 0.7165, scatter 5.839 min (median error 4.85 min). No flag.

No period stands out in the O − C.

Period change (not significant): -133.1 ± 171 ms/yr (ΔBIC 3.754).

![O − C of TOI-128.01](figures/TOI-128.01_oc.svg)

**Transits and velocities in one fit** (22 velocities: HARPS post-2015, 22; left out as too coarse for this planet: Gaia RVS, CORALIE14 CORALIE · DRS 3.3.12): the amplitude is not measured: K < 12.3 m/s, mass < 0.07795 M Jup (95%), e 0.449 +0.151 −0.207, ω 73.6 +67.1 −75.8°.

![TOI-128.01 folded, TESS](figures/TOI-128.01_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-128.01 subtracted; 332,978 points over 2581.72 d, white noise 404.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.66. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 57.72652 d | 458.5 | 3.18 | 10.65 | 6 | candidate (single event: one transit carries 76% of the SNR²; inconsistent depths: χ²/dof 22.6; odd/even depths differ by 6.1σ; odd/even depths differ by 6.0σ (37 and 620 ppm): an eclipsing binary at 115.4530 d?) |
| 59.27595 d | 299.1 | 4.65 | 9.282 | 7 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 17, 13.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ; odd/even depths differ by 3.7σ (403 and 164 ppm): an eclipsing binary at 118.5519 d?) |
| 80.1621 d | 431.9 | 6.4 | 8.879 | 4 | candidate (single event: one transit carries 62% of the SNR²) |
| 93.05336 d | 350.9 | 4.05 | 8.721 | 6 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 11, 13.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.9σ; odd/even depths differ by 7.7σ (589 and -58 ppm): an eclipsing binary at 186.1067 d?) |
| 48.99648 d | 236 | 4.58 | 7.537 | 9 | alias (single event: one transit carries 75% of the SNR²; inconsistent depths: χ²/dof 18.1) |

![Periodogram, TESS](figures/residual_tess.svg)

