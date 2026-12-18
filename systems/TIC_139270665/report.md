# TIC 139270665

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 139270665 | 1 | 2 min | 16,750 | 2459580 to 2459607 |

## TIC 139270665 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | 1 | 1.28 | 0.06950 +0.00079 −0.00089 | 88.67 +0.10 −0.11 | 0.674 +0.029 −0.033 | 26.65 +0.92 −0.97 | 6.174 +0.074 −0.079 | 4830 +110 −123 | ok, 1 window |

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (12 velocities: Gaia RVS, 12): the sets are too coarse for this planet: K < 799 m/s, mass < 11.63 M Jup (95%), e held. The catalogue: K 32.4 m/s, 0.463 M Jup, e 0.105.

![TIC 139270665 b folded, TESS](figures/TIC_139270665_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TIC 139270665 b subtracted; 16,699 points over 26.5919 d, white noise 942.1 ppm; periods 0.5 to 13.296 d; the periodogram's noise floor is SNR 3.25. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.434735 d | 832.6 | 1.13 | 7.163 | 3 | alias (single event: one transit carries 75% of the SNR²) |
| 7.583735 d | 885.6 | 1.3 | 6.644 | 2 | alias (single event: one transit carries 89% of the SNR²) |
| 10.58505 d | 901.5 | 1.23 | 6.629 | 2 | candidate (single event: one transit carries 90% of the SNR²; odd/even depths differ by 3.3σ; odd/even depths differ by 3.2σ (1340 and 467 ppm): an eclipsing binary at 21.1701 d?) |
| 10.13582 d | 868.1 | 1.26 | 6.463 | 2 | candidate (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 0, -2.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.4σ; odd/even depths differ by 3.4σ (1322 and 406 ppm): an eclipsing binary at 20.2716 d?) |
| 12.19083 d | 807.5 | 1.4 | 6.317 | 2 | candidate (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 0, -2.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.6σ; odd/even depths differ by 3.6σ (1265 and 347 ppm): an eclipsing binary at 24.3817 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

