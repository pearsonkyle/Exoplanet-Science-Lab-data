# Kepler-422

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 123495874 | 12 | 30 min, 2 min | 171,496 | 2458683 to 2460559 |
| Kepler | kplr009631995 | 41 | 29 min, 59 s | 1,516,645 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 10 sectors; 5-95 % range 6.116 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-422 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 38 | 36 | 4.56 | 0.09293 +0.00129 −0.00149 | 88.50 +0.54 −0.39 | 0.378 +0.080 −0.126 | 14.40 +0.56 −0.56 | 4.307 +0.050 −0.043 | 8635 +241 −276 | ok, 36 windows |
| Kepler | 167 | 167 | 0.367 | 0.09572 +0.00015 −0.00014 | 87.89 +0.03 −0.03 | 0.498 +0.006 −0.006 | 13.54 +0.04 −0.04 | 4.355 +0.003 −0.003 | 9163 +28 −28 | ok, not converged, 167 windows |

Kepler fit: Short cadence binned to 300 s in 132 windows (the model integrates over the longer exposure).

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 203 times over 15.3 yr; T0 2455633.674423 ± 0.000023, P 7.89144760 ± 4.3e-7 d; χ²ᵣ 1.268, scatter 2.334 min (median error 0.379 min). No flag.

No period stands out in the O − C.

Period change (not significant): -31.43 ± 17 ms/yr (ΔBIC 0.9992).

![O − C of Kepler-422 b](figures/Kepler-422_b_oc.svg)

**Kepler and TESS in one fit** (Kepler 84 transits, TESS 36 transits; one Rp/R★, limb darkening per band): Rp/R★ 0.09544 +0.00022 −0.00019, i 87.96 +0.04 −0.04°, P 7.8914470328 d (+5.2e-7 −5.0e-7), not converged. Each mission alone: Kepler 0.0957216 ± 0.000146, TESS 0.0929265 ± 0.00139 (2σ apart).

**Transits and velocities in one fit** (38 velocities: Gaia RVS, 38): the sets are too coarse for this planet: K < 3942 m/s, mass < 42.8 M Jup (95%), e held. The catalogue: K 40 m/s, 0.43 M Jup, e 0.

**Long baseline:** 203 times over 15.34 yr (Kepler 167, TESS 36): dP/dt -31.43 ± 16.9 ms/yr (ΔBIC 1.869). No flag.

![All published times of Kepler-422 b](figures/Kepler-422_b_baseline.svg)

![Kepler-422 b folded, TESS](figures/Kepler-422_b_tess_fold.svg)

![Kepler-422 b folded, Kepler](figures/Kepler-422_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-422 b subtracted; 170,780 points over 1875.84 d, white noise 6208 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.36. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 91.74708 d | 4928 | 2.17 | 8.157 | 3 | candidate (single event: one transit carries 74% of the SNR²; one transit deviates (epoch 3, 5.9σ; another planet's transit or a gap's edge?)) |
| 90.69204 d | 5288 | 3.04 | 7.972 | 2 | alias (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 3, 5.4σ; another planet's transit or a gap's edge?)) |
| 86.38005 d | 7013 | 3.56 | 7.963 | 2 | candidate (single event: one transit carries 92% of the SNR²; odd/even depths differ by 3.4σ (7622 and 2944 ppm): an eclipsing binary at 172.7601 d?) |
| 71.42644 d | 6051 | 2 | 7.559 | 2 | candidate (single event: one transit carries 89% of the SNR²; one transit deviates (epoch 4, 5.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.1σ; odd/even depths differ by 6.0σ (3135 and 13887 ppm): an eclipsing binary at 142.8529 d?) |
| 85.50832 d | 2795 | 3.92 | 6.765 | 4 | candidate (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 3, 4.7σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-422 b subtracted; 1,512,697 points over 1470.42 d, white noise 722.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 82.91308 d | 133.7 | 5.76 | 11.7 | 16 | threshold (single event: one transit carries 57% of the SNR²; inconsistent depths: χ²/dof 56.9) |
| 59.22846 d | 129.3 | 3.87 | 10.36 | 21 | threshold (single event: one transit carries 59% of the SNR²; inconsistent depths: χ²/dof 36.2) |
| 76.42244 d | 129.1 | 4.96 | 10.1 | 15 | threshold (inconsistent depths: χ²/dof 27.9) |
| 78.08346 d | 126.1 | 4.59 | 10.05 | 17 | threshold (single event: one transit carries 86% of the SNR²; inconsistent depths: χ²/dof 33.6; odd/even depths differ by 3.7σ; odd/even depths differ by 3.9σ (75 and 174 ppm): an eclipsing binary at 156.1669 d?) |
| 41.45408 d | 80.89 | 5.21 | 9.354 | 31 | alias (single event: one transit carries 55% of the SNR²; inconsistent depths: χ²/dof 28.8; odd/even depths differ by 6.1σ; odd/even depths differ by 5.8σ (133 and 31 ppm): an eclipsing binary at 82.9082 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-422 b subtracted; 1,684,321 points over 5605.67 d, white noise 763.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 82.91436 d | 135.7 | 5.77 | 11.86 | 18 | candidate (single event: one transit carries 58% of the SNR²; inconsistent depths: χ²/dof 49.8) |
| 59.22819 d | 132.1 | 3.86 | 10.53 | 25 | candidate (single event: one transit carries 59% of the SNR²; inconsistent depths: χ²/dof 30.3) |
| 99.0206 d | 191.8 | 2.49 | 10.23 | 18 | alias (single event: one transit carries 62% of the SNR²; inconsistent depths: χ²/dof 29.7; odd/even depths differ by 9.0σ; odd/even depths differ by 9.1σ (17 and 362 ppm): an eclipsing binary at 198.0412 d?) |
| 78.08367 d | 123.3 | 4.99 | 10.22 | 22 | alias (single event: one transit carries 85% of the SNR²; inconsistent depths: χ²/dof 26.6; odd/even depths differ by 3.9σ; odd/even depths differ by 3.9σ (72 and 168 ppm): an eclipsing binary at 156.1673 d?) |
| 76.46068 d | 136.7 | 4.57 | 10.16 | 19 | alias (single event: one transit carries 51% of the SNR²; inconsistent depths: χ²/dof 19.6) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

