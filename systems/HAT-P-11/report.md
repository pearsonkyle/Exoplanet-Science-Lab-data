# HAT-P-11

Built 2026-12-21 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 28230919 | 11 | 2 min | 200,822 | 2458683 to 2460584 |
| Kepler | kplr010748390 | 37 | 59 s | 1,484,042 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: 10.44 d in 5 of 11 sectors; 5-95 % range 1.138 ppt. ZTF: none (south of its sky, or too bright). Rotation period: **10.44 d** (TESS).

## HAT-P-11 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 59 | 59 | 0.561 | 0.05856 +0.00029 −0.00022 | 89.35 +0.46 −0.46 | 0.138 +0.095 −0.097 | 14.48 +0.11 −0.24 | 2.347 +0.005 −0.005 | 3429 +34 −25 | ok, 59 windows |
| Kepler | 205 | 205 | 0.305 | 0.05910 +0.00014 −0.00012 | 88.59 +0.10 −0.11 | 0.288 +0.020 −0.019 | 13.98 +0.08 −0.09 | 2.361 +0.002 −0.002 | 3493 +17 −14 | ok, not converged, 205 windows |

Kepler fit: Short cadence binned to 300 s in 205 windows (the model integrates over the longer exposure).

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 264 times over 15.4 yr; T0 2455906.046940 ± 0.000013, P 4.88780230 ± 5.9e-8 d; χ²ᵣ 1.181, scatter 0.7054 min (median error 0.354 min). No flag.

No period stands out in the O − C.

Period change (not significant): -1.64 ± 2.19 ms/yr (ΔBIC 4.914).

![O − C of HAT-P-11 b](figures/HAT-P-11_b_oc.svg)

**Kepler and TESS in one fit** (Kepler 103 transits, TESS 59 transits; one Rp/R★, limb darkening per band): Rp/R★ 0.05880 +0.00019 −0.00017, i 88.84 +0.19 −0.16°, P 4.887802309 d (+5.9e-8 −5.5e-8), not converged. Each mission alone: Kepler 0.0591005 ± 0.000129, TESS 0.0585606 ± 0.000252 (1.91σ apart).

**Transits and velocities in one fit** (49 velocities: HIRES · Bakos 2010, 49): K 12.20 +1.13 −1.05 m/s, mass 0.0868 +0.0077 −0.0077 M Jup (27.6 M⊕), e 0.230 +0.038 −0.039, ω 20.3 +8.9 −8.6°. The catalogue: K 10.42 m/s, 0.0787 M Jup, e 0.251. Also fitted as velocity signals: HAT-P-11 c (K 34.3 m/s).

**Long baseline:** 266 times over 15.4 yr (Kepler 205, literature 2, TESS 59): dP/dt -0.9176 ± 2.2 ms/yr (ΔBIC 5.409). No flag; Q′★ above 4.8e+1 (95%) if the planet raises the tide.

![All published times of HAT-P-11 b](figures/HAT-P-11_b_baseline.svg)

![HAT-P-11 b folded, TESS](figures/HAT-P-11_b_tess_fold.svg)

![HAT-P-11 b folded, Kepler](figures/HAT-P-11_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HAT-P-11 b subtracted; 199,999 points over 1900.98 d, white noise 551.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 67.00248 d | 391.3 | 2.66 | 10.38 | 4 | alias (single event: one transit carries 71% of the SNR²; inconsistent depths: χ²/dof 28.9) |
| 97.87909 d | 561.8 | 2.92 | 10.1 | 2 | candidate (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 0, 6.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.7σ; odd/even depths differ by 7.7σ (228 and 1113 ppm): an eclipsing binary at 195.7582 d?) |
| 86.14626 d | 383.7 | 2.48 | 9.776 | 4 | alias (single event: one transit carries 66% of the SNR²; inconsistent depths: χ²/dof 34.7; odd/even depths differ by 5.3σ; odd/even depths differ by 5.3σ (214 and 641 ppm): an eclipsing binary at 172.2925 d?) |
| 95.21372 d | 367.5 | 2.46 | 9.286 | 4 | candidate (single event: one transit carries 69% of the SNR²; inconsistent depths: χ²/dof 32.3; odd/even depths differ by 8.3σ; odd/even depths differ by 8.4σ (228 and 1145 ppm): an eclipsing binary at 190.4274 d?) |
| 57.15566 d | 665.7 | 1.35 | 9.17 | 4 | candidate (single event: one transit carries 66% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** HAT-P-11 b subtracted; 1,477,779 points over 1470.44 d, white noise 89.84 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 84.27827 d | 242.2 | 2.86 | 21.23 | 11 | threshold (single event: one transit carries 55% of the SNR²; inconsistent depths: χ²/dof 115.2; odd/even depths differ by 5.9σ; odd/even depths differ by 5.5σ (166 and 296 ppm): an eclipsing binary at 168.5565 d?; odd/even transits offset by -34.4 min (3.2σ): an eccentric eclipsing binary at 168.5565 d?; secondary eclipse at phase 0.377, 59% of the transit's depth (SNR 13.2): a companion that bright is a star (eclipsing binary)) |
| 48.15925 d | 182.9 | 2 | 19.51 | 22 | candidate (inconsistent depths: χ²/dof 83.6; odd/even depths differ by 4.7σ; odd/even depths differ by 4.6σ (142 and 228 ppm): an eclipsing binary at 96.3185 d?) |
| 73.31194 d | 211.2 | 2.73 | 19.4 | 12 | residue (inconsistent depths: χ²/dof 91.6; odd/even depths differ by 3.9σ; odd/even depths differ by 4.0σ (169 and 256 ppm): an eclipsing binary at 146.6239 d?; secondary eclipse at phase 0.269, 50% of the transit's depth (SNR 9.7): a companion that bright is a star (eclipsing binary)) |
| 42.13896 d | 161.4 | 2.27 | 18.66 | 23 | alias (inconsistent depths: χ²/dof 71.9; odd/even depths differ by 11.7σ; odd/even depths differ by 11.7σ (269 and 67 ppm): an eclipsing binary at 84.2779 d?; secondary eclipse at phase 0.754, 53% of the transit's depth (SNR 10.2): a companion that bright is a star (eclipsing binary)) |
| 37.45446 d | 177.1 | 0.804 | 16.25 | 28 | candidate (single event: one transit carries 61% of the SNR²; inconsistent depths: χ²/dof 52.0; secondary eclipse at phase 0.284, 80% of the transit's depth (SNR 12.3): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** HAT-P-11 b subtracted; 1,678,365 points over 5630.81 d, white noise 90.16 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 16.8. Listed: 84.27854 d (280.7 ppm, SNR 31.11, 15 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 84.27854 d | 280.7 | 2.49 | 31.11 | 15 | threshold (single event: one transit carries 57% of the SNR²; inconsistent depths: χ²/dof 166.3; odd/even depths differ by 9.7σ; odd/even depths differ by 8.8σ (182 and 347 ppm): an eclipsing binary at 168.5571 d?; odd/even transits offset by -21.5 min (6.6σ): an eccentric eclipsing binary at 168.5571 d?; secondary eclipse at phase 0.377, 53% of the transit's depth (SNR 17.3): a companion that bright is a star (eclipsing binary)) |
| 42.13869 d | 173.2 | 2.32 | 27.13 | 30 | alias (inconsistent depths: χ²/dof 107.9; odd/even depths differ by 17.2σ; odd/even depths differ by 17.2σ (289 and 69 ppm): an eclipsing binary at 84.2774 d?; secondary eclipse at phase 0.754, 50% of the transit's depth (SNR 13.9): a companion that bright is a star (eclipsing binary)) |
| 48.15877 d | 160.6 | 2.8 | 26.28 | 28 | candidate (inconsistent depths: χ²/dof 115.2; odd/even depths differ by 5.8σ; odd/even depths differ by 5.8σ (126 and 196 ppm): an eclipsing binary at 96.3175 d?; secondary eclipse at phase 0.660, 49% of the transit's depth (SNR 12.7): a companion that bright is a star (eclipsing binary)) |
| 73.31319 d | 220 | 2.51 | 25.84 | 16 | residue (inconsistent depths: χ²/dof 128.7; odd/even depths differ by 6.0σ; odd/even depths differ by 6.0σ (168 and 270 ppm): an eclipsing binary at 146.6264 d?; secondary eclipse at phase 0.270, 49% of the transit's depth (SNR 12.6): a companion that bright is a star (eclipsing binary)) |
| 49.23094 d | 201.2 | 1.04 | 24.52 | 25 | candidate (single event: one transit carries 60% of the SNR²; inconsistent depths: χ²/dof 117.3; odd/even transits offset by 5.7 min (3.0σ): an eccentric eclipsing binary at 98.4619 d?; secondary eclipse at phase 0.069, 68% of the transit's depth (SNR 16.7): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

