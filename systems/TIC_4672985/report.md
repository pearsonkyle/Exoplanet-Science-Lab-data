# TIC 4672985

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 4672985 | 4 | 30 min, 2 min | 42,470 | 2458411 to 2461345 |

## TIC 4672985 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | folded (SNR 28.4) | — | 0.05276 +0.00229 −0.00253 | 89.15 +0.04 −0.03 | 0.900 +0.012 −0.013 | 60.97 +2.02 −1.99 | 4.717 +0.165 −0.135 | 2783 +247 −261 | ok, 2 windows |

TESS: too shallow to time transit by transit; all 4 transits folded at one period: T0 2459879.38753 ± 0.00343, P 69.0252341 ± 0.000279 d, 6070 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (19 velocities: HARPS post-2015, 19): K 629.10 +63.60 −73.80 m/s, mass 12.8500 +1.3200 −1.6300 M Jup (4083.0 M⊕), e 0.074 +0.076 −0.052 (consistent with zero: under 0.198 at 95%). The catalogue: K 625.4 m/s, 12.74 M Jup, e 0.018.

![TIC 4672985 b folded, TESS](figures/TIC_4672985_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TIC 4672985 b subtracted; 42,041 points over 2934.25 d, white noise 1696 ppm; periods 0.5 to 53.093 d; the periodogram's noise floor is SNR 8.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 23.60714 d | 5871 | 3.52 | 30.68 | 2 | unstable (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 122, -4.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.6σ; odd/even depths differ by 16.7σ (6056 and 10 ppm): an eclipsing binary at 47.2143 d?) |
| 22.61396 d | 5770 | 2.5 | 27.4 | 1 |  (1 transit with data) |
| 24.4013 d | 4754 | 3.02 | 26.48 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 118, -13.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 15.5σ; odd/even depths differ by 19.5σ (6382 and 219 ppm): an eclipsing binary at 48.8026 d?) |
| 50.55849 d | 3032 | 4.2 | 25.33 | 2 | unstable (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 57, 14.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 19.6σ; odd/even depths differ by 19.8σ (5638 and 866 ppm): an eclipsing binary at 101.1170 d?) |
| 47.2612 d | 3032 | 4.2 | 25.33 | 2 | unstable (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 61, 14.4σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

