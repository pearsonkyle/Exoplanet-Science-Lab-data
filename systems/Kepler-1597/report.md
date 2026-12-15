# Kepler-1597

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 158722002 | 5 | 2 min | 85,657 | 2460313 to 2460559 |
| Kepler | kplr006937529 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-1597 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 42 | not recovered (fold SNR 3.07) | — | — | — | — | — | — | — | not run |
| Kepler | 457 | folded (SNR 11.4) | — | 0.00701 +0.00032 −0.00032 | 87.52 +1.61 −1.56 | 0.288 +0.163 −0.184 | 6.59 +0.29 −0.32 | 3.275 +0.156 −0.155 | 49 +5 −4 | ok, 454 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.07; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 489 transits folded at one period: T0 2455693.20503 ± 0.00298, P 2.9464889 ± 0.0000209 d, 47.4 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1597 b folded, Kepler](figures/Kepler-1597_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1597 b subtracted; 85,192 points over 246.344 d, white noise 13250 ppm; periods 0.5 to 90.487 d; the periodogram's noise floor is SNR 4.76. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 27.31447 d | 7715 | 5.53 | 10.31 | 4 | candidate (single event: one transit carries 51% of the SNR²; one transit deviates (epoch 1, -4.5σ; another planet's transit or a gap's edge?)) |
| 31.91239 d | 6443 | 6.85 | 10.07 | 3 | candidate (single event: one transit carries 73% of the SNR²; one transit deviates (epoch 6, 3.8σ; another planet's transit or a gap's edge?)) |
| 39.69912 d | 5753 | 7.37 | 9.179 | 3 | candidate (single event: one transit carries 75% of the SNR²; one transit deviates (epoch 0, -4.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.3σ; odd/even depths differ by 5.4σ (10481 and 3439 ppm): an eclipsing binary at 79.3982 d?) |
| 75.55936 d | 9114 | 4.26 | 9.039 | 2 | candidate (single event: one transit carries 76% of the SNR²) |
| 26.22176 d | 4854 | 5.48 | 8.962 | 6 | candidate (single event: one transit carries 54% of the SNR²; inconsistent depths: χ²/dof 13.5) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1597 b subtracted; 64,570 points over 1459.45 d, white noise 203.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.13. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.981609 d | 38.84 | 3.16 | 7.877 | 334 | threshold |
| 7.963259 d | 40.24 | 3.39 | 5.946 | 165 | alias |
| 1.990824 d | 19.45 | 3.21 | 5.637 | 672 | alias (odd/even depths differ by 5.4σ; odd/even depths differ by 5.3σ (38 and 2 ppm): an eclipsing binary at 3.9816 d?) |
| 1.168216 d | 35.89 | 0.482 | 5.27 | 0 |  (0 transits with data) |
| 1.327445 d | 26.13 | 1.02 | 5.22 | 81 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

