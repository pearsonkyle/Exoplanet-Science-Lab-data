# Kepler-1637

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 48131596 | 12 | 30 min, 10 min, 3 min, 2 min | 94,835 | 2458683 to 2460559 |
| Kepler | kplr010777591 | 18 | 29 min | 65,261 | 2454954 to 2456424 |

## Kepler-1637 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 46 | not recovered (fold SNR 3.51) | — | — | — | — | — | — | — | not run |
| Kepler | 221 | folded (SNR 12) | — | 0.00653 +0.00025 −0.00026 | 89.31 +0.48 −0.69 | 0.111 +0.107 −0.077 | 9.02 +0.42 −0.30 | 5.169 +0.156 −0.250 | 43 +3 −3 | ok, 219 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.51; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 240 transits folded at one period: T0 2455687.74140 ± 0.00474, P 6.1097427 ± 0.0000683 d, 38.4 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1637 b folded, Kepler](figures/Kepler-1637_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1637 b subtracted; 94,349 points over 1875.84 d, white noise 4153 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.45. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 95.14144 d | 11700 | 2.21 | 11.49 | 2 | alias (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 17, 3.1σ; another planet's transit or a gap's edge?)) |
| 53.60109 d | 6257 | 1.72 | 9.678 | 4 | alias (single event: one transit carries 62% of the SNR²; one transit deviates (epoch 30, 5.8σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.2σ; odd/even depths differ by 3.3σ (1904 and 7245 ppm): an eclipsing binary at 107.2022 d?) |
| 78.98298 d | 3061 | 6.05 | 8.163 | 3 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 20, 7.8σ; another planet's transit or a gap's edge?)) |
| 86.19214 d | 4282 | 3.97 | 7.887 | 4 | candidate (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 19, 7.5σ; another planet's transit or a gap's edge?)) |
| 14.05499 d | 2155 | 1.21 | 6.563 | 17 | alias (single event: one transit carries 56% of the SNR²; inconsistent depths: χ²/dof 5.8) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1637 b subtracted; 65,054 points over 1470.42 d, white noise 139.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 17.73303 d | 63.81 | 1.74 | 6.667 | 76 | candidate |
| 3.825467 d | 42.52 | 0.751 | 6.24 | 0 |  (0 transits with data) |
| 1.912744 d | 30.7 | 0.702 | 6.144 | 0 |  (0 transits with data) |
| 6.593927 d | 41.8 | 1.13 | 5.671 | 57 | candidate |
| 2.364321 d | 27.5 | 0.819 | 5.389 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

