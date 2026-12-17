# Kepler-626

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 121734202 | 9 | 30 min, 10 min, 2 min | 86,460 | 2458683 to 2460533 |
| Kepler | kplr004644604 | 16 | 29 min, 59 s | 86,458 | 2454965 to 2456424 |

## Kepler-626 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 17 | not recovered (fold SNR 3.77) | — | — | — | — | — | — | — | not run |
| Kepler | 86 | folded (SNR 47.1) | — | 0.02116 +0.00041 −0.00040 | 88.32 +0.11 −0.12 | 0.758 +0.023 −0.024 | 25.76 +1.02 −1.01 | 2.936 +0.052 −0.042 | 448 +18 −17 | ok, 80 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.77; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 93 transits folded at one period: T0 2455688.84228 ± 0.00247, P 14.4858638 ± 0.0000851 d, 403 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-626 b folded, Kepler](figures/Kepler-626_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-626 b subtracted; 85,984 points over 1849.77 d, white noise 6887 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 10.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 68.25132 d | 477500 | 0.29 | 78.24 | 0 | residue (0 transits with data) |
| 87.02093 d | 276700 | 0.319 | 59.93 | 0 | residue (0 transits with data) |
| 63.43871 d | 269200 | 0.29 | 59.39 | 0 | residue (0 transits with data) |
| 73.93868 d | 269100 | 0.29 | 58.4 | 0 | residue (0 transits with data) |
| 80.66071 d | 263100 | 0.406 | 58.36 | 1 | residue (1 transit with data; odd/even depths differ by 49.8σ (268441 and 3630 ppm): an eclipsing binary at 161.3214 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-626 b subtracted; 86,165 points over 1459.45 d, white noise 169.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.41. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.227206 d | 40.85 | 0.828 | 5.44 | 5 | alias |
| 0.7434662 d | 29.67 | 0.318 | 5.1 | 24 | alias |
| 10.74497 d | 76.12 | 0.677 | 5.053 | 2 | alias (one transit deviates (epoch 56, 2.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.0σ) |
| 10.46131 d | 51.86 | 1.39 | 4.944 | 100 | candidate |
| 21.59452 d | 70.12 | 1.42 | 4.597 | 48 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

