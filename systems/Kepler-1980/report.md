# Kepler-1980

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 139036617 | 2 | 2 min | 36,495 | 2460313 to 2460367 |
| Kepler | kplr003559860 | 13 | 29 min | 50,193 | 2455003 to 2456424 |

## Kepler-1980 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 3.47) | — | — | — | — | — | — | — | not run |
| Kepler | 30 | folded (SNR 7.66) | — | 0.01932 +0.00141 −0.00141 | 88.86 +0.25 −0.21 | 0.659 +0.089 −0.114 | 33.27 +2.25 −2.17 | 5.911 +0.466 −0.519 | 373 +57 −52 | ok, 29 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.47; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 38 transits folded at one period: T0 2455720.59133 ± 0.00738, P 33.0259063 ± 0.000594 d, 325 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1980 b folded, Kepler](figures/Kepler-1980_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1980 b subtracted; 36,312 points over 54.5764 d, white noise 93290 ppm; periods 0.5 to 27.288 d; the periodogram's noise floor is SNR 3.24. Listed: 21.45244 d (119800 ppm, SNR 8.949, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 21.45244 d | 119800 | 1.23 | 8.949 | 2 | candidate (single event: one transit carries 74% of the SNR²) |
| 9.503272 d | 96150 | 0.36 | 7.502 | 5 | alias (single event: one transit carries 78% of the SNR²; one transit deviates (epoch 2, 4.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 3.1σ) |
| 10.72533 d | 86730 | 0.571 | 7.38 | 4 | alias (single event: one transit carries 79% of the SNR²; one transit deviates (epoch 2, 4.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.6σ; odd/even depths differ by 5.4σ (27935 and 155187 ppm): an eclipsing binary at 21.4507 d?) |
| 27.1382 d | 60610 | 1.86 | 7.272 | 2 | candidate (single event: one transit carries 84% of the SNR²; odd/even depths differ by 3.1σ; odd/even depths differ by 5.7σ (175327 and 36642 ppm): an eclipsing binary at 54.2764 d?) |
| 14.0756 d | 32490 | 5.62 | 7.168 | 3 | candidate (single event: one transit carries 60% of the SNR²; one transit deviates (epoch 0, -4.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.4σ; odd/even depths differ by 7.1σ (188482 and 21875 ppm): an eclipsing binary at 28.1512 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1980 b subtracted; 50,050 points over 1421.19 d, white noise 680.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 58.93743 d | 506.7 | 3.21 | 7.002 | 17 | candidate |
| 22.9213 d | 344.5 | 1.76 | 5.439 | 40 | alias |
| 19.31837 d | 355.4 | 1.09 | 5.29 | 11 | candidate |
| 22.07066 d | 387.5 | 1.24 | 5.278 | 16 | alias |
| 3.335042 d | 219.9 | 0.518 | 5.252 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

