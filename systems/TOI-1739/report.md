# TOI-1739

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 159418353 | 18 | 2 min, 10 min | 282,507 | 2458683 to 2460663 |

## TOI-1739 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 54 | folded (SNR 17.9) | — | 0.02174 +0.00087 −0.00090 | 87.80 +0.16 −0.17 | 0.811 +0.024 −0.025 | 21.18 +1.02 −0.98 | 1.863 +0.049 −0.055 | 473 +39 −38 | ok, 54 windows |

TESS: too shallow to time transit by transit; all 69 transits folded at one period: T0 2459673.33706 ± 0.00162, P 8.3033465 ± 0.0000236 d, 476 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (37 velocities: Gaia RVS, 37): the sets are too coarse for this planet: K < 302.5 m/s, mass < 2.583 M Jup (95%), e held.

![TOI-1739 b folded, TESS](figures/TOI-1739_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1739 b subtracted; 281,395 points over 1979.44 d, white noise 922.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 32.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 80.48699 d | 11190 | 3.67 | 97.66 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 11, 165.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 47.5σ (11194 and 734 ppm): an eclipsing binary at 160.9740 d?) |
| 60.0144 d | 3247 | 4.74 | 60.52 | 6 | residue (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 15, 225.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 62.2σ; odd/even depths differ by 61.9σ (6681 and 43 ppm): an eclipsing binary at 120.0288 d?) |
| 67.27695 d | 4335 | 3.13 | 58.8 | 5 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 13, 186.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 194.3σ; odd/even depths differ by 204.4σ (58106 and 152 ppm): an eclipsing binary at 134.5539 d?) |
| 66.58141 d | 3504 | 2.84 | 52.47 | 6 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 13, 192.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 87.7σ; odd/even depths differ by 87.9σ (13811 and 169 ppm): an eclipsing binary at 133.1628 d?) |
| 49.36121 d | 3315 | 3.09 | 52.2 | 7 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 18, 191.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 41.2σ; odd/even depths differ by 41.2σ (221 and 5531 ppm): an eclipsing binary at 98.7224 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

