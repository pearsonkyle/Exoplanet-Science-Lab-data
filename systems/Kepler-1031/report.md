# Kepler-1031

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 27769737 | 8 | 30 min, 2 min | 103,532 | 2458683 to 2460584 |
| Kepler | kplr011253711 | 17 | 29 min | 64,795 | 2454965 to 2456424 |

## Kepler-1031 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 157 | not recovered (fold SNR 3.88) | — | — | — | — | — | — | — | not run |
| Kepler | 1093 | folded (SNR 17.7) | — | 0.00704 +0.00032 −0.00031 | 86.39 +2.55 −3.31 | 0.236 +0.182 −0.167 | 3.66 +0.27 −0.24 | 2.496 +0.148 −0.145 | 50 +5 −4 | ok, 380 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.88; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 1169 transits folded at one period: T0 2455694.06253 ± 0.00205, P 1.2262240 ± 0.00000597 d, 47.1 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1031 b folded, Kepler](figures/Kepler-1031_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1031 b subtracted; 102,936 points over 1900.97 d, white noise 11990 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.28. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 82.88106 d | 4838 | 5.08 | 6.459 | 3 | candidate (single event: one transit carries 63% of the SNR²) |
| 17.23797 d | 3825 | 2.55 | 6.398 | 12 | candidate |
| 85.1993 d | 7074 | 2.01 | 6.044 | 3 | candidate |
| 1.414732 d | 1348 | 0.713 | 4.982 | 98 | candidate |
| 6.123813 d | 1952 | 1.49 | 4.82 | 30 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1031 b subtracted; 64,590 points over 1459.45 d, white noise 165.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.27. Listed: 17.79102 d (359.5 ppm, SNR 36.36, 74 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 17.79102 d | 359.5 | 2.58 | 36.36 | 74 | threshold |
| 8.895511 d | 185.9 | 2.52 | 26.31 | 150 | alias (inconsistent depths: χ²/dof 5.5; odd/even depths differ by 25.0σ; odd/even depths differ by 24.6σ (364 and 15 ppm): an eclipsing binary at 17.7910 d?) |
| 35.58188 d | 357.1 | 2.56 | 25.96 | 39 | alias (secondary eclipse at phase 0.499, 93% of the transit's depth (SNR 23.1): a companion that bright is a star (eclipsing binary)) |
| 5.930384 d | 119.9 | 2.6 | 21.19 | 225 | alias (inconsistent depths: χ²/dof 4.9) |
| 53.3735 d | 351.3 | 2.69 | 21.18 | 25 | alias (secondary eclipse at phase 0.333, 99% of the transit's depth (SNR 21.0): a companion that bright is a star (eclipsing binary)) |

![Periodogram, Kepler](figures/residual_kepler.svg)

