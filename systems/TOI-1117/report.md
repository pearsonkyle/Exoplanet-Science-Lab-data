# TOI-1117

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 295541511 | 6 | 30 min, 2 min | 82,483 | 2458655 to 2461177 |

## TOI-1117 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 62 | folded (SNR 20.8) | — | 0.02273 +0.00058 −0.00063 | 88.23 +1.15 −1.10 | 0.219 +0.126 −0.142 | 7.03 +0.18 −0.19 | 2.412 +0.051 −0.040 | 517 +27 −28 | ok, 62 windows |

TESS: too shallow to time transit by transit; all 73 transits folded at one period: T0 2459917.27789 ± 0.00215, P 2.2281774 ± 0.00000658 d, 506 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (31 velocities: HARPS15 · DRS 3.3.6, 31; left out as too coarse for this planet: Gaia RVS): the amplitude is not measured: K < 6.859 m/s, mass < 0.04152 M Jup (95%), e 0.116 +0.203 −0.087 (consistent with zero: under 0.572 at 95%). The catalogue: K 4.45 m/s, 0.02800253 M Jup, e 0. Also fitted as velocity signals: TOI-1117 c (K 1.6 m/s).

![TOI-1117 b folded, TESS](figures/TOI-1117_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1117 b subtracted; 82,132 points over 2522.39 d, white noise 1291 ppm; periods 0.5 to 93.553 d; the periodogram's noise floor is SNR 5.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.578659 d | 453.1 | 1.74 | 11.06 | 29 | threshold |
| 38.0256 d | 3134 | 4.73 | 10.7 | 2 | alias (single event: one transit carries 95% of the SNR²) |
| 44.70611 d | 2733 | 3.2 | 9.954 | 2 | alias (single event: one transit carries 99% of the SNR²; odd/even depths differ by 3.8σ (849 and 3054 ppm): an eclipsing binary at 89.4122 d?) |
| 9.157297 d | 481 | 1.86 | 8.713 | 15 | alias |
| 2.289297 d | 226.5 | 1.7 | 7.725 | 58 | residue (odd/even depths differ by 6.5σ; odd/even depths differ by 6.5σ (35 and 419 ppm): an eclipsing binary at 4.5786 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

