# TIC 18942729

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 18942729 | 6 | 10 min, 3 min | 28,106 | 2459501 to 2461063 |

## TIC 18942729 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 108 | folded (SNR 9.93) | — | 0.01496 +0.00014 −0.00031 | 88.18 +1.30 −1.79 | 0.167 +0.158 −0.119 | 5.26 +0.22 −0.25 | 1.448 +0.078 −0.078 | 224 +4 −9 | ok, 105 windows |

TESS: too shallow to time transit by transit; all 130 transits folded at one period: T0 2460281.62961 ± 0.00125, P 0.9980961 ± 0.00000278 d, 455 ppm in the fold.

TESS fit: rprs sits at the edge of its prior.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (27 velocities: Gaia RVS, 27): the sets are too coarse for this planet: K < 579 m/s, mass < 2.222 M Jup (95%), e held.

![TIC 18942729 b folded, TESS](figures/TIC_18942729_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TIC 18942729 b subtracted; 27,983 points over 1562.45 d, white noise 1121 ppm; periods 0.5 to 71.661 d; the periodogram's noise floor is SNR 5.32. Listed: 23.11107 d (1457 ppm, SNR 12.02, 5 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 23.11107 d | 1457 | 3.28 | 12.02 | 5 | threshold |
| 11.5555 d | 891.8 | 3.36 | 10.04 | 9 | alias (inconsistent depths: χ²/dof 6.3; odd/even depths differ by 6.7σ; odd/even depths differ by 6.8σ (231 and 1439 ppm): an eclipsing binary at 23.1110 d?) |
| 34.66571 d | 1514 | 3.32 | 9.825 | 3 | alias |
| 5.777408 d | 581.7 | 2.25 | 7.741 | 19 | alias (inconsistent depths: χ²/dof 4.0; odd/even depths differ by 5.5σ; odd/even depths differ by 5.4σ (203 and 1018 ppm): an eclipsing binary at 11.5548 d?) |
| 17.33279 d | 807.1 | 3.52 | 7.655 | 6 | alias (inconsistent depths: χ²/dof 7.7; odd/even depths differ by 6.0σ; odd/even depths differ by 5.5σ (305 and 1456 ppm): an eclipsing binary at 34.6656 d?) |

![Periodogram, TESS](figures/residual_tess.svg)
