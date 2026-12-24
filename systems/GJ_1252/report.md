# GJ 1252

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 370133522 | 8 | 2 min | 124,709 | 2458654 to 2461233 |

## GJ 1252 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 341 | folded (SNR 49.1) | — | 0.02791 +0.00039 −0.00041 | 85.62 +1.21 −0.98 | 0.387 +0.072 −0.098 | 5.09 +0.18 −0.17 | 0.748 +0.007 −0.007 | 779 +22 −23 | ok, 339 windows |

TESS: too shallow to time transit by transit; all 393 transits folded at one period: T0 2459943.49096 ± 0.000657, P 0.5182419 ± 4.57e-7 d, 832 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (55 velocities: HARPS pre-2015, 5; HARPS post-2015, 50; left out as too coarse for this planet: Gaia RVS, ESPRESSO19 SINGLEHR21 · DRS 3.3.10): K 2.90 +0.93 −0.90 m/s, mass 0.0060 +0.0018 −0.0018 M Jup (1.9 M⊕), e 0.122 +0.195 −0.087 (consistent with zero: under 0.466 at 95%). The catalogue: K 2.36 m/s, 0.00484538 M Jup, e 0.

![GJ 1252 b folded, TESS](figures/GJ_1252_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** GJ 1252 b subtracted; 124,154 points over 2578.87 d, white noise 1186 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.98. Listed: 65.68865 d (1547 ppm, SNR 9.998, 3 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 68.11536 d | 1727 | 1.64 | 10.94 | 2 | candidate (single event: one transit carries 84% of the SNR²; one transit deviates (epoch 36, 4.0σ; another planet's transit or a gap's edge?)) |
| 67.15064 d | 1781 | 1.07 | 10.43 | 2 | candidate (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 5, -3.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.2σ; odd/even depths differ by 5.3σ (882 and 2705 ppm): an eclipsing binary at 134.3013 d?) |
| 80.06422 d | 1781 | 1.07 | 10.43 | 2 | candidate (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 4, -3.7σ; another planet's transit or a gap's edge?)) |
| 93.8817 d | 1703 | 1.17 | 10.25 | 2 | candidate (single event: one transit carries 91% of the SNR²; one transit deviates (epoch 26, 4.1σ; another planet's transit or a gap's edge?)) |
| 65.68865 d | 1547 | 0.988 | 9.998 | 3 | candidate (single event: one transit carries 82% of the SNR²; inconsistent depths: χ²/dof 24.9) |

![Periodogram, TESS](figures/residual_tess.svg)
