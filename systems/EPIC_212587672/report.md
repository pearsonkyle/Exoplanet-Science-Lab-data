# EPIC 212587672

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 771548 | 1 | 2 min | 11,412 | 2460775 to 2460799 |
| K2 | ktwo212587672 | 2 | 29 min, 59 s | 98,907 | 2457217 to 2458247 |

## EPIC 212587672 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| K2 | 9 | not recovered (fold SNR 4.81) | — | — | — | — | — | — | — | not run |

K2: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.81; 7.1 and above the same search at other phases are needed).

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## EPIC 212587672 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 1.9) | — | — | — | — | — | — | — | not run |
| K2 | 6 | folded (SNR 18.8) | — | 0.75829 +0.03093 −0.07438 | 86.93 +0.16 −0.08 | 1.719 +0.031 −0.075 | 31.97 +0.47 −0.47 | 2.058 +0.064 −0.081 | 575001 +47864 −107269 | ok, 6 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.9; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 7 transits folded at one period: T0 2457724.78290 ± 0.00261, P 23.2256416 ± 0.000204 d, 599 ppm in the fold.

K2 fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (25 velocities: Gaia RVS, 25): the sets are too coarse for this planet: K < 1688 m/s, mass < 24.06 M Jup (95%), e held.

![EPIC 212587672 c folded, K2](figures/EPIC_212587672_c_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** EPIC 212587672 b, EPIC 212587672 c subtracted; 11,335 points over 23.711 d, white noise 2993 ppm; periods 0.5 to 10.732 d; the periodogram's noise floor is SNR 2.97. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.069649 d | 2689 | 0.329 | 5.975 | 6 | alias |
| 1.837354 d | 1198 | 0.731 | 4.856 | 9 | candidate |
| 5.649857 d | 1890 | 0.646 | 4.801 | 4 | candidate (single event: one transit carries 63% of the SNR²) |
| 2.533032 d | 1515 | 0.562 | 4.747 | 7 | candidate |
| 0.9622267 d | 791.9 | 0.891 | 4.737 | 17 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** EPIC 212587672 b, EPIC 212587672 c subtracted; 98,321 points over 1029.07 d, white noise 228.8 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 11.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 82.92538 d | 2486 | 3.52 | 47.01 | 2 | residue (single event: one transit carries 68% of the SNR²; one transit deviates (epoch 0, -2.7σ; another planet's transit or a gap's edge?)) |
| 90.46405 d | 2495 | 3.52 | 46.98 | 2 | residue (single event: one transit carries 68% of the SNR²; one transit deviates (epoch 0, -2.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.4σ; odd/even depths differ by 6.0σ (2647 and 2031 ppm): an eclipsing binary at 180.9281 d?) |
| 23.31095 d | 1403 | 2.49 | 41.57 | 5 | residue (single event: one transit carries 58% of the SNR²; inconsistent depths: χ²/dof 226.0; odd/even depths differ by 6.2σ; odd/even depths differ by 6.0σ (1248 and 1663 ppm): an eclipsing binary at 46.6219 d?) |
| 55.28299 d | 1916 | 2.52 | 41.55 | 3 | residue (single event: one transit carries 68% of the SNR²; inconsistent depths: χ²/dof 264.8; odd/even depths differ by 22.3σ; odd/even depths differ by 22.8σ (36 and 2541 ppm): an eclipsing binary at 110.5660 d?; secondary eclipse at phase 0.579, 44% of the transit's depth (SNR 19.7): a companion that bright is a star (eclipsing binary)) |
| 76.54582 d | 1866 | 2.51 | 41.13 | 3 | residue (single event: one transit carries 68% of the SNR²; inconsistent depths: χ²/dof 264.0; odd/even depths differ by 3.6σ; odd/even depths differ by 4.7σ (1763 and 2228 ppm): an eclipsing binary at 153.0916 d?; odd/even transits offset by 12.1 min (10.9σ): an eccentric eclipsing binary at 153.0916 d?) |

![Periodogram, K2](figures/residual_k2.svg)

