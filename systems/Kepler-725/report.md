# Kepler-725

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164652841 | 1 | 2 min | 18,136 | 2460533 to 2460559 |
| Kepler | kplr008672910 | 26 | 29 min, 59 s | 729,584 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 1 sector; 5-95 % range 17.71 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 6.568 mmag (an upper bound). ZTF r: 17.62 d in 1 of 9 seasons (not reliable), rms beyond its errors 4.703 mmag (an upper bound).

## Kepler-725 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | 1 | 8.65 | 0.11118 +0.00854 −0.00875 | 89.59 +0.13 −0.10 | 0.515 +0.103 −0.155 | 58.60 +2.53 −2.28 | 6.424 +0.324 −0.311 | 12361 +1972 −1869 | ok, 1 window |
| Kepler | 27 | 27 | 0.885 | 0.11285 +0.00070 −0.00067 | 89.84 +0.06 −0.04 | 0.214 +0.056 −0.079 | 64.14 +0.74 −0.82 | 6.527 +0.017 −0.017 | 12736 +159 −152 | ok, 27 windows |

Kepler fit: Short cadence binned to 300 s in 13 windows (the model integrates over the longer exposure).

**All missions on one line:** 28 times over 15.1 yr; T0 2455792.817361 ± 0.000612, P 39.64316522 ± 5.5e-5 d; χ²ᵣ 27.87, scatter 5.335 min (median error 0.897 min). Flags: excess scatter, periodic candidate.

Strongest period in the O − C: 866.45 d, half-amplitude 6.102 ± 0.261 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 0.0000127.

![O − C of Kepler-725 b](figures/Kepler-725_b_oc.svg)

**Kepler and TESS in one fit** (Kepler 27 transits, TESS 1 transits; one Rp/R★, limb darkening per band): Rp/R★ 0.11286 +0.00066 −0.00057, i 89.85 +0.06 −0.04°, P 39.643165914 d (+9.6e-6 −1.1e-5), not converged. Each mission alone: Kepler 0.112854 ± 0.000688, TESS 0.11118 ± 0.00864 (0.19σ apart).

**Velocities:** no velocities.

**Long baseline:** 28 times over 15.09 yr (Kepler 27, TESS 1): dP/dt 1311 ± 3400 ms/yr (ΔBIC 3.183). No flag.

![All published times of Kepler-725 b](figures/Kepler-725_b_baseline.svg)

![Kepler-725 b folded, TESS](figures/Kepler-725_b_tess_fold.svg)

![Kepler-725 b folded, Kepler](figures/Kepler-725_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-725 b subtracted; 18,058 points over 25.8105 d, white noise 20860 ppm; periods 0.5 to 12.905 d; the periodogram's noise floor is SNR 2.82. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.668012 d | 16020 | 0.508 | 5.021 | 4 | candidate (single event: one transit carries 53% of the SNR²) |
| 3.138953 d | 10120 | 0.463 | 4.287 | 8 | candidate |
| 0.5252103 d | 7992 | 0.127 | 4.285 | 47 | alias |
| 0.5597091 d | 4440 | 0.4 | 4.185 | 46 | alias |
| 2.345303 d | 7081 | 0.722 | 4.179 | 10 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-725 b subtracted; 727,500 points over 1459.46 d, white noise 349.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.05. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 93.35471 d | 409.5 | 4.35 | 10.74 | 9 | alias (single event: one transit carries 75% of the SNR²; inconsistent depths: χ²/dof 20.7) |
| 40.00634 d | 270.5 | 3.16 | 9.221 | 24 | residue (single event: one transit carries 61% of the SNR²; inconsistent depths: χ²/dof 9.6) |
| 46.67463 d | 222.2 | 3.9 | 8.192 | 21 | alias (single event: one transit carries 70% of the SNR²; inconsistent depths: χ²/dof 11.9; odd/even depths differ by 6.5σ; odd/even depths differ by 5.9σ (87 and 410 ppm): an eclipsing binary at 93.3493 d?) |
| 72.68557 d | 305 | 3.69 | 7.853 | 12 | alias (single event: one transit carries 68% of the SNR²; inconsistent depths: χ²/dof 10.5; odd/even depths differ by 4.3σ; odd/even depths differ by 4.6σ (539 and 175 ppm): an eclipsing binary at 145.3711 d?) |
| 69.40163 d | 352 | 2.41 | 7.732 | 15 | candidate (single event: one transit carries 57% of the SNR²; inconsistent depths: χ²/dof 9.7) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-725 b subtracted; 745,864 points over 5594.69 d, white noise 350.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.64. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 93.35472 d | 409.9 | 4.35 | 10.55 | 9 | threshold (single event: one transit carries 71% of the SNR²; inconsistent depths: χ²/dof 19.7) |
| 40.00647 d | 272.3 | 3.28 | 9.383 | 25 | residue (single event: one transit carries 60% of the SNR²; inconsistent depths: χ²/dof 9.4) |
| 46.67711 d | 210.7 | 4.6 | 8.335 | 22 | alias (single event: one transit carries 70% of the SNR²; inconsistent depths: χ²/dof 10.6; odd/even depths differ by 6.8σ; odd/even depths differ by 6.7σ (59 and 401 ppm): an eclipsing binary at 93.3542 d?) |
| 72.68603 d | 318 | 3.68 | 8.134 | 13 | alias (single event: one transit carries 65% of the SNR²; inconsistent depths: χ²/dof 9.9; odd/even depths differ by 4.7σ; odd/even depths differ by 4.8σ (553 and 174 ppm): an eclipsing binary at 145.3721 d?) |
| 66.08117 d | 398.4 | 1.53 | 7.523 | 19 | candidate (inconsistent depths: χ²/dof 5.6; odd/even depths differ by 5.2σ; odd/even depths differ by 5.2σ (701 and 151 ppm): an eclipsing binary at 132.1623 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

