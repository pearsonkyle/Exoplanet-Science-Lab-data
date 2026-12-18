# TIC 117642575

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 117642575 | 4 | 30 min, 2 min, 3 min | 35,778 | 2458354 to 2460933 |

## TIC 117642575 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 18 | folded (SNR 10.6) | — | 0.01908 +0.00086 −0.00094 | 89.04 +0.69 −0.80 | 0.182 +0.151 −0.131 | 10.99 +0.51 −0.49 | 3.417 +0.162 −0.157 | 364 +33 −35 | ok, 18 windows |

TESS: too shallow to time transit by transit; all 24 transits folded at one period: T0 2459644.61778 ± 0.00355, P 4.9446740 ± 0.0000236 d, 344 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (36 velocities: Gaia RVS, 36): the sets are too coarse for this planet: K < 685.2 m/s, mass < 5.741 M Jup (95%), e held.

![TIC 117642575 b folded, TESS](figures/TIC_117642575_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TIC 117642575 b subtracted; 35,591 points over 2579.27 d, white noise 937.2 ppm; periods 0.5 to 62.718 d; the periodogram's noise floor is SNR 1290. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 18.81609 d | 17090 | 4.42 | 212.2 | 2 | candidate (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 136, -86.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 122.2σ; odd/even depths differ by 121.2σ (26985 and 7453 ppm): an eclipsing binary at 37.6322 d?; odd/even transits offset by -21.8 min (19.4σ): an eccentric eclipsing binary at 37.6322 d?) |
| 1.062517 d | 1631 | 0.929 | 56.51 | 64 | candidate (single event: one transit carries 71% of the SNR²; inconsistent depths: χ²/dof 1862.1; odd/even depths differ by 63.8σ; odd/even depths differ by 57.3σ (3269 and 47 ppm): an eclipsing binary at 2.1250 d?) |
| 1.091072 d | 616.9 | 5.29 | 52 | 88 | candidate (single event: one transit carries 52% of the SNR²; inconsistent depths: χ²/dof 1073.3; odd/even depths differ by 51.4σ; odd/even depths differ by 51.3σ (23 and 1239 ppm): an eclipsing binary at 2.1821 d?) |
| 0.9126323 d | 1098 | 1.37 | 51.17 | 93 | candidate (single event: one transit carries 75% of the SNR²; inconsistent depths: χ²/dof 1388.4; odd/even depths differ by 56.4σ; odd/even depths differ by 52.5σ (-6 and 2248 ppm): an eclipsing binary at 1.8253 d?) |
| 0.9341917 d | 556 | 5.05 | 49.54 | 104 | alias (single event: one transit carries 52% of the SNR²; inconsistent depths: χ²/dof 887.9; odd/even depths differ by 48.7σ; odd/even depths differ by 47.4σ (1102 and 29 ppm): an eclipsing binary at 1.8684 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

