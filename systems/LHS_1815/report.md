# LHS 1815

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 260004324 | 42 | 2 min | 675,613 | 2458325 to 2461046 |

## LHS 1815 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 249 | folded (SNR 31.7) | — | 0.02085 +0.00037 −0.00052 | 87.34 +0.27 −0.22 | 0.704 +0.028 −0.042 | 15.12 +0.80 −0.61 | 1.426 +0.033 −0.026 | 435 +16 −21 | ok, not converged, 249 windows |

TESS: too shallow to time transit by transit; all 316 transits folded at one period: T0 2459685.31033 ± 0.00123, P 3.8143108 ± 0.00000596 d, 395 ppm in the fold.

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (88 velocities: HARPS pre-2015, 21; HARPS post-2015, 67; left out as too coarse for this planet: Gaia RVS, ESPRESSO19 SINGLEHR21 · DRS 3.3.10): the amplitude is not measured: K < 2.711 m/s, mass < 0.009781 M Jup (95%), e 0.530 +0.154 −0.195, ω 117.3 +48.3 −123.8°. The catalogue: K 1.02 m/s, 0.00497124 M Jup, e 0.

![LHS 1815 b folded, TESS](figures/LHS_1815_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** LHS 1815 b subtracted; 672,771 points over 2720.54 d, white noise 1112 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.32. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 79.61774 d | 534.6 | 1.34 | 8.535 | 10 | candidate (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 1, 13.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.1σ; odd/even depths differ by 4.2σ (797 and 277 ppm): an eclipsing binary at 159.2355 d?) |
| 93.13741 d | 641 | 0.908 | 8.373 | 10 | candidate (single event: one transit carries 90% of the SNR²; one transit deviates (epoch 1, 12.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.2σ; odd/even depths differ by 3.1σ (838 and 352 ppm): an eclipsing binary at 186.2748 d?) |
| 71.82415 d | 514.2 | 1.19 | 8.37 | 12 | threshold (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 1, 12.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.0σ; odd/even depths differ by 3.8σ (755 and 290 ppm): an eclipsing binary at 143.6483 d?) |
| 73.53694 d | 419.8 | 1.3 | 7.515 | 13 | alias (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 1, 13.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.6σ; odd/even depths differ by 6.6σ (971 and 172 ppm): an eclipsing binary at 147.0739 d?) |
| 57.31568 d | 277.4 | 1.6 | 7.059 | 21 | candidate (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 1, 13.8σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

