# Kepler-15

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27774415 | 13 | 30 min, 2 min | 197,642 | 2458683 to 2460584 |
| Kepler | kplr011359879 | 24 | 29 min, 59 s | 594,248 | 2454965 to 2456424 |

## Kepler-15 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 67 | 58 | 5.18 | 0.10063 +0.00008 −0.00327 | 88.09 +1.06 −0.63 | 0.408 +0.102 −0.214 | 12.22 +0.60 −0.71 | 3.165 +0.043 −0.000 | 10127 +17 −647 | ok, not converged, 58 windows |
| Kepler | 244 | 244 | 0.431 | 0.09770 +0.00000 −0.00000 | 87.31 +0.00 −0.00 | 0.527 +0.000 −0.000 | 11.23 +0.00 −0.00 | 3.245 +0.000 −0.000 | 9546 +0 −0 | ok, not converged, 244 windows |

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

Kepler fit: Short cadence binned to 300 s in 78 windows (the model integrates over the longer exposure).

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 302 times over 15.4 yr; T0 2455686.033051 ± 0.000021, P 4.94278326 ± 2.3e-7 d; χ²ᵣ 1.226, scatter 2.83 min (median error 0.456 min). No flag.

No period stands out in the O − C.

Period change (not significant): -1.381 ± 9 ms/yr (ΔBIC 5.682).

![O − C of Kepler-15 b](figures/Kepler-15_b_oc.svg)

**Kepler and TESS in one fit** (Kepler 244 transits, TESS 29 transits; one Rp/R★, limb darkening per band): Rp/R★ 0.10191 +0.00000 −0.00000, i 86.24 +0.00 −0.00°, P 4.9427848194 d (+0.0e+0 −0.0e+0), not converged. Each mission alone: Kepler 0.0977022 ± 0, TESS 0.100633 ± 0.00168 (1.75σ apart).

**Transits and velocities in one fit** (29 velocities: HET-HRS · Endl 2011, 23; FIES · Endl 2011, 6; left out as too coarse for this planet: Gaia RVS): K 115.80 +0.00 −0.00 m/s, mass 0.9083 +0.0000 −0.0000 M Jup (288.7 M⊕), e 0.239 +0.000 −0.000, ω 297.2 +0.0 −0.0°. The catalogue: K 78.7 m/s, 0.66 M Jup, e 0.06. The sampler did not converge: the uncertainties are approximate.

**Long baseline:** 302 times over 15.36 yr (Kepler 244, TESS 58): dP/dt -1.381 ± 9.01 ms/yr (ΔBIC 5.687). No flag; Q′★ above 2.4e+2 (95%) if the planet raises the tide.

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

