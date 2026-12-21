# Kepler-737

Built 2026-12-21 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 63068329 | 8 | 10 min, 2 min | 113,737 | 2459391 to 2460559 |
| Kepler | kplr009710326 | 27 | 29 min, 59 s | 772,212 | 2454965 to 2456391 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 6 sectors; 5-95 % range 15.25 ppt. ZTF g: 5.529 d in 1 of 9 seasons (not reliable), rms beyond its errors 8.994 mmag (an upper bound). ZTF r: no period in 10 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-737 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 3.42) | — | — | — | — | — | — | — | not run |
| Kepler | 41 | 40 | 6.97 | 0.03673 +0.00052 −0.00053 | 89.81 +0.13 −0.13 | 0.198 +0.127 −0.133 | 61.22 +1.32 −1.91 | 3.618 +0.039 −0.039 | 1349 +39 −38 | ok, 40 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.42; 7.1 and above the same search at other phases are needed).

Kepler fit: Short cadence binned to 300 s in 17 windows (the model integrates over the longer exposure).

**All missions on one line:** 40 times over 3.8 yr; T0 2455852.300892 ± 0.000801, P 28.59911701 ± 5.6e-5 d; χ²ᵣ 1.688, scatter 12.21 min (median error 6.97 min). No flag.

No period stands out in the O − C.

Period change (not significant): -5218 ± 9850 ms/yr (ΔBIC 3.215).

![O − C of Kepler-737 b](figures/Kepler-737_b_oc.svg)

**Velocities:** no velocities.

![Kepler-737 b folded, Kepler](figures/Kepler-737_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-737 b subtracted; 113,231 points over 1168.56 d, white noise 16720 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.28. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 76.86424 d | 17100 | 0.977 | 6.732 | 3 | candidate |
| 23.10057 d | 15180 | 0.468 | 6.542 | 5 | candidate |
| 70.68934 d | 16220 | 0.704 | 5.881 | 3 | candidate (single event: one transit carries 54% of the SNR²) |
| 18.50132 d | 6988 | 0.721 | 5.336 | 12 | candidate |
| 1.310615 d | 3162 | 0.276 | 5.299 | 111 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-737 b subtracted; 770,192 points over 1426.42 d, white noise 437.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.38. Listed: 99.77474 d (635.8 ppm, SNR 9.446, 11 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.77474 d | 635.8 | 2.33 | 9.446 | 11 | threshold (single event: one transit carries 80% of the SNR²; inconsistent depths: χ²/dof 21.7) |
| 60.57065 d | 358 | 3.11 | 8.51 | 20 | threshold (single event: one transit carries 71% of the SNR²; inconsistent depths: χ²/dof 12.4) |
| 91.52894 d | 519.8 | 2.46 | 8.432 | 13 | threshold (single event: one transit carries 81% of the SNR²; inconsistent depths: χ²/dof 19.8; odd/even depths differ by 3.6σ; odd/even depths differ by 3.5σ (736 and 307 ppm): an eclipsing binary at 183.0579 d?) |
| 49.88521 d | 421.6 | 2.1 | 8.085 | 21 | alias (single event: one transit carries 73% of the SNR²; inconsistent depths: χ²/dof 11.7; odd/even depths differ by 4.7σ; odd/even depths differ by 4.7σ (167 and 660 ppm): an eclipsing binary at 99.7704 d?) |
| 83.31465 d | 405.3 | 3.05 | 7.978 | 14 | threshold (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 12, 12.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.2σ; odd/even depths differ by 3.2σ (216 and 547 ppm): an eclipsing binary at 166.6293 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-737 b subtracted; 883,796 points over 5594.69 d, white noise 1874 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.77. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 99.77211 d | 663.3 | 2.33 | 10.49 | 13 | threshold (single event: one transit carries 81% of the SNR²; inconsistent depths: χ²/dof 23.7) |
| 91.53037 d | 507.8 | 2.67 | 9.313 | 15 | threshold (single event: one transit carries 83% of the SNR²; inconsistent depths: χ²/dof 21.5; odd/even depths differ by 4.1σ; odd/even depths differ by 4.1σ (737 and 286 ppm): an eclipsing binary at 183.0607 d?) |
| 60.57047 d | 366.4 | 3.11 | 9.246 | 22 | alias (single event: one transit carries 74% of the SNR²; inconsistent depths: χ²/dof 14.1) |
| 49.88564 d | 421.4 | 2.18 | 8.901 | 25 | alias (single event: one transit carries 76% of the SNR²; inconsistent depths: χ²/dof 13.0; odd/even depths differ by 5.6σ; odd/even depths differ by 5.6σ (149 and 677 ppm): an eclipsing binary at 99.7713 d?) |
| 83.31585 d | 425.9 | 2.81 | 8.546 | 17 | threshold (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 12, 15.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.0σ; odd/even depths differ by 3.9σ (199 and 598 ppm): an eclipsing binary at 166.6317 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

