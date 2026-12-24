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

**TESS:** Kepler-1980 b subtracted; 36,318 points over 54.5791 d, white noise 93290 ppm; periods 0.5 to 27.29 d; the periodogram's noise floor is SNR 3.35. Listed: 21.4547 d (150100 ppm, SNR 9.723, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 21.4547 d | 150100 | 0.602 | 9.723 | 2 | candidate (single event: one transit carries 81% of the SNR²) |
| 14.72521 d | 193400 | 0.506 | 9.172 | 1 |  (1 transit with data) |
| 14.92199 d | 193000 | 0.508 | 9.167 | 1 |  (1 transit with data) |
| 19.08793 d | 103600 | 0.492 | 7.761 | 3 | alias (single event: one transit carries 93% of the SNR²; one transit deviates (epoch 1, 4.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.5σ; odd/even depths differ by 5.6σ (198432 and 45011 ppm): an eclipsing binary at 38.1759 d?) |
| 10.72627 d | 86570 | 0.571 | 7.718 | 4 | alias (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 2, 4.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.9σ; odd/even depths differ by 5.6σ (29778 and 153631 ppm): an eclipsing binary at 21.4525 d?) |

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
