# TIC 320419023

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 320419023 | 8 | 30 min, 10 min, 3 min | 45,788 | 2458492 to 2460718 |

## TIC 320419023 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 35 | folded (SNR 11.1) | — | 0.02566 +0.00117 −0.00108 | 89.02 +0.65 −0.84 | 0.232 +0.179 −0.154 | 13.33 +0.53 −0.54 | 2.981 +0.109 −0.110 | 658 +61 −54 | ok, 35 windows |

TESS: too shallow to time transit by transit; all 43 transits folded at one period: T0 2459603.01539 ± 0.00284, P 5.2636976 ± 0.0000232 d, 623 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (30 velocities: Gaia RVS, 30): the sets are too coarse for this planet: K < 1108 m/s, mass < 9.817 M Jup (95%), e held.

![TIC 320419023 b folded, TESS](figures/TIC_320419023_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TIC 320419023 b subtracted; 45,286 points over 2226.22 d, white noise 1185 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 98300000000000000000. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6111481 d | 3996 | 8.27 | 345.7 | 313 | alias (single event: one transit carries 55% of the SNR²; inconsistent depths: χ²/dof 98388.5; odd/even depths differ by 25.1σ; odd/even depths differ by 22.8σ (4394 and 3868 ppm): an eclipsing binary at 1.2223 d?) |
| 0.6042671 d | 4337 | 5.77 | 315 | 314 | alias (single event: one transit carries 51% of the SNR²; inconsistent depths: χ²/dof 77034.5; odd/even depths differ by 5.1σ; odd/even depths differ by 7.9σ (5317 and 5099 ppm): an eclipsing binary at 1.2085 d?) |
| 0.5903838 d | 3550 | 8.19 | 311.5 | 324 | alias (single event: one transit carries 51% of the SNR²; inconsistent depths: χ²/dof 89354.4; odd/even depths differ by 8.1σ; odd/even depths differ by 6.3σ (3664 and 3520 ppm): an eclipsing binary at 1.1808 d?) |
| 0.5764586 d | 3481 | 7.47 | 295.2 | 330 | alias (single event: one transit carries 52% of the SNR²; inconsistent depths: χ²/dof 80587.5; odd/even depths differ by 17.8σ; odd/even depths differ by 21.5σ (3360 and 3867 ppm): an eclipsing binary at 1.1529 d?) |
| 0.5451847 d | 2995 | 6.21 | 238.2 | 350 | alias (single event: one transit carries 58% of the SNR²; inconsistent depths: χ²/dof 61125.1; odd/even depths differ by 42.3σ; odd/even depths differ by 52.2σ (3806 and 2493 ppm): an eclipsing binary at 1.0904 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

