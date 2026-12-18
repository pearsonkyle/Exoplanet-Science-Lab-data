# LHS 3844

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 410153553 | 11 | 2 min | 168,801 | 2458325 to 2461205 |

## LHS 3844 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 511 | folded (SNR 100) | — | 0.06353 +0.00066 −0.00058 | 88.50 +1.05 −1.24 | 0.185 +0.141 −0.129 | 7.06 +0.13 −0.24 | 0.526 +0.004 −0.004 | 4036 +84 −74 | ok, not converged, 511 windows |

TESS: too shallow to time transit by transit; all 586 transits folded at one period: T0 2459764.97393 ± 0.000455, P 0.4629297 ± 2.53e-7 d, 4500 ppm in the fold.

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (27 velocities: ESPRESSO19 SINGLEHR21 · DRS 3.3.10, 10; ESPRESSO19 SINGLEHR42 · DRS 3.3.10, 17; left out as too coarse for this planet: Gaia RVS, ESPRESSO18 SINGLEHR21 · DRS 3.3.10, ESPRESSO19 MULTIMR84 · DRS 3.3.10): K 8.20 +2.83 −2.51 m/s, mass 0.0084 +0.0027 −0.0025 M Jup (2.7 M⊕), e 0.246 +0.147 −0.185 (consistent with zero: under 0.462 at 95%). The catalogue: K 6.95 m/s, 0.00745685 M Jup, e 0.

![LHS 3844 b folded, TESS](figures/LHS_3844_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** LHS 3844 b subtracted; 167,940 points over 2879.19 d, white noise 3197 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.44. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 90.94584 d | 3846 | 2.74 | 11.63 | 2 | candidate (single event: one transit carries 85% of the SNR²; one transit deviates (epoch 28, -2.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.7σ; odd/even depths differ by 4.7σ (4944 and 2096 ppm): an eclipsing binary at 181.8917 d?) |
| 85.65337 d | 3161 | 2.5 | 10.27 | 2 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 33, 4.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.7σ; odd/even depths differ by 5.6σ (4981 and 1528 ppm): an eclipsing binary at 171.3067 d?) |
| 89.22226 d | 3161 | 2.5 | 10.27 | 2 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 31, 4.1σ; another planet's transit or a gap's edge?)) |
| 82.35901 d | 3161 | 2.5 | 10.27 | 2 | alias (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 34, 4.1σ; another planet's transit or a gap's edge?)) |
| 83.30486 d | 3951 | 1.93 | 10.18 | 2 | alias (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 0, -3.2σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

