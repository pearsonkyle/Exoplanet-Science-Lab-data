# Kepler-828

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158386765 | 2 | 2 min | 30,048 | 2460480 to 2460533 |
| Kepler | kplr006934291 | 22 | 29 min, 59 s | 456,844 | 2454965 to 2456424 |

## Kepler-828 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 73 | not recovered (fold SNR 2.66) | — | — | — | — | — | — | — | not run |
| Kepler | 2222 | folded (SNR 49.5) | — | 0.01632 +0.00064 −0.00068 | 87.18 +1.93 −2.53 | 0.186 +0.160 −0.126 | 3.78 +0.11 −0.12 | 1.152 +0.041 −0.043 | 266 +21 −22 | ok, 165 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.66; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 2386 transits folded at one period: T0 2455694.48748 ± 0.000918, P 0.5678564 ± 0.00000124 d, 280 ppm in the fold.

Kepler fit: 165 of 494 windows fitted (one in 3), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-828 b folded, Kepler](figures/Kepler-828_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-828 b subtracted; 29,857 points over 53.2488 d, white noise 20850 ppm; periods 0.5 to 26.624 d; the periodogram's noise floor is SNR 3.17. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.035255 d | 11820 | 0.172 | 6.918 | 40 | alias |
| 0.5176201 d | 6029 | 0.26 | 6.139 | 80 | alias (odd/even depths differ by 3.6σ; odd/even depths differ by 3.5σ (2783 and 9627 ppm): an eclipsing binary at 1.0352 d?) |
| 0.8363337 d | 6011 | 0.354 | 5.543 | 48 | candidate |
| 8.316636 d | 11390 | 0.76 | 5.543 | 6 | candidate |
| 1.672721 d | 6352 | 0.527 | 5.147 | 25 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-828 b subtracted; 455,852 points over 1459.45 d, white noise 328 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.32. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 81.48604 d | 220.2 | 4.34 | 6.937 | 16 | candidate (one transit deviates (epoch 6, 3.3σ; another planet's transit or a gap's edge?)) |
| 19.84346 d | 215.9 | 1.1 | 6.727 | 24 | candidate |
| 12.17486 d | 97.07 | 2.7 | 5.975 | 103 | alias (one transit deviates (epoch 9, 4.3σ; another planet's transit or a gap's edge?)) |
| 2.723737 d | 55.58 | 1.52 | 5.453 | 461 | alias |
| 0.775631 d | 40.38 | 0.754 | 5.258 | 361 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

