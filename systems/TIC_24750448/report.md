# TIC 24750448

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 24750448 | 8 | 30 min, 10 min, 3 min | 42,931 | 2458325 to 2460908 |

## TIC 24750448 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 56 | folded (SNR 11.2) | — | 0.02904 +0.00134 −0.00152 | 88.77 +0.81 −0.77 | 0.279 +0.158 −0.181 | 12.89 +0.51 −0.64 | 2.095 +0.083 −0.086 | 843 +80 −86 | ok, 56 windows |

TESS: too shallow to time transit by transit; all 61 transits folded at one period: T0 2459615.07224 ± 0.00184, P 3.5915958 ± 0.00000887 d, 910 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (TESS; one stellar density, 3.007 +0.402 −0.396 g/cm³, every a/R★ from it): Rp/R★ 0.02893 +0.00145 −0.00151, i 88.68 +0.81 −0.76°, b 0.294 +0.159 −0.181, a/R★ 12.70 +0.54 −0.58.

**Transits and velocities in one fit** (46 velocities: Gaia RVS, 46): the sets are too coarse for this planet: K < 1446 m/s, mass < 8.793 M Jup (95%), e held.

![TIC 24750448 b folded, TESS](figures/TIC_24750448_b_tess_fold.svg)

## TIC 24750448 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 18 | folded (SNR 11.7) | — | 0.03623 +0.00177 −0.00152 | 89.53 +0.33 −0.41 | 0.213 +0.175 −0.151 | 25.35 +1.15 −1.26 | 3.063 +0.166 −0.138 | 1313 +132 −108 | ok, 18 windows |

TESS: too shallow to time transit by transit; all 24 transits folded at one period: T0 2459612.51896 ± 0.0027, P 10.1439579 ± 0.0000367 d, 1350 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (TESS; one stellar density, 3.007 +0.402 −0.396 g/cm³, every a/R★ from it): Rp/R★ 0.03641 +0.00162 −0.00160, i 89.49 +0.35 −0.40°, b 0.223 +0.171 −0.154, a/R★ 25.38 +1.08 −1.17.

**Transits and velocities in one fit** (46 velocities: Gaia RVS, 46): the sets are too coarse for this planet: K < 2998 m/s, mass < 24.92 M Jup (95%), e held.

![TIC 24750448 c folded, TESS](figures/TIC_24750448_c_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TIC 24750448 b, TIC 24750448 c subtracted; 42,672 points over 2582.17 d, white noise 1775 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 399. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 86.03856 d | 675000 | 1.84 | 1117 | 1 | threshold (1 transit with data; odd/even depths differ by 647.1σ (675701 and 3532 ppm): an eclipsing binary at 172.0771 d?) |
| 78.55694 d | 667100 | 1.84 | 1116 | 1 | threshold (1 transit with data; odd/even depths differ by 647.1σ (3532 and 675682 ppm): an eclipsing binary at 157.1139 d?) |
| 64.52836 d | 758700 | 1.19 | 1083 | 1 | alias (1 transit with data) |
| 67.49217 d | 446200 | 1.47 | 872.3 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 27, -524.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 658.5σ; odd/even depths differ by 654.0σ (3215 and 696547 ppm): an eclipsing binary at 134.9843 d?) |
| 39.0143 d | 552700 | 0.926 | 850.9 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 46, -501.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 620.4σ; odd/even depths differ by 794.4σ (918107 and 3406 ppm): an eclipsing binary at 78.0286 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

