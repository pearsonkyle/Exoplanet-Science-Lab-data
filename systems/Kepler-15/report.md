# Kepler-15

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27774415 | 13 | 30 min, 2 min | 197,642 | 2458683 to 2460584 |
| Kepler | kplr011359879 | 24 | 29 min, 59 s | 594,248 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 11 sectors; 5-95 % range 7.667 ppt. ZTF g: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: 18.29 d in 1 of 9 seasons (not reliable), rms beyond its errors 0 mmag (an upper bound).

## Kepler-15 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 67 | 58 | 5.18 | 0.10331 +0.00159 −0.00204 | 86.82 +0.50 −0.41 | 0.600 +0.050 −0.068 | 10.82 +0.51 −0.47 | 3.242 +0.044 −0.044 | 10673 +331 −418 | ok, 58 windows |
| Kepler | 244 | 244 | 0.431 | 0.10284 +0.00035 −0.00026 | 86.02 +0.04 −0.04 | 0.683 +0.004 −0.004 | 9.84 +0.03 −0.04 | 3.333 +0.004 −0.004 | 10577 +73 −54 | ok, 244 windows |

Kepler fit: Short cadence binned to 300 s in 78 windows (the model integrates over the longer exposure).

**All missions on one line:** 302 times over 15.4 yr; T0 2455686.033051 ± 0.000021, P 4.94278326 ± 2.3e-7 d; χ²ᵣ 1.226, scatter 2.83 min (median error 0.456 min). No flag.

No period stands out in the O − C.

Period change (not significant): -1.381 ± 9 ms/yr (ΔBIC 5.682).

![O − C of Kepler-15 b](figures/Kepler-15_b_oc.svg)

**Kepler and TESS in one fit** (Kepler 244 transits, TESS 29 transits; one Rp/R★, limb darkening per band): Rp/R★ 0.10300 +0.00020 −0.00023, i 86.01 +0.04 −0.03°, P 4.9427832601 d (+2.6e-7 −2.4e-7), not converged. Each mission alone: Kepler 0.102843 ± 0.000308, TESS 0.103309 ± 0.00182 (0.25σ apart).

**Transits and velocities in one fit** (29 velocities: HET-HRS · Endl 2011, 23; FIES · Endl 2011, 6; left out as too coarse for this planet: Gaia RVS): K 77.82 +5.40 −7.18 m/s, mass 0.6420 +0.0488 −0.0675 M Jup (204.0 M⊕), e 0.171 +0.041 −0.035, ω 277.6 +7.4 −13.5°. The catalogue: K 78.7 m/s, 0.66 M Jup, e 0.06.

**Long baseline:** 302 times over 15.36 yr (Kepler 244, TESS 58): dP/dt -1.381 ± 9.01 ms/yr (ΔBIC 5.687). No flag; Q′★ above 3.5e+2 (95%) if the planet raises the tide.

![All published times of Kepler-15 b](figures/Kepler-15_b_baseline.svg)

![Kepler-15 b folded, TESS](figures/Kepler-15_b_tess_fold.svg)

![Kepler-15 b folded, Kepler](figures/Kepler-15_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-15 b subtracted; 196,761 points over 1900.97 d, white noise 7912 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.13. Listed: 91.85747 d (5974 ppm, SNR 13.07, 3 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 91.85747 d | 5974 | 5.49 | 13.07 | 3 | threshold (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 18, -7.9σ; another planet's transit or a gap's edge?)) |
| 99.21613 d | 5676 | 7.03 | 12.75 | 2 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 16, -5.6σ; another planet's transit or a gap's edge?)) |
| 73.48529 d | 5641 | 5.96 | 12.69 | 3 | alias (single event: one transit carries 79% of the SNR²; one transit deviates (epoch 22, -7.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.9σ; odd/even depths differ by 7.9σ (9321 and 2293 ppm): an eclipsing binary at 146.9706 d?) |
| 61.78554 d | 5492 | 5.49 | 12.2 | 4 | alias (single event: one transit carries 64% of the SNR²; inconsistent depths: χ²/dof 60.0) |
| 62.86693 d | 4574 | 5.02 | 11.68 | 4 | candidate (single event: one transit carries 73% of the SNR²; inconsistent depths: χ²/dof 43.6; odd/even depths differ by 5.2σ; odd/even depths differ by 5.1σ (3991 and 10980 ppm): an eclipsing binary at 125.7339 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-15 b subtracted; 592,711 points over 1459.45 d, white noise 171.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.36. Listed: 0.9885689 d (60.08 ppm, SNR 11.14, 383 transits); 0.7061268 d (52.28 ppm, SNR 10.45, 538 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.942724 d | 272.3 | 0.533 | 23.42 | 78 | residue |
| 2.471353 d | 145.1 | 0.548 | 17.99 | 153 | residue (odd/even depths differ by 14.7σ (267 and 28 ppm): an eclipsing binary at 4.9427 d?) |
| 9.885421 d | 330.3 | 0.369 | 16.75 | 39 | residue |
| 1.647611 d | 102.7 | 0.489 | 14.75 | 230 | residue |
| 14.82848 d | 360.1 | 0.377 | 14.67 | 25 | residue |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-15 b subtracted; 789,758 points over 5619.82 d, white noise 497 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.76. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.942691 d | 273 | 0.492 | 22.38 | 132 | residue |
| 2.471356 d | 148.7 | 0.515 | 17.76 | 263 | residue (odd/even depths differ by 14.2σ (271 and 33 ppm): an eclipsing binary at 4.9427 d?) |
| 59.31255 d | 289 | 0.855 | 8.79 | 10 | alias |
| 44.48388 d | 252.7 | 0.782 | 8.678 | 14 | alias |
| 93.27279 d | 111.9 | 5.88 | 7.334 | 15 | alias (single event: one transit carries 76% of the SNR²; one transit deviates (epoch 7, 9.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.8σ; odd/even depths differ by 3.7σ (176 and 62 ppm): an eclipsing binary at 186.5456 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

