# TOI-1432

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 256783784 | 4 | 2 min | 63,523 | 2458711 to 2460584 |

## TOI-1432 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 15 | folded (SNR 15.6) | — | 0.02342 +0.00082 −0.00089 | 87.69 +0.36 −0.33 | 0.621 +0.052 −0.073 | 15.39 +0.86 −0.79 | 2.471 +0.061 −0.050 | 549 +39 −41 | ok, 15 windows |

TESS: too shallow to time transit by transit; all 18 transits folded at one period: T0 2459650.07340 ± 0.00212, P 6.1094979 ± 0.0000239 d, 500 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (77 velocities: Gaia RVS, 77): the sets are too coarse for this planet: K < 220 m/s, mass < 1.975 M Jup (95%), e held.

![TOI-1432 b folded, TESS](figures/TOI-1432_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1432 b subtracted; 63,230 points over 1872.97 d, white noise 802.2 ppm; periods 0.5 to 58.675 d; the periodogram's noise floor is SNR 5.74. Listed: 56.16208 d (678.4 ppm, SNR 12.47, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 40.56498 d | 701.5 | 6.54 | 12.73 | 2 | alias (single event: one transit carries 76% of the SNR²; one transit deviates (epoch 27, 3.8σ; another planet's transit or a gap's edge?)) |
| 33.18953 d | 701.8 | 6.54 | 12.73 | 2 | alias (single event: one transit carries 76% of the SNR²; one transit deviates (epoch 33, 3.8σ; another planet's transit or a gap's edge?)) |
| 52.15498 d | 701.1 | 6.54 | 12.73 | 2 | alias (single event: one transit carries 76% of the SNR²; one transit deviates (epoch 21, 3.8σ; another planet's transit or a gap's edge?)) |
| 56.16208 d | 678.4 | 6.05 | 12.47 | 2 | candidate (single event: one transit carries 74% of the SNR²; one transit deviates (epoch 19, 2.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.4σ; odd/even depths differ by 4.6σ (1028 and 496 ppm): an eclipsing binary at 112.3242 d?; odd/even transits offset by -68.3 min (3.0σ): an eccentric eclipsing binary at 112.3242 d?) |
| 45.6349 d | 713.4 | 6.01 | 12.39 | 3 | alias (single event: one transit carries 76% of the SNR²; one transit deviates (epoch 24, 3.4σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

