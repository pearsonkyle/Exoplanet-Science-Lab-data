# TIC 38828280

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 38828280 | 44 | 30 min, 10 min, 3 min | 287,283 | 2458327 to 2461046 |

## TIC 38828280 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 223 | folded (SNR 17.8) | — | — | — | — | — | — | — | no posterior, 221 windows |

TESS: too shallow to time transit by transit; all 263 transits folded at one period: T0 2459684.09636 ± 0.0019, P 4.8556645 ± 0.0000118 d, 952 ppm in the fold.

TESS fit: The sampler stopped (time limit reached) with 1.1 effective samples: no uncertainties can be given. Run it for longer.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TIC 38828280 b subtracted; 285,280 points over 2719.09 d, white noise 2118 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 56.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 78.57345 d | 67800 | 1.2 | 245.6 | 11 | residue (inconsistent depths: χ²/dof 35574.4; odd/even depths differ by 144.1σ; odd/even depths differ by 282.1σ (893 and 158763 ppm): an eclipsing binary at 157.1469 d?) |
| 52.38697 d | 58270 | 0.794 | 213.1 | 16 | residue (odd/even depths differ by 58.6σ (78356 and 45494 ppm): an eclipsing binary at 104.7739 d?; odd/even transits offset by -0.9 min (5.4σ): an eccentric eclipsing binary at 104.7739 d?) |
| 92.08109 d | 73080 | 1.17 | 184 | 9 | residue (single event: one transit carries 100% of the SNR²; inconsistent depths: χ²/dof 35594.6; odd/even depths differ by 177.9σ; odd/even depths differ by 186.9σ (249 and 148606 ppm): an eclipsing binary at 184.1622 d?) |
| 39.2866 d | 35650 | 1.21 | 178.1 | 22 | residue (single event: one transit carries 50% of the SNR²; inconsistent depths: χ²/dof 17692.3; odd/even depths differ by 113.7σ; odd/even depths differ by 167.5σ (67663 and 416 ppm): an eclipsing binary at 78.5732 d?) |
| 90.15708 d | 62730 | 1.16 | 177.3 | 11 | residue (single event: one transit carries 100% of the SNR²; inconsistent depths: χ²/dof 34855.1; odd/even depths differ by 169.3σ; odd/even depths differ by 168.7σ (19 and 119758 ppm): an eclipsing binary at 180.3142 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

