# TOI-132

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 89020549 | 6 | 2 min | 90,119 | 2458325 to 2461260 |

## TOI-132 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 63 | folded (SNR 39.1) | — | 0.03496 +0.00065 −0.00065 | 87.98 +1.22 −1.03 | 0.271 +0.122 −0.161 | 7.67 +0.24 −0.29 | 2.101 +0.026 −0.025 | 1222 +46 −45 | ok, 63 windows |

TESS: too shallow to time transit by transit; all 75 transits folded at one period: T0 2459793.13652 ± 0.00181, P 2.1096875 ± 0.0000045 d, 1240 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (58 velocities: HARPS post-2015, 20; ESPRESSO19 SINGLEHR21 · DRS 3.3.10, 38; left out as too coarse for this planet: Gaia RVS): K 12.04 +1.11 −1.01 m/s, mass 0.0746 +0.0077 −0.0070 M Jup (23.7 M⊕), e 0.044 +0.048 −0.030 (consistent with zero: under 0.126 at 95%). The catalogue: K 11.38 m/s, 0.07047793 M Jup, e 0.059.

![TOI-132 b folded, TESS](figures/TOI-132_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-132 b subtracted; 89,516 points over 2935.01 d, white noise 1544 ppm; periods 0.5 to 87.521 d; the periodogram's noise floor is SNR 10.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 72.77811 d | 7383 | 5.6 | 31.07 | 2 | untested (single event: one transit carries 99% of the SNR²) |
| 51.98437 d | 7383 | 5.6 | 31.07 | 2 | alias (single event: one transit carries 99% of the SNR²) |
| 36.38901 d | 6935 | 5.58 | 31.02 | 2 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 50, -4.0σ; another planet's transit or a gap's edge?)) |
| 45.48723 d | 6288 | 1.56 | 26.62 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 63, -12.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 14.0σ; odd/even depths differ by 12.8σ (-86 and 7994 ppm): an eclipsing binary at 90.9745 d?) |
| 77.97403 d | 3621 | 2.23 | 23.96 | 2 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 33, 13.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 18.8σ; odd/even depths differ by 19.1σ (6622 and 810 ppm): an eclipsing binary at 155.9481 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

