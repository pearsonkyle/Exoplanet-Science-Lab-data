# K2-339

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| K2 | ktwo211897691 | 3 | 29 min, 59 s | 190,340 | 2457140 to 2458302 |

## K2-339 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| K2 | 10 | folded (SNR 12.4) | — | 0.06473 +0.00606 −0.00153 | 88.40 +0.04 −0.05 | 0.959 +0.013 −0.008 | 34.33 +0.91 −0.79 | 2.009 +0.078 −0.092 | 4189 +821 −195 | ok, 10 windows |

K2: too shallow to time transit by transit; all 12 transits folded at one period: T0 2457718.72893 ± 0.00236, P 19.5079851 ± 0.000137 d, 796 ppm in the fold.

K2 fit: rprs sits at the edge of its prior.

K2 fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**Timing:** no transit could be timed one by one.

![K2-339 b folded, K2](figures/K2-339_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**K2:** K2-339 b subtracted; 189,678 points over 1162.73 d, white noise 1171 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 56.95081 d | 5813 | 1.94 | 26.5 | 2 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 19, -4.4σ; another planet's transit or a gap's edge?)) |
| 77.24634 d | 4471 | 3.28 | 24.5 | 2 | residue (single event: one transit carries 100% of the SNR²; secondary eclipse at phase 0.322, 20% of the transit's depth (SNR 8.9): a companion that bright is a star (eclipsing binary)) |
| 50.45061 d | 2151 | 1.86 | 20.52 | 4 | residue (single event: one transit carries 78% of the SNR²; inconsistent depths: χ²/dof 168.5; odd/even depths differ by 19.6σ; odd/even depths differ by 19.6σ (6115 and 1106 ppm): an eclipsing binary at 100.9012 d?) |
| 5.750565 d | 836.3 | 1.31 | 20.3 | 29 | threshold (inconsistent depths: χ²/dof 4.2) |
| 72.15767 d | 2455 | 1.93 | 19.86 | 3 | residue (single event: one transit carries 93% of the SNR²; inconsistent depths: χ²/dof 189.9; odd/even depths differ by 10.6σ; odd/even depths differ by 12.1σ (3157 and 41 ppm): an eclipsing binary at 144.3153 d?) |

![Periodogram, K2](figures/residual_k2.svg)

