# K2-157

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 349445372 | 2 | 2 min | 25,648 | 2459554 to 2460799 |
| K2 | ktwo201130233 | 1 | 29 min | 2,408 | 2457583 to 2457652 |

## K2-157 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 98 | not recovered (fold SNR 3.79) | — | — | — | — | — | — | — | not run |
| K2 | 136 | folded (SNR 7.83) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.79; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 189 transits folded at one period: T0 2457617.15620 ± 0.00176, P 0.3652975 ± 0.0000323 d, 91 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-157 b subtracted; 25,529 points over 1244.85 d, white noise 3390 ppm; periods 0.5 to 24.671 d; the periodogram's noise floor is SNR 4.3. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.695588 d | 1761 | 0.903 | 6.057 | 7 | candidate |
| 1.459969 d | 1364 | 0.425 | 5.957 | 24 | residue |
| 0.9220843 d | 717.1 | 0.864 | 5.66 | 39 | candidate |
| 0.7301496 d | 899.6 | 0.434 | 5.607 | 48 | residue |
| 0.6258041 d | 735.5 | 0.511 | 5.452 | 58 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-157 b subtracted; 2,351 points over 69.0389 d, white noise 124.9 ppm; periods 0.5 to 30.216 d; the periodogram's noise floor is SNR 9.79. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 15.76172 d | 5140 | 0.698 | 37.04 | 0 | threshold (0 transits with data) |
| 23.33319 d | 4590 | 1.37 | 35.79 | 0 | alias (0 transits with data) |
| 23.0432 d | 4711 | 1.91 | 35.68 | 1 | alias (1 transit with data; odd/even depths differ by 23.8σ (203 and 4668 ppm): an eclipsing binary at 46.0864 d?) |
| 7.859602 d | 2950 | 0.954 | 33.25 | 0 | alias (0 transits with data) |
| 12.51566 d | 3199 | 0.681 | 30.89 | 0 | alias (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)
