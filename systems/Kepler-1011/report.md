# Kepler-1011

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 273130565 | 2 | 2 min | 32,146 | 2460507 to 2460559 |
| Kepler | kplr009965957 | 14 | 29 min | 51,732 | 2454965 to 2456424 |

## Kepler-1011 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 3.01) | — | — | — | — | — | — | — | not run |
| Kepler | 186 | folded (SNR 34.4) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.01; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 204 transits folded at one period: T0 2455694.66027 ± 0.00135, P 5.7531980 ± 0.0000184 d, 605 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1011 b subtracted; 31,956 points over 52.6542 d, white noise 28050 ppm; periods 0.5 to 26.327 d; the periodogram's noise floor is SNR 3.06. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.41222 d | 11200 | 2.61 | 5.546 | 3 | candidate |
| 9.55379 d | 9705 | 1.9 | 5.353 | 5 | candidate |
| 0.910094 d | 5023 | 0.815 | 5.331 | 49 | candidate |
| 1.368191 d | 7351 | 0.541 | 5.247 | 33 | candidate |
| 1.08467 d | 3415 | 1.58 | 4.773 | 41 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1011 b subtracted; 51,544 points over 1459.45 d, white noise 382.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.2. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 17.26372 d | 159.1 | 5.68 | 9.895 | 61 | residue (inconsistent depths: χ²/dof 5.3; secondary eclipse at phase 0.354, 88% of the transit's depth (SNR 8.6): a companion that bright is a star (eclipsing binary)) |
| 51.53773 d | 403 | 1.2 | 6.318 | 10 | alias (single event: one transit carries 82% of the SNR²; inconsistent depths: χ²/dof 19.4; odd/even depths differ by 3.4σ; odd/even depths differ by 3.8σ (699 and 203 ppm): an eclipsing binary at 103.0755 d?) |
| 49.96076 d | 426.4 | 0.768 | 5.906 | 0 |  (0 transits with data) |
| 40.77878 d | 166.2 | 4.48 | 5.667 | 24 | candidate |
| 36.03878 d | 204 | 2.14 | 5.23 | 28 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

