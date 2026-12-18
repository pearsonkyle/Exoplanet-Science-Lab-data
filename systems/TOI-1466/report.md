# TOI-1466

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 237086564 | 13 | 30 min, 2 min | 197,492 | 2458711 to 2460636 |

## TOI-1466 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 158 | folded (SNR 35.2) | — | 0.02956 +0.00057 −0.00064 | 86.92 +1.00 −0.84 | 0.437 +0.090 −0.125 | 8.15 +0.42 −0.43 | 1.642 +0.016 −0.016 | 874 +34 −38 | ok, not converged, 156 windows |

TESS: too shallow to time transit by transit; all 190 transits folded at one period: T0 2459674.12952 ± 0.00143, P 1.8719114 ± 0.00000483 d, 865 ppm in the fold.

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (28 velocities: Gaia RVS, 28): the sets are too coarse for this planet: K < 918 m/s, mass < 4.35 M Jup (95%), e held.

![TOI-1466 b folded, TESS](figures/TOI-1466_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1466 b subtracted; 196,538 points over 1924.6 d, white noise 1768 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.77. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 56.15764 d | 612.5 | 4.7 | 7.083 | 4 | candidate (single event: one transit carries 59% of the SNR²; odd/even depths differ by 3.1σ; odd/even depths differ by 3.1σ (476 and 1129 ppm): an eclipsing binary at 112.3153 d?) |
| 85.48733 d | 826.6 | 3.65 | 6.791 | 3 | candidate (single event: one transit carries 68% of the SNR²) |
| 90.42694 d | 899.4 | 3.68 | 6.19 | 3 | alias (single event: one transit carries 82% of the SNR²) |
| 86.90508 d | 854.6 | 5.55 | 6.151 | 2 | alias (single event: one transit carries 85% of the SNR²) |
| 57.87459 d | 518.7 | 5.01 | 5.857 | 5 | candidate (single event: one transit carries 66% of the SNR²; one transit deviates (epoch 29, 3.4σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

