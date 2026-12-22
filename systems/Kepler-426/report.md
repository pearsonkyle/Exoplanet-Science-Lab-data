# Kepler-426

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 299220166 | 10 | 2 min | 162,279 | 2459391 to 2460559 |
| Kepler | kplr011502867 | 23 | 29 min, 59 s | 593,671 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 10 sectors; 5-95 % range 17.7 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 8 seasons, rms beyond its errors 6.233 mmag (an upper bound).

## Kepler-426 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 70 | folded (SNR 36.8) | — | 0.11623 +0.00229 −0.00212 | 86.03 +0.40 −0.35 | 0.697 +0.033 −0.041 | 10.07 +0.45 −0.40 | 2.136 +0.044 −0.045 | 13509 +538 −488 | ok, 70 windows |
| Kepler | 348 | 348 | 0.598 | 0.11860 +0.00042 −0.00036 | 85.64 +0.05 −0.05 | 0.726 +0.005 −0.005 | 9.56 +0.05 −0.05 | 2.196 +0.004 −0.004 | 14067 +99 −86 | ok, 348 windows |

TESS: too shallow to time transit by transit; all 87 transits folded at one period: T0 2459976.30797 ± 0.00156, P 3.2175265 ± 0.0000149 d, 12400 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 120 windows (the model integrates over the longer exposure).

**All missions on one line:** 348 times over 4.0 yr; T0 2455684.138674 ± 0.000025, P 3.21751892 ± 2.0e-7 d; χ²ᵣ 1.245, scatter 0.9197 min (median error 0.598 min). No flag.

No period stands out in the O − C.

Period change (not significant): 10.4 ± 34.5 ms/yr (ΔBIC 5.739).

![O − C of Kepler-426 b](figures/Kepler-426_b_oc.svg)

**Velocities:** no velocities.

**Long baseline:** 367 times over 15.31 yr (Kepler 348, TESS 19): dP/dt 7.481 ± 11.1 ms/yr (ΔBIC 5.455). No flag; Q′★ above 4.1e+2 (95%) if the planet raises the tide.

![All published times of Kepler-426 b](figures/Kepler-426_b_baseline.svg)

![Kepler-426 b folded, TESS](figures/Kepler-426_b_tess_fold.svg)

![Kepler-426 b folded, Kepler](figures/Kepler-426_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-426 b subtracted; 161,508 points over 1168.55 d, white noise 17200 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 90.82182 d | 5553 | 6.69 | 6.323 | 3 | candidate |
| 72.65746 d | 5553 | 6.69 | 6.323 | 3 | candidate |
| 56.42801 d | 10580 | 1.61 | 6.054 | 3 | candidate |
| 4.776874 d | 2432 | 1.45 | 5.683 | 47 | candidate |
| 11.33067 d | 2844 | 2.58 | 5.674 | 20 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-426 b subtracted; 592,312 points over 1459.45 d, white noise 360.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.49. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.217527 d | 653 | 0.312 | 26.38 | 119 | residue (one transit deviates (epoch 79, -6.9σ; another planet's transit or a gap's edge?)) |
| 1.608761 d | 359.6 | 0.303 | 20.8 | 239 | residue (odd/even depths differ by 17.7σ (679 and 67 ppm): an eclipsing binary at 3.2175 d?) |
| 6.435057 d | 646.5 | 0.362 | 20.31 | 60 | residue (inconsistent depths: χ²/dof 2.3) |
| 1.072507 d | 235.8 | 0.368 | 18.31 | 360 | residue |
| 9.652563 d | 735.4 | 0.29 | 16.58 | 40 | residue (one transit deviates (epoch 26, -7.0σ; another planet's transit or a gap's edge?)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-426 b subtracted; 754,022 points over 5594.69 d, white noise 1577 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.05. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.21752 d | 683.3 | 0.288 | 26.59 | 187 | residue (one transit deviates (epoch 95, -7.2σ; another planet's transit or a gap's edge?); odd/even transits offset by -1.7 min (5.3σ): an eccentric eclipsing binary at 6.4350 d?) |
| 1.608762 d | 367.5 | 0.301 | 21.18 | 381 | residue (one transit deviates (epoch 191, 3.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 17.9σ (688 and 66 ppm): an eclipsing binary at 3.2175 d?) |
| 6.435041 d | 663.8 | 0.334 | 20.17 | 95 | residue (inconsistent depths: χ²/dof 2.1) |
| 1.072508 d | 249.3 | 0.338 | 18.59 | 567 | residue |
| 9.652556 d | 822.2 | 0.224 | 16.74 | 63 | residue |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

