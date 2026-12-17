# Kepler-491

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158388163 | 9 | 30 min, 2 min | 141,762 | 2458683 to 2460533 |
| Kepler | kplr006849046 | 22 | 29 min, 59 s | 480,732 | 2454965 to 2456424 |

## Kepler-491 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 52 | folded (SNR 35.5) | — | 0.08311 +0.00173 −0.00176 | 87.87 +0.65 −0.47 | 0.420 +0.076 −0.118 | 11.30 +0.45 −0.42 | 2.862 +0.044 −0.042 | 6907 +290 −290 | ok, 51 windows |
| Kepler | 282 | 282 | 0.622 | 0.08106 +0.00025 −0.00029 | 87.46 +0.11 −0.09 | 0.484 +0.013 −0.017 | 10.89 +0.10 −0.08 | 2.872 +0.005 −0.005 | 6570 +41 −48 | ok, 282 windows |

TESS: too shallow to time transit by transit; all 63 transits folded at one period: T0 2459610.03254 ± 0.00238, P 4.2253799 ± 0.0000189 d, 6610 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 70 windows (the model integrates over the longer exposure).

**All missions on one line:** 282 times over 4.0 yr; T0 2455650.847614 ± 0.000025, P 4.22538435 ± 2.6e-7 d; χ²ᵣ 1.014, scatter 0.8242 min (median error 0.622 min). No flag.

No period stands out in the O − C.

Period change (not significant): 59.37 ± 44.8 ms/yr (ΔBIC 3.862).

![O − C of Kepler-491 b](figures/Kepler-491_b_oc.svg)

**Velocities:** no useful velocities.

**Long baseline:** 309 times over 15.22 yr (Kepler 282, TESS 27): dP/dt 0.08393 ± 13.6 ms/yr (ΔBIC 5.733). No flag; Q′★ above 5.6e+1 (95%) if the planet raises the tide.

![All published times of Kepler-491 b](figures/Kepler-491_b_baseline.svg)

![Kepler-491 b folded, TESS](figures/Kepler-491_b_tess_fold.svg)

![Kepler-491 b folded, Kepler](figures/Kepler-491_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-491 b subtracted; 141,166 points over 1849.77 d, white noise 9478 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.64. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 85.28208 d | 3356 | 4.28 | 7.003 | 4 | candidate |
| 75.09371 d | 3807 | 5.12 | 6.594 | 2 | candidate (single event: one transit carries 55% of the SNR²) |
| 77.89313 d | 3549 | 3.97 | 6.341 | 3 | alias (single event: one transit carries 59% of the SNR²) |
| 54.23151 d | 2669 | 5.6 | 6.301 | 4 | candidate (single event: one transit carries 54% of the SNR²) |
| 64.92303 d | 3272 | 3.65 | 6.229 | 4 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-491 b subtracted; 479,674 points over 1459.45 d, white noise 176 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.35. Listed: 21.12715 d (520.3 ppm, SNR 16.79, 12 transits); 0.8450805 d (111.2 ppm, SNR 14.04, 350 transits); 25.35225 d (442.3 ppm, SNR 13.62, 12 transits); 0.6036294 d (64.79 ppm, SNR 11.95, 488 transits); 19.71825 d (316.3 ppm, SNR 11.76, 16 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.225376 d | 492.9 | 0.214 | 29.01 | 70 | residue |
| 8.450801 d | 488.3 | 0.249 | 20.99 | 34 | residue (odd/even transits offset by 1.6 min (5.1σ): an eccentric eclipsing binary at 16.9016 d?) |
| 2.112688 d | 239.8 | 0.221 | 20.24 | 141 | residue (odd/even depths differ by 19.2σ (22 and 481 ppm): an eclipsing binary at 4.2254 d?) |
| 12.67619 d | 471.6 | 0.285 | 18.53 | 24 | residue |
| 1.408468 d | 163.7 | 0.235 | 17.4 | 212 | residue |

![Periodogram, Kepler](figures/residual_kepler.svg)

