# Kepler-1886

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 184417747 | 2 | 2 min | 36,011 | 2460340 to 2460533 |
| Kepler | kplr004385148 | 11 | 29 min | 41,989 | 2455185 to 2456424 |

## Kepler-1886 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 2.13) | — | — | — | — | — | — | — | not run |
| Kepler | 33 | folded (SNR 11.4) | — | 0.02189 +0.00110 −0.00107 | 89.48 +0.34 −0.40 | 0.358 +0.213 −0.225 | 39.41 +3.05 −4.41 | 4.469 +0.230 −0.216 | 479 +49 −46 | ok, 33 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.13; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 42 transits folded at one period: T0 2455810.81502 ± 0.00397, P 24.2759228 ± 0.000269 d, 455 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1886 b folded, Kepler](figures/Kepler-1886_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1886 b subtracted; 35,841 points over 193.358 d, white noise 51760 ppm; periods 0.5 to 42.251 d; the periodogram's noise floor is SNR 4.11. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 4.924361 d | 22600 | 0.667 | 5.729 | 11 | candidate |
| 0.7582085 d | 9265 | 0.561 | 5.116 | 67 | candidate |
| 7.844153 d | 12070 | 2.66 | 5.112 | 8 | candidate |
| 16.22991 d | 14250 | 5.03 | 5.106 | 3 | alias (single event: one transit carries 50% of the SNR²) |
| 22.83492 d | 19570 | 3.9 | 5.003 | 2 | unstable (single event: one transit carries 57% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1886 b subtracted; 41,853 points over 1238.54 d, white noise 603.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.25. Listed: 13.84282 d (408.2 ppm, SNR 13.63, 59 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.84282 d | 408.2 | 4.06 | 13.63 | 59 | threshold |
| 27.68561 d | 471.7 | 3.71 | 10.68 | 30 | alias (secondary eclipse at phase 0.499, 81% of the transit's depth (SNR 8.6): a companion that bright is a star (eclipsing binary)) |
| 6.92147 d | 181.4 | 3.96 | 8.702 | 125 | alias (inconsistent depths: χ²/dof 1.7; odd/even depths differ by 10.4σ; odd/even depths differ by 9.4σ (418 and 26 ppm): an eclipsing binary at 13.8429 d?) |
| 41.52984 d | 443.2 | 3.91 | 8.579 | 21 | alias (secondary eclipse at phase 0.333, 89% of the transit's depth (SNR 7.4): a companion that bright is a star (eclipsing binary)) |
| 55.37269 d | 489.9 | 3.83 | 8.217 | 16 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

