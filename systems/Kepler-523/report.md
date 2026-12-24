# Kepler-523

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164654277 | 11 | 30 min, 2 min | 156,232 | 2458683 to 2460559 |
| Kepler | kplr009139084 | 33 | 29 min, 59 s | 1,022,041 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: 7.488 d in 5 of 9 sectors; 5-95 % range 10.25 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 12.08 mmag (an upper bound). Rotation period: **7.488 d** (TESS).

## Kepler-523 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 46 | not recovered (fold SNR 7.07) | — | — | — | — | — | — | — | not run |
| Kepler | 216 | 195 | 4.98 | 0.02305 +0.00025 −0.00027 | 87.54 +0.18 −0.17 | 0.695 +0.024 −0.029 | 16.18 +0.60 −0.50 | 2.070 +0.021 −0.018 | 531 +12 −12 | ok, 98 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 7.07; 7.1 and above the same search at other phases are needed).

Kepler fit: 98 of 195 windows fitted (one in 2), to keep the fit under 60000 points.

**All missions on one line:** 195 times over 4.0 yr; T0 2455749.881382 ± 0.000202, P 5.83598494 ± 3.7e-6 d; χ²ᵣ 1.034, scatter 7.008 min (median error 4.98 min). No flag.

No period stands out in the O − C.

Period change (not significant): 863.9 ± 552 ms/yr (ΔBIC 2.744).

![O − C of Kepler-523 b](figures/Kepler-523_b_oc.svg)

**Transits and velocities in one fit** (43 velocities: Gaia RVS, 43): the sets are too coarse for this planet: K < 1006 m/s, mass < 8.446 M Jup (95%), e held.

![Kepler-523 b folded, Kepler](figures/Kepler-523_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-523 b subtracted; 155,620 points over 1875.84 d, white noise 3950 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.07. Listed: 83.7237 d (5829 ppm, SNR 17.32, 3 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 83.7237 d | 5829 | 2.68 | 17.32 | 3 | threshold (single event: one transit carries 64% of the SNR²; one transit deviates (epoch 21, 6.1σ; another planet's transit or a gap's edge?)) |
| 92.66507 d | 7674 | 2.92 | 15.31 | 2 | candidate (single event: one transit carries 88% of the SNR²; one transit deviates (epoch 11, -3.5σ; another planet's transit or a gap's edge?)) |
| 77.74369 d | 4873 | 2.92 | 14.73 | 4 | alias (single event: one transit carries 70% of the SNR²; inconsistent depths: χ²/dof 34.4; odd/even depths differ by 8.9σ; odd/even depths differ by 8.8σ (6981 and 810 ppm): an eclipsing binary at 155.4874 d?) |
| 95.68246 d | 6154 | 2.68 | 14.62 | 2 | alias (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 18, 5.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.3σ; odd/even depths differ by 7.3σ (3558 and 9787 ppm): an eclipsing binary at 191.3649 d?) |
| 98.94596 d | 4717 | 2.92 | 14.24 | 4 | alias (single event: one transit carries 70% of the SNR²; inconsistent depths: χ²/dof 38.8; odd/even depths differ by 8.6σ; odd/even depths differ by 8.6σ (2931 and 9188 ppm): an eclipsing binary at 197.8919 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-523 b subtracted; 1,018,821 points over 1470.42 d, white noise 396.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.49. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 23.33014 d | 200.2 | 8.96 | 14.58 | 55 | residue (inconsistent depths: χ²/dof 10.5) |
| 3.75986 d | 50.15 | 18.9 | 13.11 | 346 | threshold (inconsistent depths: χ²/dof 3.6; odd/even depths differ by 3.4σ; odd/even depths differ by 3.3σ (38 and 64 ppm): an eclipsing binary at 7.5197 d?) |
| 7.51393 d | 69.01 | 19 | 12.84 | 173 | threshold (inconsistent depths: χ²/dof 3.2; odd/even transits offset by 205.8 min (3.1σ): an eccentric eclipsing binary at 15.0279 d?) |
| 99.21069 d | 385 | 7.88 | 12.69 | 13 | residue (inconsistent depths: χ²/dof 24.3; secondary eclipse at phase 0.471, 65% of the transit's depth (SNR 8.2): a companion that bright is a star (eclipsing binary)) |
| 47.29521 d | 264.4 | 6.17 | 12.07 | 26 | residue (inconsistent depths: χ²/dof 24.7) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-523 b subtracted; 1,174,866 points over 5605.67 d, white noise 401.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.31. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 23.33005 d | 215.8 | 7.77 | 18.45 | 66 | residue (inconsistent depths: χ²/dof 14.1; secondary eclipse at phase 0.516, 43% of the transit's depth (SNR 7.8): a companion that bright is a star (eclipsing binary)) |
| 99.20548 d | 381.4 | 7.73 | 15.67 | 15 | threshold (inconsistent depths: χ²/dof 33.3; secondary eclipse at phase 0.534, 65% of the transit's depth (SNR 10.4): a companion that bright is a star (eclipsing binary)) |
| 47.29504 d | 266.4 | 6.16 | 14.7 | 35 | threshold (inconsistent depths: χ²/dof 27.1; secondary eclipse at phase 0.520, 48% of the transit's depth (SNR 7.2): a companion that bright is a star (eclipsing binary)) |
| 52.51598 d | 235.2 | 8.4 | 14.15 | 29 | threshold (inconsistent depths: χ²/dof 21.8; odd/even depths differ by 3.4σ; odd/even depths differ by 3.3σ (297 and 186 ppm): an eclipsing binary at 105.0320 d?; secondary eclipse at phase 0.214, 78% of the transit's depth (SNR 10.7): a companion that bright is a star (eclipsing binary)) |
| 46.6894 d | 244 | 6.66 | 14.02 | 35 | threshold (inconsistent depths: χ²/dof 22.3; odd/even depths differ by 3.0σ (186 and 292 ppm): an eclipsing binary at 93.3788 d?; secondary eclipse at phase 0.374, 76% of the transit's depth (SNR 11.2): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)
