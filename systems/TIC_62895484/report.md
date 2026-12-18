# TIC 62895484

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 62895484 | 4 | 10 min, 3 min | 19,414 | 2459500 to 2460286 |

## TIC 62895484 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 32 | folded (SNR 14.8) | — | 0.03591 +0.00123 −0.00128 | 89.05 +0.68 −0.95 | 0.156 +0.147 −0.110 | 9.34 +0.33 −0.36 | 2.367 +0.077 −0.075 | 1290 +89 −90 | ok, 31 windows |

TESS: too shallow to time transit by transit; all 38 transits folded at one period: T0 2459893.14568 ± 0.00205, P 2.8399011 ± 0.0000257 d, 1340 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (25 velocities: Gaia RVS, 25): the sets are too coarse for this planet: K < 4259 m/s, mass < 28.74 M Jup (95%), e held.

![TIC 62895484 b folded, TESS](figures/TIC_62895484_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TIC 62895484 b subtracted; 19,291 points over 785.111 d, white noise 1520 ppm; periods 0.5 to 60.663 d; the periodogram's noise floor is SNR 39. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 42.34901 d | 84200 | 0.505 | 94.18 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 18, 101.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 125.4σ; odd/even depths differ by 128.4σ (2038 and 244613 ppm): an eclipsing binary at 84.6980 d?) |
| 55.37948 d | 84190 | 0.505 | 94.17 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 13, 101.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 125.4σ; odd/even depths differ by 128.3σ (244505 and 2039 ppm): an eclipsing binary at 110.7590 d?) |
| 59.99502 d | 83550 | 0.505 | 93.44 | 2 | alias (single event: one transit carries 100% of the SNR²; one transit deviates (epoch 12, 101.6σ; another planet's transit or a gap's edge?)) |
| 52.80187 d | 81050 | 0.465 | 91.14 | 1 | alias (1 transit with data) |
| 46.20164 d | 81050 | 0.465 | 91.14 | 1 | alias (1 transit with data) |

![Periodogram, TESS](figures/residual_tess.svg)

