# TOI-1756

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 364074068 | 24 | 2 min, 30 min | 289,465 | 2458765 to 2460663 |

## TOI-1756 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 182 | folded (SNR 21.2) | — | 0.02934 +0.00084 −0.00082 | 89.07 +0.64 −0.64 | 0.202 +0.126 −0.137 | 12.36 +0.31 −0.37 | 1.729 +0.034 −0.034 | 861 +50 −48 | ok, 181 windows |

TESS: too shallow to time transit by transit; all 232 transits folded at one period: T0 2459713.86112 ± 0.00154, P 2.7830183 ± 0.00000781 d, 886 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (47 velocities: Gaia RVS, 47): the sets are too coarse for this planet: K < 1766 m/s, mass < 8.366 M Jup (95%), e held.

![TOI-1756 b folded, TESS](figures/TOI-1756_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1756 b subtracted; 287,881 points over 1898.1 d, white noise 3389 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.97. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 80.96303 d | 3254 | 3.9 | 17.91 | 4 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 20, 21.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.4σ; odd/even depths differ by 7.6σ (704 and 4049 ppm): an eclipsing binary at 161.9261 d?) |
| 67.48744 d | 2860 | 3.98 | 17.27 | 5 | threshold (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 24, 22.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 10.7σ; odd/even depths differ by 10.7σ (510 and 4203 ppm): an eclipsing binary at 134.9749 d?) |
| 91.24582 d | 2995 | 3.86 | 17.24 | 5 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 18, 22.5σ; another planet's transit or a gap's edge?)) |
| 78.09903 d | 2688 | 3.85 | 16.86 | 6 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 21, 23.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 20.4σ; odd/even depths differ by 20.3σ (7342 and 446 ppm): an eclipsing binary at 156.1981 d?) |
| 40.63282 d | 1892 | 4.67 | 16.32 | 10 | threshold (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 41, 24.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 12.4σ; odd/even depths differ by 12.4σ (3717 and 758 ppm): an eclipsing binary at 81.2656 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

