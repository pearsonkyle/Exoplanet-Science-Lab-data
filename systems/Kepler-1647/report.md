# Kepler-1647

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 170344769 | 9 | 2 min | 156,797 | 2458683 to 2460559 |
| Kepler | kplr005473556 | 26 | 29 min, 59 s | 578,341 | 2454954 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 9 sectors; 5-95 % range 38.7 ppt. ZTF g: 4.158 d in 1 of 1 seasons (not reliable), rms beyond its errors 0 mmag (an upper bound). ZTF r: no period in 1 seasons, rms beyond its errors 5.671 mmag (an upper bound).

## Kepler-1647 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | 2 | 194 | — | — | — | — | — | — | not constrained (the likelihood is flat), 2 windows |
| Kepler | 2 | 1 | 138 | 0.24027 +0.01198 −0.00937 | 89.84 +0.01 −0.01 | 0.712 +0.032 −0.027 | 269.05 +1.24 −1.14 | 31.088 +0.558 −0.588 | 57730 +5901 −4414 | ok, 1 window |

TESS fit: The sampler stopped before it converged (likelihood is flat over the whole prior): the uncertainties are approximate.

TESS fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**All missions on one line:** 3 times over 12.1 yr; T0 2458319.505671 ± 0.663000, P 1107.44624422 ± 4.6e-1 d; χ²ᵣ 187.1, scatter 1356 min (median error 138 min). No flag.

![O − C of Kepler-1647 b](figures/Kepler-1647_b_oc.svg)

**Kepler and TESS in one fit** (Kepler 1 transits, TESS 2 transits; one Rp/R★, limb darkening per band): Rp/R★ 0.29809 +0.00022 −0.00583, i 89.83 +0.00 −0.00°, P 1109.2625307 d (+8.6e-3 −1.2e-2), not converged. Each mission alone: Kepler 0.240271 ± 0.0107, TESS 0.16685 ± 0.0895 (0.81σ apart).

**Transits and velocities in one fit** (16 velocities: Gaia RVS, 16): the sets are too coarse for this planet: K < 36170 m/s, mass < 7688 M Jup (95%); the velocities vary far beyond what the planet can cause (another star, or the sets' own noise), e held.

![Kepler-1647 b folded, TESS](figures/Kepler-1647_b_tess_fold.svg)

![Kepler-1647 b folded, Kepler](figures/Kepler-1647_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1647 b subtracted; 155,883 points over 1875.85 d, white noise 9291 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 72.5. Listed: 11.25877 d (161200 ppm, SNR 426.2, 19 transits); 1.250982 d (33400 ppm, SNR 262.1, 177 transits); 1.023509 d (26420 ppm, SNR 223.4, 215 transits); 56.29406 d (156000 ppm, SNR 201.1, 5 transits); 78.81128 d (156000 ppm, SNR 196.7, 5 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 11.25877 d | 161200 | 6.36 | 426.2 | 19 | threshold (inconsistent depths: χ²/dof 24.7; odd/even depths differ by 5.7σ; odd/even depths differ by 5.4σ (163666 and 159509 ppm): an eclipsing binary at 22.5175 d?; secondary eclipse at phase 0.553, 81% of the transit's depth (SNR 366.0): a companion that bright is a star (eclipsing binary)) |
| 22.51767 d | 164300 | 6.01 | 320.8 | 11 | alias (inconsistent depths: χ²/dof 16.4; odd/even depths differ by 4.6σ; odd/even depths differ by 5.1σ (167284 and 162081 ppm): an eclipsing binary at 45.0353 d?; secondary eclipse at phase 0.276, 83% of the transit's depth (SNR 274.3): a companion that bright is a star (eclipsing binary)) |
| 5.629423 d | 74190 | 6.4 | 287.5 | 40 | alias (inconsistent depths: χ²/dof 2538.5; odd/even depths differ by 313.9σ; odd/even depths differ by 313.7σ (161052 and -532 ppm): an eclipsing binary at 11.2588 d?; secondary eclipse at phase 0.103, 87% of the transit's depth (SNR 255.7): a companion that bright is a star (eclipsing binary)) |
| 33.77639 d | 162300 | 6.29 | 283.1 | 9 | alias (inconsistent depths: χ²/dof 37.6; odd/even depths differ by 5.3σ; odd/even depths differ by 4.2σ (165106 and 160243 ppm): an eclipsing binary at 67.5528 d?; secondary eclipse at phase 0.185, 78% of the transit's depth (SNR 240.2): a companion that bright is a star (eclipsing binary)) |
| 1.250982 d | 33400 | 5.69 | 262.1 | 177 | threshold (inconsistent depths: χ²/dof 1433.9; odd/even depths differ by 7.5σ; odd/even depths differ by 7.5σ (32473 and 34389 ppm): an eclipsing binary at 2.5020 d?; odd/even transits offset by -10.1 min (9.5σ): an eccentric eclipsing binary at 2.5020 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1647 b subtracted; 575,492 points over 1470.43 d, white noise 193.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 196. Listed: 11.25872 d (164400 ppm, SNR 12780, 110 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 11.25872 d | 164400 | 5.86 | 12780 | 110 | threshold (inconsistent depths: χ²/dof 29144.3; odd/even depths differ by 40.6σ; odd/even depths differ by 32.1σ (164893 and 164067 ppm): an eclipsing binary at 22.5174 d?; secondary eclipse at phase 0.553, 45% of the transit's depth (SNR 4923.7): a companion that bright is a star (eclipsing binary)) |
| 22.51737 d | 161900 | 6.01 | 9058 | 56 | alias (inconsistent depths: χ²/dof 31651.2; odd/even depths differ by 76.3σ; odd/even depths differ by 79.9σ (163640 and 160782 ppm): an eclipsing binary at 45.0347 d?; secondary eclipse at phase 0.499, 96% of the transit's depth (SNR 8566.8): a companion that bright is a star (eclipsing binary)) |
| 5.629416 d | 78920 | 5.97 | 8868 | 226 | alias (inconsistent depths: χ²/dof 387391.5; odd/even depths differ by 9155.6σ; odd/even depths differ by 9110.7σ (38 and 162975 ppm): an eclipsing binary at 11.2588 d?; secondary eclipse at phase 0.111, 37% of the transit's depth (SNR 3036.3): a companion that bright is a star (eclipsing binary)) |
| 33.77686 d | 165100 | 5.8 | 7514 | 38 | alias (inconsistent depths: χ²/dof 38849.3; odd/even depths differ by 202.0σ; odd/even depths differ by 202.5σ (169505 and 160604 ppm): an eclipsing binary at 67.5537 d?; secondary eclipse at phase 0.667, 101% of the transit's depth (SNR 7466.0): a companion that bright is a star (eclipsing binary)) |
| 3.752935 d | 51830 | 6.08 | 7193 | 338 | alias (inconsistent depths: χ²/dof 333212.4; odd/even depths differ by 7.2σ; odd/even depths differ by 6.6σ (51914 and 51819 ppm): an eclipsing binary at 7.5059 d?; secondary eclipse at phase 0.663, 35% of the transit's depth (SNR 2443.4): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-1647 b subtracted; 731,322 points over 5605.67 d, white noise 262.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 218. Listed: 11.25886 d (164700 ppm, SNR 13150, 131 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 11.25886 d | 164700 | 5.86 | 13150 | 131 | threshold (inconsistent depths: χ²/dof 26742.3; odd/even depths differ by 50.9σ; odd/even depths differ by 53.3σ (165627 and 164290 ppm): an eclipsing binary at 22.5177 d?; secondary eclipse at phase 0.553, 44% of the transit's depth (SNR 4967.6): a companion that bright is a star (eclipsing binary)) |
| 22.51757 d | 162100 | 6.01 | 9323 | 68 | alias (inconsistent depths: χ²/dof 27617.1; odd/even depths differ by 75.5σ; odd/even depths differ by 75.3σ (163480 and 160862 ppm): an eclipsing binary at 45.0351 d?; secondary eclipse at phase 0.499, 98% of the transit's depth (SNR 8946.3): a companion that bright is a star (eclipsing binary)) |
| 5.629433 d | 82230 | 5.51 | 9237 | 267 | alias (inconsistent depths: χ²/dof 349547.6; odd/even depths differ by 9473.3σ; odd/even depths differ by 9457.0σ (40 and 169103 ppm): an eclipsing binary at 11.2589 d?; secondary eclipse at phase 0.102, 38% of the transit's depth (SNR 3298.3): a companion that bright is a star (eclipsing binary)) |
| 33.77684 d | 165200 | 5.8 | 7729 | 47 | alias (inconsistent depths: χ²/dof 33076.2; odd/even depths differ by 206.8σ; odd/even depths differ by 207.0σ (169512 and 160665 ppm): an eclipsing binary at 67.5537 d?; secondary eclipse at phase 0.667, 101% of the transit's depth (SNR 7679.0): a companion that bright is a star (eclipsing binary)) |
| 3.752957 d | 51900 | 6.08 | 7408 | 400 | alias (inconsistent depths: χ²/dof 297382.9; odd/even depths differ by 12.3σ; odd/even depths differ by 13.0σ (52033 and 51851 ppm): an eclipsing binary at 7.5059 d?; secondary eclipse at phase 0.663, 34% of the transit's depth (SNR 2459.2): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)
