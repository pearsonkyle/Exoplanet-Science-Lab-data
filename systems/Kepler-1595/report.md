# Kepler-1595

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 279915521 | 2 | 2 min | 29,570 | 2460480 to 2460533 |
| Kepler | kplr007427764 | 17 | 29 min | 64,792 | 2454965 to 2456424 |

## Kepler-1595 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 10 | not recovered (fold SNR 2.95) | — | — | — | — | — | — | — | not run |
| Kepler | 287 | folded (SNR 11.5) | — | 0.01223 +0.00064 −0.00058 | 89.29 +0.50 −0.71 | 0.171 +0.165 −0.121 | 13.63 +0.54 −0.51 | 2.531 +0.094 −0.121 | 150 +16 −14 | ok, 188 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.95; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 318 transits folded at one period: T0 2455695.47454 ± 0.00189, P 4.5638326 ± 0.0000205 d, 162 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1595 b folded, Kepler](figures/Kepler-1595_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1595 b subtracted; 29,371 points over 53.2488 d, white noise 30580 ppm; periods 0.5 to 26.624 d; the periodogram's noise floor is SNR 3.25. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.438842 d | 23020 | 0.51 | 6.747 | 7 | alias (single event: one transit carries 61% of the SNR²; one transit deviates (epoch 3, 4.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.7σ; odd/even depths differ by 4.6σ (41305 and 9468 ppm): an eclipsing binary at 12.8777 d?) |
| 3.675109 d | 14590 | 0.646 | 6.22 | 11 | candidate (single event: one transit carries 59% of the SNR²; one transit deviates (epoch 6, 4.5σ; another planet's transit or a gap's edge?)) |
| 0.7004101 d | 6657 | 0.543 | 5.87 | 59 | candidate |
| 4.812935 d | 15020 | 0.706 | 5.848 | 9 | unstable (single event: one transit carries 64% of the SNR²; one transit deviates (epoch 5, 4.8σ; another planet's transit or a gap's edge?)) |
| 1.192319 d | 7092 | 0.695 | 5.439 | 35 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1595 b subtracted; 64,564 points over 1459.45 d, white noise 434.6 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.36. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 73.04714 d | 226.4 | 6.44 | 6.931 | 17 | alias (single event: one transit carries 51% of the SNR²; inconsistent depths: χ²/dof 6.8) |
| 50.20591 d | 169.2 | 6.7 | 6.672 | 28 | candidate (inconsistent depths: χ²/dof 3.1) |
| 4.982264 d | 77.49 | 2.59 | 5.676 | 266 | candidate (inconsistent depths: χ²/dof 1.4) |
| 3.673314 d | 98.06 | 1.19 | 5.604 | 140 | candidate |
| 2.868337 d | 93.29 | 0.862 | 5.179 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

