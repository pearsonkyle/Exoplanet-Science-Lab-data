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

**TESS:** NGTS-14 A b subtracted; 55,588 points over 2934.96 d, white noise 4359 ppm; periods 0.5 to 87.521 d; the periodogram's noise floor is SNR 84. Listed: 62.71546 d (381000 ppm, SNR 321.8, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 74.07615 d | 656400 | 1.47 | 353.4 | 1 | alias (1 transit with data) |
| 82.30604 d | 708500 | 1.13 | 336.7 | 1 | untested (1 transit with data; odd/even depths differ by 279.4σ (15555 and 642983 ppm): an eclipsing binary at 164.6121 d?) |
| 62.71546 d | 381000 | 1.77 | 321.8 | 2 | threshold (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 46, -151.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 171.7σ; odd/even depths differ by 310.7σ (498432 and 2923 ppm): an eclipsing binary at 125.4309 d?) |
| 52.93786 d | 265900 | 1.66 | 268.9 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 54, -176.4σ; another planet's transit or a gap's edge?)) |
| 38.99055 d | 567100 | 2.48 | 265.8 | 1 | threshold (1 transit with data; odd/even depths differ by 250.0σ (435607 and 3916 ppm): an eclipsing binary at 77.9811 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

