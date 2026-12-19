# Kepler-419

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27454084 | 12 | 30 min, 10 min, 2 min | 119,484 | 2458683 to 2460584 |
| Kepler | kplr012365184 | 32 | 29 min, 59 s | 1,083,287 | 2454954 to 2456391 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 6 sectors; 5-95 % range 4.661 ppt. ZTF g: no period in 16 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 16 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-419 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | folded (SNR 10.3) | — | 0.11281 +0.01975 −0.02389 | 88.71 +0.07 −0.07 | 1.010 +0.025 −0.034 | 44.80 +1.73 −2.13 | 5.598 +0.305 −0.291 | 12727 +4846 −4820 | ok, 4 windows |
| Kepler | 18 | 16 | 2.74 | 0.06246 +0.00069 −0.00073 | 87.36 +1.21 −0.90 | 0.335 +0.096 −0.146 | 43.48 +1.72 −1.77 | 3.744 +0.027 −0.025 | 3901 +87 −91 | ok, 16 windows |

TESS: too shallow to time transit by transit; all 7 transits folded at one period: T0 2459631.28206 ± 0.0027, P 69.7194529 ± 0.000343 d, 4140 ppm in the fold.

TESS fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**All missions on one line:** 16 times over 3.6 yr; T0 2455796.083750 ± 0.008830, P 69.72610346 ± 1.5e-3 d; χ²ᵣ 322.3, scatter 49.64 min (median error 2.74 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -354800 ± 262000 ms/yr (ΔBIC -590.2).

![O − C of Kepler-419 b](figures/Kepler-419_b_oc.svg)

**Transits and velocities in one fit** (40 velocities: Gaia RVS, 40): the sets are too coarse for this planet: K < 7164 m/s, mass < 104.9 M Jup (95%), e held. The catalogue: K 179 m/s, 2.5 M Jup, e 0.833.

![Kepler-419 b folded, TESS](figures/Kepler-419_b_tess_fold.svg)

![Kepler-419 b folded, Kepler](figures/Kepler-419_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-419 b, TOI-7909.01 subtracted; 118,861 points over 1900.97 d, white noise 3680 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.43. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 86.35645 d | 2355 | 8.69 | 8.125 | 4 | alias (single event: one transit carries 56% of the SNR²) |
| 93.5504 d | 2479 | 8.69 | 7.851 | 2 | unstable (single event: one transit carries 62% of the SNR²) |
| 69.25886 d | 2728 | 3.73 | 7.209 | 4 | residue |
| 97.69636 d | 5260 | 3.69 | 7.033 | 3 | unstable (single event: one transit carries 76% of the SNR²) |
| 78.93763 d | 1760 | 8.63 | 6.803 | 4 | unstable (single event: one transit carries 74% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-419 b, TOI-7909.01 subtracted; 1,079,777 points over 1437.39 d, white noise 627.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 2.61. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 28.65784 d | 75.16 | 9.84 | 5.768 | 41 | candidate |
| 13.12427 d | 73.99 | 1.82 | 5.445 | 92 | alias (one transit deviates (epoch 80, 7.3σ; another planet's transit or a gap's edge?)) |
| 1.527736 d | 26.67 | 1.41 | 5.379 | 735 | alias |
| 11.36062 d | 49.39 | 6.48 | 5.184 | 106 | candidate |
| 7.177688 d | 27.85 | 13.9 | 5.124 | 170 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-419 b, TOI-7909.01 subtracted; 1,197,219 points over 5630.8 d, white noise 659.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.04. Listed: 40.68102 d (228 ppm, SNR 11.03, 38 transits); 38.98068 d (202.9 ppm, SNR 10.29, 38 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 75.20116 d | 433.1 | 2.95 | 14.35 | 19 | residue (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 0, 34.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.5σ; odd/even depths differ by 8.5σ (147 and 664 ppm): an eclipsing binary at 150.4023 d?) |
| 86.20138 d | 411.5 | 2.88 | 13.8 | 17 | unstable (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 0, 35.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.6σ; odd/even depths differ by 9.5σ (133 and 703 ppm): an eclipsing binary at 172.4028 d?) |
| 84.60291 d | 400.2 | 3.38 | 13.7 | 17 | unstable (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 0, 33.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 12.0σ; odd/even depths differ by 12.0σ (95 and 804 ppm): an eclipsing binary at 169.2058 d?) |
| 99.00056 d | 408.5 | 3.02 | 13.06 | 14 | unstable (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 34.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.4σ; odd/even depths differ by 6.8σ (161 and 600 ppm): an eclipsing binary at 198.0011 d?) |
| 40.68102 d | 228 | 2.87 | 11.03 | 38 | threshold (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 0, 37.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.9σ; odd/even depths differ by 7.8σ (56 and 378 ppm): an eclipsing binary at 81.3620 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

