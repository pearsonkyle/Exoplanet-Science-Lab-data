# BD+05 4868 A

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 466376085 | 2 | 10 min, 3 min | 12,919 | 2459797 to 2460559 |

## BD+05 4868 A b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 33 | 33 | 3.92 | 0.07465 +0.00035 −0.00027 | 89.86 +0.10 −0.16 | 0.013 +0.015 −0.009 | 5.28 +0.00 −0.00 | 1.992 +0.001 −0.001 | 5572 +52 −40 | ok, 33 windows |

TESS fit: rprs sits at the edge of its prior.

**All missions on one line:** 33 times over 2.1 yr; T0 2460317.176904 ± 0.000862, P 1.27187049 ± 3.2e-6 d; χ²ᵣ 3.73, scatter 7.237 min (median error 3.92 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -22190 ± 12300 ms/yr (ΔBIC -8.551).

![O − C of BD+05 4868 A b](figures/BD_05_4868_A_b_oc.svg)

**Transits and velocities in one fit** (39 velocities: Gaia RVS, 39): the sets are too coarse for this planet: K < 109.5 m/s, mass < 0.4155 M Jup (95%), e held. The catalogue: K 4.5 m/s, 0.01950738 M Jup.

![BD+05 4868 A b folded, TESS](figures/BD_05_4868_A_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** BD+05 4868 A b subtracted; 12,858 points over 762.11 d, white noise 403.9 ppm; periods 0.5 to 30.131 d; the periodogram's noise floor is SNR 9.62. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.271874 d | 2040 | 2.57 | 38.18 | 35 | residue (inconsistent depths: χ²/dof 7.1) |
| 5.088319 d | 2961 | 3.94 | 30.25 | 8 | residue (inconsistent depths: χ²/dof 49.5; odd/even depths differ by 4.4σ; odd/even depths differ by 4.4σ (2565 and 3422 ppm): an eclipsing binary at 10.1766 d?; secondary eclipse at phase 0.736, 42% of the transit's depth (SNR 14.4): a companion that bright is a star (eclipsing binary)) |
| 2.543768 d | 2113 | 2.23 | 27.72 | 18 | residue (inconsistent depths: χ²/dof 8.6; odd/even depths differ by 3.6σ; odd/even depths differ by 3.6σ (1812 and 2362 ppm): an eclipsing binary at 5.0875 d?; secondary eclipse at phase 0.493, 98% of the transit's depth (SNR 25.4): a companion that bright is a star (eclipsing binary)) |
| 0.6359347 d | 1068 | 2.21 | 26.77 | 67 | residue (inconsistent depths: χ²/dof 16.9; odd/even depths differ by 28.7σ; odd/even depths differ by 28.5σ (2200 and -74 ppm): an eclipsing binary at 1.2719 d?) |
| 7.632403 d | 3483 | 2.76 | 25.57 | 5 | residue (single event: one transit carries 51% of the SNR²; inconsistent depths: χ²/dof 47.6; odd/even depths differ by 10.0σ; odd/even depths differ by 10.0σ (1861 and 4635 ppm): an eclipsing binary at 15.2648 d?; secondary eclipse at phase 0.334, 52% of the transit's depth (SNR 15.4): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS](figures/residual_tess.svg)

