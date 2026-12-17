# Kepler-507

Built 2026-12-16 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27992970 | 11 | 30 min, 2 min, 3 min | 154,261 | 2458683 to 2460584 |
| Kepler | kplr012024120 | 26 | 29 min, 59 s | 622,408 | 2454954 to 2456424 |

## Kepler-507 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 78 | not recovered (fold SNR 2.72) | — | — | — | — | — | — | — | not run |
| Kepler | 323 | folded (SNR 44.6) | — | 0.00906 +0.00020 −0.00021 | 88.68 +0.87 −1.01 | 0.189 +0.135 −0.124 | 8.13 +0.22 −0.24 | 3.311 +0.072 −0.075 | 82 +4 −4 | ok, 160 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.72; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 353 transits folded at one period: T0 2455687.81732 ± 0.00289, P 3.5680833 ± 0.0000243 d, 85.1 ppm in the fold.

Kepler fit: 160 of 319 windows fitted (one in 2), to keep the fit under 60000 points.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-507 b folded, Kepler](figures/Kepler-507_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-507 b subtracted; 153,603 points over 1900.97 d, white noise 2824 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.76. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 76.01632 d | 1748 | 4.21 | 9.08 | 4 | candidate |
| 84.63413 d | 3404 | 1.32 | 8.108 | 2 | candidate (single event: one transit carries 60% of the SNR²) |
| 73.64963 d | 2077 | 3.01 | 8.05 | 2 | candidate (single event: one transit carries 55% of the SNR²) |
| 83.63513 d | 2178 | 2.33 | 8.006 | 3 | candidate (single event: one transit carries 55% of the SNR²) |
| 75.00007 d | 2836 | 1.68 | 7.824 | 3 | candidate (single event: one transit carries 62% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-507 b subtracted; 620,079 points over 1470.42 d, white noise 75.69 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 71.90095 d | 51.51 | 5.84 | 7.556 | 12 | threshold (single event: one transit carries 73% of the SNR²; one transit deviates (epoch 14, 7.3σ; another planet's transit or a gap's edge?)) |
| 35.12982 d | 29.48 | 5.3 | 6.515 | 32 | candidate (one transit deviates (epoch 2, 3.8σ; another planet's transit or a gap's edge?)) |
| 1.782364 d | 24.64 | 0.34 | 6.139 | 226 | residue |
| 0.722221 d | 7.155 | 1.59 | 6.032 | 1582 | candidate |
| 1.912131 d | 7.978 | 3.08 | 5.723 | 610 | alias (inconsistent depths: χ²/dof 1.3) |

![Periodogram, Kepler](figures/residual_kepler.svg)

