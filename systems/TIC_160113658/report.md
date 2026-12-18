# TIC 160113658

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 160113658 | 3 | 30 min, 10 min, 3 min | 27,203 | 2458411 to 2460988 |

## TIC 160113658 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 15 | folded (SNR 11.7) | — | 0.03785 +0.00180 −0.00187 | 88.06 +0.29 −0.28 | 0.624 +0.059 −0.074 | 18.44 +0.89 −0.87 | 2.316 +0.093 −0.087 | 1432 +140 −138 | ok, 15 windows |

TESS: too shallow to time transit by transit; all 17 transits folded at one period: T0 2459699.19347 ± 0.00201, P 6.7294436 ± 0.0000182 d, 1370 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (46 velocities: Gaia RVS, 46): the sets are too coarse for this planet: K < 1518 m/s, mass < 11.96 M Jup (95%), e held.

![TIC 160113658 b folded, TESS](figures/TIC_160113658_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TIC 160113658 b subtracted; 26,973 points over 2577.25 d, white noise 1379 ppm; periods 0.5 to 64.843 d; the periodogram's noise floor is SNR 75.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 27.63168 d | 132900 | 1.01 | 337.6 | 3 | threshold (single event: one transit carries 68% of the SNR²; inconsistent depths: χ²/dof 46242.4; odd/even depths differ by 234.2σ; odd/even depths differ by 272.9σ (336189 and 75474 ppm): an eclipsing binary at 55.2634 d?) |
| 28.67608 d | 139700 | 0.927 | 259.9 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 88, 224.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 294.4σ; odd/even depths differ by 298.3σ (5242 and 334724 ppm): an eclipsing binary at 57.3522 d?) |
| 13.81503 d | 74020 | 1.02 | 257.9 | 6 | alias (single event: one transit carries 66% of the SNR²; inconsistent depths: χ²/dof 32283.9; odd/even depths differ by 266.5σ; odd/even depths differ by 268.8σ (158710 and 4375 ppm): an eclipsing binary at 27.6301 d?) |
| 32.80981 d | 138600 | 0.927 | 257.7 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 77, 226.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 296.7σ; odd/even depths differ by 298.6σ (334710 and 5035 ppm): an eclipsing binary at 65.6196 d?) |
| 27.03594 d | 137100 | 1 | 255.4 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 93, 233.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 84.4σ (136791 and 1235 ppm): an eclipsing binary at 54.0719 d?; secondary eclipse at phase 0.501, 60% of the transit's depth (SNR 152.1): a companion that bright is a star (eclipsing binary)) |

![Periodogram, TESS](figures/residual_tess.svg)

