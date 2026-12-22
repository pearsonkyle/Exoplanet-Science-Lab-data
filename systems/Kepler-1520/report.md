# Kepler-1520

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 417679385 | 6 | 2 min | 95,965 | 2460313 to 2460584 |
| Kepler | kplr012557548 | 25 | 29 min, 59 s | 577,875 | 2454965 to 2456424 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 6 sectors; 5-95 % range 33.48 ppt. ZTF g: no period in 1 seasons, rms beyond its errors 13.6 mmag (an upper bound). ZTF r: 2.95 d in 1 of 1 seasons (not reliable), rms beyond its errors 6.582 mmag (an upper bound).

## Kepler-1520 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 207 | folded (SNR 10.8) | — | 0.07123 +0.00441 −0.00425 | 81.51 +1.46 −1.12 | 0.644 +0.069 −0.094 | 4.37 +0.18 −0.16 | 0.998 +0.051 −0.057 | 5073 +648 −587 | ok, 207 windows |
| Kepler | 1932 | folded (SNR 209) | — | 0.05071 +0.00052 −0.00041 | 88.69 +0.93 −1.33 | 0.092 +0.091 −0.065 | 3.99 +0.05 −0.06 | 1.324 +0.015 −0.016 | 2572 +53 −41 | ok, 632 windows |

TESS: too shallow to time transit by transit; all 245 transits folded at one period: T0 2460448.36969 ± 0.000895, P 0.6535512 ± 0.00000746 d, 5280 ppm in the fold.

Kepler: too shallow to time transit by transit; all 2055 transits folded at one period: T0 2455694.42301 ± 0.000938, P 0.6535531 ± 0.00000146 d, 3550 ppm in the fold.

Kepler fit: Short cadence binned to 300 s in 561 windows (the model integrates over the longer exposure).

Kepler fit: 632 of 1896 windows fitted (one in 3), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1520 b folded, TESS](figures/Kepler-1520_b_tess_fold.svg)

![Kepler-1520 b folded, Kepler](figures/Kepler-1520_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1520 b subtracted; 95,400 points over 271.471 d, white noise 36410 ppm; periods 0.5 to 87.521 d; the periodogram's noise floor is SNR 3.26. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 86.20398 d | 31950 | 0.931 | 6.978 | 2 | candidate (single event: one transit carries 78% of the SNR²) |
| 9.653541 d | 12220 | 0.754 | 6.274 | 15 | alias (single event: one transit carries 52% of the SNR²) |
| 11.57489 d | 13420 | 0.868 | 6.153 | 10 | candidate |
| 9.32156 d | 12300 | 0.798 | 6.057 | 14 | candidate (single event: one transit carries 51% of the SNR²) |
| 1.666018 d | 5744 | 0.587 | 5.867 | 78 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1520 b subtracted; 576,491 points over 1459.46 d, white noise 779.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.34. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6535329 d | 682.7 | 1.07 | 47.62 | 782 | residue (inconsistent depths: χ²/dof 15.1; odd/even depths differ by 6.4σ; odd/even depths differ by 6.0σ (599 and 771 ppm): an eclipsing binary at 1.3071 d?) |
| 1.307069 d | 782.8 | 1.03 | 38.27 | 349 | residue (inconsistent depths: χ²/dof 18.1; odd/even depths differ by 3.6σ; secondary eclipse at phase 0.499, 77% of the transit's depth (SNR 29.2): a companion that bright is a star (eclipsing binary)) |
| 3.267666 d | 926.4 | 1.14 | 29.6 | 191 | alias (inconsistent depths: χ²/dof 15.9; odd/even depths differ by 5.0σ; odd/even depths differ by 3.5σ (1041 and 822 ppm): an eclipsing binary at 6.5353 d?; secondary eclipse at phase 0.399, 73% of the transit's depth (SNR 21.4): a companion that bright is a star (eclipsing binary)) |
| 1.960608 d | 728.9 | 1.04 | 29.12 | 248 | residue (inconsistent depths: χ²/dof 19.1; odd/even depths differ by 6.7σ; odd/even depths differ by 6.5σ (563 and 888 ppm): an eclipsing binary at 3.9212 d?; secondary eclipse at phase 0.662, 89% of the transit's depth (SNR 25.9): a companion that bright is a star (eclipsing binary)) |
| 2.614136 d | 824.1 | 1.06 | 28.85 | 196 | residue (inconsistent depths: χ²/dof 17.7; secondary eclipse at phase 0.498, 83% of the transit's depth (SNR 23.9): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

**TESS + Kepler:** Kepler-1520 b subtracted; 672,169 points over 5619.82 d, white noise 819.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.18. Listed: 32.67819 d (2036 ppm, SNR 19.76, 15 transits); 43.78852 d (1531 ppm, SNR 18.56, 34 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6535891 d | 379.9 | 2.11 | 36.08 | 2138 | residue (inconsistent depths: χ²/dof 8.2; odd/even depths differ by 4.0σ; odd/even depths differ by 3.3σ (352 and 422 ppm): an eclipsing binary at 1.3072 d?; odd/even transits offset by 20.3 min (12.4σ): an eccentric eclipsing binary at 1.3072 d?) |
| 1.307177 d | 387.1 | 2.64 | 28.68 | 1070 | residue (inconsistent depths: χ²/dof 8.0; secondary eclipse at phase 0.518, 79% of the transit's depth (SNR 22.6): a companion that bright is a star (eclipsing binary)) |
| 3.267865 d | 539.5 | 2.13 | 23.01 | 429 | alias (inconsistent depths: χ²/dof 10.3; secondary eclipse at phase 0.602, 69% of the transit's depth (SNR 15.8): a companion that bright is a star (eclipsing binary)) |
| 1.960804 d | 344.2 | 3.01 | 21.98 | 714 | residue (inconsistent depths: χ²/dof 6.4; odd/even depths differ by 4.2σ; odd/even depths differ by 4.2σ (278 and 411 ppm): an eclipsing binary at 3.9216 d?; secondary eclipse at phase 0.331, 93% of the transit's depth (SNR 20.4): a companion that bright is a star (eclipsing binary)) |
| 2.614333 d | 382.3 | 2.72 | 20.37 | 538 | residue (inconsistent depths: χ²/dof 8.3; secondary eclipse at phase 0.499, 98% of the transit's depth (SNR 19.9): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS + Kepler](figures/residual_combined.svg)

