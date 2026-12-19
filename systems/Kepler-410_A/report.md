# Kepler-410 A

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164458714 | 11 | 2 min | 190,874 | 2458683 to 2460559 |
| Kepler | kplr008866102 | 46 | 29 min, 59 s | 1,834,887 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 11 sectors; 5-95 % range 0.7139 ppt. ZTF: none (south of its sky, or too bright).

## Kepler-410 A b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 11 | folded (SNR 10.7) | — | 0.01741 +0.00076 −0.00082 | 87.95 +0.17 −0.15 | 0.723 +0.039 −0.044 | 20.18 +0.68 −0.65 | 4.839 +0.219 −0.257 | 303 +27 −28 | ok, 11 windows |
| Kepler | 71 | 71 | 2.23 | 0.01810 +0.00016 −0.00015 | 87.85 +0.12 −0.11 | 0.758 +0.016 −0.020 | 20.18 +0.67 −0.61 | 4.594 +0.016 −0.017 | 327 +6 −5 | ok, 36 windows |

TESS: too shallow to time transit by transit; all 24 transits folded at one period: T0 2459615.31452 ± 0.00474, P 17.8336594 ± 0.000156 d, 240 ppm in the fold.

Kepler fit: 36 of 71 windows fitted (one in 2), to keep the fit under 60000 points.

**All missions on one line:** 71 times over 4.0 yr; T0 2455727.580997 ± 0.000900, P 17.83365108 ± 3.9e-5 d; χ²ᵣ 24.75, scatter 11.35 min (median error 2.23 min). Flags: excess scatter, period change candidate, periodic candidate.

Strongest period in the O − C: 980.23 d, half-amplitude 15.22 ± 0.397 min (a sinusoid: the real curve of a resonant pair is not one), false-alarm probability 5.56e-28.

![O − C of Kepler-410 A b](figures/Kepler-410_A_b_oc.svg)

**Transits and velocities in one fit** (11 velocities: Gaia RVS, 11): the sets are too coarse for this planet: K < 734.6 m/s, mass < 10.76 M Jup (95%), e held.

**Long baseline:** 72 times over 11.13 yr (Kepler 71, TESS 1): dP/dt -14980 ± 4750 ms/yr (ΔBIC -5.657). No flag.

![All published times of Kepler-410 A b](figures/Kepler-410_A_b_baseline.svg)

![Kepler-410 A b folded, TESS](figures/Kepler-410_A_b_tess_fold.svg)

![Kepler-410 A b folded, Kepler](figures/Kepler-410_A_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-410 A b subtracted; 190,108 points over 1875.85 d, white noise 696.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.92. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.2489 d | 386.2 | 3.54 | 7.647 | 3 | candidate (single event: one transit carries 53% of the SNR²) |
| 85.30532 d | 381.9 | 3 | 7.122 | 3 | alias (single event: one transit carries 51% of the SNR²) |
| 78.09998 d | 436.4 | 3.26 | 6.934 | 2 | candidate (single event: one transit carries 71% of the SNR²) |
| 65.71528 d | 487 | 2.14 | 6.864 | 3 | candidate (single event: one transit carries 68% of the SNR²) |
| 87.17337 d | 433.5 | 3.25 | 6.84 | 2 | candidate (single event: one transit carries 73% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-410 A b subtracted; 1,827,798 points over 1470.43 d, white noise 92.54 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.36. Listed: 76.01192 d (69.06 ppm, SNR 13.28, 18 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 76.01192 d | 69.06 | 3.41 | 13.28 | 18 | threshold (single event: one transit carries 85% of the SNR²; inconsistent depths: χ²/dof 47.6; odd/even depths differ by 8.1σ; odd/even depths differ by 7.9σ (29 and 111 ppm): an eclipsing binary at 152.0238 d?) |
| 52.87694 d | 51.71 | 3.4 | 11.29 | 21 | threshold (single event: one transit carries 87% of the SNR²; inconsistent depths: χ²/dof 41.8; odd/even depths differ by 4.7σ; odd/even depths differ by 4.7σ (77 and 33 ppm): an eclipsing binary at 105.7539 d?) |
| 70.86981 d | 65.75 | 2.38 | 11.24 | 16 | threshold (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 17, 27.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.5σ; odd/even depths differ by 7.5σ (111 and 23 ppm): an eclipsing binary at 141.7396 d?) |
| 86.86942 d | 58.92 | 3.29 | 11.07 | 16 | threshold (single event: one transit carries 87% of the SNR²; inconsistent depths: χ²/dof 56.2; odd/even depths differ by 7.1σ; odd/even depths differ by 7.0σ (17 and 92 ppm): an eclipsing binary at 173.7388 d?) |
| 81.58767 d | 60.08 | 3.22 | 10.47 | 14 | threshold (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 15, 23.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.2σ; odd/even depths differ by 5.1σ (90 and 31 ppm): an eclipsing binary at 163.1753 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-410 A b subtracted; 2,018,776 points over 5605.67 d, white noise 93.43 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.83. Listed: 76.01173 d (68.84 ppm, SNR 14.38, 22 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 76.01173 d | 68.84 | 3.41 | 14.38 | 22 | threshold (single event: one transit carries 85% of the SNR²; inconsistent depths: χ²/dof 45.1; odd/even depths differ by 8.7σ; odd/even depths differ by 8.5σ (29 and 111 ppm): an eclipsing binary at 152.0235 d?) |
| 52.87712 d | 52.15 | 3.4 | 12.38 | 27 | threshold (single event: one transit carries 87% of the SNR²; inconsistent depths: χ²/dof 38.0; odd/even depths differ by 5.1σ; odd/even depths differ by 5.1σ (77 and 34 ppm): an eclipsing binary at 105.7542 d?) |
| 86.86995 d | 61.53 | 3.01 | 12.18 | 19 | threshold (single event: one transit carries 87% of the SNR²; inconsistent depths: χ²/dof 55.1; odd/even depths differ by 7.9σ; odd/even depths differ by 7.7σ (18 and 97 ppm): an eclipsing binary at 173.7399 d?) |
| 81.58779 d | 61.94 | 3.49 | 12.01 | 14 | threshold (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 15, 27.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.2σ; odd/even depths differ by 6.4σ (96 and 30 ppm): an eclipsing binary at 163.1756 d?) |
| 70.87082 d | 62.15 | 2.59 | 11.63 | 21 | threshold (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 17, 29.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.9σ; odd/even depths differ by 7.9σ (105 and 21 ppm): an eclipsing binary at 141.7416 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

