# Kepler-1480

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 26541144 | 4 | 2 min | 67,291 | 2460313 to 2460559 |
| Kepler | kplr011455428 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1480 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 3.12) | — | — | — | — | — | — | — | not run |
| Kepler | 57 | folded (SNR 15.6) | — | 0.01685 +0.00064 −0.00061 | 89.07 +0.15 −0.14 | 0.630 +0.057 −0.077 | 38.84 +2.26 −1.97 | 3.474 +0.129 −0.118 | 284 +22 −20 | ok, 56 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.12; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 66 transits folded at one period: T0 2455685.99031 ± 0.00302, P 22.1268641 ± 0.000159 d, 252 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1480 b folded, Kepler](figures/Kepler-1480_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1480 b subtracted; 66,920 points over 246.343 d, white noise 12970 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 4.28. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 31.76742 d | 4972 | 3.21 | 5.864 | 3 | alias (single event: one transit carries 51% of the SNR²) |
| 0.6603321 d | 2433 | 0.291 | 5.727 | 137 | candidate |
| 12.14255 d | 4704 | 1.52 | 5.669 | 7 | candidate |
| 15.8814 d | 6322 | 1.42 | 5.592 | 4 | candidate |
| 12.35293 d | 3780 | 2.51 | 5.336 | 6 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1480 b subtracted; 64,523 points over 1459.45 d, white noise 244.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.84. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 22.06799 d | 150.2 | 6.85 | 13.17 | 58 | residue (inconsistent depths: χ²/dof 17.3) |
| 96.24486 d | 318.1 | 5.49 | 11.69 | 13 | residue (single event: one transit carries 71% of the SNR²; inconsistent depths: χ²/dof 26.9; odd/even depths differ by 7.6σ; odd/even depths differ by 8.5σ (144 and 613 ppm): an eclipsing binary at 192.4897 d?) |
| 44.34615 d | 175.7 | 7.04 | 11.54 | 31 | residue (inconsistent depths: χ²/dof 18.9) |
| 67.32388 d | 232.2 | 5.75 | 11.14 | 20 | threshold (single event: one transit carries 58% of the SNR²; inconsistent depths: χ²/dof 24.0) |
| 87.31976 d | 257.7 | 7.49 | 11.1 | 13 | residue (single event: one transit carries 62% of the SNR²; inconsistent depths: χ²/dof 42.2) |

![Periodogram, Kepler](figures/residual_kepler.svg)

