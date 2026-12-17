# Kepler-8

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 123233041 | 8 | 30 min, 2 min | 121,490 | 2458683 to 2460533 |
| Kepler | kplr006922244 | 36 | 29 min, 59 s | 1,343,491 | 2454954 to 2456424 |

## Kepler-8 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 56 | 52 | 6.1 | 0.09350 +0.00117 −0.00104 | 83.72 +0.42 −0.42 | 0.731 +0.024 −0.027 | 6.68 +0.22 −0.23 | 3.309 +0.048 −0.051 | 8742 +221 −193 | ok, 52 windows |
| Kepler | 344 | 344 | 0.506 | 0.09495 +0.00025 −0.00023 | 83.83 +0.05 −0.06 | 0.728 +0.003 −0.004 | 6.78 +0.02 −0.02 | 3.274 +0.004 −0.003 | 9015 +47 −44 | ok, not converged, 172 windows |

Kepler fit: Short cadence binned to 300 s in 263 windows (the model integrates over the longer exposure).

Kepler fit: 172 of 344 windows fitted (one in 2), to keep the fit under 60000 points.

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 396 times over 15.3 yr; T0 2455655.096623 ± 0.000020, P 3.52249834 ± 1.6e-7 d; χ²ᵣ 1.105, scatter 2.397 min (median error 0.513 min). No flag.

No period stands out in the O − C.

Period change (not significant): -1.966 ± 7.56 ms/yr (ΔBIC 5.907).

![O − C of Kepler-8 b](figures/Kepler-8_b_oc.svg)

**Transits and velocities in one fit** (15 velocities: HIRES · Jenkins 2010, 15; left out as too coarse for this planet: Gaia RVS): K 68.83 +17.42 −16.09 m/s, mass 0.5937 +0.1537 −0.1445 M Jup (188.7 M⊕), e 0.021 +0.019 −0.015 (consistent with zero: under 0.0519 at 95%). The catalogue: K 68.4 m/s, 0.59 M Jup, e 0.

**Long baseline:** 396 times over 15.27 yr (Kepler 344, TESS 52): dP/dt -1.966 ± 7.57 ms/yr (ΔBIC 5.914). No flag; Q′★ above 3.3e+3 (95%) if the planet raises the tide.

![All published times of Kepler-8 b](figures/Kepler-8_b_baseline.svg)

![Kepler-8 b folded, TESS](figures/Kepler-8_b_tess_fold.svg)

![Kepler-8 b folded, Kepler](figures/Kepler-8_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-8 b subtracted; 120,949 points over 1849.77 d, white noise 6721 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.75. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.82851 d | 4516 | 3.76 | 9.045 | 2 | alias (single event: one transit carries 83% of the SNR²; one transit deviates (epoch 11, 2.6σ; another planet's transit or a gap's edge?)) |
| 72.84731 d | 4700 | 3.76 | 9.022 | 2 | alias (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 22, -2.4σ; another planet's transit or a gap's edge?)) |
| 81.28522 d | 4806 | 3.17 | 8.394 | 3 | candidate (single event: one transit carries 85% of the SNR²; odd/even depths differ by 3.4σ; odd/even depths differ by 3.4σ (6849 and 2926 ppm): an eclipsing binary at 162.5704 d?) |
| 56.64023 d | 4138 | 3.76 | 8.304 | 2 | alias (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 18, 3.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.3σ; odd/even depths differ by 4.3σ (2108 and 6409 ppm): an eclipsing binary at 113.2805 d?) |
| 61.88935 d | 2936 | 4.86 | 8.234 | 4 | alias (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 17, 3.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ; odd/even depths differ by 3.9σ (3959 and 1070 ppm): an eclipsing binary at 123.7787 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-8 b subtracted; 1,340,186 points over 1470.42 d, white noise 888.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.18. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.522411 d | 112.8 | 0.903 | 14.05 | 262 | residue (secondary eclipse at phase 0.041, 79% of the transit's depth (SNR 11.1): a companion that bright is a star (eclipsing binary)) |
| 1.761223 d | 26.66 | 5.57 | 11.28 | 720 | residue (inconsistent depths: χ²/dof 1.9; odd/even depths differ by 7.4σ; odd/even depths differ by 6.9σ (11 and 44 ppm): an eclipsing binary at 3.5224 d?) |
| 7.044771 d | 97.41 | 1.43 | 10.66 | 169 | residue (one transit deviates (epoch 200, 4.1σ; another planet's transit or a gap's edge?); secondary eclipse at phase 0.501, 73% of the transit's depth (SNR 7.8): a companion that bright is a star (eclipsing binary)) |
| 10.56534 d | 50.94 | 6.55 | 9.637 | 119 | residue (inconsistent depths: χ²/dof 1.8) |
| 14.09045 d | 54.27 | 7.21 | 9.636 | 93 | residue (inconsistent depths: χ²/dof 2.5; secondary eclipse at phase 0.750, 81% of the transit's depth (SNR 7.7): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

