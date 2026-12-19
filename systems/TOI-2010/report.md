# TOI-2010

Built 2026-12-19 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 26547036 | 13 | 2 min | 213,681 | 2458683 to 2460584 |

## TOI-2010 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | 3 | 0.573 | 0.10111 +0.00054 −0.00051 | 89.84 +0.06 −0.04 | 0.237 +0.062 −0.087 | 108.37 +1.73 −1.86 | 8.691 +0.030 −0.026 | 10222 +109 −104 | ok, 3 windows |

**All missions on one line:** 3 times over 5.0 yr; T0 2459705.143697 ± 0.000542, P 141.83421894 ± 1.1e-4 d; χ²ᵣ 6.091, scatter 0.7584 min (median error 0.573 min). No flag.

![O − C of TOI-2010 b](figures/TOI-2010_b_oc.svg)

**Transits and velocities in one fit** (16 velocities: Gaia RVS, 16): the sets are too coarse for this planet: K < 488.4 m/s, mass < 13.21 M Jup (95%), e held. The catalogue: K 47.8 m/s, 1.286 M Jup, e 0.212.

![TOI-2010 b folded, TESS](figures/TOI-2010_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-2010 b, TOI-2010.01 subtracted; 212,637 points over 1900.98 d, white noise 741.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.02. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.25318 d | 1655 | 3.49 | 23.46 | 2 | unstable (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, -13.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 18.0σ; odd/even depths differ by 18.0σ (2848 and 302 ppm): an eclipsing binary at 190.5064 d?) |
| 67.0298 d | 1642 | 3.49 | 23.37 | 4 | threshold (single event: one transit carries 99% of the SNR²; inconsistent depths: χ²/dof 116.9; odd/even depths differ by 18.6σ; odd/even depths differ by 18.7σ (2880 and 255 ppm): an eclipsing binary at 134.0596 d?) |
| 93.47464 d | 1240 | 3.82 | 21.26 | 3 | unstable (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 19, 16.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 15.6σ; odd/even depths differ by 15.9σ (2048 and 141 ppm): an eclipsing binary at 186.9493 d?) |
| 74.77456 d | 1226 | 4.12 | 21.12 | 3 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 24, 16.5σ; another planet's transit or a gap's edge?)) |
| 62.31874 d | 965 | 4.15 | 19.15 | 3 | threshold (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 29, 19.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 16.2σ; odd/even depths differ by 16.4σ (1722 and 52 ppm): an eclipsing binary at 124.6375 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

