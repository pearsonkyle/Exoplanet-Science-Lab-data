# Kepler-1543

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 272843289 | 8 | 30 min, 10 min, 2 min | 78,488 | 2458683 to 2460559 |
| Kepler | kplr010089911 | 15 | 29 min | 52,201 | 2454954 to 2456424 |

## Kepler-1543 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 28 | not recovered (fold SNR 3.64) | — | — | — | — | — | — | — | not run |
| Kepler | 159 | folded (SNR 9.96) | — | 0.01399 +0.00079 −0.00088 | 87.37 +0.81 −0.62 | 0.554 +0.100 −0.150 | 12.12 +0.75 −0.76 | 3.745 +0.220 −0.227 | 196 +23 −24 | ok, 159 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.64; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 170 transits folded at one period: T0 2455688.85631 ± 0.00322, P 6.9670698 ± 0.0000529 d, 190 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1543 b folded, Kepler](figures/Kepler-1543_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1543 b subtracted; 78,069 points over 1875.84 d, white noise 6914 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.33. Listed: 81.60658 d (4015 ppm, SNR 9.844, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 81.60658 d | 4015 | 8.44 | 9.844 | 2 | candidate (single event: one transit carries 79% of the SNR²) |
| 75.16545 d | 3727 | 8.45 | 9.527 | 3 | alias (single event: one transit carries 83% of the SNR²) |
| 94.49003 d | 3746 | 7.77 | 9.364 | 4 | alias (single event: one transit carries 76% of the SNR²) |
| 80.34779 d | 3726 | 9.16 | 9.263 | 2 | alias (single event: one transit carries 91% of the SNR²) |
| 76.99997 d | 3726 | 9.16 | 9.263 | 2 | alias (single event: one transit carries 91% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1543 b subtracted; 52,006 points over 1470.42 d, white noise 138.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.17. Listed: 1.757236 d (54.75 ppm, SNR 8.614, 617 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.742396 d | 61.64 | 8.27 | 9.418 | 629 | residue (inconsistent depths: χ²/dof 1.8) |
| 1.757236 d | 54.75 | 8.99 | 8.614 | 617 | threshold (inconsistent depths: χ²/dof 1.7) |
| 3.487103 d | 70.48 | 8.03 | 7.449 | 310 | alias (inconsistent depths: χ²/dof 1.8) |
| 5.230415 d | 78.55 | 9.2 | 7.34 | 211 | residue (inconsistent depths: χ²/dof 1.7) |
| 0.8710255 d | 28.89 | 11.5 | 7.336 | 1259 | alias (inconsistent depths: χ²/dof 1.4; odd/even depths differ by 5.8σ; odd/even depths differ by 5.7σ (52 and 7 ppm): an eclipsing binary at 1.7421 d?) |

![Periodogram, Kepler](figures/residual_kepler.svg)

