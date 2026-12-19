# Kepler-96

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 169081296 | 7 | 2 min | 119,614 | 2458683 to 2460559 |
| Kepler | kplr005383248 | 33 | 29 min, 59 s | 1,215,599 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: 9.226 d in 1 of 7 sectors (not reliable); 5-95 % range 1.729 ppt. ZTF: none (south of its sky, or too bright).

## Kepler-96 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | folded (SNR 10.9) | — | 0.02401 +0.00117 −0.00126 | 89.06 +0.30 −0.22 | 0.463 +0.099 −0.138 | 28.48 +1.15 −1.06 | 3.978 +0.165 −0.195 | 577 +58 −59 | ok, 9 windows |
| Kepler | 59 | 58 | 1.29 | 0.02410 +0.00020 −0.00023 | 88.80 +0.14 −0.11 | 0.574 +0.033 −0.046 | 27.42 +1.01 −0.78 | 3.836 +0.012 −0.012 | 581 +10 −11 | ok, 29 windows |

TESS: too shallow to time transit by transit; all 16 transits folded at one period: T0 2459615.74016 ± 0.00399, P 16.2384808 ± 0.00012 d, 504 ppm in the fold.

Kepler fit: 29 of 58 windows fitted (one in 2), to keep the fit under 60000 points.

**All missions on one line:** 58 times over 4.0 yr; T0 2455734.750993 ± 0.000178, P 16.23847966 ± 7.5e-6 d; χ²ᵣ 2.422, scatter 4.297 min (median error 1.29 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -1775 ± 1230 ms/yr (ΔBIC -0.9775).

![O − C of Kepler-96 b](figures/Kepler-96_b_oc.svg)

**Transits and velocities in one fit** (29 velocities: Gaia RVS, 29): the sets are too coarse for this planet: K < 371.7 m/s, mass < 4.687 M Jup (95%), e held. The catalogue: K 2.1 m/s, 0.027 M Jup, e 0.

**Long baseline:** 62 times over 15.34 yr (Kepler 58, TESS 4): dP/dt -603.2 ± 343 ms/yr (ΔBIC 1.03). No flag.

![All published times of Kepler-96 b](figures/Kepler-96_b_baseline.svg)

![Kepler-96 b folded, TESS](figures/Kepler-96_b_tess_fold.svg)

![Kepler-96 b folded, Kepler](figures/Kepler-96_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-96 b subtracted; 119,135 points over 1875.85 d, white noise 1159 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 5.95. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 49.9505 d | 2636 | 4.15 | 13.71 | 2 | alias (single event: one transit carries 96% of the SNR²; odd/even depths differ by 4.9σ (869 and 2504 ppm): an eclipsing binary at 99.9010 d?) |
| 66.49776 d | 2470 | 3.82 | 13.5 | 2 | alias (single event: one transit carries 99% of the SNR²) |
| 88.66312 d | 2494 | 3.5 | 13.45 | 2 | alias (single event: one transit carries 99% of the SNR²; odd/even depths differ by 3.9σ (1035 and 2481 ppm): an eclipsing binary at 177.3262 d?) |
| 81.08578 d | 1371 | 3.49 | 12.55 | 2 | candidate (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 0, 4.8σ; another planet's transit or a gap's edge?)) |
| 93.35388 d | 1441 | 2.73 | 11.41 | 2 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 0, 5.3σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-96 b subtracted; 1,211,267 points over 1470.43 d, white noise 149.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.16. Listed: 88.37605 d (93.76 ppm, SNR 12.66, 11 transits); 93.00754 d (156.3 ppm, SNR 11.43, 8 transits); 86.95226 d (69.52 ppm, SNR 10.31, 11 transits); 77.28524 d (62.27 ppm, SNR 9.405, 15 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 88.37605 d | 93.76 | 6.27 | 12.66 | 11 | threshold (single event: one transit carries 54% of the SNR²; inconsistent depths: χ²/dof 34.4; odd/even depths differ by 10.5σ; odd/even depths differ by 10.3σ (164 and 11 ppm): an eclipsing binary at 176.7521 d?) |
| 93.00754 d | 156.3 | 1.52 | 11.43 | 8 | threshold (single event: one transit carries 85% of the SNR²; inconsistent depths: χ²/dof 67.9; odd/even depths differ by 6.5σ; odd/even depths differ by 6.3σ (272 and 96 ppm): an eclipsing binary at 186.0151 d?) |
| 86.95226 d | 69.52 | 6.45 | 10.31 | 11 | threshold (single event: one transit carries 61% of the SNR²; inconsistent depths: χ²/dof 34.3; odd/even depths differ by 8.3σ; odd/even depths differ by 7.8σ (120 and 14 ppm): an eclipsing binary at 173.9045 d?) |
| 77.28524 d | 62.27 | 5.09 | 9.405 | 15 | threshold (single event: one transit carries 60% of the SNR²; inconsistent depths: χ²/dof 26.0) |
| 14.90357 d | 14.72 | 19.2 | 9.03 | 73 | unstable |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-96 b subtracted; 1,330,962 points over 5605.67 d, white noise 152.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.11. Listed: 88.37847 d (92.93 ppm, SNR 12.96, 14 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 88.37847 d | 92.93 | 6.28 | 12.96 | 14 | threshold (single event: one transit carries 53% of the SNR²; inconsistent depths: χ²/dof 28.6; odd/even depths differ by 10.9σ; odd/even depths differ by 10.5σ (163 and 12 ppm): an eclipsing binary at 176.7569 d?) |
| 86.94355 d | 63.37 | 6.92 | 9.878 | 13 | alias (single event: one transit carries 70% of the SNR²; inconsistent depths: χ²/dof 26.0; odd/even depths differ by 8.0σ; odd/even depths differ by 7.9σ (111 and 8 ppm): an eclipsing binary at 173.8871 d?) |
| 93.01001 d | 112.8 | 2.28 | 9.664 | 11 | candidate (single event: one transit carries 60% of the SNR²; inconsistent depths: χ²/dof 19.9; odd/even transits offset by 45.4 min (3.3σ): an eccentric eclipsing binary at 186.0200 d?) |
| 58.92127 d | 46.72 | 5.86 | 9.056 | 23 | alias (single event: one transit carries 50% of the SNR²; inconsistent depths: χ²/dof 22.0; odd/even depths differ by 8.4σ; odd/even depths differ by 8.3σ (7 and 93 ppm): an eclipsing binary at 117.8425 d?) |
| 63.23465 d | 53.68 | 4.35 | 9.008 | 22 | candidate (single event: one transit carries 60% of the SNR²; inconsistent depths: χ²/dof 19.2) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

