# Kepler-1680

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 169079027 | 8 | 30 min, 10 min, 2 min | 67,892 | 2458683 to 2460559 |
| Kepler | kplr004857213 | 17 | 29 min | 64,797 | 2454965 to 2456424 |

## Kepler-1680 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 23 | not recovered (fold SNR 3.26) | — | — | — | — | — | — | — | not run |
| Kepler | 155 | folded (SNR 24.6) | — | 0.01447 +0.00081 −0.00075 | 88.28 +0.21 −0.19 | 0.711 +0.046 −0.072 | 23.63 +1.07 −1.00 | 2.050 +0.152 −0.089 | 209 +24 −21 | ok, 50 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.26; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 166 transits folded at one period: T0 2455693.59834 ± 0.00175, P 8.7742654 ± 0.0000364 d, 194 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1680 b folded, Kepler](figures/Kepler-1680_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1680 b subtracted; 67,585 points over 1875.84 d, white noise 8292 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 13.8. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 81.7019 d | 114100 | 0.734 | 26.53 | 1 | threshold (1 transit with data) |
| 74.76808 d | 87640 | 0.678 | 26.27 | 2 | threshold (odd/even depths differ by 23.9σ (5506 and 160735 ppm): an eclipsing binary at 149.5362 d?) |
| 93.57989 d | 76460 | 0.677 | 25.28 | 2 | threshold (one transit deviates (epoch 8, 4.4σ; another planet's transit or a gap's edge?)) |
| 62.38659 d | 76460 | 0.677 | 25.28 | 2 | threshold (one transit deviates (epoch 12, 4.4σ; another planet's transit or a gap's edge?)) |
| 13.31609 d | 10200 | 0.762 | 12.76 | 12 | threshold |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1680 b subtracted; 64,529 points over 1459.45 d, white noise 172.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.41. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 57.2686 d | 166.1 | 1.79 | 7.874 | 24 | threshold (single event: one transit carries 72% of the SNR²; one transit deviates (epoch 18, 9.8σ; another planet's transit or a gap's edge?)) |
| 57.84723 d | 158.9 | 1.89 | 7.723 | 23 | threshold (single event: one transit carries 68% of the SNR²; one transit deviates (epoch 18, 9.9σ; another planet's transit or a gap's edge?)) |
| 69.95339 d | 124.6 | 3.68 | 7.287 | 18 | threshold (single event: one transit carries 67% of the SNR²; one transit deviates (epoch 1, 9.0σ; another planet's transit or a gap's edge?)) |
| 41.98155 d | 116.6 | 2.26 | 7.035 | 30 | candidate (single event: one transit carries 67% of the SNR²; one transit deviates (epoch 25, 9.9σ; another planet's transit or a gap's edge?)) |
| 8.698532 d | 80.06 | 0.78 | 6.37 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

