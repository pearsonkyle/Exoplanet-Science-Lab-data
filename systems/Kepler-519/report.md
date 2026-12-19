# Kepler-519

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 171971913 | 8 | 30 min, 2 min | 126,612 | 2458683 to 2460559 |
| Kepler | kplr006071903 | 35 | 29 min, 59 s | 1,146,699 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 7 sectors; 5-95 % range 5.727 ppt. ZTF g: 17.56 d in 1 of 8 seasons (not reliable), rms beyond its errors 10.1 mmag (an upper bound). ZTF r: no period in 8 seasons, rms beyond its errors 38.08 mmag (an upper bound).

## Kepler-519 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 4.31) | — | — | — | — | — | — | — | not run |
| Kepler | 52 | 50 | 4.51 | 0.02768 +0.00040 −0.00039 | 88.75 +0.06 −0.06 | 0.854 +0.010 −0.013 | 39.11 +1.31 −1.27 | 2.720 +0.030 −0.029 | 766 +22 −21 | ok, 50 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.31; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 50 times over 4.0 yr; T0 2455813.524900 ± 0.000384, P 24.30787057 ± 3.0e-5 d; χ²ᵣ 1.153, scatter 8.262 min (median error 4.51 min). No flag.

No period stands out in the O − C.

Period change (not significant): 5267 ± 4950 ms/yr (ΔBIC 2.61).

![O − C of Kepler-519 b](figures/Kepler-519_b_oc.svg)

**Transits and velocities in one fit** (19 velocities: Gaia RVS, 19): the sets are too coarse for this planet: K < 2909 m/s, mass < 39.37 M Jup (95%), e held.

![Kepler-519 b folded, Kepler](figures/Kepler-519_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-519 b subtracted; 126,135 points over 1875.84 d, white noise 3987 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 10.5. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 76.06116 d | 9891 | 3.68 | 24.36 | 2 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 32.8σ; another planet's transit or a gap's edge?)) |
| 42.44085 d | 9017 | 3.68 | 22.88 | 2 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 33.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 37.5σ; odd/even depths differ by 37.5σ (1876 and 39565 ppm): an eclipsing binary at 84.8817 d?) |
| 71.32668 d | 13370 | 1.73 | 20.33 | 2 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 24.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 28.5σ; odd/even depths differ by 28.5σ (3007 and 47278 ppm): an eclipsing binary at 142.6534 d?) |
| 96.17789 d | 9661 | 1.89 | 16.39 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 27.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 30.5σ; odd/even depths differ by 30.5σ (905 and 45833 ppm): an eclipsing binary at 192.3558 d?) |
| 14.13775 d | 2562 | 3.32 | 14.07 | 11 | threshold (single event: one transit carries 77% of the SNR²; inconsistent depths: χ²/dof 191.6; odd/even depths differ by 3.5σ; odd/even depths differ by 4.2σ (1907 and 3449 ppm): an eclipsing binary at 28.2755 d?; odd/even transits offset by -29.5 min (3.7σ): an eccentric eclipsing binary at 28.2755 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-519 b subtracted; 1,143,053 points over 1470.42 d, white noise 486.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.75. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 72.91879 d | 127.4 | 5.43 | 12.1 | 18 | residue (inconsistent depths: χ²/dof 35.7) |
| 83.49679 d | 127.2 | 6.7 | 11.88 | 15 | threshold (single event: one transit carries 74% of the SNR²; inconsistent depths: χ²/dof 36.7; odd/even transits offset by -112.8 min (4.7σ): an eccentric eclipsing binary at 166.9936 d?) |
| 87.62975 d | 165.9 | 3.13 | 10.77 | 14 | threshold (single event: one transit carries 84% of the SNR²; inconsistent depths: χ²/dof 42.4) |
| 51.02009 d | 92.06 | 4.82 | 10.31 | 28 | threshold (single event: one transit carries 70% of the SNR²; inconsistent depths: χ²/dof 26.0; odd/even depths differ by 7.0σ; odd/even depths differ by 6.9σ (161 and 37 ppm): an eclipsing binary at 102.0402 d?) |
| 55.00292 d | 98.56 | 5.63 | 10.21 | 22 | threshold (single event: one transit carries 58% of the SNR²; inconsistent depths: χ²/dof 34.0; odd/even depths differ by 3.4σ; odd/even depths differ by 3.4σ (136 and 69 ppm): an eclipsing binary at 110.0058 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-519 b subtracted; 1,269,862 points over 5605.67 d, white noise 500.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 10.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 97.27633 d | 184.2 | 2.97 | 11.9 | 16 | residue (inconsistent depths: χ²/dof 17.6; secondary eclipse at phase 0.749, 64% of the transit's depth (SNR 7.8): a companion that bright is a star (eclipsing binary)) |
| 75.62858 d | 121.2 | 3.47 | 9.427 | 19 | candidate (single event: one transit carries 80% of the SNR²; inconsistent depths: χ²/dof 37.0; odd/even depths differ by 8.2σ; odd/even depths differ by 7.9σ (20 and 224 ppm): an eclipsing binary at 151.2572 d?) |
| 77.92103 d | 119.8 | 4.13 | 9.301 | 18 | alias (single event: one transit carries 71% of the SNR²; inconsistent depths: χ²/dof 45.7; odd/even depths differ by 10.6σ; odd/even depths differ by 10.4σ (7 and 276 ppm): an eclipsing binary at 155.8421 d?) |
| 71.92617 d | 109.4 | 4.19 | 9.065 | 19 | alias (single event: one transit carries 71% of the SNR²; inconsistent depths: χ²/dof 44.0) |
| 64.74286 d | 119.9 | 3.04 | 9.01 | 22 | alias (single event: one transit carries 77% of the SNR²; inconsistent depths: χ²/dof 32.6) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

