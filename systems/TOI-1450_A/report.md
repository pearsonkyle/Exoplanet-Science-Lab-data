# TOI-1450 A

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 377293776 | 40 | 2 min, 30 min | 608,652 | 2458683 to 2460663 |

## TOI-1450 A b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 431 | folded (SNR 34.9) | — | 0.02349 +0.00060 −0.00055 | 85.47 +0.32 −0.32 | 0.787 +0.023 −0.026 | 9.98 +0.45 −0.41 | 1.026 +0.025 −0.023 | 552 +29 −26 | ok, not converged, 215 windows |

TESS: too shallow to time transit by transit; all 521 transits folded at one period: T0 2459672.55914 ± 0.000858, P 2.0439281 ± 0.00000307 d, 420 ppm in the fold.

TESS fit: 215 of 429 windows fitted (one in 2), to keep the fit under 60000 points.

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (34 velocities: Gaia RVS, 34): the sets are too coarse for this planet: K < 488.6 m/s, mass < 1.886 M Jup (95%), e held. The catalogue: K 1.05 m/s, 0.00395811 M Jup.

![TOI-1450 A b folded, TESS](figures/TOI-1450_A_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1450 A b subtracted; 605,764 points over 1979.43 d, white noise 1108 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 62.5. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 90.5822 d | 15840 | 2.97 | 251.9 | 5 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 1, 585.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 216.7σ; odd/even depths differ by 216.9σ (27407 and -82 ppm): an eclipsing binary at 181.1644 d?) |
| 84.26062 d | 13000 | 3.02 | 230.7 | 7 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 1, 602.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 158.3σ; odd/even depths differ by 172.3σ (19221 and 227 ppm): an eclipsing binary at 168.5212 d?) |
| 97.60724 d | 9949 | 3.04 | 201.2 | 9 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 1, 619.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 163.5σ; odd/even depths differ by 163.6σ (16557 and 34 ppm): an eclipsing binary at 195.2145 d?) |
| 77.0846 d | 7796 | 2.93 | 177.8 | 10 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 1, 631.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 148.7σ; odd/even depths differ by 148.4σ (13294 and 74 ppm): an eclipsing binary at 154.1692 d?) |
| 69.28666 d | 7536 | 2.83 | 171.6 | 11 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 1, 634.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 136.8σ; odd/even depths differ by 137.2σ (12419 and 74 ppm): an eclipsing binary at 138.5733 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

