# TOI-1245

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 229781583 | 39 | 2 min | 612,410 | 2458683 to 2460663 |

## TOI-1245 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 186 | folded (SNR 41.9) | — | 0.04133 +0.00068 −0.00077 | 88.79 +0.43 −0.31 | 0.399 +0.082 −0.133 | 18.87 +0.85 −0.74 | 1.878 +0.027 −0.024 | 1708 +57 −63 | ok, not converged, 186 windows |

TESS: too shallow to time transit by transit; all 225 transits folded at one period: T0 2459672.74081 ± 0.0016, P 4.8204406 ± 0.0000135 d, 1680 ppm in the fold.

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (32 velocities: Gaia RVS, 32): the sets are too coarse for this planet: K < 2287 m/s, mass < 12.44 M Jup (95%), e held.

![TOI-1245 b folded, TESS](figures/TOI-1245_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1245 b subtracted; 609,883 points over 1979.43 d, white noise 3465 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.53. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 86.31765 d | 1073 | 4.84 | 9.701 | 9 | alias (single event: one transit carries 54% of the SNR²; inconsistent depths: χ²/dof 25.0) |
| 46.05268 d | 779.8 | 3.08 | 7.875 | 17 | candidate (single event: one transit carries 63% of the SNR²; inconsistent depths: χ²/dof 11.0) |
| 99.32133 d | 919.7 | 3.23 | 7.394 | 11 | threshold (single event: one transit carries 84% of the SNR²; inconsistent depths: χ²/dof 20.5; odd/even depths differ by 6.1σ; odd/even depths differ by 6.1σ (308 and 1867 ppm): an eclipsing binary at 198.6427 d?) |
| 90.64388 d | 842.7 | 4.18 | 6.806 | 9 | candidate (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 19, 10.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.2σ; odd/even depths differ by 3.3σ (1264 and 454 ppm): an eclipsing binary at 181.2878 d?) |
| 85.46935 d | 1146 | 1.88 | 6.791 | 10 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 11, 11.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.7σ; odd/even depths differ by 4.7σ (1853 and 240 ppm): an eclipsing binary at 170.9387 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

