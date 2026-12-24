# NGTS-14 A

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 197643976 | 6 | 30 min, 10 min, 3 min, 2 min | 56,067 | 2458325 to 2461260 |

## NGTS-14 A b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 39 | folded (SNR 23.2) | — | 0.05299 +0.00138 −0.00149 | 87.19 +0.52 −0.40 | 0.529 +0.057 −0.083 | 10.78 +0.45 −0.37 | 2.285 +0.055 −0.049 | 2808 +148 −155 | ok, 37 windows |

TESS: too shallow to time transit by transit; all 48 transits folded at one period: T0 2459793.70070 ± 0.00194, P 3.5357112 ± 0.00000811 d, 2710 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (38 velocities: Gaia RVS, 24; HARPS15 · DRS 3.3.6, 14): the sets are too coarse for this planet: K < 1132 m/s, mass < 8.161 M Jup (95%), e held. The catalogue: K 13.2 m/s, 0.092 M Jup, e 0.

![NGTS-14 A b folded, TESS](figures/NGTS-14_A_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** NGTS-14 A b subtracted; 55,594 points over 2934.96 d, white noise 4360 ppm; periods 0.5 to 87.521 d; the periodogram's noise floor is SNR 95.7. Listed: 62.71548 d (380500 ppm, SNR 340.1, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 74.07632 d | 617900 | 1.73 | 364.9 | 1 | alias (1 transit with data) |
| 82.30658 d | 635800 | 1.03 | 359 | 1 | untested (1 transit with data; odd/even depths differ by 287.2σ (15342 and 614141 ppm): an eclipsing binary at 164.6132 d?) |
| 62.71548 d | 380500 | 1.77 | 340.1 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 46, -149.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 166.0σ; odd/even depths differ by 312.0σ (469408 and 2932 ppm): an eclipsing binary at 125.4310 d?) |
| 52.93786 d | 275900 | 1.66 | 291.7 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 54, -181.7σ; another planet's transit or a gap's edge?)) |
| 66.1724 d | 277200 | 1.54 | 284.4 | 3 | alias (single event: one transit carries 100% of the SNR²; inconsistent depths: χ²/dof 29063.0; odd/even depths differ by 41.5σ; odd/even depths differ by 150.8σ (283191 and 3848 ppm): an eclipsing binary at 132.3448 d?) |

![Periodogram, TESS](figures/residual_tess.svg)
