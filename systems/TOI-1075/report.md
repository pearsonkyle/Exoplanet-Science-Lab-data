# TOI-1075

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 351601843 | 8 | 2 min | 118,091 | 2458654 to 2461205 |

## TOI-1075 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 276 | folded (SNR 32.8) | — | 0.02808 +0.00054 −0.00051 | 86.40 +2.14 −1.81 | 0.280 +0.122 −0.164 | 4.44 +0.14 −0.19 | 1.039 +0.014 −0.013 | 789 +31 −28 | ok, not converged, 276 windows |

TESS: too shallow to time transit by transit; all 328 transits folded at one period: T0 2459929.03610 ± 0.000906, P 0.6047359 ± 7.44e-7 d, 834 ppm in the fold.

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (98 velocities: Gaia RVS, 98): the sets are too coarse for this planet: K < 405.5 m/s, mass < 1.199 M Jup (95%), e held. The catalogue: K 10.95 m/s, 0.0313062 M Jup, e 0.

![TOI-1075 b folded, TESS](figures/TOI-1075_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1075 b subtracted; 117,531 points over 2550.57 d, white noise 1926 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.98. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 91.44444 d | 2142 | 2.69 | 12.46 | 2 | untested (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 0, -4.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.4σ; odd/even depths differ by 6.4σ (3110 and 881 ppm): an eclipsing binary at 182.8889 d?) |
| 70.54285 d | 2141 | 2.69 | 12.46 | 2 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 0, -4.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.4σ; odd/even depths differ by 6.4σ (3110 and 881 ppm): an eclipsing binary at 141.0857 d?) |
| 57.4186 d | 2140 | 2.69 | 12.45 | 2 | alias (single event: one transit carries 94% of the SNR²; one transit deviates (epoch 0, -4.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 6.4σ; odd/even depths differ by 6.4σ (3110 and 881 ppm): an eclipsing binary at 114.8372 d?) |
| 94.60721 d | 1985 | 2.69 | 11.98 | 2 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 4, -5.2σ; another planet's transit or a gap's edge?)) |
| 80.05225 d | 1983 | 2.69 | 11.97 | 2 | alias (single event: one transit carries 95% of the SNR²; one transit deviates (epoch 4, -5.2σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

