# Kepler-1537

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271046907 | 4 | 2 min | 74,529 | 2460313 to 2460559 |
| Kepler | kplr008036287 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-1537 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 73 | not recovered (fold SNR 3.25) | — | — | — | — | — | — | — | not run |
| Kepler | 916 | folded (SNR 25) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.25; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 992 transits folded at one period: T0 2455693.80865 ± 0.000846, P 1.4444500 ± 0.00000293 d, 163 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** not fitted: no fit of single transits to join the velocities to.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1537 b subtracted; 74,208 points over 246.344 d, white noise 14760 ppm; periods 0.5 to 93.553 d; the periodogram's noise floor is SNR 4.48. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.9008275 d | 3663 | 0.252 | 6.14 | 116 | candidate |
| 4.587666 d | 5799 | 0.475 | 5.914 | 23 | candidate |
| 2.293794 d | 5216 | 0.294 | 5.848 | 45 | candidate |
| 3.943001 d | 4856 | 0.451 | 4.946 | 24 | candidate |
| 13.70256 d | 4969 | 1.3 | 4.911 | 8 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1537 b subtracted; 64,532 points over 1459.45 d, white noise 248.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.28. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 92.24945 d | 210.2 | 7.36 | 9.125 | 12 | threshold (single event: one transit carries 61% of the SNR²; inconsistent depths: χ²/dof 17.2; odd/even depths differ by 4.4σ; odd/even depths differ by 4.2σ (297 and 100 ppm): an eclipsing binary at 184.4989 d?) |
| 0.6711469 d | 20.03 | 5.1 | 8.89 | 2003 | threshold (inconsistent depths: χ²/dof 1.5) |
| 0.7817096 d | 18.82 | 5.86 | 8.424 | 1723 | threshold (inconsistent depths: χ²/dof 1.7) |
| 4.698258 d | 44.53 | 5.86 | 8.141 | 288 | threshold (inconsistent depths: χ²/dof 1.7) |
| 2.013499 d | 23.72 | 6.69 | 7.187 | 672 | threshold (inconsistent depths: χ²/dof 1.3) |

![Periodogram, Kepler](figures/residual_kepler.svg)

