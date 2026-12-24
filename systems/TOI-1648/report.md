# TOI-1648

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 376353509 | 7 | 30 min, 2 min | 64,333 | 2458791 to 2460663 |

## TOI-1648 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 24 | folded (SNR 22.1) | — | 0.03211 +0.00136 −0.00111 | 87.23 +0.14 −0.12 | 0.896 +0.012 −0.013 | 18.55 +0.72 −0.67 | 1.548 +0.055 −0.049 | 1031 +89 −70 | ok, 23 windows |

TESS: too shallow to time transit by transit; all 29 transits folded at one period: T0 2459727.38951 ± 0.0013, P 7.3315645 ± 0.0000177 d, 731 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (52 velocities: Gaia RVS, 52): the sets are too coarse for this planet: K < 276.7 m/s, mass < 2.244 M Jup (95%), e held. The catalogue: K 2.83 m/s, 0.0233 M Jup, e 0.178.

![TOI-1648 b folded, TESS](figures/TOI-1648_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1648 b subtracted; 64,001 points over 1872.09 d, white noise 577.7 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 7.74. Listed: 85.35243 d (1624 ppm, SNR 13.96, 2 transits); 78.23972 d (1624 ppm, SNR 13.96, 2 transits); 58.67979 d (1624 ppm, SNR 13.96, 2 transits); 55.22804 d (1624 ppm, SNR 13.96, 2 transits); 57.44703 d (1093 ppm, SNR 12.24, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 85.35243 d | 1624 | 2.25 | 13.96 | 2 | candidate (single event: one transit carries 93% of the SNR²; odd/even depths differ by 4.7σ (677 and 1656 ppm): an eclipsing binary at 170.7049 d?) |
| 78.23972 d | 1624 | 2.25 | 13.96 | 2 | candidate (single event: one transit carries 93% of the SNR²) |
| 58.67979 d | 1624 | 2.25 | 13.96 | 2 | candidate (single event: one transit carries 93% of the SNR²) |
| 55.22804 d | 1624 | 2.25 | 13.96 | 2 | candidate (single event: one transit carries 93% of the SNR²; odd/even depths differ by 4.7σ (677 and 1656 ppm): an eclipsing binary at 110.4561 d?) |
| 83.29819 d | 1093 | 2.07 | 12.24 | 2 | candidate (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 20, -4.5σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)
