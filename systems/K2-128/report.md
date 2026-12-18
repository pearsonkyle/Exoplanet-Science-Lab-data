# K2-128

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 677945 | 1 | 2 min | 11,348 | 2460775 to 2460799 |
| K2 | ktwo212686205 | 2 | 29 min, 59 s | 99,865 | 2457217 to 2458247 |

## K2-128 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | not recovered (fold SNR 1.95) | — | — | — | — | — | — | — | not run |
| K2 | 26 | folded (SNR 9.6) | — | 0.01553 +0.00122 −0.00119 | 88.16 +0.64 −0.37 | 0.579 +0.102 −0.200 | 18.02 +0.90 −0.83 | 2.011 +0.218 −0.185 | 241 +39 −36 | ok, 26 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 1.95; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 26 transits folded at one period: T0 2457732.26950 ± 0.00141, P 5.6757803 ± 0.0000269 d, 290 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (23 velocities: Gaia RVS, 23): the amplitude is not measured: K < 1407 m/s, mass < 9.348 M Jup (95%), e held.

![K2-128 b folded, K2](figures/K2-128_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-128 b subtracted; 11,271 points over 23.7109 d, white noise 2495 ppm; periods 0.5 to 10.52 d; the periodogram's noise floor is SNR 3.46. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.473101 d | 1219 | 2.23 | 6.18 | 5 | candidate (single event: one transit carries 75% of the SNR²; one transit deviates (epoch 3, 4.4σ; another planet's transit or a gap's edge?)) |
| 4.341965 d | 1098 | 2.13 | 5.568 | 5 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 3, 4.7σ; another planet's transit or a gap's edge?)) |
| 1.785857 d | 1058 | 1.13 | 5.497 | 9 | candidate (single event: one transit carries 65% of the SNR²) |
| 1.34136 d | 626.3 | 2.33 | 5.343 | 13 | candidate (single event: one transit carries 69% of the SNR²; one transit deviates (epoch 10, 5.8σ; another planet's transit or a gap's edge?)) |
| 3.131502 d | 884.2 | 2.52 | 5.299 | 6 | candidate (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 4, 5.2σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-128 b subtracted; 99,485 points over 1029.09 d, white noise 231.5 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 5.37. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 85.97742 d | 1167 | 3.11 | 13.15 | 2 | alias (single event: one transit carries 56% of the SNR²; secondary eclipse at phase 0.990, 65% of the transit's depth (SNR 8.6): a companion that bright is a star (eclipsing binary)) |
| 94.57562 d | 1163 | 3.11 | 13.12 | 2 | candidate (single event: one transit carries 56% of the SNR²; secondary eclipse at phase 0.991, 66% of the transit's depth (SNR 8.7): a companion that bright is a star (eclipsing binary)) |
| 78.81302 d | 1163 | 3.11 | 13.12 | 2 | alias (single event: one transit carries 56% of the SNR²) |
| 22.09464 d | 688.3 | 1.69 | 10 | 4 | candidate (single event: one transit carries 58% of the SNR²; inconsistent depths: χ²/dof 16.3; odd/even depths differ by 4.5σ) |
| 10.62639 d | 388.9 | 1.9 | 9.62 | 12 | alias (inconsistent depths: χ²/dof 16.0) |

![Periodogram, K2](figures/residual_k2.svg)

