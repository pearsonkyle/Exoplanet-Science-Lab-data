# TOI-1439

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 232982558 | 43 | 2 min | 658,057 | 2458683 to 2460663 |

## TOI-1439 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 32 | folded (SNR 28.8) | — | 0.02454 +0.00047 −0.00044 | 88.26 +0.10 −0.12 | 0.765 +0.022 −0.022 | 25.22 +0.89 −0.89 | 5.710 +0.085 −0.086 | 602 +23 −21 | ok, 32 windows |

TESS: too shallow to time transit by transit; all 45 transits folded at one period: T0 2459671.01040 ± 0.00489, P 27.6439129 ± 0.000236 d, 475 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (31 velocities: Gaia RVS, 31): the sets are too coarse for this planet: K < 472.3 m/s, mass < 8.18 M Jup (95%), e held. The catalogue: K 7 m/s, 0.12113455 M Jup, e 0.157.

![TOI-1439 b folded, TESS](figures/TOI-1439_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1439 b subtracted; 655,058 points over 1979.43 d, white noise 990.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.79. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 15.99311 d | 69.98 | 5.9 | 6.202 | 62 | alias (inconsistent depths: χ²/dof 2.7) |
| 66.54298 d | 125.1 | 9.51 | 6.144 | 13 | candidate (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 17, 7.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.0σ) |
| 55.99092 d | 128.1 | 6.19 | 6.119 | 17 | alias (single event: one transit carries 67% of the SNR²; one transit deviates (epoch 33, 8.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.1σ; odd/even depths differ by 4.1σ (211 and 39 ppm): an eclipsing binary at 111.9818 d?) |
| 57.35482 d | 203.4 | 3.13 | 5.776 | 12 | candidate (single event: one transit carries 66% of the SNR²; one transit deviates (epoch 33, 6.1σ; another planet's transit or a gap's edge?)) |
| 27.73152 d | 85.02 | 5.53 | 5.692 | 38 | residue (single event: one transit carries 51% of the SNR²; inconsistent depths: χ²/dof 4.1) |

![Periodogram, TESS](figures/residual_tess.svg)

