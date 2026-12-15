# Kepler-1520

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 417679385 | 6 | 2 min | 95,965 | 2460313 to 2460584 |
| Kepler | kplr012557548 | 25 | 29 min, 59 s | 577,875 | 2454965 to 2456424 |

## Kepler-1520 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 207 | folded (SNR 10.8) | — | 0.07108 +0.00431 −0.00418 | 81.65 +1.33 −1.28 | 0.637 +0.075 −0.087 | 4.39 +0.17 −0.17 | 0.995 +0.053 −0.053 | 5052 +631 −576 | ok, 206 windows |
| Kepler | 1932 | folded (SNR 208) | — | 0.05400 +0.00067 −0.00064 | 88.29 +1.11 −1.59 | 0.126 +0.112 −0.082 | 4.16 +0.07 −0.09 | 1.263 +0.023 −0.016 | 2916 +73 −68 | ok, not converged, 112 windows |

TESS: too shallow to time transit by transit; all 245 transits folded at one period: T0 2460448.36969 ± 0.000894, P 0.6535512 ± 0.00000745 d, 5290 ppm in the fold.

Kepler: too shallow to time transit by transit; all 2029 transits folded at one period: T0 2455694.42502 ± 0.00104, P 0.6535581 ± 0.00000162 d, 3330 ppm in the fold.

Kepler fit: 112 of 559 windows fitted (one in 5), to keep the fit under 60000 points.

Kepler fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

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

