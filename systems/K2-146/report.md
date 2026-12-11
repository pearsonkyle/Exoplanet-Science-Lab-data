# K2-146

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| K2 | ktwo211924657 | 3 | 29 min, 59 s | 190,178 | 2457140 to 2458302 |

## K2-146 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| K2 | 76 | part by part | — | 0.02799 +0.00001 −0.00003 | 89.87 +0.09 −0.11 | 0.036 +0.029 −0.023 | 15.19 +0.29 −0.26 | 1.370 +0.024 −0.026 | 783 +1 −2 | ok, not converged, 49 windows |

K2: too shallow to time transit by transit; each part searched for its local period and phase: T0 2457176.36751 ± null, P 2.6505428 ± 0.000278 d, 238 ppm in the fold.

K2 fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

K2 fit: rprs sits at the edge of its prior.

**Timing:** no transit could be timed one by one.

![K2-146 b folded, K2](figures/K2-146_b_k2_fold.svg)

## K2-146 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| K2 | 47 | folded (SNR 11.2) | — | 0.03788 +0.00292 −0.00261 | 87.67 +0.12 −0.10 | 0.899 +0.022 −0.036 | 22.02 +0.74 −0.69 | 0.714 +0.075 −0.046 | 1435 +230 −191 | ok, 33 windows |

K2: too shallow to time transit by transit; all 53 transits folded at one period: T0 2457720.50870 ± 0.00134, P 3.9664249 ± 0.0000158 d, 518 ppm in the fold.

**Timing:** no transit could be timed one by one.

![K2-146 c folded, K2](figures/K2-146_c_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**K2:** K2-146 b, K2-146 c subtracted; 189,551 points over 1162.73 d, white noise 1829 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.22. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 75.36994 d | 5302 | 1.44 | 26.66 | 2 | candidate (single event: one transit carries 53% of the SNR²; odd/even transits offset by 5.8 min (3.4σ): an eccentric eclipsing binary at 150.7399 d?; secondary eclipse at phase 0.720, 51% of the transit's depth (SNR 12.5): a companion that bright is a star (eclipsing binary)) |
| 51.35897 d | 3909 | 1.77 | 26.29 | 4 | candidate (inconsistent depths: χ²/dof 41.6; odd/even depths differ by 10.3σ; odd/even depths differ by 9.1σ (2438 and 5241 ppm): an eclipsing binary at 102.7179 d?; odd/even transits offset by -13.4 min (3.2σ): an eccentric eclipsing binary at 102.7179 d?) |
| 71.75234 d | 5166 | 1.26 | 24.75 | 3 | candidate (single event: one transit carries 56% of the SNR²; one transit deviates (epoch 0, -8.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.8σ; odd/even depths differ by 7.5σ (8255 and 4501 ppm): an eclipsing binary at 143.5047 d?; odd/even transits offset by -10.7 min (7.6σ): an eccentric eclipsing binary at 143.5047 d?) |
| 73.58517 d | 4458 | 1.32 | 24.41 | 2 | threshold (single event: one transit carries 52% of the SNR²; odd/even depths differ by 5.0σ (5620 and 3755 ppm): an eclipsing binary at 147.1703 d?; odd/even transits offset by -5.2 min (3.3σ): an eccentric eclipsing binary at 147.1703 d?; secondary eclipse at phase 0.024, 99% of the transit's depth (SNR 20.2): a companion that bright is a star (eclipsing binary)) |
| 47.66887 d | 1578 | 6.18 | 21.77 | 4 | residue (single event: one transit carries 61% of the SNR²; inconsistent depths: χ²/dof 63.6; odd/even transits offset by 30.1 min (3.8σ): an eccentric eclipsing binary at 95.3377 d?) |

![Periodogram, K2](figures/residual_k2.svg)

