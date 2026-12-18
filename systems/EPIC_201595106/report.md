# EPIC 201595106

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 397052808 | 2 | 2 min | 26,490 | 2459553 to 2460799 |
| K2 | ktwo201595106 | 1 | 29 min | 2,352 | 2457583 to 2457652 |

## EPIC 201595106 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 42 | not recovered (fold SNR 4.68) | — | — | — | — | — | — | — | not run |
| K2 | 47 | folded (SNR 7.67) | — | 0.01376 +0.00172 −0.00161 | 78.74 +2.11 −1.50 | 0.767 +0.084 −0.136 | 3.91 +0.15 −0.13 | 1.157 +0.209 −0.178 | 189 +50 −42 | ok, 48 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.68; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 79 transits folded at one period: T0 2457617.25991 ± 0.00139, P 0.8772897 ± 0.0000614 d, 157 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (63 velocities: HARPS15 · DRS 3.3.6, 63; left out as too coarse for this planet: Gaia RVS): K 4.86 +1.42 −1.09 m/s, mass 0.0218 +0.0064 −0.0050 M Jup (6.9 M⊕), e 0.243 +0.160 −0.162 (consistent with zero: under 0.522 at 95%). The catalogue: K 5.19 m/s, 0.02413252 M Jup, e 0. Also fitted as velocity signals: K2-360 c (K 4.6 m/s).

![EPIC 201595106 b folded, K2](figures/EPIC_201595106_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** EPIC 201595106 b subtracted; 26,352 points over 1245.49 d, white noise 1933 ppm; periods 0.5 to 24.671 d; the periodogram's noise floor is SNR 4.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6213225 d | 489 | 0.435 | 5.839 | 58 | candidate |
| 0.8461129 d | 468.2 | 0.621 | 5.692 | 42 | alias |
| 2.295494 d | 324 | 3.46 | 5.677 | 17 | candidate |
| 0.8192979 d | 326.8 | 1.2 | 5.612 | 44 | unstable |
| 1.906742 d | 638.8 | 0.661 | 5.343 | 19 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** EPIC 201595106 b subtracted; 2,273 points over 69.0389 d, white noise 93.58 ppm; periods 0.5 to 30.216 d; the periodogram's noise floor is SNR 6.91. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 25.54587 d | 6798 | 2.29 | 45.23 | 1 | alias (1 transit with data; odd/even depths differ by 36.6σ (-46 and 6803 ppm): an eclipsing binary at 51.0917 d?) |
| 28.53394 d | 6737 | 2.36 | 44.77 | 1 | alias (1 transit with data; odd/even depths differ by 36.3σ (-95 and 6756 ppm): an eclipsing binary at 57.0679 d?) |
| 23.15921 d | 6370 | 2.83 | 43.07 | 1 | alias (1 transit with data) |
| 25.05189 d | 6534 | 2.91 | 42.75 | 1 | alias (1 transit with data; odd/even depths differ by 34.9σ (7 and 6492 ppm): an eclipsing binary at 50.1038 d?) |
| 27.50664 d | 6335 | 2.98 | 42.53 | 1 | alias (1 transit with data) |

![Periodogram, K2](figures/residual_k2.svg)

