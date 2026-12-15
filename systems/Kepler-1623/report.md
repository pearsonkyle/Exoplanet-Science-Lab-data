# Kepler-1623

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr004473613 | 14 | 29 min | 51,813 | 2454965 to 2456424 |

## Kepler-1623 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 247 | folded (SNR 9.78) | — | 0.01192 +0.00423 −0.00298 | 86.49 +1.64 −0.92 | 0.764 +0.181 −0.358 | 12.47 +0.61 −0.59 | 1.777 +0.665 −0.778 | 142 +119 −62 | ok, 43 windows |

Kepler: too shallow to time transit by transit; all 269 transits folded at one period: T0 2455693.85900 ± 0.00214, P 4.3612606 ± 0.0000221 d, 138 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1623 b folded, Kepler](figures/Kepler-1623_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1623 b subtracted; 51,639 points over 1459.45 d, white noise 331.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.15. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 78.50142 d | 214.3 | 7.77 | 7.533 | 15 | threshold (inconsistent depths: χ²/dof 6.7) |
| 96.72315 d | 354.8 | 5.12 | 7.308 | 9 | candidate (single event: one transit carries 57% of the SNR²; one transit deviates (epoch 8, 5.3σ; another planet's transit or a gap's edge?)) |
| 73.14763 d | 187.5 | 7.59 | 7.078 | 17 | candidate (inconsistent depths: χ²/dof 4.4) |
| 30.51803 d | 134.1 | 6.62 | 6.641 | 35 | candidate (one transit deviates (epoch 10, 3.2σ; another planet's transit or a gap's edge?)) |
| 29.68458 d | 110.7 | 9.37 | 6.503 | 35 | candidate (inconsistent depths: χ²/dof 2.5) |

![Periodogram, Kepler](figures/residual_kepler.svg)

