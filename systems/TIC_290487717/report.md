# TIC 290487717

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 290487717 | 5 | 30 min, 3 min | 42,375 | 2458518 to 2461074 |

## TIC 290487717 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 34 | folded (SNR 21) | — | 0.01498 +0.00002 −0.00003 | 89.68 +0.23 −0.30 | 0.039 +0.036 −0.028 | 6.97 +0.22 −0.18 | 3.794 +0.099 −0.116 | 224 +0 −1 | ok, not converged, 34 windows |

TESS: too shallow to time transit by transit; all 41 transits folded at one period: T0 2459795.16858 ± 0.00224, P 3.4007249 ± 0.0000103 d, 3190 ppm in the fold.

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

TESS fit: rprs sits at the edge of its prior.

TESS fit: per sits at the edge of its prior.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (27 velocities: Gaia RVS, 27): the sets are too coarse for this planet: K < 4352 m/s, mass < 31.1 M Jup (95%), e held.

![TIC 290487717 b folded, TESS](figures/TIC_290487717_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TIC 290487717 b subtracted; 41,957 points over 2555.25 d, white noise 3745 ppm; periods 0.5 to 74.089 d; the periodogram's noise floor is SNR 321. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 65.75805 d | 784500 | 1.91 | 1006 | 2 | threshold (single event: one transit carries 52% of the SNR²; one transit deviates (epoch 33, 80.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 105.0σ; odd/even depths differ by 115.7σ (881723 and 700522 ppm): an eclipsing binary at 131.5161 d?) |
| 32.87903 d | 784500 | 1.91 | 1006 | 2 | alias (single event: one transit carries 52% of the SNR²; one transit deviates (epoch 66, 80.4σ; another planet's transit or a gap's edge?)) |
| 46.96713 d | 433700 | 2.45 | 822.5 | 3 | alias (single event: one transit carries 60% of the SNR²; inconsistent depths: χ²/dof 177235.2; odd/even depths differ by 124.1σ; odd/even depths differ by 136.8σ (520827 and 374144 ppm): an eclipsing binary at 93.9343 d?) |
| 29.88817 d | 367600 | 2.45 | 757.7 | 4 | alias (single event: one transit carries 60% of the SNR²; inconsistent depths: χ²/dof 151499.2; odd/even depths differ by 491.6σ; odd/even depths differ by 507.1σ (838671 and 237633 ppm): an eclipsing binary at 59.7763 d?) |
| 63.34511 d | 571600 | 3.16 | 729.9 | 2 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 27, -323.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 394.2σ; odd/even depths differ by 395.4σ (129944 and 790590 ppm): an eclipsing binary at 126.6902 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

