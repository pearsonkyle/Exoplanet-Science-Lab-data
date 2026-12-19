# GJ 367

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 34068865 | 8 | 2 min, 3 min | 129,214 | 2458544 to 2461074 |

## GJ 367 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 588 | folded (SNR 32.5) | — | 0.01497 +0.00030 −0.00026 | 76.87 +1.30 −1.21 | 0.684 +0.037 −0.041 | 3.02 +0.12 −0.11 | 0.634 +0.011 −0.011 | 224 +9 −8 | ok, 586 windows |

TESS: too shallow to time transit by transit; all 658 transits folded at one period: T0 2459808.96988 ± 0.000559, P 0.3219226 ± 2.46e-7 d, 219 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (336 velocities: HARPS pre-2015, 19; HARPS post-2015, 261; HARPS15 · DRS 3.3.6 · DACE, 56; left out as too coarse for this planet: Gaia RVS): K 1.11 +0.23 −0.28 m/s, mass 0.0022 +0.0005 −0.0005 M Jup (0.7 M⊕), e 0.200 +0.110 −0.113 (consistent with zero: under 0.377 at 95%). The catalogue: K 0.78 m/s, 0.00158261 M Jup, e 0. Also fitted as velocity signals: GJ 367 d (K 2.3 m/s), GJ 367 c (K 2.0 m/s).

![GJ 367 b folded, TESS](figures/GJ_367_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** GJ 367 b subtracted; 128,689 points over 2529.85 d, white noise 449.5 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.58. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 97.12232 d | 1294 | 2.66 | 25.18 | 3 | threshold (single event: one transit carries 69% of the SNR²; inconsistent depths: χ²/dof 83.3; odd/even depths differ by 10.6σ; odd/even depths differ by 10.9σ (2060 and 890 ppm): an eclipsing binary at 194.2446 d?) |
| 88.26625 d | 1660 | 3.14 | 24.82 | 2 | alias (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 8, -6.1σ; another planet's transit or a gap's edge?)) |
| 70.61325 d | 1661 | 3.14 | 24.8 | 2 | threshold (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 10, -6.4σ; another planet's transit or a gap's edge?)) |
| 78.45804 d | 1674 | 2.89 | 24.41 | 2 | alias (single event: one transit carries 92% of the SNR²; one transit deviates (epoch 9, -6.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 7.7σ; odd/even depths differ by 12.2σ (711 and 2029 ppm): an eclipsing binary at 156.9161 d?; odd/even transits offset by 99.1 min (12.2σ): an eccentric eclipsing binary at 156.9161 d?) |
| 76.67553 d | 1007 | 2.67 | 22.5 | 3 | alias (single event: one transit carries 69% of the SNR²; inconsistent depths: χ²/dof 148.6) |

![Periodogram, TESS](figures/residual_tess.svg)

