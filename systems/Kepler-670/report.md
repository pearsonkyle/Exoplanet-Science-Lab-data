# Kepler-670

Built 2026-12-21 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27990610 | 10 | 2 min | 176,245 | 2459420 to 2460584 |
| Kepler | kplr011414511 | 21 | 29 min, 59 s | 682,039 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 10 sectors; 5-95 % range 28.65 ppt. ZTF g: no period in 13 seasons, rms beyond its errors 5.973 mmag (an upper bound). ZTF r: 8.628 d in 1 of 16 seasons (not reliable), rms beyond its errors 0 mmag (an upper bound).

## Kepler-670 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 92 | folded (SNR 41.8) | — | 0.13257 +0.00285 −0.00281 | 87.96 +1.09 −0.82 | 0.320 +0.110 −0.165 | 8.99 +0.31 −0.36 | 2.609 +0.043 −0.042 | 17576 +763 −738 | ok, 92 windows |
| Kepler | 360 | 360 | 0.64 | 0.12018 +0.00053 −0.00047 | 87.07 +0.13 −0.14 | 0.443 +0.018 −0.017 | 8.67 +0.07 −0.06 | 2.565 +0.004 −0.005 | 14443 +129 −112 | ok, not converged, 360 windows |

TESS: too shallow to time transit by transit; all 99 transits folded at one period: T0 2460003.26368 ± 0.00206, P 2.8165048 ± 0.0000172 d, 17600 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 105 windows (the model integrates over the longer exposure).

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 360 times over 4.0 yr; T0 2455736.258938 ± 0.000026, P 2.81650487 ± 1.6e-7 d; χ²ᵣ 1.301, scatter 0.8002 min (median error 0.64 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -33.8 ± 28.4 ms/yr (ΔBIC 4.045).

![O − C of Kepler-670 b](figures/Kepler-670_b_oc.svg)

**Velocities:** no velocities.

**Long baseline:** 379 times over 15.34 yr (Kepler 360, TESS 19): dP/dt -27.03 ± 11 ms/yr (ΔBIC -0.1519). No flag.

![All published times of Kepler-670 b](figures/Kepler-670_b_baseline.svg)

![Kepler-670 b folded, TESS](figures/Kepler-670_b_tess_fold.svg)

![Kepler-670 b folded, Kepler](figures/Kepler-670_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-670 b subtracted; 175,466 points over 1164.34 d, white noise 28430 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.88. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 98.72948 d | 28540 | 1.7 | 6.243 | 2 | candidate (single event: one transit carries 62% of the SNR²) |
| 78.99526 d | 13040 | 1.7 | 5.946 | 4 | candidate |
| 4.036622 d | 3221 | 1.44 | 5.192 | 62 | candidate |
| 1.62348 d | 3334 | 0.555 | 5.101 | 149 | candidate |
| 4.872964 d | 4379 | 0.902 | 5.041 | 50 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-670 b subtracted; 680,105 points over 1459.46 d, white noise 421.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.31. Listed: 0.768139 d (342.6 ppm, SNR 10.71, 571 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.816513 d | 976.1 | 0.245 | 27.86 | 157 | residue |
| 5.633045 d | 902.3 | 0.308 | 20.03 | 80 | residue |
| 8.449591 d | 1151 | 0.243 | 19.49 | 52 | residue |
| 1.408243 d | 287 | 0.676 | 18.91 | 315 | residue (odd/even depths differ by 16.3σ (539 and 43 ppm): an eclipsing binary at 2.8165 d?) |
| 0.9388364 d | 401.1 | 0.221 | 18.53 | 472 | residue |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-670 b subtracted; 855,902 points over 5619.82 d, white noise 1928 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.9. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.816514 d | 995.9 | 0.245 | 29.4 | 249 | residue |
| 5.633046 d | 913.5 | 0.308 | 21.03 | 127 | residue |
| 1.408261 d | 436.3 | 0.328 | 20.92 | 491 | residue (odd/even depths differ by 18.3σ (838 and 68 ppm): an eclipsing binary at 2.8165 d?) |
| 8.44949 d | 1182 | 0.203 | 19.99 | 82 | residue |
| 0.9388373 d | 399.3 | 0.225 | 19.37 | 738 | residue |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

