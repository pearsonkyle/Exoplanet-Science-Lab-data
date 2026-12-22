# TOI-2071

Built 2026-12-22 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 198360694 | 43 | 2 min, 30 min | 643,711 | 2458683 to 2460663 |

## Rotation of the star

From the light curve as delivered (TESS PDCSAP of SPOC and TESS-SPOC; ZTF one point a night), transits masked; a sector or season counts at Lomb-Scargle power 0.4 with the autocorrelation agreeing, a period is reliable with two agreeing (docs/guide/validation.md, "Rotation from TESS and ground surveys").

TESS: 9.938 d in 1 of 42 sectors (not reliable); 5-95 % range 2.22 ppt. ZTF: none (south of its sky, or too bright).

## TOI-2071 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 165 | folded (SNR 29.2) | — | 0.02136 +0.00073 −0.00070 | 87.79 +0.45 −0.44 | 0.531 +0.073 −0.091 | 13.75 +0.68 −0.71 | 2.759 +0.067 −0.062 | 456 +32 −29 | ok, 83 windows |

TESS: too shallow to time transit by transit; all 207 transits folded at one period: T0 2459670.96495 ± 0.00249, P 5.6739603 ± 0.0000247 d, 538 ppm in the fold.

TESS fit: 83 of 165 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (37 velocities: Gaia RVS, 37): the sets are too coarse for this planet: K < 680.1 m/s, mass < 6.366 M Jup (95%), e held.

![TOI-2071 b folded, TESS](figures/TOI-2071_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-2071 b subtracted; 640,848 points over 1979.43 d, white noise 1716 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 18.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 77.65471 d | 4882 | 3.55 | 64.41 | 8 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 233.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 90.6σ; odd/even depths differ by 90.4σ (112 and 14668 ppm): an eclipsing binary at 155.3094 d?) |
| 82.16977 d | 4865 | 3.58 | 64.16 | 9 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 235.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 55.8σ; odd/even depths differ by 55.2σ (231 and 8656 ppm): an eclipsing binary at 164.3395 d?) |
| 78.62909 d | 4584 | 3.57 | 62.28 | 9 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 235.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 65.7σ; odd/even depths differ by 64.8σ (160 and 9726 ppm): an eclipsing binary at 157.2582 d?) |
| 95.62448 d | 4906 | 3.51 | 61.68 | 7 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 214.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 81.6σ; odd/even depths differ by 81.2σ (48 and 13448 ppm): an eclipsing binary at 191.2490 d?) |
| 75.06439 d | 4785 | 2.9 | 60.88 | 9 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 0, 228.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 84.6σ; odd/even depths differ by 84.5σ (255 and 14484 ppm): an eclipsing binary at 150.1288 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

