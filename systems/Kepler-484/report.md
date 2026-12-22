# Kepler-484

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 164721759 | 12 | 30 min, 2 min | 170,206 | 2458683 to 2460559 |
| Kepler | kplr009573539 | 25 | 29 min, 59 s | 600,873 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 10 sectors; 5-95 % range 6.193 ppt. ZTF g: no period in 8 seasons, rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 9 seasons, rms beyond its errors 0 mmag (an upper bound).

## Kepler-484 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 33 | not recovered (fold SNR 4.35) | — | — | — | — | — | — | — | not run |
| Kepler | 117 | 110 | 6.16 | 0.02376 +0.00031 −0.00033 | 88.98 +0.30 −0.21 | 0.398 +0.066 −0.105 | 22.29 +0.87 −0.76 | 3.251 +0.027 −0.023 | 565 +15 −15 | ok, 110 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.35; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 110 times over 4.0 yr; T0 2455554.782086 ± 0.000562, P 10.04556446 ± 1.5e-5 d; χ²ᵣ 3.043, scatter 18.68 min (median error 6.16 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -1092 ± 2650 ms/yr (ΔBIC 4.185).

![O − C of Kepler-484 b](figures/Kepler-484_b_oc.svg)

**Transits and velocities in one fit** (41 velocities: Gaia RVS, 41): the sets are too coarse for this planet: K < 1545 m/s, mass < 16.19 M Jup (95%), e held.

![Kepler-484 b folded, Kepler](figures/Kepler-484_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-484 b subtracted; 169,507 points over 1875.84 d, white noise 4551 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.31. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.75352 d | 3696 | 4.09 | 10.75 | 2 | alias (single event: one transit carries 67% of the SNR²) |
| 94.86414 d | 3636 | 3.76 | 9.262 | 2 | alias (single event: one transit carries 84% of the SNR²) |
| 86.41731 d | 3069 | 2.92 | 9.252 | 3 | candidate (single event: one transit carries 54% of the SNR²; one transit deviates (epoch 12, -4.9σ; another planet's transit or a gap's edge?)) |
| 88.51395 d | 2057 | 6.75 | 9.128 | 3 | candidate (single event: one transit carries 66% of the SNR²; one transit deviates (epoch 20, 4.6σ; another planet's transit or a gap's edge?)) |
| 73.03344 d | 2251 | 3.17 | 8.653 | 5 | candidate (single event: one transit carries 64% of the SNR²; one transit deviates (epoch 24, 4.1σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-484 b subtracted; 599,379 points over 1470.42 d, white noise 108.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.7. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 70.23897 d | 153.2 | 7.8 | 13.69 | 17 | threshold (inconsistent depths: χ²/dof 26.4; odd/even depths differ by 4.2σ; odd/even depths differ by 4.2σ (203 and 109 ppm): an eclipsing binary at 140.4779 d?; secondary eclipse at phase 0.426, 54% of the transit's depth (SNR 7.3): a companion that bright is a star (eclipsing binary)) |
| 36.83528 d | 101.8 | 8.38 | 13.28 | 35 | threshold (inconsistent depths: χ²/dof 17.9) |
| 55.25765 d | 101.4 | 9.6 | 11.77 | 24 | threshold (inconsistent depths: χ²/dof 22.8; odd/even depths differ by 10.5σ; odd/even depths differ by 10.0σ (22 and 194 ppm): an eclipsing binary at 110.5153 d?; secondary eclipse at phase 0.918, 83% of the transit's depth (SNR 9.1): a companion that bright is a star (eclipsing binary)) |
| 10.33982 d | 43.4 | 8.85 | 10.86 | 121 | unstable (inconsistent depths: χ²/dof 6.3) |
| 80.19771 d | 207.7 | 2.42 | 10.48 | 17 | threshold (single event: one transit carries 57% of the SNR²; inconsistent depths: χ²/dof 21.7; odd/even depths differ by 6.7σ; odd/even depths differ by 6.3σ (355 and 104 ppm): an eclipsing binary at 160.3954 d?; secondary eclipse at phase 0.629, 80% of the transit's depth (SNR 8.4): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-484 b subtracted; 769,124 points over 5605.67 d, white noise 114.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.98. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 70.238 d | 152.6 | 7.8 | 14.7 | 20 | residue (inconsistent depths: χ²/dof 25.8; odd/even depths differ by 4.5σ; odd/even depths differ by 4.5σ (202 and 109 ppm): an eclipsing binary at 140.4760 d?; secondary eclipse at phase 0.426, 54% of the transit's depth (SNR 7.8): a companion that bright is a star (eclipsing binary)) |
| 36.83577 d | 97.77 | 9.06 | 14.28 | 45 | residue (inconsistent depths: χ²/dof 16.7) |
| 55.25523 d | 97.58 | 10.4 | 12.68 | 30 | residue (inconsistent depths: χ²/dof 21.0; odd/even depths differ by 11.2σ; odd/even depths differ by 10.8σ (19 and 186 ppm): an eclipsing binary at 110.5105 d?; secondary eclipse at phase 0.916, 79% of the transit's depth (SNR 9.4): a companion that bright is a star (eclipsing binary)) |
| 95.3618 d | 228.6 | 2.88 | 11.56 | 15 | residue (single event: one transit carries 62% of the SNR²; inconsistent depths: χ²/dof 22.5; odd/even depths differ by 11.8σ; odd/even depths differ by 11.8σ (512 and 37 ppm): an eclipsing binary at 190.7236 d?) |
| 85.32837 d | 135.1 | 7.67 | 11.53 | 18 | residue (inconsistent depths: χ²/dof 18.5; odd/even depths differ by 7.6σ; odd/even depths differ by 7.5σ (34 and 211 ppm): an eclipsing binary at 170.6567 d?) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

