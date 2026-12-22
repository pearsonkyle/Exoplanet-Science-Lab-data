# TOI-2095

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 235678745 | 40 | 2 min | 614,071 | 2458683 to 2460636 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: no period in 40 sectors; 5-95 % range 1.734 ppt. ZTF g: no period in 16 seasons, rms beyond its errors 11.02 mmag (an upper bound).

## TOI-2095 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 50 | folded (SNR 18.6) | — | 0.02656 +0.00073 −0.00069 | 89.54 +0.17 −0.12 | 0.384 +0.083 −0.134 | 47.82 +2.17 −1.86 | 2.687 +0.040 −0.041 | 706 +39 −36 | ok, 49 windows |

TESS: too shallow to time transit by transit; all 66 transits folded at one period: T0 2459664.36687 ± 0.00234, P 17.6648557 ± 0.0000733 d, 628 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (TESS; one stellar density, 6.482 +0.637 −0.665 g/cm³, every a/R★ from it): Rp/R★ 0.02570 +0.00087 −0.00096, i 89.59 +0.19 −0.14°, b 0.345 +0.101 −0.156, a/R★ 47.46 +1.51 −1.68.

**Transits and velocities in one fit** (36 velocities: Gaia RVS, 36): the sets are too coarse for this planet: K < 608.8 m/s, mass < 4.534 M Jup (95%), e held. The catalogue: K 0.54 m/s, 0.01290004 M Jup, e 0.

![TOI-2095 b folded, TESS](figures/TOI-2095_b_tess_fold.svg)

## TOI-2095 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 33 | folded (SNR 18.2) | — | 0.02692 +0.00073 −0.00075 | 89.81 +0.12 −0.13 | 0.210 +0.135 −0.136 | 64.46 +1.81 −2.19 | 3.334 +0.066 −0.063 | 725 +40 −40 | ok, 33 windows |

TESS: too shallow to time transit by transit; all 44 transits folded at one period: T0 2459662.14861 ± 0.00295, P 28.1723915 ± 0.000147 d, 663 ppm in the fold.

**Timing:** no transit could be timed one by one.

**All 2 planets of the star in one fit** (TESS; one stellar density, 6.482 +0.637 −0.665 g/cm³, every a/R★ from it): Rp/R★ 0.02569 +0.00110 −0.00100, i 89.84 +0.10 −0.14°, b 0.185 +0.156 −0.118, a/R★ 64.79 +2.05 −2.30.

**Transits and velocities in one fit** (36 velocities: Gaia RVS, 36): the sets are too coarse for this planet: K < 656.4 m/s, mass < 5.707 M Jup (95%), e held. The catalogue: K 1.31 m/s, 0.023283 M Jup, e 0.

![TOI-2095 c folded, TESS](figures/TOI-2095_c_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-2095 b, TOI-2095 c, TOI-2095.03 subtracted; 611,461 points over 1952.65 d, white noise 1869 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.32. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 93.35306 d | 757.9 | 1.72 | 7.134 | 8 | candidate (single event: one transit carries 55% of the SNR²; one transit deviates (epoch 11, 4.8σ; another planet's transit or a gap's edge?)) |
| 90.06847 d | 601.3 | 1.71 | 6.096 | 9 | alias (single event: one transit carries 69% of the SNR²; one transit deviates (epoch 0, 5.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.9σ; odd/even depths differ by 3.9σ (288 and 1064 ppm): an eclipsing binary at 180.1369 d?) |
| 66.31212 d | 638.1 | 1.25 | 6.094 | 12 | candidate (single event: one transit carries 58% of the SNR²; one transit deviates (epoch 0, 5.2σ; another planet's transit or a gap's edge?)) |
| 71.57632 d | 452.7 | 2.21 | 6.08 | 12 | candidate (single event: one transit carries 67% of the SNR²; one transit deviates (epoch 15, 5.5σ; another planet's transit or a gap's edge?)) |
| 64.54597 d | 331.8 | 3.01 | 5.62 | 14 | candidate (single event: one transit carries 62% of the SNR²; one transit deviates (epoch 16, 5.3σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

